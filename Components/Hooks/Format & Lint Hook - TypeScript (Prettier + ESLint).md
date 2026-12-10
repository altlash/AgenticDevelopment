---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: format-and-lint-eslint
category: hook
language: TypeScript
related:
  - "[[Hook]]"
  - "[[Format & Lint Hook - Java]]"
  - "[[Format & Lint Hook - TypeScript (Biome)]]"
  - "[[Session Start Context Hook - TypeScript]]"
  - "[[Type Check Hook - TypeScript]]"
  - "[[Worklet Lint Hook - React Native]]"
summary: "A single sequential PostToolUse hook that runs Prettier, then ESLint (flat config, report-only), on the one edited .ts/.tsx/.js file, and Prettier alone on .json/.graphql, for both the React Native app and the Node API. eslint-config-prettier plays the role the Checkstyle-alignment fix played in the Java version. The alternative is Format & Lint Hook - TypeScript (Biome)."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> One **`PostToolUse`** hook on `Edit|MultiEdit|Write` that runs **Prettier, then ESLint**, in that order and inside one script, on the file Claude just edited. It's the TypeScript version of [[Format & Lint Hook - Java]], and one of two interchangeable variants: register this **or** [[Format & Lint Hook - TypeScript (Biome)]], never both.

## What it's for

It does the same job as the Java version: style is never a manual step, and lint findings come back on the edit that caused them, while the change is still what Claude is working on. It's built as one script from the start, for the reason [[Format & Lint Hook - Java]] documented: hooks on the same event run **in parallel with no ordering guarantee**, so separate format and lint hooks could lint the file before it's formatted.

Two things make this simpler than the Java version:

- **ESLint lints a single file.** Checkstyle needed a whole-module Maven/Gradle run filtered by filename afterwards. `eslint <file>` just lints that file, so there's no filtering step and no module-sized cost per edit.
- **The formatter/linter conflict has an official fix.** `eslint-config-prettier` turns off every ESLint rule that disagrees with Prettier. That replaces the hand-built `Indentation` suppression and `SingleLineJavadoc` change in [[Format & Lint Hook - Java]]. Checked 2026-09-28: a config that set `semi: ["error", "never"]` *before* `eslint-config-prettier` produced no `semi` errors after Prettier added semicolons, because the later config switched the rule off.

### When to choose this variant over Biome

Choose this one when the project needs the **ESLint plugin ecosystem**: `@react-native/eslint-config` / `eslint-config-expo`, `eslint-plugin-react-hooks`, `typescript-eslint`'s type-aware rules, or any custom rules written as ESLint plugins. The cost is two tools, two configs, and slower runs than Biome (Node startup, and type-aware rules load the whole TS program). See [[Format & Lint Hook - TypeScript (Biome)]] for the other side of the trade-off.

## Setup

### Packages (per workspace, or once at the root of a monorepo)

```bash
pnpm add -D prettier eslint @eslint/js typescript-eslint eslint-config-prettier
# RN app additionally: @react-native/eslint-config (bare) or eslint-config-expo (Expo)
```

Use whichever package manager the repo uses. [[Session Start Context Hook - TypeScript]] tells Claude which one that is.

### ESLint flat config: `eslint-config-prettier` goes last

`eslint.config.js`:

```js
import js from "@eslint/js";
import tseslint from "typescript-eslint";
import eslintConfigPrettier from "eslint-config-prettier/flat";

export default tseslint.config(
  { ignores: ["**/__generated__/**", "dist/**", "ios/**", "android/**"] },
  js.configs.recommended,
  ...tseslint.configs.recommended,
  // project/stack-specific configs and rules here
  eslintConfigPrettier, // LAST — switches off every rule that fights Prettier
);
```

The order matters because later flat-config entries override earlier ones. Anything listed after `eslintConfigPrettier` can switch a conflicting rule back on.

**Per-workspace configs are fine.** ESLint 10 looks up `eslint.config.*` starting from the *linted file's* directory. Checked: a nested `pkg2/eslint.config.js` applied to `pkg2/src/z.js` while the root config didn't. So `apps/mobile` and `apps/api` can each have their own. The script also finds the nearest config itself and runs ESLint from that directory, so it behaves the same on older ESLint 9 setups where lookup started from the working directory.

### Prettier ignore and config

Prettier is run **from the project root**, so the root `.prettierignore` (and `.gitignore`) apply. Its config (`.prettierrc`, `prettier.config.js`, or the `prettier` key in `package.json`) is resolved per file anyway. Keep generated output such as GraphQL codegen files and `ios/`/`android/` in `.prettierignore`, so a codegen run and this hook never fight over formatting.

### The hook script

`.claude/hooks/format-and-lint-eslint.sh` (sources the shared helper from [[Session Start Context Hook - TypeScript]], and uses its `find_bin` to find the project's own `prettier`/`eslint` in `node_modules/.bin`):

```bash
#!/usr/bin/env bash
# .claude/hooks/format-and-lint-eslint.sh
# PostToolUse (Edit|MultiEdit|Write): Prettier, THEN ESLint, on the one edited file — in one
# script, because same-event hooks run in parallel with no ordering guarantee.
set -uo pipefail

source "${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/lib/detect-package-manager.sh"

input="$(cat)"
file_path="$(echo "$input" | jq -r '.tool_input.file_path // empty')"
proj_dir="${CLAUDE_PROJECT_DIR:-.}"
export FORCE_COLOR=0 NO_COLOR=1

[[ -z "$file_path" || ! -f "$file_path" ]] && exit 0
[[ "$file_path" == */node_modules/* ]] && exit 0
in_project "$file_path" || exit 0   # never format files outside the project
# Canonical paths, so they compare cleanly with what find_up/find_package_root return.
proj_dir=$(project_root); file_path=$(abs_path "$file_path")

lintable=false
case "$file_path" in
  *.ts|*.tsx|*.js|*.jsx|*.mjs|*.cjs|*.mts|*.cts) lintable=true ;;
  *.json|*.graphql|*.gql) ;;            # formatted, not linted
  *) exit 0 ;;
esac

pkg_root=$(find_package_root "$file_path") || pkg_root="$proj_dir"
rel_file="${file_path#"$proj_dir"/}"

# --- Step 1: Prettier, synchronously. Run from the project root so the root
# .prettierignore applies; config (.prettierrc etc.) is resolved per file anyway.
emit() { jq -n --arg m "$1" '{hookSpecificOutput: {hookEventName: "PostToolUse", additionalContext: $m}}'; }
fmt_note=""
if prettier=$(find_bin "$pkg_root" prettier); then
  if ! fmt_err=$(cd "$proj_dir" && "$prettier" --write --ignore-unknown --log-level warn "$file_path" 2>&1); then
    fmt_note="Prettier could not format $rel_file (left as-is):"$'\n'"$(echo "$fmt_err" | head -n 6)"
  fi
fi

if [[ "$lintable" != true ]]; then
  [[ -n "$fmt_note" ]] && emit "$fmt_note"
  exit 0
fi

# --- Step 2: ESLint, now guaranteed to see the formatted file ---
if ! eslint=$(find_bin "$pkg_root" eslint); then
  [[ -n "$fmt_note" ]] && emit "$fmt_note"
  exit 0
fi
config=""
for name in eslint.config.js eslint.config.mjs eslint.config.cjs eslint.config.ts eslint.config.mts eslint.config.cts; do
  config=$(find_up "$file_path" "$name") && break
done
lint_dir=$(dirname "${config:-$pkg_root/package.json}")

errfile=$(mktemp); trap 'rm -f "$errfile"' EXIT
report=$(cd "$lint_dir" && "$eslint" -f json --no-warn-ignored "$file_path" 2>"$errfile")
code=$?
err=$(cat "$errfile")

if [[ $code -eq 2 ]] || ! echo "$report" | jq -e 'type == "array"' >/dev/null 2>&1; then
  emit "${fmt_note:+$fmt_note$'\n\n'}ESLint couldn't run on $rel_file (configuration error, not a lint result):"$'\n'"$(echo "$err" | grep -v '^$' | head -n 12)"
  exit 0
fi

# Drop ESLint's own "file ignored / no matching configuration" notices — not violations.
violations=$(echo "$report" | jq -r '.[].messages[]
  | select(.ruleId != null or .fatal == true)
  | "\(.line // 0):\(.column // 0) \(if .severity == 2 then "error" else "warning" end) \(.message)\(if .ruleId then " (" + .ruleId + ")" else "" end)"')

if [[ -n "$violations" ]]; then
  emit "${fmt_note:+$fmt_note$'\n\n'}ESLint findings in $rel_file (after Prettier):"$'\n'"$(echo "$violations" | head -n 40)"
elif [[ -n "$fmt_note" ]]; then
  emit "$fmt_note"
fi
exit 0
```

What Claude sees:

```text
ESLint findings in apps/api/src/x.ts (after Prettier):
1:7 error 'unused' is assigned a value but never used. (@typescript-eslint/no-unused-vars)
2:22 error Unexpected any. Specify a different type. (@typescript-eslint/no-explicit-any)
3:3 warning Unexpected console statement. (no-console)
```

## Usage

`.claude/settings.json`, as **one** entry:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|MultiEdit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/format-and-lint-eslint.sh",
            "timeout": 60
          }
        ]
      }
    ]
  }
}
```

It runs in parallel with [[Type Check Hook - TypeScript]], [[Test on Edit Hook - TypeScript]], and [[Worklet Lint Hook - React Native]]. None of those depends on formatting output, since Prettier never changes types or behavior, so no ordering is needed between them.

## Notes

- **Report-only lint.** ESLint runs without `--fix`, the same choice as the Java hook. Auto-fix would silently rewrite code Claude just wrote, and Claude should *see* the finding. Formatting is the exception: that's what Prettier is for. If a project wants safe fixes applied too, add `--fix` to the ESLint line. The JSON report still lists whatever couldn't be fixed.
- **Type-aware rules cost startup time.** `typescript-eslint` configs that use `projectService` / `parserOptions.project` build the whole TS program on each run, which can take seconds cold on a large RN app. Options if that's too slow: keep type-aware rules for CI and [[Test Gate Hook - TypeScript]]'s `typecheck`, or run ESLint through a daemon (`eslint_d`) by swapping the `find_bin ... eslint` lookup. The plain `recommended` configs used above aren't type-aware and run fast.
- **What gets reported:** rule findings (errors and warnings), parse errors, and configuration errors (ESLint exits `2`, and the message says it's a config problem, not a lint result). A Prettier failure, usually a syntax error, is reported too and the file is left as it was. ESLint's own "file ignored" notices are dropped, and `--no-warn-ignored` suppresses the rest.
- **Tools missing = silent.** If `prettier` or `eslint` isn't installed in the workspace, that step is skipped. That's what makes it safe to have this hook in a shared settings file for a repo that uses Biome instead: nothing happens. Still, don't register both variants.
- **Generated GraphQL types:** don't lint or format them by hand. [[Protected File Guard Hook - TypeScript]] blocks hand-edits, and ignoring them in both configs keeps a codegen run from producing a wall of findings.
- **Files outside the project are skipped, and `MultiEdit` is matched** (review fixes, 2026-10-01). Before that, an edit to a file outside the project, such as `/tmp/x.ts`, was formatted with the project's formatter.
- **Tested 2026-09-28** with Prettier 3.9, ESLint 10.11, typescript-eslint, and eslint-config-prettier 10: violations after formatting, a clean file (silent), an ignored path, `.graphql` formatted but not linted, a syntax error, an invalid rule config, and a nested per-package config.
