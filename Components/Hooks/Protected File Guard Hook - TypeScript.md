---
maturity: incubating
maturitySince: 2026-12-14
version: "0.1"
componentId: protected-file-guard-ts
category: hook
language: TypeScript
related:
  - "[[Hook]]"
  - "[[Protected File Guard Hook - Java]]"
  - "[[GraphQL Schema Check Hook - GraphQL]]"
  - "[[Session Start Context Hook - TypeScript]]"
  - "[[Secret & PII Exposure Guard Hook]]"
  - "[[Native Rebuild Reminder Hook - React Native]]"
summary: "A PreToolUse hook (Edit|MultiEdit|Write|NotebookEdit, plus file writes made through Bash) that hard-blocks hand-edits to files a tool owns. Always blocked: JS/Pods lockfiles, node_modules and build output, __generated__/ and @generated files, Expo-prebuild native folders (detected from .gitignore), drizzle metadata, and the GraphQL breaking-change allowlist. Postgres migrations for node-pg-migrate, Knex, Kysely, TypeORM, Prisma, and Drizzle are blocked once they're on origin/main."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **`PreToolUse`** hook on `Edit|MultiEdit|Write|NotebookEdit` and `Bash` (for commands that write a file: `>`, `tee`, `sed -i`, `cp`, `mv`, …) that stops Claude from hand-editing files that a tool owns: lockfiles, build output, generated code, and generated native folders. It uses the same two tiers as [[Protected File Guard Hook - Java]]: most paths are **always** blocked, and **migrations** are blocked only once they've reached `origin/main`. Exit code 2 stops the edit before it happens.

## What it's for

The reasoning is the same as the Java version: some files are regenerated or re-resolved by a tool, so a hand edit is either silently lost on the next run or corrupts something the tool depends on. This stack has more of those files than a Maven project, and several of them regenerate without warning:

- **Lockfiles** (`pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`, `bun.lock`, `ios/Podfile.lock`). A hand-edited lockfile disagrees with what the package manager would resolve, which means CI installs something different from local.
- **GraphQL codegen output.** It's overwritten on the next codegen run, which [[GraphQL Schema Check Hook - GraphQL]] triggers on every schema edit. A "fix" made there disappears within minutes.
- **Expo prebuild (CNG) native folders.** In a Continuous Native Generation project, `ios/` and `android/` are generated from `app.json` / `app.config.*` and config plugins. `expo prebuild --clean` wipes hand edits. The real fix goes in the config or a config plugin.
- **Applied migrations.** Editing one after CI/CD has run it against the shared dev database makes history and schema disagree.

## Setup

### What's protected, and how each case is detected

The stub listed two open questions: Expo or bare, and which migration tool. Neither needs answering before this hook works. Following the Maven-and-Gradle rule, both are **detected** instead of configured.

**Always blocked:**

| Rule | Matches | Why |
|---|---|---|
| git internals | anything under `.git/` | Use git commands |
| Lockfiles | `package-lock.json`, `npm-shrinkwrap.json`, `pnpm-lock.yaml`, `yarn.lock`, `bun.lock`, `bun.lockb`, `Podfile.lock` | Only change by running the tool. The message names the repo's own package manager. |
| Installed / generated / build output | any path segment `node_modules/`, `__generated__/`, `.expo/`, `.turbo/`, `ios/Pods/`, `ios/build/`, `android/app/build/`, `android/build/`, `android/.gradle/`, `coverage/` | Regenerated; hand edits are lost |
| Build output that might be source | `dist/`, `build/`, `out/`, **only when gitignored** | Some repos have a real `src/build/` folder; checked: `src/build/index.ts` passed, gitignored `dist/index.js` was blocked |
| `@generated` header | first 5 lines of the existing file, or of the content a `Write` is about to create | Covers codegen output wherever it lives, and Prisma/protobuf-style generated files |
| Generated native folders | files under `ios/` or `android/` that **`.gitignore` excludes** | See below |
| Drizzle metadata | `drizzle/meta/*` (journal and snapshots) | Written by `drizzle-kit generate` |
| Prisma migration lock | `migration_lock.toml` | Written by Prisma Migrate |
| Breaking-change allowlist | `.graphql-breaking-allow` | A human decision. Claude records the request with `journal-cli.sh needs-you` instead. See [[GraphQL Schema Check Hook - GraphQL]]. |

**Blocked only once on `origin/main`** (the same check as the Java version: the ref's file list via `git ls-tree`, case-insensitively, in the file's own repo, so it also works when the project folder is a subfolder of the repo):

- Any `.sql`/`.ts`/`.js` file under a `migrations/` folder. That covers node-pg-migrate and Knex (`migrations/`), Kysely and TypeORM (`src/migrations/`, `db/migrations/`), and Prisma (`prisma/migrations/<timestamp>/migration.sql`).
- `.sql` files directly in `drizzle/` (Drizzle's default output folder).

A new, uncommitted, or feature-branch-only migration stays freely editable. Iterating on a migration before it merges is normal work. Other files under a `migrations/` folder, such as a `docs/migrations/howto.md` guide, are never matched.

### Expo vs bare: detected from `.gitignore`

The deciding fact is **whether git ignores the native folder**:

- **Expo CNG:** `ios/` and `android/` are in `.gitignore`, because they're regenerated from config. The hook blocks with an Expo-specific message: change `app.json` / `app.config.*` or a config plugin, then re-run `expo prebuild`.
- **Bare React Native (or Expo with committed native folders):** `ios/` and `android/` are committed, so they're hand-owned source. Only their build output (`ios/Pods/`, `ios/build/`, `android/app/build/`) is blocked. This is also where the possible Swift Apple Pencil module would live and be edited normally.

So the project's own `.gitignore` answers the question, and the hook follows it if the project switches approaches.

### Generated GraphQL types: `__generated__/` plus a header

Two rules cover codegen output, because they cover different setups:

- **Put codegen output under a `__generated__/` folder.** It's a common convention (Relay and Apollo tooling use it too), and a path rule doesn't depend on file contents. This matters because graphql-codegen's **client preset ignores the `add` plugin**. Checked 2026-09-28: the header appeared in the `typescript-resolvers` output but not in the client-preset files.
- **Add an `@generated` header wherever the `add` plugin works**, so a generated file placed somewhere else is still caught:

```ts
// codegen.ts
const header = { add: { content: "// @generated by graphql-codegen. Do not edit: change the schema/operations and re-run codegen." } };

const config: CodegenConfig = {
  schema: "apps/api/src/schema/**/*.graphql",
  documents: ["apps/mobile/src/**/*.graphql"],
  generates: {
    "apps/api/src/__generated__/resolvers-types.ts": { plugins: [header, "typescript", "typescript-resolvers"] },
    "apps/mobile/src/__generated__/": { preset: "client", plugins: [header] },
  },
};
```

### The hook script

`.claude/hooks/protected-file-guard-ts.sh` (sources the shared helper from [[Session Start Context Hook - TypeScript]] and the run journal, both optional). Every path, from a tool call or from the files a `Bash` command would write, is resolved (`..`, symlinks, a symlinked project folder) to a project-relative path and matched **case-insensitively**, because macOS file systems are case-insensitive (`PNPM-LOCK.YAML` *is* the lockfile there). It fails closed: missing `jq` or unreadable input is a deny with a reason, not a crash that lets the edit through. The path helpers are the same as in [[Protected File Guard Hook - Java]].

```bash
#!/usr/bin/env bash
# .claude/hooks/protected-file-guard-ts.sh
# PreToolUse (Edit|MultiEdit|Write|NotebookEdit|Bash): hard-block hand-edits to files a tool owns.
# Unconditional: git internals, lockfiles, installed/build output, @generated files,
# generated native folders. Git-aware: migrations, once they exist on origin/main.
# Fails CLOSED: a crash or any exit other than 2 would let the edit through. bash 3.2-safe.
set -uo pipefail

journal() { :; }; journal_init() { :; }; NO_WAIT=""   # no-ops unless the run journal is installed
detect_package_manager() { echo unknown; }; find_package_root() { return 1; }
lib="${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/lib"
[[ -f "$lib/detect-package-manager.sh" ]] && source "$lib/detect-package-manager.sh"
[[ -f "$lib/run-journal.sh" ]] && source "$lib/run-journal.sh"
fail_closed() { echo "Blocked: protected-file-guard couldn't check this ($1), so it wasn't done. $NO_WAIT" >&2; exit 2; }
command -v jq >/dev/null 2>&1 || fail_closed "jq is not installed"

input="$(cat)"
tool_name="$(jq -r '.tool_name // empty' <<< "$input" 2>/dev/null)" || fail_closed "unreadable hook input"
cwd="$(jq -r '.cwd // empty' <<< "$input")"; [[ -n "$cwd" ]] || cwd="$PWD"
journal_init "$input"
proj_dir="$(cd "${CLAUDE_PROJECT_DIR:-$cwd}" 2>/dev/null && pwd -P)" || proj_dir="${CLAUDE_PROJECT_DIR:-$cwd}"

# ---------------------------------------------------------------------------------
# Path helpers. Paths are resolved (.., symlinks, a symlinked project dir) and compared
# lower-cased, because macOS file systems are case-insensitive: .GIT/config is .git/config.
# ---------------------------------------------------------------------------------
lc() { printf '%s' "$1" | tr '[:upper:]' '[:lower:]'; }

# Absolute, symlink-free path with . and .. resolved; works for files that don't exist yet.
canon_path() {
  local p="$1" dir rest="" out seg k=0 link parts
  [[ "$p" == /* ]] || p="$cwd/$p"
  while [[ -L "$p" && $k -lt 20 ]]; do          # Write/Edit write through a symlink
    link=$(readlink "$p"); k=$((k + 1))
    if [[ "$link" == /* ]]; then p="$link"; else p="$(dirname "$p")/$link"; fi
  done
  dir="$p"
  while [[ ! -d "$dir" ]]; do rest="/$(basename "$dir")$rest"; dir=$(dirname "$dir"); done
  out=$(cd "$dir" 2>/dev/null && pwd -P) || out="$dir"
  out="${out%/}"
  if [[ -n "$rest" ]]; then
    parts=(); IFS=/ read -ra parts <<< "${rest#/}"
    for (( k = 0; k < ${#parts[@]}; k++ )); do
      seg="${parts[k]}"
      case "$seg" in ''|.) ;; ..) out="${out%/*}" ;; *) out="$out/$seg" ;; esac
    done
  fi
  printf '%s\n' "${out:-/}"
}

# Prints the ref (origin/main or origin/master) that already contains this file, if any.
# Uses the file's own repo, so it works when the project dir is a subfolder of the repo.
on_shared_branch() {
  local abs="$1" dir top path ref
  dir=$(dirname "$abs"); while [[ ! -d "$dir" ]]; do dir=$(dirname "$dir"); done
  top=$(git -C "$dir" rev-parse --show-toplevel 2>/dev/null) || return 1
  top=$(cd "$top" && pwd -P) || return 1
  [[ "$(lc "$abs")" == "$(lc "$top")"/* ]] || return 1
  path="${abs:${#top}+1}"
  for ref in origin/main origin/master; do
    git -C "$top" rev-parse --verify -q "$ref" >/dev/null 2>&1 || continue
    git -C "$top" ls-tree -r -z --name-only --full-tree "$ref" 2>/dev/null | tr '\0' '\n' \
      | grep -qixF -- "$path" && { echo "$ref"; return 0; }
    return 1
  done
  return 1
}

# Files a shell command would write or move away: > / >> targets, tee, sed/perl -i,
# cp/mv/install/ln/rsync destinations, mv sources, dd of=, truncate. Running a tool
# (./gradlew --write-locks, mvn, git) isn't a hand edit and isn't listed.
bash_write_targets() {
  local part tok toks n i j c cmd last inplace
  while IFS= read -r part; do
    toks=(); n=0
    while IFS= read -r tok; do toks[n]="$tok"; n=$((n + 1)); done \
      < <(printf '%s\n' "$part" | sed -E 's/[0-9]*>+/ > /g' | xargs -n1 printf '%s\n' 2>/dev/null)
    (( n )) || continue
    c=0; cmd=""
    for (( i = 0; i < n; i++ )); do
      if [[ "${toks[i]}" == ">" ]]; then
        tok="${toks[i+1]:-}"; [[ -n "$tok" && "$tok" != \&* ]] && echo "$tok"
      fi
    done
    while (( c < n )); do case "${toks[c]}" in *=*|sudo|command|env|nice|time) c=$((c + 1)) ;; *) break ;; esac; done
    (( c < n )) && cmd="${toks[c]##*/}"
    case "$cmd" in
      tee)
        for (( j = c + 1; j < n; j++ )); do [[ "${toks[j]}" == ">" ]] && break; [[ "${toks[j]}" == -* ]] || echo "${toks[j]}"; done ;;
      sed|gsed|perl|ruby)
        inplace=0
        for (( j = c + 1; j < n; j++ )); do case "${toks[j]}" in --in-place*|-i*|-[a-zA-Z]*i*) inplace=1 ;; esac; done
        (( inplace )) && for (( j = c + 1; j < n; j++ )); do
          [[ "${toks[j]}" == ">" ]] && break
          [[ "${toks[j]}" != -* && -f "${toks[j]}" || "${toks[j]}" != -* && -f "$cwd/${toks[j]}" ]] && echo "${toks[j]}"
        done ;;
      cp|mv|install|ln|rsync|gcp|gmv)
        last=""
        for (( j = c + 1; j < n; j++ )); do [[ "${toks[j]}" == ">" ]] && break; [[ "${toks[j]}" == -* ]] || last="${toks[j]}"; done
        [[ -n "$last" ]] && echo "$last"
        for (( j = c + 1; j < n; j++ )); do
          tok="${toks[j]}"; [[ "$tok" == ">" ]] && break; [[ "$tok" == -* || "$tok" == "$last" ]] && continue
          [[ "$cmd" == mv || "$cmd" == gmv ]] && echo "$tok"                    # mv removes its sources
          [[ "$last" == */ || -d "$last" || -d "$cwd/$last" ]] && echo "${last%/}/${tok##*/}"
        done ;;
      dd) for (( j = c + 1; j < n; j++ )); do [[ "${toks[j]}" == of=* ]] && echo "${toks[j]#of=}"; done ;;
      truncate) for (( j = c + 1; j < n; j++ )); do [[ "${toks[j]}" == -* ]] || echo "${toks[j]}"; done ;;
    esac
  done < <(printf '%s\n' "$1" | tr ';&|()' '\n\n\n\n\n')
}

block() {
  journal protected-file-guard blocked "'$rel' — $1"
  echo "Blocked: '$rel' — $1 See Protected File Guard Hook - TypeScript." >&2
  exit 2
}
in_git() { git -C "$proj_dir" rev-parse --is-inside-work-tree >/dev/null 2>&1; }
ignored() { in_git && git -C "$proj_dir" check-ignore -q --no-index "$rel" 2>/dev/null; }

check_path() {  # $1 = path as given; $2 = content a Write is about to create (may be empty)
  local abs lrel seg pm pkg head_lines is_migration ref
  abs=$(canon_path "$1")
  # Project-relative, so every pattern below matches however the path was spelled
  # (../, a symlinked project dir, different case on macOS). Outside: not this hook's business.
  [[ "$(lc "$abs")" == "$(lc "$proj_dir")"/* ]] || return 0
  rel="${abs:${#proj_dir}+1}"
  lrel=$(lc "$rel")

  # --- 1. git internals ---
  [[ "/$lrel" == */.git/* ]] && block "git internals. Operate on the repo with git commands."

  # --- 2. Lockfiles: change them by running the tool, never by hand ---
  # (Running 'pnpm add' via Bash still updates them normally: only hand edits are blocked.)
  case "${lrel##*/}" in
    package-lock.json|npm-shrinkwrap.json|pnpm-lock.yaml|yarn.lock|bun.lock|bun.lockb)
      pm=$(detect_package_manager "$proj_dir")
      block "lockfile. Change it by running the package manager (${pm/unknown/npm} add / remove / up), not by editing it." ;;
    podfile.lock)
      block "CocoaPods lockfile. Change it with 'pod install' / 'pod update'." ;;
    migration_lock.toml)
      block "written by Prisma Migrate. Never edit it by hand." ;;
    .graphql-breaking-allow)
      block "the GraphQL breaking-change allowlist is a human decision. Record the request with: bash .claude/hooks/journal-cli.sh needs-you \"GraphQL: <change> because <reason>\" and keep the schema additive." ;;
  esac

  # --- 3. Installed dependencies and build output (always tool-owned) ---
  for seg in node_modules __generated__ .expo .turbo ios/pods ios/build android/app/build android/build android/.gradle coverage; do
    [[ "/$lrel" == */"$seg"/* ]] && block "under '$seg/', which is installed, generated, or build output. It gets regenerated, so hand edits are lost."
  done
  # dist/, build/, out/ are sometimes real source folders — only block them when gitignored.
  for seg in dist build out; do
    [[ "/$lrel" == */"$seg"/* ]] && ignored && block "gitignored build output under '$seg/'. Change the source and rebuild."
  done

  # --- 4. Generated files, by header (graphql-codegen, Prisma, protobuf, ...) ---
  # Existing file: its first lines. New file (Write): the content about to be written.
  if [[ -f "$abs" ]]; then
    head_lines=$(head -n 5 "$abs" 2>/dev/null)
  else
    head_lines=$(printf '%s\n' "${2:-}" | head -n 5)
  fi
  if grep -q '@generated' <<< "$head_lines"; then
    block "generated file (its header says @generated). Regenerate it (e.g. run codegen) instead of editing it."
  fi

  # --- 5. Generated native folders (Expo prebuild / CNG) ---
  # ios/ or android/ that git ignores are generated: by 'expo prebuild' in a CNG project,
  # or by the build. In bare RN they're committed and editable, so they pass.
  if [[ "/$lrel" == */ios/* || "/$lrel" == */android/* ]] && ignored; then
    pkg=$(find_package_root "$abs" 2>/dev/null || echo "$proj_dir")
    if jq -e '[(.dependencies // {}), (.devDependencies // {})] | add | has("expo")' "$pkg/package.json" >/dev/null 2>&1; then
      block "generated by 'expo prebuild' (ios/ and android/ are gitignored, so this is a CNG project). Change app.json / app.config.* or a config plugin, then re-run prebuild."
    fi
    block "gitignored native output. Change the source, not the build product."
  fi

  # --- 6. Drizzle's own metadata is always generated ---
  [[ "/$lrel" == */drizzle/meta/* ]] && block "drizzle-kit metadata (journal/snapshots). It's written by 'drizzle-kit generate', never by hand."

  # --- 7. Migrations: protected only once they're on the shared branch ---
  # Any .sql/.ts/.js file under a migrations/ folder (node-pg-migrate, Knex, Kysely,
  # TypeORM, Prisma's prisma/migrations/), or a .sql file directly in drizzle/.
  is_migration=false
  if [[ "/$lrel" == */migrations/* ]]; then
    case "$lrel" in *.sql|*.ts|*.js|*.mjs|*.cjs|*.mts|*.cts) is_migration=true ;; esac
  fi
  [[ "/$lrel" =~ /drizzle/[^/]+\.sql$ ]] && is_migration=true

  if [[ "$is_migration" == true ]] && ref=$(on_shared_branch "$abs"); then
    block "migration already on ${ref}. CI/CD runs it against dev on merge, so treat it as applied. Write a new migration instead."
  fi
  return 0
}

rel=""
case "$tool_name" in
  Edit|MultiEdit)
    file_path="$(jq -r '.tool_input.file_path // empty' <<< "$input")"
    [[ -n "$file_path" ]] && check_path "$file_path" ;;
  Write)
    file_path="$(jq -r '.tool_input.file_path // empty' <<< "$input")"
    [[ -n "$file_path" ]] && check_path "$file_path" "$(jq -r '.tool_input.content // empty' <<< "$input")" ;;
  NotebookEdit)
    file_path="$(jq -r '.tool_input.notebook_path // empty' <<< "$input")"
    [[ -n "$file_path" ]] && check_path "$file_path" ;;
  Bash)
    command="$(jq -r '.tool_input.command // empty' <<< "$input")"
    while IFS= read -r target; do
      [[ -n "$target" ]] && check_path "$target"
    done < <(bash_write_targets "$command") ;;
esac

exit 0
```

## Usage

`.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|MultiEdit|Write|NotebookEdit|Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/protected-file-guard-ts.sh",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

It's a hard block (exit 2), like the Java version. It runs in parallel with [[Secret & PII Exposure Guard Hook]]'s write-side guard on the same event. Both are independent yes/no checks, and whichever denies wins.

## Notes

- **Unattended runs:** every block is also journaled (see [[Overnight Mode Hook]]), so the morning report lists what Claude was stopped from touching. Each message already says what to do instead (run the tool, write a new migration, regenerate), so nothing waits on a person.

- **Tools still work; only hand edits are blocked.** On `Bash` the hook only looks at files the command line itself writes: `>`/`>>` redirects, `tee`, `sed -i`/`perl -pi`, `cp`/`install`/`ln`/`rsync` destinations, `mv` sources and destinations, `dd of=`, `truncate`. So `pnpm add`, `pod install`, `graphql-codegen`, `expo prebuild`, `drizzle-kit generate` and `rm -rf node_modules` all run and update their files normally, and `sed -i … pnpm-lock.yaml` or `echo … >> migrations/1700_init.sql` doesn't. That's the intended split: tools own these files, and Claude drives the tools. Not caught: a write inside a script or `node -e`, or after a `cd` (relative paths resolve against the session's `cwd`).
- **The git-branch check is a proxy for "applied,"** with the same caveats as the Java version: it reads the local `origin/main` (no fetch), and a migration applied straight from a feature branch isn't seen. Erring toward blocking a migration that merged but hasn't run anywhere is fine, because the fix (a new migration) is correct anyway.
- **The JSONB page-state risk isn't a path problem.** Changing the sticker `position`/`rotation`/`scale` shape needs no DDL migration, but it breaks every saved planner page. No path rule can catch that. It needs a versioned-document convention (a `version` field plus a read-time upgrader), which is a candidate for the planned data-model skill, not this hook.
- **Expo with committed native folders.** If a project runs `expo prebuild` but commits `ios/`/`android/`, those folders aren't gitignored, so this hook allows edits, and a later `prebuild --clean` will still overwrite them. That's a project-setup inconsistency worth fixing (pick CNG or bare); this hook follows whatever `.gitignore` says.
- **`@generated` is only checked in the first 5 lines**, so a file that merely *mentions* the word further down isn't blocked. A hand-written file that starts with a comment containing `@generated` would be blocked, which is rare and easy to reword.
- **Exceptions:** for a genuine one-off (resolving a lockfile merge conflict by hand, for example), use a personal override in `.claude/settings.local.json` rather than loosening the shared script, the same guidance as the Java version.
- **Tested 2026-10-01** with 52 table-driven cases, all passing (the original passed 36). Newly blocked: `PNPM-LOCK.YAML`, `Node_Modules/`, `Migrations/` case variants, a symlinked project folder, a symlink into `node_modules`, NotebookEdit, a migration when the project folder is `apps/api` inside the repo (the old `cat-file` path was relative to the repo root, so it never matched), and `sed -i`/`>>`/`cp`/heredoc/`tee` writes from `Bash`. The original also failed open with `jq` missing or malformed input. Earlier, **2026-09-28**, it was tested with 24 cases against a test monorepo containing an Expo CNG app, a bare RN app, and an API with node-pg-migrate-style, Prisma, and Drizzle migrations. That includes new files that don't exist yet, which is how the Expo case got fixed: the shared helper now resolves the package for a path whose folders don't exist yet.

## Promotion log

- 2026-12-14: idea → incubating. Registered on a React Native app; no run has been confirmed from project files. Incubating because it is installed. The idea-to-candidate checks have not been run, and no evaluation note exists yet.
