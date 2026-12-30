---
maturity: incubating
maturitySince: 2026-12-14
version: "0.1"
componentId: session-start-context-typescript
category: hook
language: TypeScript
related:
  - "[[Hook]]"
  - "[[Session Start Context Hook - Java]]"
  - "[[Type Check Hook - TypeScript]]"
  - "[[Test on Edit Hook - TypeScript]]"
  - "[[Test Gate Hook - TypeScript]]"
  - "[[Dependency Vulnerability Scan Hook - TypeScript]]"
  - "[[Native Rebuild Reminder Hook - React Native]]"
summary: "A SessionStart hook that prints a few lines of context before Claude's first turn — package manager (packageManager field, then lockfile), the workspace layout and what each workspace is (React Native app, Node GraphQL API, plain package), a Node version mismatch, stale iOS Pods, and the git branch/dirty count. It also defines the shared detect-package-manager.sh helper that the rest of the TypeScript hook set sources."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **`SessionStart`** hook that gives Claude the facts it most often gets wrong in a JS/TS repo — which package manager, which workspace is which, whether the local environment is out of sync — before its first turn. The output is injected as plain text, per [[Hook]]'s `SessionStart` semantics. It's the TypeScript counterpart of [[Session Start Context Hook - Java]], and it also defines the shared helper library the other TypeScript hooks use.

## What it's for

The TypeScript version of the Java "Maven or Gradle?" problem is **"npm, pnpm, Yarn, or Bun?"**. Getting it wrong is worse than a failed command. Running `npm install` in a pnpm repo creates a second lockfile and an install that disagrees with CI, and the mistake gets committed if nobody notices. A monorepo adds a second question: running `test` at the root does something different from running it inside `apps/mobile` or `apps/api`, and Claude needs to know which workspace is the React Native app and which is the Node API before it touches either.

Two local-environment problems are also worth catching before Claude starts debugging the wrong thing:

- **A Node version mismatch** against `.nvmrc`/`.node-version`. This leads to native-module build failures and lockfile churn that look like code problems.
- **Stale iOS Pods.** The JS side installed a native dependency but `pod install` hasn't run, so the iOS build fails in a way that has nothing to do with the code Claude just wrote (see [[Native Rebuild Reminder Hook - React Native]]).

See [[Hook]] for the general mechanics. This note only covers what's specific to this hook and the shared helper.

## Setup

### The shared helper

`.claude/hooks/lib/detect-package-manager.sh` does for the TypeScript set what `detect-build-tool.sh` does for the Java set: one place for "what kind of project is this," which every other hook sources instead of re-detecting. It follows the same rule as the Java helper, **never assume one tool.** It supports npm, pnpm, Yarn (classic and Berry), and Bun, plus Turborepo and Nx as task runners, and it returns `unknown` instead of guessing.

| Function | Returns | Used by |
|---|---|---|
| `detect_package_manager` | `pnpm` / `yarn` / `bun` / `npm` / `unknown`. The `packageManager` field (Corepack) wins over lockfiles because it's explicit. | every hook |
| `yarn_flavor` | `berry` / `classic` (`.yarnrc.yml` or `packageManager: yarn@2+` means Berry) | [[Test Gate Hook - TypeScript]], [[Dependency Vulnerability Scan Hook - TypeScript]] |
| `list_lockfiles` | lockfiles present at the root | this hook |
| `find_package_root` / `find_up` | nearest `package.json` / nearest named file (e.g. `tsconfig.json`, `eslint.config.js`) above a file, stopping at the project root. Works for a path that doesn't exist yet (a `Write` creating a new file) via `existing_dir`. Both fail for a path outside the project. | most hooks |
| `in_project <path>` / `project_root` / `abs_path` | whether a path is inside the project / the canonical (symlink-resolved) project root that every upward walk stops at / a file's canonical path, comparable with both | every per-file hook |
| `find_bin <dir> <bin>` | path to a locally installed CLI in `node_modules/.bin`, walking up | [[Format & Lint Hook - TypeScript (Prettier + ESLint)]], [[Format & Lint Hook - TypeScript (Biome)]] |
| `pm_exec <dir> <bin> ...` | runs a locally installed CLI (`tsc`, `jest`, `vitest`, `turbo`, `nx`, `graphql-codegen`) with `<dir>` as cwd | most hooks |
| `detect_task_runner` | `turbo` / `nx` / `pnpm` / `yarn-berry` / `yarn-classic` / `bun` / `npm` / `single` | this hook, [[Test Gate Hook - TypeScript]] |
| `list_workspaces` / `classify_package` | workspace dirs / a short label for what a package is | this hook |

`pm_exec` deliberately **prefers `node_modules/.bin`**, walking up to the project root, over `npx`/`pnpm exec`/`yarn`. That's faster (no package-manager startup on every edit), it can't hit the network, and it always uses the version the project pinned. It falls back to the package manager only when there's no `node_modules` at all, which is Yarn Plug'n'Play.

```bash
#!/usr/bin/env bash
# .claude/hooks/lib/detect-package-manager.sh
# Shared helpers for the TypeScript hook set. Source this file; don't run it.

# Echoes pnpm | yarn | bun | npm | unknown.
# The packageManager field (Corepack) wins over lockfiles because it's explicit.
# No field and no lockfile -> "unknown", never a guess.
detect_package_manager() {
  local root="${1:-$CLAUDE_PROJECT_DIR}" field=""
  if [[ -f "$root/package.json" ]]; then
    field=$(jq -r '.packageManager // empty' "$root/package.json" 2>/dev/null)
    field="${field%%@*}"
  fi
  case "$field" in pnpm|yarn|bun|npm) echo "$field"; return ;; esac
  if   [[ -f "$root/pnpm-lock.yaml" ]]; then echo pnpm
  elif [[ -f "$root/yarn.lock" ]]; then echo yarn
  elif [[ -f "$root/bun.lock" || -f "$root/bun.lockb" ]]; then echo bun
  elif [[ -f "$root/package-lock.json" ]]; then echo npm
  else echo unknown
  fi
}

# Echoes berry | classic. Only meaningful when the package manager is yarn.
yarn_flavor() {
  local root="${1:-$CLAUDE_PROJECT_DIR}" field
  field=$(jq -r '.packageManager // empty' "$root/package.json" 2>/dev/null)
  # An explicit packageManager version wins over the presence of .yarnrc.yml.
  if [[ "$field" =~ ^yarn@1\. ]]; then echo classic
  elif [[ "$field" =~ ^yarn@[0-9] || -f "$root/.yarnrc.yml" ]]; then echo berry
  else echo classic; fi
}

# Space-separated list of lockfiles present at the root.
list_lockfiles() {
  local root="${1:-$CLAUDE_PROJECT_DIR}" f out=()
  for f in pnpm-lock.yaml yarn.lock bun.lock bun.lockb package-lock.json; do
    [[ -f "$root/$f" ]] && out+=("$f")
  done
  echo "${out[*]:-}"
}

# Canonical (symlink-resolved, no trailing slash) project root. Every upward walk
# compares against this, so a CLAUDE_PROJECT_DIR given as /tmp/x/ or via a symlink
# (macOS: /tmp -> /private/tmp) can't let the walk escape into a parent directory.
project_root() { (cd "${CLAUDE_PROJECT_DIR:-.}" 2>/dev/null && pwd -P); }

# Absolute, symlink-resolved path of the nearest existing directory containing path $1
# (the file itself may not exist yet — e.g. a Write that creates it).
existing_dir() {
  local dir; dir="$(dirname "$1")"
  while [[ ! -d "$dir" && "$dir" != "/" && "$dir" != "." ]]; do dir="$(dirname "$dir")"; done
  (cd "$dir" 2>/dev/null && pwd -P)
}

# Canonical absolute path of an existing file (symlinks in its directory resolved), so
# it can be compared with project_root and the paths find_up / find_package_root return.
abs_path() { local d; d=$(existing_dir "$1") && echo "$d/$(basename "$1")"; }

# True if path $1 is inside the project. Hooks skip files outside it.
in_project() {
  local dir root; root=$(project_root) || return 1
  dir=$(existing_dir "$1") || return 1
  [[ "$dir" == "$root" || "$dir" == "$root"/* ]]
}

# Nearest directory at or above $1 containing a package.json, stopping at the project
# root. Fails for a path outside the project.
find_package_root() {
  local dir root; root=$(project_root) || return 1
  dir=$(existing_dir "$1") || return 1
  [[ "$dir" == "$root" || "$dir" == "$root"/* ]] || return 1
  while :; do
    [[ -f "$dir/package.json" ]] && { echo "$dir"; return 0; }
    [[ "$dir" == "$root" || "$dir" == "/" ]] && return 1
    dir="$(dirname "$dir")"
  done
}

# Nearest file named $2 at or above the directory of $1, stopping at the project root.
find_up() {
  local dir root name="$2"; root=$(project_root) || return 1
  dir=$(existing_dir "$1") || return 1
  [[ "$dir" == "$root" || "$dir" == "$root"/* ]] || return 1
  while :; do
    [[ -f "$dir/$name" ]] && { echo "$dir/$name"; return 0; }
    [[ "$dir" == "$root" || "$dir" == "/" ]] && return 1
    dir="$(dirname "$dir")"
  done
}

# Path to a locally installed CLI in node_modules/.bin, walking up from directory $1
# to the project root. Empty (and status 1) if it isn't installed.
find_bin() {
  local dir bin="$2" root; root=$(project_root) || return 1
  dir=$(cd "$1" 2>/dev/null && pwd -P) || return 1
  [[ "$dir" == "$root" || "$dir" == "$root"/* ]] || return 1
  while :; do
    [[ -x "$dir/node_modules/.bin/$bin" ]] && { echo "$dir/node_modules/.bin/$bin"; return 0; }
    [[ "$dir" == "$root" || "$dir" == "/" ]] && return 1
    dir="$(dirname "$dir")"
  done
}

# Run a locally installed CLI (tsc, jest, vitest, ...) with directory $1 as cwd.
# Prefers node_modules/.bin (via find_bin) so it never touches a global install or
# the network; falls back to the package manager for Yarn PnP (no node_modules).
pm_exec() {
  local from="$1" bin="$2" path; shift 2
  if path=$(find_bin "$from" "$bin"); then
    (cd "$from" && "$path" "$@"); return
  fi
  case "$(detect_package_manager "${CLAUDE_PROJECT_DIR:-.}")" in
    pnpm) (cd "$from" && pnpm exec "$bin" "$@") ;;
    yarn) (cd "$from" && yarn "$bin" "$@") ;;   # PnP; note: a script with the same name wins
    bun)  (cd "$from" && bun x "$bin" "$@") ;;
    *)    (cd "$from" && npx --no -- "$bin" "$@") ;;
  esac
}

# Echoes turbo | nx | pnpm | yarn-berry | yarn-classic | bun | npm | single
# — how to run a script across changed workspaces. Task runners win over the package manager.
detect_task_runner() {
  local root="${1:-$CLAUDE_PROJECT_DIR}" pm
  [[ -f "$root/turbo.json" ]] && { echo turbo; return; }
  [[ -f "$root/nx.json" ]] && { echo nx; return; }
  pm=$(detect_package_manager "$root")
  if [[ "$pm" == pnpm && -f "$root/pnpm-workspace.yaml" ]]; then echo pnpm; return; fi
  if jq -e '.workspaces' "$root/package.json" >/dev/null 2>&1; then
    case "$pm" in
      yarn) echo "yarn-$(yarn_flavor "$root")" ;;
      bun)  echo bun ;;
      *)    echo npm ;;
    esac
    return
  fi
  echo single
}

# Workspace directories (relative to root), one per line. Empty for a single-package repo.
list_workspaces() {
  local root="${1:-$CLAUDE_PROJECT_DIR}" globs g d
  if [[ -f "$root/pnpm-workspace.yaml" ]]; then
    # Only the list under the top-level "packages:" key (pnpm 10 keeps other lists in
    # this file, e.g. onlyBuiltDependencies), with quotes and trailing # comments removed.
    globs=$(awk '
      /^[^[:space:]#]/ { inpk = ($0 ~ /^packages:/); next }
      inpk && /^[[:space:]]*-/ {
        l = $0; sub(/[[:space:]]#.*$/, "", l); sub(/^[[:space:]]*-[[:space:]]*/, "", l)
        gsub(/["\047]/, "", l); sub(/[[:space:]]+$/, "", l); if (l != "") print l
      }' "$root/pnpm-workspace.yaml")
  else
    globs=$(jq -r '(.workspaces | if type=="object" then .packages else . end) // [] | .[]' "$root/package.json" 2>/dev/null)
  fi
  (
    cd "$root" || exit 0
    shopt -s nullglob; shopt -s globstar 2>/dev/null   # globstar needs bash 4+; macOS ships 3.2
    while IFS= read -r g; do
      [[ -z "$g" || "$g" == !* ]] && continue
      for d in $g; do [[ -f "$d/package.json" && "$d" != *node_modules* ]] && echo "${d%/}"; done
    done <<< "$globs"
  ) | sort -u
}

# Short label for what a package is, from its dependencies.
classify_package() {
  local pkg_json="$1" deps
  deps=$(jq -r '[(.dependencies // {}), (.devDependencies // {})] | add | keys[]' "$pkg_json" 2>/dev/null)
  if grep -qx 'react-native' <<< "$deps"; then
    grep -qx 'expo' <<< "$deps" && echo "React Native, Expo" || echo "React Native, bare"
  elif grep -qxE '@apollo/server|graphql-yoga|mercurius|@nestjs/graphql|graphql-http' <<< "$deps"; then
    echo "Node GraphQL API"
  elif grep -qxE 'express|fastify|koa|hono|@nestjs/core' <<< "$deps"; then
    echo "Node API"
  else
    echo "package"
  fi
}
```

### The hook script

`.claude/hooks/session-start-context.sh`:

```bash
#!/usr/bin/env bash
# .claude/hooks/session-start-context.sh
set -uo pipefail

source "${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/lib/detect-package-manager.sh"

cd "$CLAUDE_PROJECT_DIR" 2>/dev/null || exit 0
[[ -f package.json ]] || exit 0   # Not a JS/TS project — say nothing.

# --- Package manager ---
pm=$(detect_package_manager "$CLAUDE_PROJECT_DIR")
if [[ "$pm" == "unknown" ]]; then
  echo "Package manager: not determined (no packageManager field, no lockfile) — ask before installing anything."
else
  echo "Package manager: $pm — use '$pm install', '$pm run test', '$pm run typecheck'. Don't use any other package manager in this repo."
fi

lockfiles=$(list_lockfiles "$CLAUDE_PROJECT_DIR")
if (( $(wc -w <<< "$lockfiles") > 1 )); then
  echo "Warning: more than one lockfile ($lockfiles) — one was probably created by the wrong tool. Don't add to it; flag it to the maintainer."
fi

# --- Layout: workspaces and what each one is ---
runner=$(detect_task_runner "$CLAUDE_PROJECT_DIR")
workspaces=$(list_workspaces "$CLAUDE_PROJECT_DIR")
if [[ -n "$workspaces" ]]; then
  parts=(); count=0; total=$(wc -l <<< "$workspaces" | tr -d ' ')
  while IFS= read -r ws; do
    (( count++ < 6 )) && parts+=("$ws ($(classify_package "$ws/package.json"))")
  done <<< "$workspaces"
  line=$(printf '%s · ' "${parts[@]}"); line="${line% · }"
  (( total > 6 )) && line="$line · +$((total - 6)) more"
  echo "Workspaces [$runner]: $line"
else
  echo "Layout: single package ($(classify_package package.json))"
fi

# --- Node version vs the pinned one (only printed when they differ) ---
pinned=""
for f in .nvmrc .node-version; do
  [[ -f "$f" ]] && { pinned=$(head -n1 "$f" | tr -d '[:space:]v'); break; }
done
if [[ "$pinned" =~ ^[0-9]+ ]]; then
  want="${BASH_REMATCH[0]}"
  have=$(node -v 2>/dev/null | sed -E 's/^v([0-9]+).*/\1/')
  if [[ -z "$have" ]]; then
    echo "Node: repo pins $pinned but node isn't on PATH."
  elif [[ "$have" != "$want" ]]; then
    echo "Node: repo pins $pinned but this shell has $(node -v) — switch versions before installing or building."
  fi
fi

# --- iOS Pods drift (same check CocoaPods' own Xcode build phase runs) ---
for dir in . $workspaces; do
  lock="$dir/ios/Podfile.lock"
  [[ -f "$lock" ]] || continue
  if [[ ! -f "$dir/ios/Pods/Manifest.lock" ]]; then
    echo "iOS Pods not installed in ${dir#./} — run 'cd ${dir#./}/ios && pod install' before an iOS build."
  elif ! cmp -s "$lock" "$dir/ios/Pods/Manifest.lock"; then
    echo "iOS Pods out of date in ${dir#./} — Podfile.lock and Pods/Manifest.lock differ; run pod install before an iOS build."
  fi
done

# --- Git ---
branch=$(git branch --show-current 2>/dev/null || true)
if [[ -n "$branch" ]]; then
  changed=$(git status --short 2>/dev/null | wc -l | tr -d ' ')
  echo "Git branch: $branch ($changed uncommitted file(s))"
fi

exit 0
```

### What it prints

This is real output from a test pnpm monorepo: an Expo app, an Apollo API, a shared package, a stray `package-lock.json`, a mismatched `.nvmrc`, and drifted Pods.

```text
Package manager: pnpm — use 'pnpm install', 'pnpm run test', 'pnpm run typecheck'. Don't use any other package manager in this repo.
Warning: more than one lockfile (pnpm-lock.yaml package-lock.json) — one was probably created by the wrong tool. Don't add to it; flag it to the maintainer.
Workspaces [pnpm]: apps/api (Node GraphQL API) · apps/mobile (React Native, Expo) · packages/shared (package)
Node: repo pins 20.11.1 but this shell has v22.22.2 — switch versions before installing or building.
iOS Pods out of date in apps/mobile — Podfile.lock and Pods/Manifest.lock differ; run pod install before an iOS build.
Git branch: main (8 uncommitted file(s))
```

In a healthy repo, only the package-manager, workspaces, and git lines appear. The warning, Node, and Pods lines only show up when something is actually wrong.

### Keep the output short

As with the Java version, exit-0 stdout from `SessionStart` goes **straight into Claude's context** on every session. The script limits itself to one line per fact, shows at most six workspaces (then `+N more`), and prints the Node and Pods lines only when they report a problem.

### Gitignore the hook state folder

Several hooks in this set keep local caches under `.claude/hooks/state/`: [[Type Check Hook - TypeScript]]'s error baseline, [[Test on Edit Hook - TypeScript]]'s pass/fail cache, [[Test Gate Hook - TypeScript]]'s last-green fingerprint, and [[Dependency Vulnerability Scan Hook - TypeScript]]'s audit snapshot. Add it to `.gitignore` once, when the first of these hooks is set up:

```gitignore
.claude/hooks/state/
```

## Usage

`.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/session-start-context.sh",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

No matcher, so it fires on `startup`, `resume`, `clear`, and `compact`, for the same reasons given in [[Session Start Context Hook - Java]]. The same `"matcher": "startup"` option applies if the repeat on `resume` gets annoying.

## Notes

- **Must be a `command` hook.** MCP-tool hooks aren't available at `SessionStart` (see [[Hook]]).
- **Keep it fast and offline.** It checks file existence, reads a few `package.json` files with `jq`, and runs `node -v`, `cmp`, and `git`. Never add `pod install`, a package-manager install, or anything that uses the network. A session can't start until this finishes.
- **Expo vs bare is detected, not decided.** The `React Native, Expo` / `React Native, bare` label comes from whether `expo` is a dependency, so this note works either way. That early project decision still matters elsewhere, mainly [[Protected File Guard Hook - TypeScript]], which has to know whether `ios/`/`android/` are generated.
- **Workspace classification is a dependency heuristic.** "Node GraphQL API" means the package depends on a GraphQL *server* library (`@apollo/server`, `graphql-yoga`, `mercurius`, `@nestjs/graphql`, `graphql-http`). Plain `graphql` doesn't count, because the RN client depends on it too. Extend the lists in `classify_package` if the API uses something else. A wrong label only makes this line misleading; nothing else depends on it.
- **Only `.nvmrc` / `.node-version` are compared, by major version.** `engines.node` ranges (`>=20 <23`) would need a semver parser, and aliases like `lts/*` are skipped rather than guessed.
- **The Pods check is the one CocoaPods itself uses.** The `[CP] Check Pods Manifest.lock` build phase compares the same two files. It's silent when there's no `ios/` folder, which is the normal state for an Expo prebuild (CNG) project before `expo prebuild` runs.
- **Yarn PnP caveat:** with no `node_modules`, `pm_exec` falls back to `yarn <bin>`, and Yarn runs a *script* with that name before a binary. That only matters if someone adds a script literally named `tsc` or `jest`.
- **Review fixes (2026-10-01).** Upward walks (`find_package_root`, `find_up`, `find_bin`) now compare against a canonical project root (`pwd -P`). With a trailing slash on `CLAUDE_PROJECT_DIR` or a symlinked project path they used to miss the root and keep climbing, so a `package.json` *above* the project was picked up as the edited file's package. They also fail for files outside the project, and every per-file hook skips those via `in_project` (Prettier was formatting `/tmp/x.ts`). Returned paths are symlink-resolved, so callers should compare them with `project_root`, not the raw `CLAUDE_PROJECT_DIR`. `list_workspaces` now reads only the `packages:` list of `pnpm-workspace.yaml`, tolerating trailing `# comments`; a commented entry used to be dropped (checked: `- "apps/*"   # apps` hid both apps), and pnpm 10's `onlyBuiltDependencies:` list was read as workspace globs. An explicit `packageManager: yarn@1.x` now wins over a stray `.yarnrc.yml`.
- **Written for macOS's bash 3.2.** No associative arrays or `mapfile`. `globstar` is enabled only if the shell supports it, so a `**` workspace glob degrades to `*` on stock macOS bash. Tested 2026-09-28 on bash 5 against npm 10.9, pnpm 10.28, Yarn 1.22 and 4.18, and Bun 1.4 repos, but not yet run on bash 3.2 itself.

## Promotion log

- 2026-12-14: idea → incubating. Registered on a React Native app; no run has been confirmed from project files. Incubating because it is installed. The idea-to-candidate checks have not been run, and no evaluation note exists yet.
