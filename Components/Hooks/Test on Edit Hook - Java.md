---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: test-on-edit-java
category: hook
language: Java
related:
  - "[[Hook]]"
  - "[[Test Gate Hook - Java]]"
  - "[[Lint Feedback Hook - Java]]"
summary: "A PostToolUse hook mapping an edited Java file to its one corresponding test (Maven *Test/Surefire, *IT/Failsafe, or a touched Cucumber feature/step file) in the module that owns it, and running just that — resolving the open red-phase-vs-regression question via a local per-test-case pass/fail cache: only a test case that was green and is now red (or a compile/setup failure) gets flagged, a new or already-red test case does not."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **`PostToolUse`** hook (matcher `Edit|MultiEdit|Write`, filtered to `*.java`/`*.feature`) that maps the edited file to its one corresponding test — `Foo.java` → `FooTest`/`FooIT`, a touched `*Test.java`/`*IT.java` file → itself, a touched `.feature` file → itself — runs just that, in the module that owns the file, and flags it loudly (`decision: "block"`, which feeds the reason straight to Claude) **only when a test case that passed before just turned red**, or when it fails to even compile. A test that was already red before this edit is reported as a low-key FYI, not an alarm — this is what resolves the design question this note was stubbed on: telling an intentional TDD red phase apart from a real regression.

## What it's for

The other test-related hook in this set, [[Test Gate Hook - Java]], is a `Stop`-event hard gate: it runs the *whole* suite before Claude is allowed to finish a turn, and blocks if anything is red. That's a necessary backstop, but it's coarse — it can't tell Claude *which* edit broke *which* test, and it only fires once per turn, not once per edit. This hook is the fast, narrow complement: the moment Claude edits one Java file, run the one test that file maps to, and hand the result straight back — same immediate-feedback shape as [[Lint Feedback Hook - Java]], just for test outcomes instead of lint violations.

The reason this note sat stubbed rather than shipped alongside the other seven is that "run the test and report if it's red" is actively wrong applied naively during TDD. Writing a failing test *on purpose*, before the implementation exists, is the entire first step of the red-green-refactor cycle — a hook that treats every red test as bad news would flag correct TDD practice as a problem on every single red phase, which is worse than not having the hook at all. The fix below is what makes this safe to pair with test-first work rather than fighting it.

## Setup

### The actual fix: track a before/after transition, not a bare pass/fail

The naive version of this hook asks "did the mapped test fail?" The version below asks a different question: **"did the mapped test just go from passing to failing?"** Concretely, a small local cache (`.claude/hooks/state/test-results-cache.json`, keyed by **module + test case**, e.g. `services/api|com.acme.api.UtilTest#name`) remembers the last known result for each test case this hook has run, read from the JUnit XML reports the run writes. Every invocation compares the fresh result against that cached "before" state:

| Before | After | Verdict |
|---|---|---|
| pass | fail | **Regression** — this edit just broke something that worked. Flag it. |
| fail / unknown / didn't exist | fail | Still red, nothing new broke. This is exactly the shape of an in-progress TDD red phase — low-key note, not an alarm. |
| fail | pass | Progress — worth a small positive note. |
| — | doesn't even compile | **Always** flagged, regardless of before-state — a compile/setup failure was never what "intentional red phase" means; TDD's red step is "compiles, runs, fails an assertion," not "doesn't build." |

This single rule handles the hard case directly: writing a brand-new failing test maps to "unknown → fail," which is bucketed with "still red," not "regression." Because the cache is per test **case**, that includes the most common TDD move of all — adding a new failing `@Test` method to a test class that was already green. (The first version cached per class, so that edit read as "`FooTest` was passing, now failing" and got the regression alarm; it also keyed on the simple class name, so `core`'s `UtilTest` and `api`'s `UtilTest` shared one cache entry.) Editing production code while a test is still failing mid-implementation maps to "fail → fail," same bucket. The only thing that gets a loud regression flag is a test that this hook itself already saw pass, on a *later* edit, now failing — which is precisely what "Claude's change broke something" means.

### Mapping an edited file to what to run

```
<module>/src/test/java/**/FooTest.java  -> run FooTest itself (Surefire, unit)
<module>/src/test/java/**/FooIT.java    -> run FooIT itself (Failsafe, integration)
<module>/src/main/java/**/Foo.java      -> run FooTest if it exists, else FooIT if it exists, else nothing
<module>/src/test/resources/**/*.feature -> run that one feature file (Cucumber)
<module>/src/test/java/**/*Steps.java / *StepDefinitions.java / *Stepdefs.java -> run the module's whole test task (see Notes)
anything else (non-Java, outside src/, outside the project) -> nothing to do
```

`<module>` is everything before the first `/src/` (empty for a single-module build), so `services/api/src/main/java/com/acme/api/Greeter.java` runs `com.acme.api.GreeterTest` with `./gradlew :services:api:test --tests com.acme.api.GreeterTest` or `mvn -pl services/api -am test -Dtest=com.acme.api.GreeterTest -Dsurefire.failIfNoSpecifiedTests=false`. Tests are selected by **fully-qualified** name, so two `UtilTest`s in different packages never get run (or cached) together. The first version only matched paths starting with `src/`, so in a multi-module build every file was silently skipped; and even in a single-module build, running `mvn test -Dtest=X` / `./gradlew test --tests X` from the root of a multi-module build fails in every module that doesn't contain `X` (Surefire's "No tests matching pattern", Gradle's "No tests found for given includes"). The Gradle project path is derived from the directory (`services/api` → `:services:api`), which holds for the default `include` layout but not for builds that remap `projectDir`.

Cucumber coverage is deliberately scoped to **test-side edits only** — see Notes on why there's no equivalent "which feature files does this production class affect" mapping the way `Foo → FooTest`/`FooIT` is a fixed, reliable convention.

### The hook script

`.claude/hooks/test-on-edit.sh`:

```bash
#!/usr/bin/env bash
# .claude/hooks/test-on-edit.sh
# PostToolUse (Edit|MultiEdit|Write): run the one test that maps to the edited file, in the
# module that owns it, and report per TEST CASE what changed since this hook last saw it.
set -uo pipefail

proj_dir="${CLAUDE_PROJECT_DIR:-}"; proj_dir="${proj_dir%/}"
[[ -n "$proj_dir" ]] || exit 0
# shellcheck source=/dev/null
source "$proj_dir/.claude/hooks/lib/detect-build-tool.sh" || exit 0
junit="$proj_dir/.claude/hooks/lib/junit-failures.py"   # from Test Gate Hook - Java
budget="${TEST_ON_EDIT_BUDGET:-150}"                     # seconds; keep below the hook timeout

input="$(cat)"
file_path=$(hook_file_path "$input")
[[ -n "$file_path" && -f "$file_path" ]] || exit 0
rel="${file_path#"$proj_dir"/}"
[[ "$rel" != "$file_path" ]] || exit 0                  # outside the project
mod=$(java_module "$rel") || exit 0                     # not under <module>/src/
mod_dir="$proj_dir${mod:+/$mod}"
in_mod="${rel#"${mod:+$mod/}"}"                         # path inside the module: src/...

build_tool=$(detect_build_tool "$proj_dir")
[[ "$build_tool" == "unknown" ]] && exit 0
command -v python3 >/dev/null 2>&1 && [[ -f "$junit" ]] || exit 0

run_kind=""      # unit | integration | cucumber-feature | cucumber-full
run_target=""    # fully-qualified test class, or module-relative feature file path
case "$in_mod" in
  src/test/java/*Steps.java|src/test/java/*StepDefinitions.java|src/test/java/*Stepdefs.java)
    run_kind="cucumber-full" ;;
  src/test/java/*Test.java)
    run_kind="unit"; run_target="${in_mod#src/test/java/}" ;;
  src/test/java/*IT.java)
    run_kind="integration"; run_target="${in_mod#src/test/java/}" ;;
  src/test/resources/*.feature)
    run_kind="cucumber-feature"; run_target="$in_mod" ;;
  src/main/java/*.java)
    stem="${in_mod#src/main/java/}"; stem="${stem%.java}"
    if [[ -f "$mod_dir/src/test/java/${stem}Test.java" ]]; then
      run_kind="unit"; run_target="${stem}Test.java"
    elif [[ -f "$mod_dir/src/test/java/${stem}IT.java" ]]; then
      run_kind="integration"; run_target="${stem}IT.java"
    else
      exit 0  # No test written for this class yet.
    fi
    ;;
  *)
    exit 0 ;;
esac
if [[ "$run_kind" == unit || "$run_kind" == integration ]]; then
  run_target="${run_target%.java}"; run_target="${run_target//\//.}"   # com/acme/FooTest.java -> com.acme.FooTest
fi

cd "$proj_dir" || exit 0
cmd=()
if [[ "$build_tool" == maven ]]; then
  pl=(); [[ -n "$mod" ]] && pl=(-pl "$mod" -am)   # just this module (+ what it needs to build)
  # -am also runs the filter in upstream modules, which have no matching test: don't fail there.
  nomatch=(-Dsurefire.failIfNoSpecifiedTests=false -DfailIfNoTests=false)
  case "$run_kind" in
    unit)             cmd=("$(mvn_cmd)" -B -q ${pl[@]+"${pl[@]}"} test -Dtest="$run_target" "${nomatch[@]}") ;;
    # test-compile (no surefire run), then the Failsafe goals directly. NOT -DskipTests: Failsafe honors it too.
    integration)      cmd=("$(mvn_cmd)" -B -q ${pl[@]+"${pl[@]}"} test-compile \
                             org.apache.maven.plugins:maven-failsafe-plugin:integration-test \
                             org.apache.maven.plugins:maven-failsafe-plugin:verify \
                             -Dit.test="$run_target" -Dit.failIfNoSpecifiedTests=false) ;;
    cucumber-feature) cmd=("$(mvn_cmd)" -B -q ${pl[@]+"${pl[@]}"} test -Dcucumber.features="$run_target") ;;
    cucumber-full)    cmd=("$(mvn_cmd)" -B -q ${pl[@]+"${pl[@]}"} test) ;;
  esac
else
  gp=$(gradle_path "$mod")
  task="$gp:test"
  if [[ "$run_kind" == integration ]] \
     && grep -qs "integrationTest" "$mod_dir"/build.gradle* "$proj_dir"/build.gradle* 2>/dev/null; then
    task="$gp:integrationTest"
  fi
  case "$run_kind" in
    unit|integration) cmd=("$(gradle_cmd)" -q "$task" --tests "$run_target") ;;
    cucumber-feature) cmd=("$(gradle_cmd)" -q "$task" -Dcucumber.features="$run_target") ;;
    cucumber-full)    cmd=("$(gradle_cmd)" -q "$task") ;;
  esac
fi

# Run it with a time budget (portable: no coreutils `timeout` on macOS).
marker=$(mktemp); out=$(mktemp); trap 'rm -f "$marker" "$out"' EXIT
"${cmd[@]}" > "$out" 2>&1 &
pid=$!; waited=0; code=0
while kill -0 "$pid" 2>/dev/null; do
  if (( waited >= budget )); then
    kill "$pid" 2>/dev/null; sleep 2; kill -9 "$pid" 2>/dev/null
    jq -n --arg m "Test on Edit: ${run_target:-$run_kind} didn't finish within ${budget}s; no result for this edit." \
      '{hookSpecificOutput: {hookEventName: "PostToolUse", additionalContext: $m}}'
    exit 0
  fi
  sleep 1; waited=$((waited + 1))
done
wait "$pid"; code=$?
output=$(cat "$out")

# Per-test-case results from the reports THIS run wrote, keyed "<module>|Class#method".
results=$(python3 "$junit" --all "$mod_dir" "$marker" \
  | jq -Rn --arg m "${mod:-.}" '[inputs | split("\t") | {key: ($m + "|" + .[1]), value: .[0]}] | from_entries')
[[ -n "$results" ]] || results='{}'

if [[ "$results" == "{}" ]]; then
  (( code == 0 )) && exit 0       # nothing ran (e.g. Gradle found the test task UP-TO-DATE)
  if echo "$output" | grep -q "No tests found for given includes"; then exit 0; fi
  # Red with no test results at all: it didn't compile / couldn't start. Never a TDD red phase.
  jq -n --arg r "${run_target:-$run_kind} did not compile or failed to run at all after this edit (no test results were produced) — fix the build before going further." \
        --arg tail "$(echo "$output" | tail -n 40)" \
    '{decision: "block", reason: ($r + "\n\n" + $tail)}'
  exit 0
fi

# Compare against the cache under a lock (two edits can finish at once), then merge.
state_dir="$proj_dir/.claude/hooks/state"; mkdir -p "$state_dir"
cache_file="$state_dir/test-results-cache.json"; lock="$state_dir/test-results-cache.lock"
for _ in 1 2 3 4 5 6 7 8 9 10; do mkdir "$lock" 2>/dev/null && break; sleep 1; done
trap 'rm -f "$marker" "$out"; rmdir "$lock" 2>/dev/null' EXIT
cache=$(cat "$cache_file" 2>/dev/null); echo "$cache" | jq -e 'type == "object"' >/dev/null 2>&1 || cache='{}'
verdict=$(jq -n --argjson c "$cache" --argjson r "$results" '
  def short: sub("^[^|]*\\|"; "");
  { regressed: [$r | to_entries[] | select(.value == "fail" and $c[.key] == "pass") | .key | short],
    still_red: [$r | to_entries[] | select(.value == "fail" and $c[.key] != "pass") | .key | short],
    fixed:     [$r | to_entries[] | select(.value == "pass" and $c[.key] == "fail") | .key | short] }')
tmp=$(mktemp "$state_dir/cache.XXXXXX")
jq -n --argjson c "$cache" --argjson r "$results" '$c + $r' > "$tmp" && mv "$tmp" "$cache_file"
rmdir "$lock" 2>/dev/null

list() { echo "$verdict" | jq -r --arg k "$1" '.[$k] | .[:10] | join(", ")'; }
count() { echo "$verdict" | jq -r --arg k "$1" '.[$k] | length'; }
tail_out="$(echo "$output" | tail -n 40)"

if (( $(count regressed) > 0 )); then
  # Loud: decision "block" makes Claude Code feed the reason to Claude as feedback on this edit.
  jq -n --arg r "Regression: $(list regressed) passed the last time this hook ran and fails after this edit." \
        --arg tail "$tail_out" '{decision: "block", reason: ($r + "\n\n" + $tail)}'
elif (( $(count still_red) > 0 )); then
  msg="Still red (expected mid-TDD; nothing that passed before is failing): $(list still_red)."
  (( $(count fixed) > 0 )) && msg="$msg Now passing: $(list fixed)."
  jq -n --arg m "$msg" --arg tail "$tail_out" \
    '{hookSpecificOutput: {hookEventName: "PostToolUse", additionalContext: ($m + "\n\n" + $tail)}}'
elif (( $(count fixed) > 0 )); then
  jq -n --arg m "Now passing (were failing before this edit): $(list fixed)." \
    '{hookSpecificOutput: {hookEventName: "PostToolUse", additionalContext: $m}}'
fi
exit 0
```

How it decides, tested 2026-10-01 against a real two-module Gradle 8.14 build (JUnit 4) and a stub `mvn` for the Maven command lines:

- **Result source:** `junit-failures.py --all` (the helper from [[Test Gate Hook - Java]]) lists every test case in the XML reports *this run* wrote under the module. If the build failed and **no reports were written at all**, it didn't compile or couldn't start — that's flagged regardless of history. This replaced grepping console output, which misfired under `-q`: Gradle's quiet mode never prints `> Task :compileJava FAILED`, so a compile error was reported as "still failing, as it was before — expected mid-TDD" (reproduced on the original script) and cached as an ordinary failure.
- **Gradle `UP-TO-DATE`** (nothing relevant changed, so no tests ran): exit 0 and leave the cache alone.
- **Time budget:** the run gets `TEST_ON_EDIT_BUDGET` seconds (default 150, under the 180s hook timeout); past that it's stopped and Claude gets a one-line "didn't finish" note, instead of Claude Code killing the hook silently. A cold Gradle daemon plus compiling a module fits comfortably; a slow integration test may not.
- **Loud vs. quiet:** a regression or a build failure uses `PostToolUse`'s top-level `decision: "block"` + `reason` (the edit has already happened — "block" here just means Claude Code prompts Claude with the reason). Still-red and now-passing are plain `additionalContext` notes.
- **Two edits finishing at once** (Claude can issue edits in parallel): the cache read-modify-write is serialized with a `mkdir` lock; a stale lock is waited on for 10s and then taken over.

`.claude/hooks/state/` should be gitignored — it's a local, per-machine cache of "what did this test do last time," not project state anyone else's clone needs or should inherit.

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
            "timeout": 180
          }
        ]
      }
    ]
  }
}
```

This matches the same `Edit|MultiEdit|Write` event as [[Format & Lint Hook - Java]]'s consolidated hook, [[Dependency Vulnerability Scan Hook - Java]], and [[Secret & PII Exposure Guard Hook]]'s write-side guard — all firing in parallel per [[Hook]]. Unlike the format-then-lint case, none of that matters here: whether a file is reformatted, whether a lint violation gets flagged, or whether a hardcoded secret gets blocked has no bearing on whether a test passes — reformatting never changes runtime behavior. There's no output-dependency to worry about, so parallel execution with no ordering guarantee is fine. (Two Gradle/Maven invocations in the same project at once — this hook's test run and [[Format & Lint Hook - Java]]'s Checkstyle run — just queue on the build tool's own locks. In practice the formatter's single-file rewrite has finished long before either build reaches compilation, but that's relative speed, not a guarantee — on a red result that makes no sense, re-running is cheap.)

## Notes

- **This resolves the original open question, but with a real remaining seam.** The green→red rule correctly separates "you just broke something that worked" from "this is still being built" for the file *actually edited*. What it can't catch: editing a shared utility class breaks `FooTest`, but the file this hook maps from is that utility class's own (possibly nonexistent) test — not `FooTest`, which never gets run by this invocation at all, because this hook only ever runs the test that maps to the *one file just touched*, not every test that transitively depends on it. That cross-cutting case is exactly what [[Test Gate Hook - Java]]'s full-suite `Stop` gate is still for; this hook narrows the feedback loop, it doesn't replace the broader one.
- **The cache is local, uncommitted state, and can go stale.** It just remembers "the last time this hook ran this test, what happened" — switching branches, or discarding uncommitted work outside of Claude's own edits, can leave it describing a "before" that no longer reflects reality. It's always safe to delete `.claude/hooks/state/test-results-cache.json` — an absent key reads as `unknown`, which is bucketed with "already red" and never raises a false alarm, so wiping it can only make the hook more conservative, never less.
- **Maven's Surefire/Failsafe split is a real, fixed convention; Gradle's is not.** `*Test` always runs via `mvn test` (Surefire) and `*IT` always runs via the Failsafe goals bound to `verify` — that's standard across virtually any Maven project. The script runs `test-compile` and then the two Failsafe goals directly, so Surefire's unit tests don't run first. It deliberately does **not** pass `-DskipTests` (the original did): Failsafe honors `skipTests` too, so that command skipped the very IT it was meant to run, and calling the Failsafe goals on their own never compiled the test classes. Running the goals directly also skips `pre-integration-test`/`post-integration-test`, so an IT that needs a server or container started by those phases has to go through `mvn -pl <module> -am verify -Dit.test=…` instead (which also runs the module's unit tests). Gradle has no equivalent built-in split: whether `*IT` classes get their own `integrationTest` task at all depends entirely on how a given `build.gradle` is set up (a plugin like `org.unbroken-dome.test-sets`, or a hand-rolled source set). The script's `grep -qs "integrationTest"` over the module's and root's `build.gradle*` is a cheap text heuristic, not a guarantee — it can miss a task defined in an included/applied script, or false-positive on a comment. Verify it against the actual project before trusting it blindly.
- **Cucumber's `-Dcucumber.features=` scoping needs verifying per project.** This is a real, documented Cucumber-JVM/JUnit-Platform system property, but exact behavior can shift across Cucumber versions — the same caution [[Format on Edit Hook - Java (google-java-format)]]'s Notes give about not inventing an unverified flag applies here too: check it against the project's actual Cucumber version before relying on it as a hard gate.
- **Gradle does not forward `-D` system properties into the test JVM by default.** Maven does this transparently; Gradle only does it if the build script explicitly wires it up (e.g. `test { systemProperties(System.getProperties()) }`). Without that, the Gradle `cucumber.features` scoping above silently does nothing and Cucumber just runs unscoped — confirm the project's `build.gradle` actually forwards system properties before assuming this works.
- **No production-code-to-feature-file mapping exists, and this hook doesn't invent one.** Unlike `Foo.java → FooTest.java`, there's no fixed convention tying an arbitrary production class to the `.feature` files that exercise it — so editing production code never triggers a scoped Cucumber run here, only editing a `.feature` or step-definition file does. Cucumber coverage for a production-code change still depends on [[Test Gate Hook - Java]]'s full-suite run, not this hook.
- **Still a warn/annotate pattern, same as [[Lint Feedback Hook - Java]].** `PostToolUse` can't block (see [[Hook]]) — if Claude doesn't act on the injected `additionalContext`, nothing stops it from moving on with a genuinely broken test. [[Test Gate Hook - Java]]'s `Stop`-event hard gate is what actually prevents finishing a turn on red; this hook is the earlier, narrower nudge, not a substitute for that gate.
