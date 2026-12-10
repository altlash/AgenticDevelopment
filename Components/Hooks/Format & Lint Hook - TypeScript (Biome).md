---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: format-and-lint-biome
category: hook
language: TypeScript
related:
  - "[[Hook]]"
  - "[[Format & Lint Hook - TypeScript (Prettier + ESLint)]]"
  - "[[Format & Lint Hook - Java]]"
  - "[[Session Start Context Hook - TypeScript]]"
  - "[[Worklet Lint Hook - React Native]]"
summary: "A single PostToolUse hook that runs Biome on the one edited file: format and organize imports first, then lint (report-only), with no formatter/linter conflict to manage because one tool owns both. Covers TS/JS, JSON, GraphQL, and CSS. The alternative is Format & Lint Hook - TypeScript (Prettier + ESLint)."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> One **`PostToolUse`** hook on `Edit|MultiEdit|Write` that runs **Biome**, a single Rust binary that formats and lints, on the file Claude just edited. It formats and organizes imports first, then lints and reports the findings. It's the other variant of [[Format & Lint Hook - TypeScript (Prettier + ESLint)]]: register **one or the other**, never both.

## What it's for

It's the same job as every Format & Lint hook in this set: style is never a manual step, and lint findings come back on the edit that caused them. Biome removes the two problems the other variants had to solve:

- **No formatter/linter conflict.** The Java version needed Checkstyle config changes, and the ESLint variant needs `eslint-config-prettier`, because two separate tools disagreed. With Biome, one tool owns both, so there's nothing to align.
- **Much less startup cost per edit.** It's a native binary with no Node startup and no TS program to load, so it's fast enough that per-edit cost stops being a factor.

### When to choose this variant over Prettier + ESLint

Choose Biome when speed and a single config file matter more than the ESLint plugin ecosystem. What you give up:

- **No ESLint plugins.** There's no `@react-native/eslint-config`, no `eslint-config-expo`, and no `typescript-eslint` *type-aware* rules. Biome has its own versions of the most important React rules: `useExhaustiveDependencies` and `useHookAtTopLevel` (both part of its `react` domain; checked with `biome explain`). But anything RN-specific that only exists as an ESLint plugin is missing.
- **Custom rules are written as GritQL plugins instead.** Biome 2 runs `.grit` pattern files as lint rules. Checked 2026-09-28: a one-line `.grit` rule flagging `runOnJS(...)` reported a `plugin` diagnostic through the same JSON output. That's directly relevant to [[Worklet Lint Hook - React Native]]'s mechanical checks, if the project goes with Biome.

## Setup

### Package and config

```bash
pnpm add -D @biomejs/biome     # the repo's package manager — see Session Start Context Hook - TypeScript
pnpm exec biome init           # writes biome.json
```

`biome.json` at the repo root:

```json
{
  "$schema": "./node_modules/@biomejs/biome/configuration_schema.json",
  "files": { "includes": ["**", "!**/__generated__/**", "!ios/**", "!android/**", "!dist/**"] },
  "formatter": { "enabled": true, "indentStyle": "space" },
  "linter": { "enabled": true, "rules": { "recommended": true } },
  "assist": { "actions": { "source": { "organizeImports": "on" } } },
  "graphql": { "formatter": { "enabled": true }, "linter": { "enabled": true } }
}
```

- **Excluding generated code** (`!` patterns in `files.includes`) keeps GraphQL codegen output and generated native folders out of both passes. See [[Protected File Guard Hook - TypeScript]].
- **Monorepo:** Biome finds `biome.json` by walking up from the working directory, and the script runs from the edited file's package. That means a root config applies everywhere, and a workspace can have its own nested `biome.json` (marked `"root": false`) with overrides. Checked: linting `apps/api/src/x.ts` from `apps/api/` picked up the root config, and adding `apps/api/biome.json` with `"root": false` and `noDebugger: "off"` switched off just that rule for that package.

### Why two Biome calls, not one `biome check --write`

`biome check --write` would format *and* apply lint fixes in one pass. That's the auto-fix-silently behavior this set avoids (see Notes). So the script runs:

1. `biome check --write --linter-enabled=false`: formatting plus the organize-imports assist, with no lint rules applied.
2. `biome lint --reporter=json`: report-only lint on the now-formatted file.

Both are sub-second native calls, so splitting them costs almost nothing.

### The hook script

`.claude/hooks/format-and-lint-biome.sh` (sources the shared helper from [[Session Start Context Hook - TypeScript]]):

```bash
#!/usr/bin/env bash
# .claude/hooks/format-and-lint-biome.sh
# PostToolUse (Edit|MultiEdit|Write): Biome formats (and organizes imports), THEN lints,
# the one edited file. Lint findings are reported, never auto-fixed.
set -uo pipefail

source "${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/lib/detect-package-manager.sh"

input="$(cat)"
file_path="$(echo "$input" | jq -r '.tool_input.file_path // empty')"
proj_dir="${CLAUDE_PROJECT_DIR:-.}"
export NO_COLOR=1

[[ -z "$file_path" || ! -f "$file_path" ]] && exit 0
[[ "$file_path" == */node_modules/* ]] && exit 0
in_project "$file_path" || exit 0   # never format files outside the project
proj_dir=$(project_root); file_path=$(abs_path "$file_path")
case "$file_path" in
  *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs|*.mts|*.cts|*.json|*.jsonc|*.graphql|*.gql|*.css) ;;
  *) exit 0 ;;
esac

pkg_root=$(find_package_root "$file_path") || pkg_root="$proj_dir"
biome=$(find_bin "$pkg_root" biome) || exit 0   # Biome not installed here — nothing to do.
rel_file="${file_path#"$proj_dir"/}"

emit() { jq -n --arg m "$1" '{hookSpecificOutput: {hookEventName: "PostToolUse", additionalContext: $m}}'; }

# Biome finds biome.json by walking up from the working directory, so run it
# from the edited file's package: a nested config ("root": false) applies there,
# and the root config otherwise.

# --- Step 1: format + organize imports, lint rules disabled for this pass ---
fmt_note=""
if ! fmt_out=$(cd "$pkg_root" && "$biome" check --write --linter-enabled=false \
                 --no-errors-on-unmatched "$file_path" 2>&1); then
  fmt_note="Biome could not format $rel_file (left as-is):"$'\n'"$(echo "$fmt_out" | grep -v '━' | grep -v '^[[:space:]]*$' | head -n 8)"
fi

# --- Step 2: lint, report-only ---
errfile=$(mktemp); trap 'rm -f "$errfile"' EXIT
report=$(cd "$pkg_root" && "$biome" lint --reporter=json --no-errors-on-unmatched "$file_path" 2>"$errfile")

if ! echo "$report" | jq -e '.diagnostics' >/dev/null 2>&1; then
  # No JSON at all = Biome didn't get as far as linting (usually a biome.json error).
  emit "Biome couldn't lint $rel_file (configuration error, not a lint result):"$'\n'"$(grep -v '━' "$errfile" | grep -v '^[[:space:]]*$' | head -n 12)"
  exit 0
fi

# .message is a plain string in Biome 2.5; older 2.x printed it as an array of markup
# fragments, so flatten that too. Biome can emit the same parse diagnostic twice: dedupe.
violations=$(echo "$report" | jq -r '.diagnostics[]
  | "\(.location.start.line // 0):\(.location.start.column // 0) \(.severity) \(.message | if type == "array" then map(.content) | join("") else . end) (\(.category))"' \
  | awk '!seen[$0]++')

# A parse error already shows up as a "parse" diagnostic; don't repeat it from the format pass.
echo "$report" | jq -e '[.diagnostics[] | select(.category == "parse")] | length > 0' >/dev/null && fmt_note=""

if [[ -n "$violations" ]]; then
  emit "${fmt_note:+$fmt_note$'\n\n'}Biome findings in $rel_file (after formatting):"$'\n'"$(echo "$violations" | head -n 40)"
elif [[ -n "$fmt_note" ]]; then
  emit "$fmt_note"
fi
exit 0
```

What Claude sees:

```text
Biome findings in src/x.ts (after formatting):
3:22 warning Unexpected any. Specify a different type. (lint/suspicious/noExplicitAny)
5:5 error This is an unexpected use of the debugger statement. (lint/suspicious/noDebugger)
```

## Usage

`.claude/settings.json`, as one entry, and **instead of** the Prettier + ESLint variant:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|MultiEdit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/format-and-lint-biome.sh",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

It runs in parallel with [[Type Check Hook - TypeScript]], [[Test on Edit Hook - TypeScript]], and [[Worklet Lint Hook - React Native]]. No ordering is needed, for the same reason as the other variant.

## Notes

- **Report-only lint, same as every variant.** Formatting and import ordering are applied automatically; lint findings, including ones Biome could fix safely, are reported and left for Claude to fix. To apply safe fixes too, replace the two calls with a single `biome check --write`. Be aware that also applies fixes Biome marks safe without Claude seeing them.
- **Biome's JSON reporter is marked experimental.** Biome prints a notice that the `json` reporter "may change in patch releases." The script reads only `diagnostics[].severity/message/category/location.start`. Checked 2026-10-01: Biome 2.3 printed `message` as an array of markup fragments (the hook showed raw JSON), so the script now flattens either shape, and drops the duplicate `parse` diagnostic Biome 2.5 emits for some syntax errors. If an upgrade changes that shape, the hook reports "couldn't lint" instead of silently passing. Pin the Biome version in `package.json`, which Biome recommends anyway, and re-check after upgrades.
- **What gets reported:** rule findings, parse errors (shown once, as a `parse` diagnostic, not repeated from the format pass), and configuration errors (no JSON output → "configuration error, not a lint result"). Ignored and unsupported files are silent, thanks to `--no-errors-on-unmatched`.
- **GraphQL support is newer than Biome's TS/JS support.** Formatting and linting of `.graphql` worked in testing (enabled explicitly in `biome.json`), but it has fewer rules than the TS/JS linter. Schema correctness is [[GraphQL Schema Check Hook - GraphQL]]'s job either way.
- **Biome not installed = silent**, so a shared settings file doesn't break a repo that uses the ESLint variant. Still, register only one.
- **Files outside the project are skipped, and `MultiEdit` is matched** (review fixes, 2026-10-01). Before that, an edit to a file outside the project, such as `/tmp/x.ts`, was formatted with the project's formatter.
- **Tested 2026-09-28** with Biome 2.5: findings after formatting (including import reordering), a clean file (silent), an ignored path, `.graphql` formatting, a syntax error, an invalid `biome.json`, a subpackage using the root config, and a GritQL plugin rule.
