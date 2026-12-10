---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: test-gate-java
category: hook
language: Java
related:
  - "[[Hook]]"
  - "[[Overnight Mode Hook]]"
  - "[[Overnight Autonomous Run Playbook]]"
  - "[[Test Gate Hook - TypeScript]]"
summary: "A Stop (or SubagentStop) hook that runs the Maven or Gradle test suite (JUnit plus Cucumber/BDD) before Claude may finish, and blocks with exit 2 on failing tests. Built to run unattended: a --baseline run before an overnight session records already-failing test cases from the JUnit XML reports so they never block, and new failures block while Claude is making progress, then give up into the morning report."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **`Stop`** (or **`SubagentStop`**) hook that runs the test suite whenever Claude is about to finish responding, and **blocks (exit 2)** with the failure output if any test fails — so Claude can't declare a task done while the build is red.

## TODO

Salesforce follow-ups added 2026-10-02, rolled up on the index note.

- [ ] Tag integration tests that call a real Salesforce sandbox (for example JUnit `@Tag("salesforce-sandbox")` or a Failsafe group) and exclude them from the gate, so it never needs live org credentials. Run them only on request.

## What it's for

Nothing about Claude's own turn-taking stops it from finishing a response on code that doesn't compile or that breaks an existing test — Claude can say "done" and simply be wrong. A test gate closes that specific gap: it hooks the moment Claude tries to stop, actually runs the suite, and if it's red, blocks the stop and hands the failure output back so Claude keeps working instead of declaring victory. It's the difference between "Claude says it's done" and "the tests actually pass."

## Setup

### Detecting the build tool

Client projects use either **Maven or Gradle** — never assume one; Maven is the personal preference, but plenty of client repos are Gradle. The script sources the shared `.claude/hooks/lib/detect-build-tool.sh` — **canonical copy in [[Session Start Context Hook - Java]]** (this note used to carry its own copy; the copies had drifted). Besides `detect_build_tool`, the gate uses its `mvn_cmd`/`gradle_cmd`, so a project's `./mvnw`/`./gradlew` wrapper is preferred over a global binary.

### Full-suite commands

| Build tool | Full suite |
|---|---|
| Gradle | `./gradlew test --continue` |
| Maven | `mvn -B -fae test` |

### Scoping to avoid a slow full run on every `Stop`

The script below always runs the **full** suite, because the per-test-case baseline needs a complete picture of what's red. Two things keep that tolerable: a `Stop` where **nothing changed since the last green run** (same HEAD, diff and untracked files — e.g. a turn that only answered a question) is passed without re-running anything, and the run has a time budget (below). If a full suite is still too slow for daytime `Stop`s, the scoped commands below are the usual swap (at the cost of the baseline's completeness):

| Build tool | Targeted class | Targeted module |
|---|---|---|
| Gradle | `./gradlew test --tests "*<ClassName>*"` | In a multi-module build, unaffected modules are skipped automatically by Gradle's up-to-date checks — no extra flag needed. |
| Maven | `mvn test -Dtest=<ClassName>Test -Dsurefire.failIfNoSpecifiedTests=false` (without the flag, every reactor module that lacks the class fails) | `mvn -pl <module> -am test` — tests just that module plus its dependencies, in a multi-module reactor build. |

### Cucumber/BDD

Stacks here often mix Cucumber/BDD `.feature` files alongside plain JUnit — this doesn't need a separate hook or command:

- **Gradle**: Cucumber is usually wired into the JUnit Platform (via `cucumber-junit-platform-engine`), so `.feature` scenarios run as part of the same `./gradlew test` used for everything else.
- **Maven**: same idea — Cucumber typically runs via the same `mvn test`, once `maven-surefire-plugin` is configured with a JUnit runner class that picks up the `.feature` files. No extra invocation to remember.

In both cases, the full-suite and scoped commands above already exercise the Cucumber scenarios; there's nothing Cucumber-specific to add to the hook script itself.

### The hook script

`.claude/hooks/test-gate.sh` sources the shared helpers from [[Overnight Mode Hook]] (`run-journal.sh`, `stop-gate.sh`) and parses JUnit XML with a small Python helper. Maven Surefire/Failsafe and Gradle both write the same `TEST-*.xml` format, and Cucumber's JUnit platform engine reports its scenarios there too.

```bash
#!/usr/bin/env bash
# .claude/hooks/test-gate.sh [--baseline]
# Stop / SubagentStop: block finishing while the Maven/Gradle suite (JUnit + Cucumber)
# has NEW failing tests. --baseline (run by the overnight launcher, not as a hook)
# records the tests that were already failing, per test case, from the JUnit XML reports.
set -uo pipefail

proj_dir="${CLAUDE_PROJECT_DIR:-$PWD}"; proj_dir="${proj_dir%/}"
lib="$proj_dir/.claude/hooks/lib"
# A gate whose libraries are missing must not pass silently: say so (non-blocking error, shown
# to the user). Without this, the missing gate_should_block "returned" 127 = give up = exit 0.
for f in detect-build-tool.sh run-journal.sh stop-gate.sh junit-failures.py; do
  [[ -f "$lib/$f" ]] || { echo "test-gate: $lib/$f is missing — the test gate is NOT running." >&2; exit 1; }
done
command -v python3 >/dev/null 2>&1 || { echo "test-gate: python3 not found — the test gate is NOT running." >&2; exit 1; }
# shellcheck source=/dev/null
source "$lib/detect-build-tool.sh"
# shellcheck source=/dev/null
source "$lib/run-journal.sh"
# shellcheck source=/dev/null
source "$lib/stop-gate.sh"

mode="gate"; [[ "${1:-}" == "--baseline" ]] && mode="baseline"
input=""; [[ "$mode" == "gate" ]] && input=$(cat)
journal_init "$input"
[[ "${SKIP_TEST_GATE:-}" == "1" ]] && exit 0
# No stop_hook_active shortcut — lib/stop-gate.sh decides when to give up.

cd "$proj_dir" 2>/dev/null || exit 0
state_dir="$proj_dir/.claude/hooks/state"; mkdir -p "$state_dir"
baseline_file="$state_dir/test-gate-baseline-java.txt"
green_file="$state_dir/test-gate-green-java.fp"
budget="${TEST_GATE_BUDGET:-540}"   # seconds; keep below the hook's timeout (600)

case "$(detect_build_tool "$proj_dir")" in
  gradle) test_cmd=("$(gradle_cmd)" test --continue) ;;   # --continue: run every module's tests, not stop at the first red one
  maven)  test_cmd=("$(mvn_cmd)" -B -fae test) ;;         # -fae: fail at end, so every module's tests still run
  *)      exit 0 ;;
esac

# Nothing changed since the last green run (e.g. a turn that only answered a question):
# don't re-run a multi-minute suite to learn the same thing.
fp=$(tree_fingerprint)
if [[ "$mode" == "gate" && -f "$green_file" && "$(cat "$green_file")" == "$fp" ]]; then
  gate_passed test-gate
  exit 0
fi

# Run the suite under a time budget (portable; macOS has no coreutils `timeout`), then
# collect failing test cases from reports written by THIS run.
marker=$(mktemp); out=$(mktemp); trap 'rm -f "$marker" "$out"' EXIT
sleep 1   # reports must be strictly newer than the marker on 1-second-resolution filesystems
"${test_cmd[@]}" > "$out" 2>&1 &
pid=$!; waited=0
while kill -0 "$pid" 2>/dev/null; do
  if (( waited >= budget )); then
    kill "$pid" 2>/dev/null; sleep 2; kill -9 "$pid" 2>/dev/null
    journal test-gate gave-up "Test suite didn't finish within ${budget}s, so it couldn't be checked; not blocking."
    jq -n --arg m "Test gate: the suite didn't finish within ${budget}s, so it wasn't checked (raise TEST_GATE_BUDGET and the hook timeout together)." '{systemMessage: $m}'
    exit 0
  fi
  sleep 1; waited=$((waited + 1))
done
wait "$pid"; code=$?
output=$(cat "$out")
failing=$(python3 "$lib/junit-failures.py" "$proj_dir" "$marker" | sort -u)
build_broken=false
[[ $code -ne 0 && -z "$failing" ]] && build_broken=true   # red, but no test results: compile/setup failure
# With --continue / -fae, a module that doesn't compile sits next to modules whose tests ran.
# Don't let their (possibly baselined) failures hide it.
if [[ $code -ne 0 ]] && grep -qE "COMPILATION ERROR|Compilation failure|Compilation failed|Execution failed for task '[^']*:compile[A-Za-z]*'" <<< "$output"; then
  build_broken=true
fi

if [[ "$mode" == "baseline" ]]; then
  { echo "# run=${CLAUDE_OVERNIGHT_RUN_ID:-none} head=$(git rev-parse --short HEAD 2>/dev/null) build_broken=$build_broken"
    [[ -n "$failing" ]] && echo "$failing"; } > "$baseline_file"
  if [[ "$build_broken" == true ]]; then
    journal test-gate warning "Baseline: the build itself is broken before the run started (it doesn't compile, or produced no test results). The gate will block on any failure tonight."
  elif [[ -n "$failing" ]]; then
    label="Baseline"; [[ -n "${CLAUDE_OVERNIGHT_REQ:-}" ]] && label="Re-baseline after ${CLAUDE_OVERNIGHT_REQ}"
    journal test-gate note "$label: $(echo "$failing" | wc -l | tr -d ' ') test(s) already failing ($(echo "$failing" | head -n 5 | paste -sd, -)); the gate won't block on these."
  fi
  echo "Baseline recorded: $(echo "$failing" | grep -c . || true) failing test(s), build_broken=$build_broken"
  exit 0
fi

if [[ $code -eq 0 ]]; then
  echo "$fp" > "$green_file"
  gate_passed test-gate
  exit 0
fi
rm -f "$green_file"

summary="test suite red"; new="$failing"
if [[ "$build_broken" == true ]]; then
  summary="build/compile failure"
  [[ -n "$failing" ]] && summary="$summary (plus $(echo "$failing" | wc -l | tr -d ' ') failing test(s))"
elif [[ -f "$baseline_file" ]] && is_overnight \
     && head -n1 "$baseline_file" | grep -qF "run=${CLAUDE_OVERNIGHT_RUN_ID:-} " \
     && head -n1 "$baseline_file" | grep -qF "build_broken=false"; then
  new=$(comm -13 <(tail -n +2 "$baseline_file" | sort -u) <(echo "$failing") | grep . || true)
  if [[ -z "$new" ]]; then
    journal test-gate note "Only pre-existing test failures remain ($(echo "$failing" | wc -l | tr -d ' ')); not blocking."
    exit 0
  fi
  summary="$(echo "$new" | wc -l | tr -d ' ') new failing test(s): $(echo "$new" | head -n 5 | paste -sd, -)"
else
  summary="$(echo "$failing" | wc -l | tr -d ' ') failing test(s): $(echo "$failing" | head -n 5 | paste -sd, -)"
fi

if gate_should_block test-gate "$summary"; then
  {
    echo "Test gate failed — $summary"
    [[ -n "$new" ]] && { echo "Failing tests:"; echo "$new" | head -n 20; }
    gate_block_hint
    echo "Tail of output:"
    echo "$output" | tail -n 60
  } >&2
  exit 2
fi
exit 0   # gave up — journaled for the morning report
```

`.claude/hooks/lib/junit-failures.py`, which lists failed/errored test cases from reports written **after** a marker file, so old reports never count. With `--all` it lists every executed case with its pass/fail status instead — that's what [[Test on Edit Hook - Java]] uses for its per-test-case cache:

```python
#!/usr/bin/env python3
# .claude/hooks/lib/junit-failures.py [--all] <root_dir> <marker_file>
# Prints one "ClassName#testName" line per failed/errored test case, from JUnit XML
# reports (Maven Surefire/Failsafe, Gradle) under <root_dir> written AFTER <marker_file> —
# so reports left over from earlier runs are never counted.
# --all: print every executed case instead, as "pass<TAB>Class#test" / "fail<TAB>Class#test"
#        (skipped cases are left out). Used by Test on Edit Hook - Java.
import glob, os, sys
import xml.etree.ElementTree as ET

args = sys.argv[1:]
show_all = bool(args) and args[0] == "--all"
if show_all:
    args = args[1:]
root, marker = args[0], args[1]
since = os.path.getmtime(marker)
patterns = ["**/target/surefire-reports/TEST-*.xml",
            "**/target/failsafe-reports/TEST-*.xml",
            "**/build/test-results/**/*.xml"]
seen = set()
for pattern in patterns:
    for path in glob.glob(os.path.join(root, pattern), recursive=True):
        if "/node_modules/" in path or os.path.getmtime(path) < since:
            continue
        try:
            tree = ET.parse(path)
        except ET.ParseError:
            continue
        for case in tree.iter("testcase"):
            key = f"{case.get('classname', '?')}#{case.get('name', '?')}"
            if key in seen:
                continue
            failed = case.find("failure") is not None or case.find("error") is not None
            if show_all:
                if case.find("skipped") is not None:
                    continue
                seen.add(key)
                print(("fail" if failed else "pass") + "\t" + key)
            elif failed:
                seen.add(key)
                print(key)
```

### Unattended runs: baseline, retry, give up

Decided 2026-09-29 for hands-off overnight runs ([[Overnight Autonomous Run Playbook]]):

| Situation | What the gate does |
|---|---|
| Suite green | Passes, and journals "green after N attempts" if it had been blocking. |
| Red, but every failing test case was in this run's baseline | Passes, and journals a note ("only pre-existing test failures remain"). |
| Red with **new** failing test cases, and Claude changed something since the last attempt | Blocks with the new test names, the output tail, and how to record a `needs-you` item if it can't be fixed. |
| Red with **no test results at all**, or a module that **doesn't compile** (even if other modules' tests ran) | Always counts as new: a broken build is never "pre-existing" unless the baseline itself was broken. |
| Suite doesn't finish within `TEST_GATE_BUDGET` (default 540s) | Stops the run, journals `gave-up` ("couldn't be checked"), shows a one-line `systemMessage`, and lets Claude stop. |
| Gate libraries (`lib/stop-gate.sh`, `run-journal.sh`, …) or `python3` missing | Exits 1 with "the test gate is NOT running" — a visible hook error rather than a silent pass. |
| Still red after `GATE_MAX_BLOCKS` attempts, or an attempt that changed nothing | **Gives up**: lets Claude stop, and journals `gave-up` for the top of the morning report. |

The baseline is per **test case** (`Class#method`), not per module, so one flaky test in a module doesn't hide a new failure in the same module. It's only trusted when it was recorded for the current `CLAUDE_OVERNIGHT_RUN_ID` and the build wasn't already broken at the time.

### Alternative: an `agent`-type hook

The script above always runs the same fixed command. An `agent`-type hook (see [[Hook]]) trades that for judgment: instead of a script, give it a prompt like *"run only the tests relevant to what changed this turn, report pass/fail"* and let Claude itself pick between the full suite, a scoped class, or a module run — no per-project scripting or build-tool detection needed, and it scales better across a mix of Maven/Gradle/Cucumber client repos than hand-maintaining the command table above.

## Usage

`.claude/settings.json` — command-based version (no matcher needed; `Stop` isn't tool-scoped):

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/test-gate.sh",
            "timeout": 600
          }
        ]
      }
    ]
  }
}
```

`agent`-type alternative:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "agent",
            "prompt": "Run only the tests relevant to what changed this turn (use git diff to see what changed, then pick the narrowest Maven or Gradle test command that covers it — falling back to the full suite if unsure). Report pass/fail. If anything fails, block with the failure details.",
            "timeout": 300
          }
        ]
      }
    ]
  }
}
```

## Notes

- **No `stop_hook_active` shortcut anymore.** The original version let Claude stop on its second attempt, so it only ever blocked once. The retry/give-up policy in [[Overnight Mode Hook]]'s `stop-gate.sh` replaces it. It gives up after `GATE_MAX_BLOCKS` (default 3) blocks or an attempt that changed nothing, which always lands below Claude Code's ~8-block cap, so the give-up is journaled instead of forced.
- **Full suite vs. scoped is a real tradeoff.** Running `./gradlew test` / `mvn test` on every routine `Stop` is correct but slow enough to feel sluggish turn over turn. The unchanged-since-green skip removes the worst of it (turns that didn't touch the tree); beyond that, scoping routine `Stop`s means giving up the complete per-test-case baseline.
- **Runtime bound.** Claude Code kills a hook at its `timeout`, and a killed `Stop` hook is a non-blocking error: Claude stops, nothing is journaled. So the script stops the suite itself at `TEST_GATE_BUDGET` (540s) — under the 600s timeout above, which leaves room for a cold Gradle daemon or Maven's startup plus the parse — and journals that the suite couldn't be checked. The earlier 300s timeout with no internal bound could be hit by a cold-start multi-module build and fail open silently. If the suite genuinely needs longer, raise both numbers together.
- **Compile failures next to red tests.** `--continue` / `-fae` keep going after a module fails to compile, so the reports can still contain other modules' failing tests. The gate checks the output for a compile failure (`COMPILATION ERROR` / `Compilation failure` from Maven, `Compilation failed` / `Execution failed for task '…:compileJava'` from Gradle) and treats that as a broken build either way. Before this, a module that didn't compile, next to a module whose only failure was baselined, was passed as "only pre-existing test failures remain" (reproduced on a real two-module Gradle build).
- **The baseline must be for this run exactly.** Its header is matched as `run=<id> ` with the trailing space, so a baseline for `run7` is no longer accepted by `run77`.
- **Pre-existing red tests are handled by the baseline, not by a human.** The overnight launcher runs `test-gate.sh --baseline` before the first requirement, and again after any requirement whose gate gave up. `SKIP_TEST_GATE=1` still turns the gate off for daytime use.
- **Whole suite, every module.** `mvn -fae test` (fail at end) and `./gradlew test --continue` keep going past the first red module, so the gate sees *every* failing test, and the baseline comparison is complete.
- **Tested 2026-09-29** with a stand-in `mvn` that writes Surefire XML: a baseline with one flaky test; that test alone (passes); a new failing test (blocks, then blocks again after a change); a compile failure with no reports (blocks); green (passes, with the recovery journaled); and a stale failing report older than the run (ignored). Not yet run against a real Maven or Gradle project.
- **Tested 2026-10-01 against a real two-module Gradle 8.14 build** (JUnit 4; Maven still via a stub, since Maven Central wasn't reachable from the sandbox): baseline with a pre-existing failure in `services:api`; `core` no longer compiling → blocks, then gives up on an unchanged tree; compile fixed, only the baselined failure left → passes with a note; baseline from a different run id (`run7` vs `run77`) → ignored, blocks; green → passes and records the fingerprint; the next `Stop` on the same tree → passes in under a second without running Gradle; a suite slower than the budget → stopped, `gave-up` journaled; `stop-gate.sh` removed → exit 1 with a visible error (the previous version exited 0 there, because the missing `gate_should_block` returned 127, which reads as "give up").
