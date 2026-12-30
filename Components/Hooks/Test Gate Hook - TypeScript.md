---
maturity: incubating
maturitySince: 2026-12-14
version: "0.1"
componentId: test-gate-typescript
category: hook
language: TypeScript
related:
  - "[[Hook]]"
  - "[[Test Gate Hook - Java]]"
  - "[[Test on Edit Hook - TypeScript]]"
  - "[[Type Check Hook - TypeScript]]"
  - "[[Session Start Context Hook - TypeScript]]"
  - "[[Auto-Commit Checkpoint Hook]]"
  - "[[Overnight Mode Hook]]"
  - "[[Overnight Autonomous Run Playbook]]"
summary: "A Stop/SubagentStop hook that runs the typecheck and test scripts for each changed workspace and its dependents, using whatever the repo has (Turborepo, Nx, pnpm, Yarn Berry, or a git-diff fallback for npm, Yarn classic, and Bun), and blocks with exit 2 if either is red. Built to run unattended: failures recorded by a --baseline run before an overnight session never block, and new failures block while Claude is making progress, then give up into the morning report. --full adds every workspace and the test:int suites."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **`Stop`** (or **`SubagentStop`**) hook that **blocks Claude from finishing while types or tests are red**. By default it only covers the workspaces this branch changed, plus everything that depends on them. It's the TypeScript counterpart of [[Test Gate Hook - Java]], with a type-check step the Java version never needed.

## What it's for

It's the same backstop as the Java gate. Claude saying "done" isn't the same as the build being green. Two things change in this stack:

- **The gate has to type-check.** Neither Jest (Babel) nor Vitest checks types (see [[Type Check Hook - TypeScript]]), so "tests green" can still mean "doesn't compile." Every gate run does `typecheck` first, then `test`.
- **Scoping follows workspaces, not modules.** The equivalent of Maven's `-pl <module> -am` is "workspaces changed since `origin/main`, plus their dependents." A change to `packages/shared` has to re-gate both `apps/mobile` and `apps/api`, because either one can break from it.

## Setup

### Script convention (one-time, per workspace)

The gate doesn't hardcode `tsc`/`jest`/`vitest` commands. It runs **package scripts**, so each workspace decides its own tools:

```json
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "test": "jest",
    "test:int": "jest -c jest.int.config.js"
  }
}
```

- `typecheck` and `test` in every workspace that has TypeScript or tests. A workspace without a given script is skipped, not treated as a failure.
- `test:int` only where integration tests exist (the `*.int.test.ts` convention from [[Test on Edit Hook - TypeScript]]). Only `--full` mode runs it.
- With **Turborepo**, the three tasks must also appear under `tasks` in `turbo.json`. Turbo refuses to run a task it doesn't know about.

### Monorepo tooling, detected rather than decided

The stub was blocked on "which monorepo tool?". Following the Maven-and-Gradle rule, the script instead **detects what the repo uses** (`detect_task_runner` in [[Session Start Context Hook - TypeScript]]) and scopes with that tool's own filter. Every command below was run against a test monorepo on 2026-09-28, where an uncommitted change in the shared package correctly selected the shared package plus both apps, and a change in the API selected only the API.

| Repo has | Scoped (default) | `--full` |
|---|---|---|
| `turbo.json` | `turbo run typecheck test --filter=...[origin/main]` | `turbo run typecheck test test:int` |
| `nx.json` | `nx affected -t typecheck test --base=origin/main` | `nx run-many -t typecheck test test:int` |
| pnpm + `pnpm-workspace.yaml` | `pnpm --filter "...[origin/main]" --if-present run <script>` | `pnpm -r --if-present run <script>` |
| Yarn Berry workspaces | `yarn workspaces foreach --since=origin/main -R run <script>` | `yarn workspaces foreach --all run <script>` |
| npm / Yarn classic / Bun workspaces | fallback: `git diff` → changed workspaces → add dependents until nothing new is added → `<pm> run <script>` in each | same, all workspaces |
| single package | `<pm> run typecheck`, `<pm> run test` (whole suite) | adds `test:int` |

Tool-specific details worth knowing:

- In pnpm and Turbo filters, the leading `...` is what pulls in **dependents**.
- In Yarn Berry, `--since` can't be combined with `--all`. `-R` together with `--since` is what adds dependents.
- All of these include **uncommitted** changes. Claude's work is usually uncommitted when `Stop` fires, so that matters.
- The npm/Yarn classic/Bun fallback only follows dependencies declared in `package.json`, not TypeScript `paths` aliases.

### Unattended runs: baseline, retry, give up

Decided 2026-09-29 for hands-off overnight runs ([[Overnight Autonomous Run Playbook]]):

| Situation | What the gate does |
|---|---|
| Everything green | Passes. Clears any retry state, and journals "green after N attempts" if it had been blocking. |
| Red, but only on `workspace:script` pairs the run's baseline already recorded | Passes, and journals a note ("only pre-existing failures remain"). |
| Red with **new** failures, and Claude changed something since the last attempt | Blocks (exit 2) with the failing pairs, the output tail, and how to record a `needs-you` item if it can't be fixed. |
| Still red after `GATE_MAX_BLOCKS` attempts, or an attempt that changed nothing | **Gives up**: lets Claude stop, and journals `gave-up` for the top of the morning report. |

The per-pair re-check runs only *after* a failure (so the green path costs no more than before), and bypasses the task runner's cache on purpose, so each pair's own result is known.

### Skip turns where nothing changed

`Stop` fires on *every* turn, including ones where Claude only answered a question. The script fingerprints the tree (HEAD + uncommitted diff + untracked file contents + mode). If that fingerprint matches the last **green** run, it exits immediately; measured at about 0.04s. `.claude/hooks/state/` is excluded from the fingerprint explicitly, so the skip works even if that folder was never gitignored. If nothing differs from `origin/main` at all, there's nothing to gate either.

### The hook script

`.claude/hooks/test-gate.sh` (sources the shared helper from [[Session Start Context Hook - TypeScript]]):

```bash
#!/usr/bin/env bash
# .claude/hooks/test-gate.sh [--full | --baseline]
# Stop / SubagentStop: block finishing while typecheck or tests are red.
# Default    = only workspaces changed vs origin/main plus their dependents.
# --full     = every workspace, plus the test:int integration suites.
# --baseline = (run by the overnight launcher, not as a hook) record which
#              workspace:script pairs are ALREADY red, so the gate only blocks on new ones.
set -uo pipefail

# ${CLAUDE_PROJECT_DIR:-.}: a bare $CLAUDE_PROJECT_DIR under set -u would crash, and a crashed
# Stop hook is a non-blocking error, i.e. the gate silently passes.
source "${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/lib/detect-package-manager.sh"
# The journal and the retry policy come from Overnight Mode Hook. If they're missing, the
# gate must not silently pass red (a "command not found" from gate_should_block reads as
# "give up"): fall back to a no-op journal and a block-once policy, and say so.
lib="${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/lib"
# shellcheck disable=SC1091
source "$lib/run-journal.sh" 2>/dev/null \
  || { journal_init() { :; }; journal() { :; }; is_overnight() { false; }; }
# shellcheck disable=SC1091
if ! source "$lib/stop-gate.sh" 2>/dev/null; then
  gate_should_block() { [[ "$(jq -r '.stop_hook_active // false' <<< "$input" 2>/dev/null)" != true ]]; }
  gate_passed() { :; }
  gate_block_hint() { echo "Fix it and try to finish again. (lib/stop-gate.sh from Overnight Mode Hook isn't installed, so this gate blocks only once per stop: install it for the retry/give-up policy.)"; }
fi

mode="scoped"
case "${1:-}" in --full) mode="full" ;; --baseline) mode="baseline" ;; esac
requested="$mode"   # mode can widen to "full" below; test:int only runs when asked for
input=""; [[ "$mode" != "baseline" ]] && input=$(cat)
journal_init "$input"
# Retry/give-up state is per gate name: keep the SubagentStop --full gate separate, so a
# --full give-up (e.g. test:int with Postgres down) can't switch off the scoped Stop gate.
gate_name="test-gate"; [[ "$mode" == "full" ]] && gate_name="test-gate-full"

# --- Time budget ---
# Claude Code kills a hook at its timeout, and a killed Stop hook is a non-blocking error:
# Claude stops and nothing is journaled. So the real work runs in a child with its own
# process group, and this parent stops it (npm/jest/tsc grandchildren included) before the
# hook timeout and journals that the tree couldn't be checked. Portable: macOS has no
# coreutils `timeout`. Keep TEST_GATE_BUDGET ~30s under the registered timeout.
if [[ -z "${TEST_GATE_CHILD:-}" && "$mode" != "baseline" ]]; then
  if [[ "$mode" == "full" ]]; then budget="${TEST_GATE_BUDGET:-570}"; else budget="${TEST_GATE_BUDGET:-270}"; fi
  set -m   # background job gets its own process group
  TEST_GATE_CHILD=1 bash "${BASH_SOURCE[0]}" "$@" <<< "$input" &
  pid=$!; set +m; waited=0
  while kill -0 "$pid" 2>/dev/null; do
    if (( waited >= budget )); then
      kill -TERM -- -"$pid" 2>/dev/null; sleep 2; kill -KILL -- -"$pid" 2>/dev/null
      journal "$gate_name" gave-up "Typecheck/tests didn't finish within ${budget}s, so the tree couldn't be checked; not blocking."
      jq -n --arg m "Test gate: typecheck/tests didn't finish within ${budget}s, so they weren't checked (raise TEST_GATE_BUDGET and the hook timeout together)." '{systemMessage: $m}'
      exit 0
    fi
    sleep 1; waited=$((waited + 1))
  done
  wait "$pid"; exit $?
fi
esc=$'\033'   # literal ESC for stripping colour codes (BSD sed has no \x1b)

# No stop_hook_active shortcut: the retry/give-up policy in lib/stop-gate.sh
# decides when to let Claude stop, so an unattended run doesn't quit on the 2nd try.
[[ "${SKIP_TEST_GATE:-}" == "1" ]] && exit 0

proj_dir="${CLAUDE_PROJECT_DIR:-.}"
cd "$proj_dir" 2>/dev/null || exit 0
[[ -f package.json ]] || exit 0
export FORCE_COLOR=0 NO_COLOR=1 CI=true   # non-interactive: no watch mode, no color codes


base=""
for ref in origin/main origin/master; do
  git rev-parse --verify -q "$ref" >/dev/null 2>&1 && { base="$ref"; break; }
done
[[ -z "$base" && "$mode" == "scoped" ]] && mode="full"   # nothing to scope against

# --- Skip if the tree hasn't changed since the last green gate ---
# Stop fires on every turn, including turns that only talked. Fingerprint = HEAD +
# uncommitted diff + untracked file contents.
state_dir="$proj_dir/.claude/hooks/state"; mkdir -p "$state_dir"
baseline_file="$state_dir/test-gate-baseline.txt"
# The hooks' own state dir is excluded explicitly, so the skip still works if it was
# never gitignored (otherwise writing test-gate-last-green would change the fingerprint).
# Logs that change on every tool call (.claude/audit.log, checkpoints.log) are excluded too,
# or the skip would never hit.
fp_skip=(':(exclude).claude/hooks/state' ':(exclude,glob).claude/*.log')
fingerprint=$( { git rev-parse HEAD; git diff HEAD -- . "${fp_skip[@]}"; \
  git ls-files -z -o --exclude-standard -- . "${fp_skip[@]}" \
    | while IFS= read -r -d '' f; do git hash-object -- "$f"; done; \
  echo "$mode"; } 2>/dev/null | shasum | cut -d' ' -f1 )
green_file="$state_dir/test-gate-last-green"
if [[ "$mode" != "baseline" ]]; then
  [[ -n "$fingerprint" && -f "$green_file" && "$(cat "$green_file")" == "$fingerprint" ]] && exit 0
fi

if [[ "$mode" == "scoped" ]] && git diff --quiet "$base" -- . ':(exclude).claude/hooks/state' 2>/dev/null \
   && [[ -z "$(git ls-files -o --exclude-standard -- . "${fp_skip[@]}")" ]]; then
  gate_passed "$gate_name"   # clear any stale block count (e.g. the change was reverted)
  exit 0   # Nothing differs from the shared branch — nothing to gate.
fi

pm=$(detect_package_manager "$proj_dir"); [[ "$pm" == "unknown" ]] && pm="npm"
runner=$(detect_task_runner "$proj_dir")

has_script() { jq -e --arg s "$2" '.scripts[$s]' "$1/package.json" >/dev/null 2>&1; }

# Generic fallback for npm / yarn classic / bun workspaces, which have no built-in
# "changed since" filter: changed workspaces, then (repeatedly) anything depending on them.
changed_workspaces_with_dependents() {
  # Plain strings instead of associative arrays: macOS still ships bash 3.2.
  local all files picked="" ws n names added
  all=$(list_workspaces "$proj_dir")
  files=$( { git diff --name-only "$base"; git ls-files -o --exclude-standard; } 2>/dev/null )
  while IFS= read -r ws; do
    [[ -n "$ws" ]] && grep -q "^$ws/" <<< "$files" && picked+="$ws"$'\n'
  done <<< "$all"
  added=1
  while (( added )); do
    added=0
    names=$(while IFS= read -r ws; do [[ -n "$ws" ]] && jq -r .name "$ws/package.json"; done <<< "$picked")
    while IFS= read -r ws; do
      [[ -z "$ws" ]] && continue
      grep -qxF "$ws" <<< "$picked" && continue
      while IFS= read -r n; do
        [[ -z "$n" ]] && continue
        if jq -e --arg n "$n" '[(.dependencies // {}), (.devDependencies // {})] | add | has($n)' \
             "$ws/package.json" >/dev/null 2>&1; then
          picked+="$ws"$'\n'; added=1; break
        fi
      done <<< "$names"
    done <<< "$all"
  done
  echo -n "$picked" | sort -u
}

fail_label=""; fail_out=""
run_step() {  # $1 = label, rest = command. Records the FIRST failure; later steps are skipped.
  local label="$1"; shift
  local out
  [[ -n "$fail_label" ]] && return 0
  if ! out=$("$@" 2>&1); then
    fail_label="$label"
    fail_out=$(echo "$out" | sed -E "s/${esc}\[[0-9;]*m//g" | tail -n 60)
  fi
}
in_dir() { local d="$1"; shift; (cd "$d" && "$@"); }   # no bash -c, so no quoting games

# Per-workspace attribution: which workspace:script pairs are red right now?
# Runs each script directly (no task runner, no cache) — only used by --baseline and
# after a failure, to separate new failures from ones that were already there.
red_pairs() {  # $1 = newline-separated workspaces
  local ws s out
  while IFS= read -r ws; do
    [[ -z "$ws" ]] && continue
    for s in "${scripts[@]}"; do
      has_script "$ws" "$s" || continue
      if ! out=$(cd "$ws" && "$pm" run "$s" 2>&1); then
        echo "$ws:$s"
        echo "$out" | sed -E "s/${esc}\[[0-9;]*m//g" | tail -n 40 > "$state_dir/test-gate-red-$(echo "$ws:$s" | tr -c 'A-Za-z0-9\n' '_').log"
      fi
    done
  done <<< "$1"
}
all_targets() { local w; w=$(list_workspaces "$proj_dir"); [[ -n "$w" ]] && echo "$w" || echo "."; }

scripts=(typecheck test); [[ "$requested" == "full" || "$requested" == "baseline" ]] && scripts+=("test:int")

# ---------- --baseline: record what's already red, then stop ----------
if [[ "$mode" == "baseline" ]]; then
  reds=$(red_pairs "$(all_targets)")
  { echo "# run=${CLAUDE_OVERNIGHT_RUN_ID:-none} head=$(git rev-parse --short HEAD 2>/dev/null) at=$(date -u +%FT%TZ)"
    echo -n "$reds"; [[ -n "$reds" ]] && echo; } > "$baseline_file"
  if [[ -n "$reds" ]]; then
    label="Baseline"; [[ -n "${CLAUDE_OVERNIGHT_REQ:-}" ]] && label="Re-baseline after ${CLAUDE_OVERNIGHT_REQ}"
    journal test-gate note "$label: already red — $(echo "$reds" | paste -sd, -). The gate won't block on these."
    echo "Baseline: pre-existing red: $(echo "$reds" | paste -sd' ' -)"
  else
    echo "Baseline: everything green."
  fi
  exit 0
fi

case "$runner" in
  turbo)
    if [[ "$mode" == "scoped" ]]; then
      run_step "turbo typecheck+test (changed since $base)" pm_exec "$proj_dir" turbo run typecheck test --filter="...[$base]"
    else
      run_step "turbo ${scripts[*]}" pm_exec "$proj_dir" turbo run "${scripts[@]}"
    fi ;;
  nx)
    if [[ "$mode" == "scoped" ]]; then
      run_step "nx affected typecheck+test (base $base)" pm_exec "$proj_dir" nx affected -t typecheck test --base="$base"
    else
      run_step "nx ${scripts[*]}" pm_exec "$proj_dir" nx run-many -t "${scripts[@]}"
    fi ;;
  pnpm)
    for s in "${scripts[@]}"; do
      if [[ "$mode" == "scoped" ]]; then
        run_step "pnpm $s (changed since $base + dependents)" pnpm --filter "...[$base]" --if-present run "$s"
      else
        run_step "pnpm $s (all workspaces)" pnpm -r --if-present run "$s"
      fi
    done ;;
  yarn-berry)
    for s in "${scripts[@]}"; do
      if [[ "$mode" == "scoped" ]]; then
        run_step "yarn $s (changed since $base + dependents)" yarn workspaces foreach --since="$base" -R run "$s"
      else
        run_step "yarn $s (all workspaces)" yarn workspaces foreach --all run "$s"
      fi
    done ;;
  yarn-classic|bun|npm)
    if [[ "$mode" == "scoped" ]]; then targets=$(changed_workspaces_with_dependents)
    else targets=$(list_workspaces "$proj_dir"); fi
    while IFS= read -r ws; do
      [[ -z "$ws" ]] && continue
      for s in "${scripts[@]}"; do
        has_script "$ws" "$s" && run_step "$ws: $s" in_dir "$ws" "$pm" run "$s"
      done
    done <<< "$targets" ;;
  single)
    for s in "${scripts[@]}"; do
      has_script . "$s" && run_step "$s" "$pm" run "$s"
    done ;;
esac

# ---------- decide ----------
if [[ -z "$fail_label" ]]; then
  gate_passed "$gate_name"
  echo "$fingerprint" > "$green_file"
  exit 0
fi

summary="$fail_label"; details="$fail_out"
# A baseline from THIS overnight run lets us ignore failures that were already there.
if [[ -f "$baseline_file" ]] && is_overnight \
   && head -n1 "$baseline_file" | grep -qF "run=${CLAUDE_OVERNIGHT_RUN_ID:-}"; then
  if [[ "$mode" == "scoped" && "$runner" != "single" ]]; then targets=$(changed_workspaces_with_dependents); else targets=$(all_targets); fi
  [[ -z "$targets" ]] && targets=$(all_targets)
  reds=$(red_pairs "$targets")
  new_reds=$(comm -13 <(tail -n +2 "$baseline_file" | sort -u) <(echo "$reds" | grep . | sort -u) | grep . || true)
  if [[ -z "$new_reds" ]]; then
    journal "$gate_name" note "Only pre-existing failures remain ($(echo "$reds" | paste -sd, -)); not blocking."
    gate_passed "$gate_name"
    echo "$fingerprint" > "$green_file"
    exit 0
  fi
  summary="new failures: $(echo "$new_reds" | paste -sd, -)"
  first=$(echo "$new_reds" | head -n1 | tr -c 'A-Za-z0-9\n' '_')
  details=$(cat "$state_dir/test-gate-red-$first.log" 2>/dev/null || echo "$fail_out")
fi

if gate_should_block "$gate_name" "$summary"; then
  {
    echo "Test gate failed — $summary"
    gate_block_hint
    echo "Tail of output:"
    echo "$details"
  } >&2
  exit 2
fi
exit 0   # gave up — journaled for the morning report
```

## Usage

`.claude/settings.json`: scoped on every `Stop`, full (including integration tests) when a subagent finishes:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/test-gate.sh",
            "timeout": 300
          }
        ]
      }
    ],
    "SubagentStop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/test-gate.sh --full",
            "timeout": 600
          }
        ]
      }
    ]
  }
}
```

The `agent`-type alternative from [[Test Gate Hook - Java]] works here unchanged: a prompt that picks the narrowest command covering what changed. It's worth considering while the repo layout is still settling, although the detection above already adapts as tools are added.

## Notes

- **No `stop_hook_active` shortcut.** The earlier version let Claude stop on its second attempt, so it only ever blocked once. The retry/give-up policy in [[Overnight Mode Hook]]'s `stop-gate.sh` replaces it: blocks continue while each attempt changes something, and the gate gives up after `GATE_MAX_BLOCKS` (default 3) or one attempt with no change. That always lands below Claude Code's ~8-block cap, so the give-up is journaled instead of forced.
- **The scoped `Stop` gate and the `--full` `SubagentStop` gate keep separate retry state** (`test-gate` and `test-gate-full`). They used to share one, so a `--full` give-up, typically a `test:int` suite with Postgres down, switched the scoped gate off for the rest of the session: checked 2026-10-01, a newly broken `apps/mobile` test then didn't block.
- **If [[Overnight Mode Hook]]'s `run-journal.sh` / `stop-gate.sh` aren't installed**, the gate falls back to a no-op journal and blocks once per stop (it lets Claude stop when `stop_hook_active` is set), with a hint to install them. Before 2026-10-01 the missing `gate_should_block` came back as "command not found", which the script read as "give up", so a red tree passed silently.
- **No `origin/main` means every workspace, not `test:int`.** Without a base ref the scoped gate widens to all workspaces, but integration suites still only run when `--full` (or `--baseline`) is asked for.
- **Runtime bound.** Claude Code kills a hook at its `timeout`, and a killed `Stop` hook is a non-blocking error: Claude stops, and nothing is journaled. So the script runs the work in a child process group and stops it itself at `TEST_GATE_BUDGET` (270s scoped / 570s `--full`, ~30s under the 300s/600s timeouts above), journals `gave-up` ("couldn't be checked"), and shows a one-line `systemMessage`. If the suite genuinely needs longer, raise both numbers together.
- **Giving up is reported, not silent.** A gave-up gate writes a `gave-up` journal entry naming the failing `workspace:script` pairs, and it goes to the top of the morning report ([[Overnight Autonomous Run Playbook]]). For the rest of that session the gate stays out of the way, so it can't trap the next turn.
- **Pre-existing red is handled by a baseline, not a human.** The overnight launcher runs `test-gate.sh --baseline` before the first requirement (and again after any requirement whose gate gave up). That runs every workspace's `typecheck`, `test`, and `test:int` directly and records the red `workspace:script` pairs. On a later failure, the gate re-runs the affected workspaces per script and blocks only on pairs that **weren't** in the baseline. The baseline is only trusted if it was recorded for the current `CLAUDE_OVERNIGHT_RUN_ID`, so a stale one from last week never hides a new failure. `SKIP_TEST_GATE=1` still exists for daytime use.
- **`test:int` needs its services running.** The Postgres and Redis integration suites expect a local database and Redis (e.g. `docker compose up -d`). `--full` fails loudly if they aren't up, and that's the correct result, since an integration suite that silently skips proves nothing.
- **`origin/main` is only as fresh as the last `git fetch`.** The hook never fetches, so it stays offline and fast. If `main` has moved on upstream, the scoped set can include workspaces that were changed by *other* merges. That errs toward testing more, not less.
- **`CI=true` is set** so runners never enter watch mode and print plain output. A tool that changes behavior under `CI` (some Expo and Turbo output settings, for example) behaves the same way it does in the real CI pipeline, which is arguably the right reference.
- **Turbo's cache can replay a green result** for a workspace whose inputs didn't change. That's correct, not a hole: the inputs are the same, so the result is the same.
- **Parallel with [[Auto-Commit Checkpoint Hook]] on `Stop`** is fine, for the reason that note gives: a checkpoint is wanted *especially* when the tree is red.
- **What the gate can't see:** device-only behavior (gestures, Apple Pencil pressure and tilt, Skia rendering on a real GPU) and IAP flows against the StoreKit or Play Billing sandbox. Those need a manual or device step in a project playbook.
- **Tested 2026-09-28** on bash 5 against pnpm 10.28, Turborepo 2.11, Nx 23.2, Yarn Berry 4.18, and npm 10.9 workspace repos, plus a single-package Jest repo: green, red, dependents pulled in by a shared change, `--full` with a failing `test:int`, `stop_hook_active`, and the fingerprint skip. The Yarn Berry and Nx paths were verified at the command level; their exact filter commands were run directly, not through the full hook.
- **Unattended behavior was tested 2026-09-29** on an npm-workspaces repo with a mobile workspace that was already failing:
  - the baseline recorded `apps/mobile:test`;
  - a change to the shared package, with only that failure still present, passed;
  - a newly broken `apps/api:test` blocked, then gave up on the next attempt with no change;
  - a fixed tree passed.
  - End-to-end, a gave-up requirement triggered a re-baseline, so the requirements after it weren't blocked by the same failure.

## Promotion log

- 2026-12-14: idea → incubating. Registered on a React Native app; its last-green marker from 2026-12-11 shows it ran. Incubating because it is installed. The idea-to-candidate checks have not been run, and no evaluation note exists yet.
