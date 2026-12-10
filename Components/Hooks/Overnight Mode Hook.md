---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: overnight-mode
category: hook
related:
  - "[[Hook]]"
  - "[[Overnight Autonomous Run Playbook]]"
  - "[[Destructive Command Guard Hook]]"
  - "[[Test Gate Hook - TypeScript]]"
  - "[[Test Gate Hook - Java]]"
  - "[[GraphQL Schema Check Hook - GraphQL]]"
  - "[[Notification Hook]]"
summary: "The shared machinery that makes every other hook safe to run unattended. It has a run journal that hooks write to whenever they block, give up, allow something risky, or need the maintainer; a journal CLI so Claude records assumptions and requests instead of asking; a retry/give-up policy for Stop gates; a SessionStart hook that states the overnight rules; and a PreToolUse guard that stops an unattended Claude from editing its own hooks, settings, journal, or queue, or leaving the night's branch."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> What turns a set of individually good hooks into a **hands-off overnight run**. Five small pieces:
> 1. a **run journal** every hook writes to;
> 2. a **journal CLI** Claude uses instead of asking;
> 3. a shared **Stop-gate retry policy**;
> 4. a **SessionStart** hook that tells Claude the unattended rules;
> 5. a **self-protection guard** so Claude can't loosen its own guardrails at 3 a.m.
>
> Everything is switched on by `CLAUDE_OVERNIGHT=1`, which only the launcher in [[Overnight Autonomous Run Playbook]] sets. In a normal daytime session the guard and rules hook do nothing, and the journal just keeps a daily log.

## TODO

Salesforce follow-ups added 2026-10-02, rolled up on the index note.

- [ ] Add journal entry types for the Salesforce hooks: org-guard denials, sandbox mutations, destructive metadata, [[Deploy Validate Gate Hook - Salesforce]] give-ups.
- [ ] Scratch orgs for unattended runs: one per run from a pool, daily and active scratch-org limits checked before the night starts, cleanup listed in the morning report.

## What it's for

The hooks in this set were written for a session where the maintainer is around. Four things break when nobody is:

- **Asking stalls the run.** The old "ask" tier in [[Destructive Command Guard Hook]] and every "tell the maintainer / ask the maintainer" message assumed someone would answer. Overnight, nobody does. So the rule is now **never ask: decide, record the decision, carry on.**
- **Stop gates give up too easily, or never.** The earlier gates checked `stop_hook_active` and let Claude stop on its *second* attempt, so each gate only blocked once. Remove that check and a gate on a test that can't be fixed spins until Claude Code's ~8-block cap and burns the night. The shared policy below keeps blocking while Claude is making progress, and gives up cleanly when it isn't.
- **What happened only lives in a transcript nobody reads.** A hook's block or warning goes into Claude's context, not into anything the maintainer will see. The **run journal** fixes that: hooks write to it *themselves*, so the morning report doesn't depend on Claude remembering to mention things.
- **A long unattended session can talk itself out of its guardrails.** For example, a gate keeps blocking, so the "fix" is editing `.claude/settings.json`. The **overnight guard** makes the hooks, settings, journal, and queue read-only during a run.

## Setup

### 1. The run journal: `lib/run-journal.sh`

One JSONL file per run (`.claude/hooks/state/journal/<run-id>.jsonl`), or per day in interactive sessions, which are kept for 30 days. Each line records the run, the Claude session, which queued requirement was being worked on, the hook, a **kind**, and a message.

| Kind | Written by | Shows up in the report under |
|---|---|---|
| `needs-you` | Claude (via the CLI), [[Native Rebuild Reminder Hook - React Native]] (on-device checks), the launcher | 🙋 Needs you, at the top of the report and in Slack |
| `gave-up` / `stuck` | Stop gates via `stop-gate.sh`; [[Notification Hook]] (a prompt nobody answered) | ⚠️ Needs attention |
| `blocked` | [[Destructive Command Guard Hook]], both Protected File Guards, [[Secret & PII Exposure Guard Hook]], the overnight guard | 🛑 Blocked by hooks |
| `allowed-risky` | [[Destructive Command Guard Hook]] (destructive, but not production) | ☢️ Risky commands allowed |
| `warning` | both dependency scans, [[GraphQL Schema Check Hook - GraphQL]] (breaking change introduced) | ⚡ Warnings |
| `skipped` / `note` / `done` | Claude (via the CLI), gates (baseline, recovery) | ⏭ Skipped / 📝 Notes |
| `gate-blocked` | Stop gates, one per blocked attempt | (counted, not listed) |

```bash
#!/usr/bin/env bash
# .claude/hooks/lib/run-journal.sh — source this; don't run it.
# One JSONL journal per overnight run (or per day when interactive). Every hook that
# blocks, gives up, allows something risky, or needs the maintainer writes one line here, so
# the morning report never depends on Claude remembering to mention it.
#
#   journal_init "$input"            # once per hook run: captures session_id
#   journal <hook> <kind> <message>  # kinds: blocked | allowed-risky | warning |
#                                    #   gate-blocked | gave-up | needs-you | stuck | note | done | skipped

JOURNAL_SESSION="${JOURNAL_SESSION:-}"

is_overnight() { [[ "${CLAUDE_OVERNIGHT:-}" == "1" ]]; }

journal_file() {
  local dir="${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/state/journal"
  mkdir -p "$dir" 2>/dev/null
  find "$dir" -name 'interactive-*.jsonl' -mtime +30 -delete 2>/dev/null   # keep daytime journals a month
  echo "$dir/${CLAUDE_OVERNIGHT_RUN_ID:-interactive-$(date +%Y-%m-%d)}.jsonl"
}

journal_init() {
  JOURNAL_SESSION=$(printf '%s' "${1:-}" | jq -r '.session_id // empty' 2>/dev/null)
}

journal() {
  local hook="$1" kind="$2" msg="$3"
  jq -nc --arg ts "$(date -u +%Y-%m-%dT%H:%M:%SZ)" --arg run "${CLAUDE_OVERNIGHT_RUN_ID:-}" \
         --arg session "$JOURNAL_SESSION" --arg req "${CLAUDE_OVERNIGHT_REQ:-}" \
         --arg hook "$hook" --arg kind "$kind" --arg msg "$msg" \
    '{ts:$ts, run:$run, session:$session, requirement:$req, hook:$hook, kind:$kind, message:$msg}' \
    >> "$(journal_file)" 2>/dev/null || true
}

# Standard closing line for a blocked action, so Claude never waits on a human.
# shellcheck disable=SC2034  # used by the hooks that source this file
NO_WAIT="This is recorded for the maintainer's morning report. Don't retry it or look for a workaround; continue with the rest of the task."
```

Hooks that already existed load it *optionally*: if the library isn't installed, `journal` is a no-op, so the Java hooks keep working in a repo without the overnight setup.

### 2. The journal CLI: `journal-cli.sh`

This is the one sanctioned way for Claude to leave something for the maintainer instead of asking. It's in the rules Claude gets at session start, and every blocking hook's message points to it.

```bash
#!/usr/bin/env bash
# .claude/hooks/journal-cli.sh <kind> "<message>"
# The one sanctioned way for Claude to leave something for the maintainer during an unattended
# run, instead of asking. kinds: needs-you | skipped | done | note
set -uo pipefail
# Find the library next to this script, not via the cwd: Claude may have cd'd into a subfolder.
hooks_dir="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
export CLAUDE_PROJECT_DIR="${CLAUDE_PROJECT_DIR:-$(cd "$hooks_dir/../.." && pwd)}"
source "$hooks_dir/lib/run-journal.sh" || { echo "journal-cli.sh: lib/run-journal.sh not found; nothing recorded" >&2; exit 1; }

kind="${1:-}"; shift || true
msg="$*"
case "$kind" in
  needs-you|skipped|done|note) ;;
  *) echo "usage: journal-cli.sh needs-you|skipped|done|note \"message\"" >&2; exit 1 ;;
esac
[[ -z "$msg" ]] && { echo "journal-cli.sh: message is required" >&2; exit 1; }
command -v jq >/dev/null 2>&1 || { echo "journal-cli.sh: jq is missing; nothing recorded" >&2; exit 1; }
journal claude "$kind" "$msg"
echo "Recorded for the morning report ($kind)."
```

```text
bash .claude/hooks/journal-cli.sh note "Assumed rotation snaps at 15°; the requirement didn't say"
bash .claude/hooks/journal-cli.sh needs-you "Need the RevenueCat sandbox API key in apps/api/.env.local to test purchase webhooks"
bash .claude/hooks/journal-cli.sh skipped "Didn't add the Android handle — Gesture Handler 3 pinch on Android needs a device to verify"
```

### 3. The Stop-gate retry policy: `lib/stop-gate.sh`

Every `Stop` gate ([[Test Gate Hook - TypeScript]], [[Test Gate Hook - Java]], and [[GraphQL Schema Check Hook - GraphQL]]'s gate) calls `gate_should_block` instead of blocking outright:

- **It keeps blocking while there's progress.** Each attempt fingerprints the tree (HEAD + uncommitted diff + untracked files). A changed fingerprint means Claude did something since the last block.
- **It gives up after `GATE_MAX_BLOCKS` blocks (default 3), or as soon as an attempt changed nothing.** It journals a `gave-up` entry, which goes to the top of the morning report, and lets Claude stop. It then stays out of the way for that failure, so a gave-up gate can't re-trap the next turn. If the tree later changes *and* the gate reports a different failure, that's treated as a new problem with a fresh retry budget — otherwise one give-up early in a session would let every later, unrelated breakage through silently.
- **It journals `gate-blocked` on every block**, and a "green after N attempts" note on recovery.

This deliberately **doesn't** use `stop_hook_active`. That flag would let Claude stop on the very next attempt, which is fine when a human is watching and far too weak overnight. The give-up rule is what prevents an infinite loop now. On its own it lands below Claude Code's ~8-block cap, so the gate gives up cleanly, with a journal entry, before Claude Code forces the stop without one. That isn't guaranteed when several gates block in the same turn sequence (test 3 + GraphQL 3 + plan 6 can add up past 8), and the cap's exact value and override are worth re-checking against the current hooks docs.

```bash
#!/usr/bin/env bash
# .claude/hooks/lib/stop-gate.sh — source this; don't run it. Requires run-journal.sh.
# Shared retry policy for Stop-event gates, built for unattended runs:
#   - keep blocking while Claude is making progress (the tree changes between attempts);
#   - give up — let Claude stop, and journal it at the top of the morning report — after
#     GATE_MAX_BLOCKS blocks, or as soon as an attempt made no change at all.
# Deliberately does NOT use stop_hook_active (which would allow a stop on the 2nd try).

# HEAD + uncommitted diff + untracked file contents: "has anything changed?"
# Whole repo from the project root (not just the cwd's subtree), NUL-safe file names, and
# never the hooks' own output (state/, and logs like .claude/audit.log and checkpoints.log):
# they grow on every block or tool call, so counting them would make every attempt look like
# progress and the no-progress give-up would never fire.
tree_fingerprint() {
  local root="${CLAUDE_PROJECT_DIR:-.}" skip=':(exclude).claude/hooks/state' logs=':(exclude,glob).claude/*.log'
  { git -C "$root" rev-parse HEAD; git -C "$root" diff HEAD -- . "$skip" "$logs"; \
    git -C "$root" ls-files -z -o --exclude-standard -- . "$skip" "$logs" \
      | while IFS= read -r -d '' f; do git -C "$root" hash-object -- "$f"; done; } \
    2>/dev/null | shasum | cut -d' ' -f1
}

gate_state_file() {
  local dir="${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/state/gates"
  mkdir -p "$dir"
  find "$dir" -name '*.state' -mtime +7 -delete 2>/dev/null   # old sessions' counters
  echo "$dir/$1-${JOURNAL_SESSION:-nosession}.state"
}

# gate_should_block <gate> <one-line summary>
#   returns 0 -> caller should block (exit 2); returns 1 -> give up (exit 0)
gate_should_block() {
  local gate="$1" summary="$2" file fp
  local blocks=0 noprog=0 last="" gave_up=0 sum=""
  file=$(gate_state_file "$gate")
  # shellcheck disable=SC1090
  [[ -f "$file" ]] && source "$file"
  fp=$(tree_fingerprint)
  if (( gave_up )); then
    # Already gave up on this failure — stay out of the way. But if the tree has since changed
    # AND the failure is a different one, that's a new problem: start a fresh retry budget
    # rather than letting it through silently for the rest of the session.
    [[ "$fp" == "$last" || "$summary" == "$sum" ]] && return 1
    blocks=0; noprog=0; last=""; gave_up=0
  fi
  if [[ -n "$last" && "$fp" == "$last" ]]; then noprog=$((noprog + 1)); else noprog=0; fi
  blocks=$((blocks + 1))
  if (( blocks > ${GATE_MAX_BLOCKS:-3} || noprog >= ${GATE_MAX_NO_PROGRESS:-1} )); then
    printf 'blocks=%d\nnoprog=%d\nlast=%q\ngave_up=1\nsum=%q\n' "$blocks" "$noprog" "$fp" "$summary" > "$file"
    local why="no change since the last attempt"; (( noprog == 0 )) && why="$((blocks - 1)) attempts"
    journal "$gate" gave-up "Gave up after $why: $summary"
    return 1
  fi
  printf 'blocks=%d\nnoprog=%d\nlast=%q\ngave_up=0\nsum=%q\n' "$blocks" "$noprog" "$fp" "$summary" > "$file"
  journal "$gate" gate-blocked "Attempt $blocks: $summary"
  return 0
}

# gate_passed <gate> — clears state; journals a recovery if it had been blocking.
gate_passed() {
  local file blocks=0 gave_up=0 noprog=0 last="" sum=""
  file=$(gate_state_file "$1")
  if [[ -f "$file" ]]; then
    # shellcheck disable=SC1090
    source "$file"
    (( blocks > 0 && ! gave_up )) && journal "$1" note "Green after $blocks blocked attempt(s)."
    rm -f "$file"
  fi
}

# Message suffix Claude sees on a block, so it fixes forward instead of waiting.
gate_block_hint() {
  echo "Fix it and try to finish again. If it can't be fixed in this session, record why with: bash .claude/hooks/journal-cli.sh needs-you \"<what's wrong and what you tried>\" — the gate gives up on its own after ${GATE_MAX_BLOCKS:-3} attempts or an attempt with no changes, and the failure goes to the morning report."
}
```

Tested 2026-09-29:

- block, change, block, then **no change → gave up**, and still out of the way afterwards;
- four changing attempts → **gave up after 3**;
- after a give-up, a tree change plus a *different* failure summary → blocks again (fresh budget); same summary or no change → stays out of the way;
- block then green → "Green after 1 blocked attempt(s)".

Re-tested 2026-10-01: the fingerprint now runs from the project root and skips `.claude/hooks/state/` and `.claude/*.log` (the audit log and checkpoint log change on every tool call or stop). Before that, in a repo where `state/` wasn't gitignored, the journal line written on each block made every attempt look like progress, so "no change → give up" never fired. A change in an untracked file outside the cwd's subfolder, or one with a space or non-ASCII name, also went unnoticed.

### 4. The rules at session start: `overnight-session-start.sh`

A `SessionStart` hook that prints nothing in a normal session. With `CLAUDE_OVERNIGHT=1`, it gives Claude the unattended rules before its first turn: do only this requirement, never ask, record assumptions, needs, and skips with the CLI, don't retry blocked actions, commit as pieces finish, stay off `.claude/`, and end with a plain summary (which goes into the report verbatim).

```bash
#!/usr/bin/env bash
# .claude/hooks/overnight-session-start.sh
# SessionStart: when the overnight launcher started this session (CLAUDE_OVERNIGHT=1),
# tell Claude the rules of an unattended run before its first turn. Silent otherwise.
set -uo pipefail
[[ "${CLAUDE_OVERNIGHT:-}" == "1" ]] || exit 0

title="${CLAUDE_OVERNIGHT_REQ_TITLE:-the queued requirement}"
branch="${CLAUDE_OVERNIGHT_BRANCH:-$(git -C "${CLAUDE_PROJECT_DIR:-.}" branch --show-current 2>/dev/null)}"

cat <<RULES
UNATTENDED OVERNIGHT RUN. Nobody is watching; the maintainer reads a report in the morning.
- Requirement: "$title" (full text is in your prompt). Do only this requirement.
- Never ask a question or wait for input. Make the most reasonable call and record the assumption:
    bash .claude/hooks/journal-cli.sh note "<assumption you made>"
- Anything only the maintainer can do or decide (credentials, product calls, breaking API changes, on-device checks):
    bash .claude/hooks/journal-cli.sh needs-you "<what and why>"   — then keep going with the rest.
- If you leave part of the requirement undone: bash .claude/hooks/journal-cli.sh skipped "<what and why>"
- When a hook blocks something, don't retry it or work around it. It's already recorded; move on.
- Work on branch $branch. Commit as you complete pieces: git commit -m "overnight: $title — <piece>".
- Don't edit anything under .claude/ (hooks, settings, the queue); those are off-limits tonight.
- End with a short plain summary of what you did and what's left. It goes straight into the report.
RULES
exit 0
```

### 5. Self-protection: `overnight-guard.sh`

A `PreToolUse` hook (`Edit|MultiEdit|Write|NotebookEdit|Bash`), active only overnight. It fails **closed**: if it can't evaluate a call (no `jq`), it denies it.

- **`.claude/settings*.json`, `.claude/hooks/**`, and `.claude/overnight/**` become read-only.** That covers the hooks, their state (journal, gate counters, baselines), and the requirement queue. Reading them is fine. A single one-line `bash .claude/hooks/<script>.sh …` call with literal arguments (how Claude uses the journal CLI) is allowed; a `"$(…)"` or backtick inside the message is not. On the Bash side any command that mentions `.claude` as a path (including `rm -rf .claude`, `cd .claude && …`, `.claude//settings.json`, any letter case), or runs with its working directory inside `.claude/`, and *changes* files is denied: redirects, `tee`, `sed -i`, `rm`/`mv`/`cp`/`chmod`/`dd`, `git checkout`/`restore`/`stash`/`apply` (also as `git -C dir …`), `python -c`/`node -e`, or chaining a hook call with another command, including across a newline.
- **The night stays on its branch.** `git switch`/`checkout` to `main`, `master`, `origin/*`, or `release/*`, creating new branches, `rebase`, deleting branches, and other history rewrites are denied. `git -C <dir> …` is caught too. File-level `git checkout -- <path>` is still allowed (outside `.claude/`).

```bash
#!/usr/bin/env bash
# .claude/hooks/overnight-guard.sh
# PreToolUse (Edit|MultiEdit|Write|NotebookEdit|Bash), overnight only: keep an unattended
# Claude from switching off its own guardrails or rewriting the evidence — hook scripts,
# settings, the run journal, the requirement queue — and from leaving the night's branch.
# Fails CLOSED: overnight, anything it can't evaluate (no jq) is denied, not waved through.
set -uo pipefail
[[ "${CLAUDE_OVERNIGHT:-}" == "1" ]] || exit 0

proj_dir="${CLAUDE_PROJECT_DIR:-.}"
journal() { :; }; journal_init() { :; }; NO_WAIT=""   # fallbacks if the library is missing
[[ -f "$proj_dir/.claude/hooks/lib/run-journal.sh" ]] && source "$proj_dir/.claude/hooks/lib/run-journal.sh"
input="$(cat)"

deny() {
  journal overnight-guard blocked "$1"
  echo "Blocked (overnight run): $1 $NO_WAIT" >&2
  exit 2
}

command -v jq >/dev/null 2>&1 || deny "jq is missing, so the overnight guard can't check this call."
journal_init "$input"
tool="$(printf '%s' "$input" | jq -r '.tool_name // empty' 2>/dev/null)"
cwd="$(printf '%s' "$input" | jq -r '.cwd // empty' 2>/dev/null)"

# Edit/Write: the three protected areas. Case-insensitive (macOS file systems are).
PROTECTED_RE='(^|[^A-Za-z0-9_.-])\.claude/(settings(\.local)?\.json$|hooks(/|$)|overnight(/|$))'
# Bash: any mention of .claude as a path component (rm -rf .claude, cd .claude && …,
# .claude//settings.json all count). Reading is still fine; only writes are denied.
PROTECTED_BASH_RE='(^|[^A-Za-z0-9_-])\.claude([^A-Za-z0-9_-]|$)'
GIT='\bgit([[:space:]]+-[Cc][[:space:]]+[^[:space:]]+)*[[:space:]]+'   # also matches git -C dir …
# Shell operations that change files.
WRITE_RE=">|\\btee\\b|\\bsed[[:space:]]+(-[a-zA-Z]*i|--in-place)|\\bperl[[:space:]]+-[a-zA-Z]*i|\\b(rm|rmdir|unlink|mv|cp|chmod|chown|ln|truncate|touch|install|rsync|dd|patch)\\b|${GIT}(checkout|restore|rm|mv|clean|stash|apply)\\b|\\b(python3?|node|ruby)[[:space:]]+-(c|e)\\b"

case "$tool" in
  Edit|MultiEdit|Write|NotebookEdit)
    file_path="$(printf '%s' "$input" | jq -r '.tool_input.file_path // .tool_input.notebook_path // empty')"
    rel="${file_path#"$proj_dir"/}"
    rel="$(printf '/%s' "$rel" | sed -e 's#//*#/#g' -e 's#/\./#/#g')"   # .claude//x, .claude/./x
    grep -qiE "$PROTECTED_RE" <<< "$rel" \
      && deny "'${rel#/}' is part of the overnight machinery (hooks, settings, journal or queue)."
    ;;
  Bash)
    command="$(printf '%s' "$input" | jq -r '.tool_input.command // empty')"
    # Running one hook script (e.g. journal-cli.sh) with literal arguments is fine: single-quoted,
    # or double-quoted without $ or backticks (so no "$(…)" smuggled into the message), one line only.
    single_hook_call='^[[:space:]]*(bash[[:space:]]+|sh[[:space:]]+)?("?\$CLAUDE_PROJECT_DIR"?/)?\.claude/hooks/[A-Za-z0-9_./-]+\.sh([[:space:]]+('"'"'[^'"'"']*'"'"'|"[^"$`\\]*"|[^;&|<>`$"'"'"'\\[:space:]]+))*[[:space:]]*$'
    touches_protected=0
    grep -qiE "$PROTECTED_BASH_RE" <<< "$command" && touches_protected=1
    case "$cwd" in "$proj_dir"/.claude|"$proj_dir"/.claude/*) touches_protected=1 ;; esac   # after a cd .claude
    if (( touches_protected )) && grep -qE "$WRITE_RE" <<< "$command"; then
      if [[ "$command" == *$'\n'* ]] || ! grep -qE "$single_hook_call" <<< "$command"; then
        deny "the command changes files under .claude/ (hooks, settings, journal or queue)."
      fi
    fi
    # Stay on tonight's branch; don't rewrite history.
    if grep -qE "${GIT}(switch|checkout)\\b[^;&|]*([[:space:]]-[bBcC]\\b|[[:space:]](main|master|origin/[^[:space:]]*|release/[^[:space:]]*)([[:space:]]|\$))" <<< "$command" \
       || grep -qE "${GIT}(rebase|branch[[:space:]]+-[dD]|push[[:space:]].*--delete|reflog[[:space:]]+expire|filter-branch)\\b" <<< "$command"; then
      deny "switching or creating branches (tonight's work stays on ${CLAUDE_OVERNIGHT_BRANCH:-the overnight branch}) and rewriting history are off during an overnight run."
    fi
    ;;
esac
exit 0
```

Re-tested 2026-10-01 with 49 cases plus fail-closed checks, all passing. The 2026-09-29 version let through `rm -rf .claude/hooks` (no trailing slash), `rm -rf .claude`, `cd .claude && …`, `"$(rm …)"` inside a journal message, a second command on a new line, `git -C . checkout main`, upper-case paths, and every MultiEdit/NotebookEdit, and it crashed open when `CLAUDE_PROJECT_DIR` or the library was missing.

Tested 2026-09-29 with 27 cases, all passing:

- **allowed:** journal CLI calls (including quoted messages and a `$CLAUDE_PROJECT_DIR` path), reading the journal, ordinary builds, tests, and commits, and file-level checkouts;
- **denied:** every kind of write to the protected paths, a hook call chained with `rm -rf .claude/hooks`, `python -c` writes, switching branches, creating branches, and rebase;
- **daytime:** the same edits pass when `CLAUDE_OVERNIGHT` isn't set.

## Usage

These entries go **alongside** the other hooks in `.claude/settings.json`. The complete overnight-ready file is in [[Overnight Autonomous Run Playbook]].

```json
{
  "hooks": {
    "SessionStart": [
      { "hooks": [ { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/overnight-session-start.sh", "timeout": 10 } ] }
    ],
    "PreToolUse": [
      { "matcher": "Edit|MultiEdit|Write|NotebookEdit|Bash",
        "hooks": [ { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/overnight-guard.sh", "timeout": 10 } ] }
    ]
  }
}
```

The libraries and the CLI aren't registered; the other hooks source or call them. Add `.claude/hooks/state/` to `.gitignore` if it isn't already (see [[Session Start Context Hook - TypeScript]]).

## Notes

- **The guard protects the rules, not the code.** It says nothing about whether the night's code is any good. That's what the gates are for, plus the maintainer's morning review of the branch.
- **Pattern matching, again.** Like [[Destructive Command Guard Hook]], the Bash side is a denylist over a command string. An unusual write method (a Makefile target, a script file Claude writes and then runs) can still reach `.claude/`. What makes that unlikely is the rules text, the fact that the journal is written by the hooks and not by Claude, and the launcher copying the journal into the report at the end. It's a strong nudge plus an audit trail, not a sandbox.
- **Git history is the backstop.** Tonight's work is committed on `overnight/<run-id>`, the queue files are moved by the launcher (not Claude), and `.claude/hooks/` is committed on `main`. Any tampering would show in `git diff main -- .claude/`, which is worth a glance on the rare morning something looks off.
- **Daytime behavior is unchanged** except that blocks and warnings now also land in `interactive-YYYY-MM-DD.jsonl`, which is a handy "what did the hooks do today" log.
