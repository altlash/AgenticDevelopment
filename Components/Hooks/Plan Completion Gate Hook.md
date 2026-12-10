---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: plan-completion-gate
category: hook
status: built
related:
  - "[[Hook]]"
  - "[[Planning with Files Skill]]"
  - "[[Inline Plan Execution Skill]]"
  - "[[Subagent-Driven Execution Skill]]"
  - "[[Plan Re-injection Hook]]"
  - "[[Overnight Mode Hook]]"
  - "[[Overnight Autonomous Run Playbook]]"
  - "[[Test Gate Hook - Java]]"
  - "[[Test Gate Hook - TypeScript]]"
  - "[[Project Setup Skill]]"
summary: "A Stop hook that blocks Claude from finishing while the active run record has a pending or in-progress row, using the shared retry policy: keep blocking while each attempt changes something (code, status table, Next step or ledger), give up and journal after PLAN_GATE_MAX_BLOCKS (default 6) or an attempt with no change. Active only when CLAUDE_OVERNIGHT=1 or PLAN_GATE=1; otherwise it never blocks and reminds once. Blocked, deferred and skipped rows close the gate. Bash and jq; 19 cases tested in throwaway repos."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> The run record says what is left; this hook stops the session from ending while something is. When Claude tries to finish and a row in the active `docs/plans/<name>.run/task_plan.md` is `pending` or `in progress`, it blocks with the open rows listed. It keeps blocking while each attempt changes something, and gives up (journaled, so it shows in the morning report) after six blocks or an attempt that changed nothing. It blocks only unattended (`CLAUDE_OVERNIGHT=1`) or when you set `PLAN_GATE=1`; in a normal session it never blocks and only reminds you once. A row set to `blocked`, `deferred` or `skipped` counts as closed. Companion to [[Plan Re-injection Hook]].

> [!info] Status
> Built 2026-10-01. Bash and `jq`, using `lib/run-record.sh` (from [[Plan Re-injection Hook]]) and `lib/run-journal.sh` and `lib/stop-gate.sh` (from [[Overnight Mode Hook]]). **19 cases pass** in throwaway repos (interactive reminder once, no run folder, block with the open rows listed, journaling, a ledger-only change counting as progress, giving up on no change and staying out of the way, six blocks then give up, the configurable limit, recovery noted when rows close, blocked and deferred rows closing the gate with one journal note, the overnight switch, the disable switch, missing libraries, the executors' table format, `stop_hook_active` ignored), and it was run against a real run record from the plan-execution skill's test runs. Not run inside a live Claude Code session or on macOS.

> [!question] Decisions
> **Decided:** **bash and `jq`** with the shared libraries; the gate **blocks only unattended or when `PLAN_GATE=1`**, and otherwise never blocks and only reminds once.
>
> **Open interpretation:**
> - **The block limit is 6 by default, not the stub's idea of 20 and not the test gates' 3.** A plan gate is asked to stop early more often than a test gate, so it gets a few more blocks, but it stays under Claude Code's own cap of about 8 so the give-up is journaled first. `PLAN_GATE_MAX_BLOCKS` changes it; the no-progress limit is the shared `GATE_MAX_NO_PROGRESS` (1).
> - **Progress includes the run record.** The tree fingerprint is extended with the status table, `Next step` and the ledger length, because run folders are usually untracked or ignored and a turn that only closes a row would otherwise look like "no change" and trigger a give-up.
> - **`blocked`, `deferred` and `skipped` rows close the gate,** as the skill says; a closed record that ended with any of them is journaled once per session, so the morning report lists them.
> - **Interactive reminder:** a one-line message to you (not to Claude), once per session for each distinct set of open rows.
> - **It does not use `stop_hook_active`,** the same as the other gates.
> - **If the shared journal or retry libraries are missing it does not block** and says why on stderr, because a gate with no give-up rule can trap a session.
> - **It registers for `Stop` only,** not `SubagentStop`: subagents finishing are not the session finishing.
> - **Not chosen:** blocking in every session, a reminder-only mode as the only mode, verifying that "complete" rows are really complete, and gating on `findings.md` content.

## What it's for

The failure this prevents is the cheerful early finish: a long task, a compaction, and a final message that says "done" with phases three and four still pending. The skills say not to stop with open phases; this makes that mechanical. In an unattended run it matters most, because nobody is there to ask "what about phase three?".

How it behaves:

| Situation | What happens |
|---|---|
| No run record, or none with an open row | Nothing. If it was blocking earlier and every row is now closed, it clears its state and journals the recovery. |
| Open rows, not unattended and `PLAN_GATE` not set | Never blocks. One reminder line to you, once per session per open set. |
| Open rows, unattended or `PLAN_GATE=1` | Blocks (exit 2) with the open rows and what to do; journals `gate-blocked`. |
| Claude changed something since the last block (code, table, `Next step`, ledger) | Blocks again, up to `PLAN_GATE_MAX_BLOCKS`. |
| Nothing changed since the last block, or the limit is reached | Gives up: lets Claude stop, journals `gave-up`, and stays out of the way while the open set is the same. If a later attempt changes the tree *and* the open set (a row closed), that's a new situation and the gate starts a fresh budget (shared `lib/stop-gate.sh` rule). |
| All rows closed, some `blocked`, `deferred` or `skipped` | Passes; journals one note listing the counts. |

## Setup

Files, in a repo with the libraries from [[Overnight Mode Hook]] and [[Plan Re-injection Hook]]:

```text
.claude/hooks/lib/run-journal.sh      (from Overnight Mode Hook)
.claude/hooks/lib/stop-gate.sh        (from Overnight Mode Hook)
.claude/hooks/lib/run-record.sh       (from Plan Re-injection Hook)
.claude/hooks/plan-completion-gate.sh
```

Make the script executable. Add `.claude/hooks/state/` to `.gitignore` if it is not there.

### `plan-completion-gate.sh`

```bash
#!/usr/bin/env bash
# .claude/hooks/plan-completion-gate.sh
# Stop. While the active run record (docs/plans/<name>.run/) has a pending or in-progress
# row, block stopping, with the shared retry policy (lib/stop-gate.sh): keep blocking while
# each attempt changes something (code, status table, Next step or ledger), give up after
# PLAN_GATE_MAX_BLOCKS blocks (default 6, below Claude Code's own cap of about 8) or an attempt
# that changed nothing, and journal both.
# Active only when CLAUDE_OVERNIGHT=1 or PLAN_GATE=1. Otherwise it never blocks: it shows the
# person a one-line reminder, once per session for each distinct set of open rows.
# Rows that are complete, blocked, skipped or deferred do not block. Never asks.
set -uo pipefail
hooks_dir="${CLAUDE_PROJECT_DIR:-.}/.claude/hooks"
# shellcheck disable=SC1091
source "$hooks_dir/lib/run-record.sh" 2>/dev/null || exit 0
rr_disabled && exit 0
input="$(cat)"

active=0; [[ "${CLAUDE_OVERNIGHT:-}" == "1" || "${PLAN_GATE:-}" == "1" ]] && active=1

have_libs=0
if [[ -f "$hooks_dir/lib/run-journal.sh" && -f "$hooks_dir/lib/stop-gate.sh" ]]; then
  # shellcheck disable=SC1091
  source "$hooks_dir/lib/run-journal.sh"; source "$hooks_dir/lib/stop-gate.sh"; have_libs=1
  journal_init "$input"
else
  journal() { :; }
fi

# A run record that has no open row (any more): clear the gate's state, note how it ended.
if ! rr_find; then
  (( active && have_libs )) || exit 0
  gate_passed plan-gate
  if rr_latest_closed; then
    plan="$RR_RUN/task_plan.md"; rel="${RR_RUN#"$(rr_root)"/}"
    b=$(rr_count "$plan" blocked); d=$(rr_count "$plan" deferred); s=$(rr_count "$plan" skipped)
    if (( b + d + s > 0 )); then
      marker="$(rr_root)/.claude/hooks/state/gates/plan-closed-${JOURNAL_SESSION:-nosession}"
      if [[ ! -e "$marker" ]]; then
        mkdir -p "$(dirname "$marker")" 2>/dev/null; : > "$marker" 2>/dev/null
        journal plan-completion-gate note "Run record $rel closed with $b blocked, $d deferred, $s skipped row(s): see findings.md."
      fi
    fi
  fi
  exit 0
fi
run="$RR_RUN"
plan="$run/task_plan.md"
rel="${run#"$(rr_root)"/}"
open_rows=$(rr_open_rows "$plan")
open_n=$(printf '%s\n' "$open_rows" | grep -c . || true)

# Not an unattended or opted-in session: never block; remind once per distinct open set.
if (( ! active )); then
  sess=$(jq -r '.session_id // "nosession"' <<< "$input" 2>/dev/null)
  key=$(printf '%s' "$rel$open_rows" | shasum | cut -c1-12)
  dir="$(rr_root)/.claude/hooks/state/gates"; mkdir -p "$dir" 2>/dev/null
  marker="$dir/plan-reminded-$sess-$key"
  if [[ ! -e "$marker" ]]; then
    : > "$marker" 2>/dev/null
    jq -nc --arg m "Run record $rel has $open_n open row(s). Say \"continue\" to resume; set PLAN_GATE=1 to make stopping wait for them." '{systemMessage:$m}'
  fi
  exit 0
fi

# From here on the gate is active.
(( have_libs )) || { echo "plan-completion-gate: lib/run-journal.sh or lib/stop-gate.sh missing; not blocking." >&2; exit 0; }

# Count changes to the run record as progress, as well as changes to the code. A run record
# under .worktrees/<name>/ is worked on in that worktree, so fingerprint its tree too.
eval "$(declare -f tree_fingerprint | sed '1s/tree_fingerprint/_git_fingerprint/')"
wt=""; case "$run" in "$(rr_root)"/.worktrees/*/docs/plans/*) wt="${run%/docs/plans/*}" ;; esac
tree_fingerprint() {
  { _git_fingerprint
    [[ -n "$wt" ]] && (cd "$wt" 2>/dev/null && CLAUDE_PROJECT_DIR="$wt" _git_fingerprint)
    rr_signature "$run"; } | shasum | cut -d' ' -f1
}

# A plan gate is asked to stop early more often than a test gate is, so it allows a few more blocks.
GATE_MAX_BLOCKS="${PLAN_GATE_MAX_BLOCKS:-${GATE_MAX_BLOCKS:-6}}"
summary="$open_n open in $rel: $(printf '%s' "$open_rows" | head -n 6 | tr '\n' ';' | cut -c1-300)"
if gate_should_block plan-gate "$summary"; then
  {
    echo "The run record $rel still has $open_n open row(s):"
    printf '%s\n' "$open_rows" | head -n 8 | sed 's/^/  - /'
    echo "Finish them, or set each to complete (with a ledger line in progress.md), or to blocked or deferred with the reason in findings.md. Say so in your final message."
    gate_block_hint
  } >&2
  exit 2
fi
exit 0
```

### Register it: `.claude/settings.json`

```json
{
  "hooks": {
    "Stop": [
      { "hooks": [ { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/plan-completion-gate.sh", "timeout": 10 } ] }
    ]
  }
}
```

Switches: `CLAUDE_OVERNIGHT=1` (set by the overnight launcher) or `PLAN_GATE=1` turn blocking on; `PLAN_GATE_MAX_BLOCKS` (default 6) and `GATE_MAX_NO_PROGRESS` (default 1) tune the give-up; `PLANNING_DISABLED=1` turns it off; `PLANNING_RUN` picks a run folder.

## Usage

With `PLAN_GATE=1` (or overnight), when Claude tries to finish with a row open it is told:

```text
The run record docs/plans/2026-10-01-slugify.run still has 1 open row(s):
  - 2 max length
Finish them, or set each to complete (with a ledger line in progress.md), or to blocked or deferred with the reason in findings.md. Say so in your final message.
Fix it and try to finish again. If it can't be fixed in this session, record why with: bash .claude/hooks/journal-cli.sh needs-you "<what's wrong and what you tried>" — the gate gives up on its own after 6 attempts or an attempt with no changes, and the failure goes to the morning report.
```

(The last sentence is the shared hint from `lib/stop-gate.sh`; it quotes this gate's limit, `PLAN_GATE_MAX_BLOCKS`, 6 by default, because the gate sets `GATE_MAX_BLOCKS` before calling it.) In a normal session you only see, once: `Run record docs/plans/... has 1 open row(s). Say "continue" to resume; set PLAN_GATE=1 to make stopping wait for them.`

The give-up and every block go to the run journal, so the morning report lists them without Claude having to mention it.

## Notes

- **Tested 2026-10-01, 19 cases, all passing:** interactive reminder once and then silent; no run folder silent; active gate exits 2 with the open rows and journals `gate-blocked`; a ledger-only change keeps blocking; an unchanged attempt gives up and later stops stay out of the way; seven changing attempts give six blocks and then `gave-up`; `PLAN_GATE_MAX_BLOCKS=2` honored; all rows closed gives exit 0 and "Green after 1 blocked attempt(s)"; blocked and deferred rows close the gate with one journal note, not two; `CLAUDE_OVERNIGHT=1` activates it; `PLANNING_DISABLED=1` silent; missing libraries do not block; the executors' table format blocks and `stop_hook_active` is ignored. It was also run on a real run record from the plan-execution skill. Re-tested 2026-10-01 against the updated `lib/stop-gate.sh` (give-up resets when both the tree and the summary change): 23 cases pass, including closing a row after a give-up (fresh budget, blocks again) and a `pending` to `in progress` change after a give-up (summary unchanged, stays out). The summary is the open count plus each open row's id and title, with no timestamps or statuses, so only closing or adding a row resets the budget. Each closed row can therefore buy up to `PLAN_GATE_MAX_BLOCKS` more blocks.
- **It cannot tell whether a "complete" row is true.** Claude could mark a row complete to get out. The ledger line, the skills' checks and the test gates ([[Test Gate Hook - Java]], [[Test Gate Hook - TypeScript]]) are the defense; this gate only enforces that every row has been dealt with.
- **Several `Stop` hooks run in parallel,** so this gate and a test gate can both block on the same stop. Each keeps its own state and its own give-up, and Claude Code's own cap of about 8 blocks sits above them.
- **The hint text quotes this gate's limit** (6, or `PLAN_GATE_MAX_BLOCKS`), since `GATE_MAX_BLOCKS` is set before `gate_block_hint` runs. (Corrected 2026-10-01; an earlier version of this note said it showed 3.)
- **Worktree runs count worktree changes as progress.** For a run record under `.worktrees/<name>/`, the fingerprint also covers that worktree's HEAD, diff and untracked files (added 2026-10-01; before, code-only progress in the worktree looked like "no change" and the gate gave up after one block).
- **Giving up is a feature.** A plan that cannot be finished tonight (a blocked step nobody recorded) should end the session with a `gave-up` line at the top of the report, not spin.
- **Unattended is chosen by an environment variable.** A normal session never blocks, so daytime conversation in a repo with an old open run record is not interrupted; set `PLAN_GATE=1` when you want it in a daytime session.
- **Same table limits as the re-injection hook:** status must be the last cell of a row; worktree run folders are found only under `.worktrees/*/`.
- **Not tested:** a live Claude Code session, macOS bash 3.2 and BSD tools, and the full overnight launcher.
