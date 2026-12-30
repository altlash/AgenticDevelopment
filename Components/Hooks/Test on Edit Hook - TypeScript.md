---
maturity: incubating
maturitySince: 2026-12-14
version: "0.1"
componentId: test-on-edit-typescript
category: hook
language: TypeScript
related:
  - "[[Hook]]"
  - "[[Test on Edit Hook - Java]]"
  - "[[Test Gate Hook - TypeScript]]"
  - "[[Type Check Hook - TypeScript]]"
  - "[[Session Start Context Hook - TypeScript]]"
summary: "A PostToolUse hook that runs the tests related to the edited file, using jest --findRelatedTests or vitest related (detected per workspace). Both follow the import graph to transitive dependents, which closes the gap the Java version couldn't. It reports only a fresh pass-to-fail change or a failure to run, using the same local before/after cache as the Java version."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **`PostToolUse`** hook (matcher `Edit|MultiEdit|Write`, filtered to JS/TS source) that runs **every test file that imports the edited file, directly or indirectly**, using the runner that workspace uses (Jest or Vitest). It reports back **only when a test just went from passing to failing, or fails to run at all**. The red-phase-vs-regression rule is the same one [[Test on Edit Hook - Java]] uses, applied per test file.

## What it's for

It gives the same fast, narrow feedback as the Java version, with one structural improvement. The Java hook maps `Foo.java` → `FooTest` by filename, so editing a shared utility never runs the tests of the classes that *use* it; that seam was left to the `Stop` gate. Here, both runners can follow the module graph instead:

- **`jest --findRelatedTests <file>`** finds every test file whose imports reach the edited file, however indirectly.
- **`vitest related <file>`** does the same for Vitest.

Checked on 2026-09-28: editing `src/util.ts` ran `src/transform.test.ts`, whose only link to `util.ts` goes through `src/transform.ts`. For a canvas app, that means editing the sticker transform math also runs the canvas-state and gesture-logic tests built on top of it, which is exactly the regression surface that matters.

## Setup

### Jest or Vitest, detected per workspace

The stub's open question (Jest vs Vitest on the backend) doesn't need an answer before this hook works. Following the vault's Maven-*and*-Gradle rule, the script supports both and **detects the runner per workspace**: `vitest` in dependencies or a `vitest.config.*` means Vitest; `jest`/`jest-expo` in dependencies, a `jest.config.*`, or a `"jest"` key in `package.json` means Jest. It checks the workspace first and then the repo root, and if both runners are present, Vitest wins. So an RN app on `jest-expo` and an API on Vitest in the same monorepo each get their own runner, with no configuration.

### Pass/fail cache: the same rule as the Java version

`.claude/hooks/state/ts-test-results-cache.json` records the last result of each **test file** (keyed by project-relative path) that this hook has run:

| Before | After | Reported as |
|---|---|---|
| pass | fail | **Regression**: "was passing and now fails," with the assertion failure. If the edited file *is* that test file, it's worded as a probable red phase (a newly added failing case), still with the failure shown. |
| unknown | fail, test file **unchanged** vs `HEAD` | "fails, and this hook has no earlier result for it — either it was already failing or this edit broke it," with the failure, once |
| unknown (test file new or modified) / fail | fail | "still failing — expected if this is mid-TDD" (one line, no details) |
| fail / error | pass | "now passes" |
| fail / error | **skip** (every test in the file skipped) | "now entirely skipped (was failing)," since skipping isn't fixing |
| any | **error** (the file failed with no failing assertion: a missing import, syntax error, broken setup file, or a throwing `afterAll`) | **Always** reported, with the error. That is never an intentional red phase. |
| pass | pass | Silent |

A new test written *before* its implementation starts as `unknown → fail` on a new (untracked) or modified test file, which lands in the "still failing" row: correct TDD, not an alarm. An unknown result on a test file nobody touched can't be a red phase Claude started, so it's shown once instead of being muted. Before 2026-10-01 that case was also reported as "still failing, as before," which hid the first regression of every session with an empty cache. The file name is different from the Java hook's `test-results-cache.json` so the two can never mix, even in a repo that has both.

### Keep integration tests out of the per-edit run

Tests that need a real Postgres or Redis (testcontainers, a local `docker compose`) are too slow and too environment-dependent for every edit. The convention for this set, the TypeScript equivalent of Maven's Surefire `*Test` vs Failsafe `*IT` split:

- Name them **`*.int.test.ts`**.
- **Exclude them from the workspace's default test config**, so both `test` and this hook skip them.
- Run them from a separate **`test:int`** script, which only [[Test Gate Hook - TypeScript]]'s `--full` mode calls.

```js
// jest.config.js (or the "jest" key in package.json)
module.exports = {
  testPathIgnorePatterns: ["/node_modules/", "\\.int\\.test\\.[jt]sx?$"],
};
```

```ts
// vitest.config.ts
import { defineConfig, configDefaults } from "vitest/config";
export default defineConfig({
  test: { exclude: [...configDefaults.exclude, "**/*.int.test.ts"] },
});
```

### React Native: native modules need their Jest setup, or every canvas test "fails to run"

Skia, Reanimated, and Gesture Handler all ship native code that doesn't exist in Node. Without their Jest setup, any test that imports canvas or gesture code fails at import, and this hook reports it as an **error**, correctly, but for a setup reason rather than a code reason. Wire these into the RN workspace's Jest config once. Paths below are as shipped in the npm packages on 2026-09-28 (Skia 2.13, Reanimated 4.7, Gesture Handler 3.3). Check each library's testing docs for the installed version, because these change between majors.

- **Skia:** `setupFiles: ["@shopify/react-native-skia/jestSetup.js"]`. For tests that actually draw, also use `testEnvironment: "@shopify/react-native-skia/jestEnv.js"`, which loads CanvasKit (WASM) into the test environment.
- **Gesture Handler:** `setupFiles: ["react-native-gesture-handler/jestSetup.js"]`.
- **Reanimated:** call `require("react-native-reanimated").setUpTests()` from a setup file. Reanimated 4 also ships `react-native-reanimated/jest/resolver.js`, which delegates to `react-native-worklets/jest/resolver`, for Jest's `resolver` option.
- These packages ship untranspiled code, so they usually also need adding to `transformIgnorePatterns` exceptions. The `jest-expo` / `react-native` presets cover most of this.

### Over-selection guard

A widely imported file, such as the GraphQL client, the theme, or a shared type, can pull in most of the test suite. For Jest, the script first runs `jest --listTests --findRelatedTests` (it lists without running). If more than `TEST_ON_EDIT_MAX_FILES` test files are related (default 25), it skips the run with a one-line note and leaves it to [[Test Gate Hook - TypeScript]]. Vitest has no equivalent: `vitest list` doesn't accept a related-files filter, so Vitest workspaces always run the related set.

### The hook script

`.claude/hooks/test-on-edit.sh` (sources the shared helper from [[Session Start Context Hook - TypeScript]]):

```bash
#!/usr/bin/env bash
# .claude/hooks/test-on-edit.sh
# PostToolUse (Edit|MultiEdit|Write): run the tests related to the edited file (Jest or Vitest,
# per workspace) and report only a fresh pass->fail change or a failure to run.
set -uo pipefail

source "${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/lib/detect-package-manager.sh"

input="$(cat)"
file_path="$(echo "$input" | jq -r '.tool_input.file_path // empty')"
proj_dir="${CLAUDE_PROJECT_DIR:-.}"
max_files="${TEST_ON_EDIT_MAX_FILES:-25}"
export FORCE_COLOR=0 NO_COLOR=1   # keep ANSI codes out of what gets handed to Claude

[[ -z "$file_path" || ! -f "$file_path" ]] && exit 0
[[ "$file_path" == */node_modules/* ]] && exit 0
case "$file_path" in
  *.d.ts|*.d.mts|*.d.cts) exit 0 ;;   # declarations only: no runtime, no tests to run
  *.ts|*.tsx|*.js|*.jsx|*.mts|*.cts|*.mjs|*.cjs) ;;
  *) exit 0 ;;
esac
in_project "$file_path" || exit 0
proj_dir=$(project_root); file_path=$(abs_path "$file_path")   # canonical, like the runners report

pkg_root=$(find_package_root "$file_path") || exit 0

# --- Which runner does this workspace use? Vitest wins if both are present. ---
uses() {  # $1 = package dir, $2 = runner name
  local dir="$1" name="$2" deps
  deps=$(jq -r '[(.dependencies // {}), (.devDependencies // {})] | add | keys[]' "$dir/package.json" 2>/dev/null)
  case "$name" in
    vitest) grep -qx vitest <<< "$deps" || compgen -G "$dir/vitest.config.*" >/dev/null ;;
    jest)   grep -qxE 'jest|jest-expo' <<< "$deps" || compgen -G "$dir/jest.config.*" >/dev/null \
              || jq -e '.jest' "$dir/package.json" >/dev/null 2>&1 ;;
  esac
}
runner=""
for dir in "$pkg_root" "$proj_dir"; do
  if   uses "$dir" vitest; then runner=vitest; break
  elif uses "$dir" jest;   then runner=jest;   break
  fi
done
[[ -z "$runner" ]] && exit 0

esc=$'\033'   # BSD sed (macOS) doesn't understand \x1b, so pass a literal ESC
strip_ansi() { sed -E "s/${esc}\[[0-9;]*m//g" | cut -c1-300; }
emit() { jq -n --arg m "$1" '{hookSpecificOutput: {hookEventName: "PostToolUse", additionalContext: $m}}'; }
rel_file="${file_path#"$proj_dir"/}"

# --- Over-selection guard (Jest can list related tests without running them). ---
# If the listing itself fails (broken Jest config), fall through: the real run below
# then reports the configuration problem instead of this hook going silent.
if [[ "$runner" == "jest" ]] \
   && listing=$(pm_exec "$pkg_root" jest --listTests --findRelatedTests "$file_path" 2>/dev/null); then
  related=$(grep -c '^/' <<< "$listing" || true)
  (( related == 0 )) && exit 0
  if (( related > max_files )); then
    emit "$rel_file is imported by $related test files (limit $max_files) — skipped the per-edit run. Test Gate Hook - TypeScript covers it at the end of the turn."
    exit 0
  fi
fi

# --- Run the related tests ---
report=$(mktemp); errlog=$(mktemp)
trap 'rm -f "$report" "$errlog"' EXIT   # extended below once the cache lock is held
case "$runner" in
  jest)   pm_exec "$pkg_root" jest --findRelatedTests "$file_path" --passWithNoTests \
            --json --outputFile="$report" >/dev/null 2>"$errlog" ;;
  vitest) pm_exec "$pkg_root" vitest related "$file_path" --run --passWithNoTests \
            --reporter=json --outputFile="$report" >/dev/null 2>"$errlog" ;;
esac

if ! jq -e '.testResults' "$report" >/dev/null 2>&1; then
  emit "The $runner run for $rel_file didn't start (config or environment problem, not a test result):"$'\n'"$(strip_ansi < "$errlog" | tail -n 20)"
  exit 0
fi

# Per test file: pass | fail | error | skip. "fail" = at least one assertion failed.
# "error" = the file failed without any failing assertion: it never got to run a test
# (import/syntax/setup failure) or a hook like afterAll threw. "skip" = every test skipped.
results=$(jq -r --arg root "$proj_dir/" '.testResults[] |
  [(.name | ltrimstr($root)),
   (if .status == "failed" or ((.message // "") != "" and .status != "passed") then
      (if ([.assertionResults[]? | select(.status == "failed")] | length) > 0 then "fail" else "error" end)
    elif ((.assertionResults // []) | length) > 0
         and ([.assertionResults[] | select(.status == "passed" or .status == "failed")] | length) == 0 then "skip"
    else "pass" end)] | @tsv' "$report")
[[ -z "$results" ]] && exit 0

cache="$proj_dir/.claude/hooks/state/ts-test-results-cache.json"
mkdir -p "$(dirname "$cache")"
# Parallel edits run this hook concurrently: serialize the cache's read-modify-write.
lock="$cache.lock"; got_lock=false
find "$lock" -maxdepth 0 -mmin +5 -exec rmdir {} \; 2>/dev/null
for _ in $(seq 1 40); do mkdir "$lock" 2>/dev/null && { got_lock=true; break; }; sleep 0.25; done
trap 'rm -f "$report" "$errlog"; $got_lock && rmdir "$lock" 2>/dev/null' EXIT
[[ -f "$cache" ]] || echo '{}' > "$cache"

# Did Claude write or change this test file (untracked, or differs from HEAD)? Only then
# can a failure with no recorded history be a deliberate red phase. Outside git: assume yes.
test_changed() {
  local s; s=$(git -C "$proj_dir" status --porcelain -- "$1" 2>/dev/null) || return 0
  [[ -n "$s" ]]
}

msg=""; details=""
while IFS=$'\t' read -r test_file status; do
  prev=$(jq -r --arg k "$test_file" '.[$k] // "unknown"' "$cache")
  failure=$(jq -r --arg root "$proj_dir/" --arg k "$test_file" \
    '.testResults[] | select((.name | ltrimstr($root)) == $k)
     | if ((.message // "") != "") then .message
       else ([.assertionResults[]? | select(.status == "failed") | .failureMessages[]?] | join("\n")) end' "$report" | strip_ansi | grep -v 'node_modules/' | head -n 25)
  case "$status" in
    error)
      msg+="- $test_file FAILED TO RUN (import/compile/setup error) — never an intentional TDD red phase."$'\n'
      details+="$failure"$'\n' ;;
    fail)
      if [[ "$prev" == "pass" && "$test_file" == "$rel_file" ]]; then
        # Claude edited the test file itself: a newly added failing case is a red phase.
        msg+="- $test_file was passing and fails after this edit to the test itself — expected if you just added a failing test (red phase); otherwise check it:"$'\n'
        details+="$failure"$'\n'
      elif [[ "$prev" == "pass" ]]; then
        msg+="- $test_file was passing and now fails — likely a regression from this edit."$'\n'
        details+="$failure"$'\n'
      elif [[ "$prev" == "unknown" ]] && ! test_changed "$test_file"; then
        # No history, and nobody has touched this test: it can't be a red phase Claude
        # started. Either it was already red or this edit broke it — show it once.
        msg+="- $test_file fails, and this hook has no earlier result for it — either it was already failing or this edit broke it:"$'\n'
        details+="$failure"$'\n'
      else
        msg+="- $test_file is still failing — expected if this is mid-TDD."$'\n'
      fi ;;
    skip)
      [[ "$prev" == "fail" || "$prev" == "error" ]] && msg+="- $test_file is now entirely skipped (was failing) — skipping a test doesn't fix it."$'\n' ;;
    pass)
      [[ "$prev" == "fail" || "$prev" == "error" ]] && msg+="- $test_file now passes (was failing)."$'\n' ;;
  esac
  tmp=$(mktemp)
  jq --arg k "$test_file" --arg v "$status" '.[$k] = $v' "$cache" > "$tmp" && mv "$tmp" "$cache"
done <<< "$results"

if [[ -n "$msg" ]]; then
  full="Related $runner tests for $rel_file:"$'\n'"$msg"
  [[ -n "${details//$'\n'/}" ]] && full+=$'\n'"$(echo "$details" | head -n 40)"
  emit "$full"
fi
exit 0
```

## Usage

`.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|MultiEdit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/test-on-edit.sh",
            "timeout": 150
          }
        ]
      }
    ]
  }
}
```

It fires in parallel with [[Format & Lint Hook - TypeScript (Prettier + ESLint)]] (or [[Format & Lint Hook - TypeScript (Biome)]]) and [[Type Check Hook - TypeScript]]. As in the Java note, that's safe: formatting never changes runtime behavior, and a test result doesn't depend on the type check.

## Notes

- **Green tests don't mean the types are right.** Jest with Babel and Vitest both run code without type-checking it. That's [[Type Check Hook - TypeScript]]'s job, and the two are designed to be registered together.
- **Parallel edits share the cache safely.** The cache update is serialized with a `mkdir` lock (macOS has no `flock`), so two concurrent runs can't drop each other's entries. `.d.ts` edits and files outside the project are skipped.
- **Results are per test file, not per test case.** A file that was already red (one failing test) and gains a *second* failing test still reads as "still failing." Going per test case would catch that, but TDD adds and removes cases constantly, so the cache would churn on every edit. [[Test Gate Hook - TypeScript]] is the backstop for anything that ends the turn red.
- **The cache is local and can go stale**, for the same reasons as the Java version (branch switches, changes made outside Claude). Deleting `.claude/hooks/state/ts-test-results-cache.json` is always safe: every entry goes back to `unknown`, which can only make the hook quieter, never louder.
- **"Failed to run" is detected structurally:** a test file reported as failed without a single failing assertion means it never got as far as running a test, or a suite-level hook threw. Checked for both runners with a missing-module import (Jest reports "Test suite failed to run", Vitest "Cannot find module"). A runner that can't even start, such as an invalid Jest preset, produces no JSON report at all, and is reported separately as a configuration problem, not a test result. (A failing `jest --listTests` used to make the hook exit silently before that check; it now falls through to the run. Checked 2026-10-01.)
- **Output is cleaned up for Claude:** `FORCE_COLOR=0`/`NO_COLOR=1`, ANSI codes stripped, lines capped at 300 characters, and stack frames inside `node_modules/` removed. Vitest puts assertion failures in `assertionResults[].failureMessages` rather than the top-level `message` that Jest uses; the script reads whichever is present.
- **Gesture feel, Apple Pencil input, and Skia rendering can't be meaningfully unit-tested.** This hook covers the pure logic: transform math, hit-testing, sticker-state serialization, and entitlement checks. Device behavior still needs manual or on-device testing, which belongs in the Skia/Reanimated skill or subagent and the eventual playbook, not in a hook.
- **Tested 2026-09-28** with Jest 30.5 (Babel TypeScript preset) and Vitest 5.0: a transitive pass, a regression, still-failing, fixed, failed-to-run, the over-selection cap, a file with no related tests (silent), and a broken runner config.

## Promotion log

- 2026-12-14: idea → incubating. Registered on a React Native app; no run has been confirmed from project files. Incubating because it is installed. The idea-to-candidate checks have not been run, and no evaluation note exists yet.
