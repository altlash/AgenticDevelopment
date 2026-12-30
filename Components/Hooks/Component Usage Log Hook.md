---
maturity: incubating
maturitySince: 2026-12-14
version: "0.1"
componentId: usage-log
category: hook
related:
  - "[[Hook]]"
  - "[[Tool Use Audit Log Hook]]"
  - "[[Overnight Mode Hook]]"
  - "[[Skill]]"
summary: "A PostToolUse and UserPromptSubmit hook that appends the name of every skill, subagent and slash command that ran to a local JSONL usage log, plus a rollup script that copies new lines into a CSV the maturity dashboard reads. Names only: no arguments, prompts or output. Never blocks. Feeds the usage gate for promoting a component to stable."
updated: 2026-12-07
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **`PostToolUse`** hook (matcher `Skill|Task|Agent`) plus a **`UserPromptSubmit`** hook that record *which* skill, subagent or slash command was used, in which session and project. A separate rollup script copies the log into a CSV that the maturity dashboard reads. It answers "is this component actually triggering, and how often?" without logging anything you typed or anything Claude did.

## What it's for

The promotion rules in `CONTRIBUTING.md` (*How a note moves through the stages*) ask for real usage before a component can become `stable`: about 10 uses across at least 2 projects over at least 3 weeks. Without a record, "I think it fires" is a guess. A skill that never triggers looks identical to one that works quietly, and a skill that triggers on the wrong prompts only shows up if someone counts.

This hook records the facts and nothing else:

- **Skills** that Claude loaded through the `Skill` tool, and skills or commands you typed as `/name`.
- **Subagents** that Claude started (the `Task` tool, called `Agent` in newer versions).
- **Hook events**, but only for hooks that choose to report themselves through the shared helper (see *Usage*). A hook cannot see other hooks, so nothing is logged for a hook unless it calls `usage_log`.

It is the narrow cousin of [[Tool Use Audit Log Hook]]. The audit log records every tool call with its full input, which makes it a forensic record and a place secrets can end up. This log holds only a timestamp, a session id, a project folder name, a kind, a component name and an event, so it is safe to summarize and to feed into notes. Like every hook here that is `PostToolUse`-only, it observes and never blocks.

**What counts as a "use".** A use is one *session* in which the component ran at least once. Calling a skill five times in one session is one use and five events. The dashboard shows both. This keeps a single long session from satisfying the usage gate on its own.

## Setup

Three scripts. The first is a helper that other hooks can source, the second is the hook itself, the third copies the log into your notes.

### The helper

`~/.claude/hooks/usage-lib.sh`:

```bash
#!/usr/bin/env bash
# ~/.claude/hooks/usage-lib.sh
# Shared helper: append one usage event to the local usage log.
#   usage_log <kind> <component> <event> [via] [session] [project]
# kind: skill | subagent | hook | slash-command   event: invoked | fired | blocked | warned
# Never fails and never prints: a broken log must not break a session.
usage_log() {
  command -v jq >/dev/null 2>&1 || return 0
  local kind="${1:-}" component="${2:-}" event="${3:-}" via="${4:-hook}"
  local session="${5:-${CLAUDE_SESSION_ID:-unknown}}"
  local project="${6:-$(basename "${CLAUDE_PROJECT_DIR:-$PWD}")}"
  [ -n "$kind" ] && [ -n "$component" ] && [ -n "$event" ] || return 0
  local file="${CLAUDE_USAGE_LOG:-$HOME/.claude/usage/usage.jsonl}"
  mkdir -p "$(dirname "$file")" 2>/dev/null || return 0
  # One short line per write: appends under the pipe-buffer size are atomic, so no lock is needed.
  jq -n -c \
    --arg ts "$(date -u +%Y-%m-%dT%H:%M:%SZ)" --arg session "$session" --arg project "$project" \
    --arg kind "$kind" --arg component "$component" --arg event "$event" --arg via "$via" \
    '{ts:$ts, session:$session, project:$project, kind:$kind, component:$component, event:$event, via:$via}' \
    >> "$file" 2>/dev/null || true
  return 0
}
```

### The hook script

`~/.claude/hooks/usage-log.sh`:

```bash
#!/usr/bin/env bash
# ~/.claude/hooks/usage-log.sh
# Registered on PostToolUse (matcher "Skill|Task|Agent") and on UserPromptSubmit.
# Logs the NAME of each skill, subagent or slash command that was used. It never logs
# arguments, prompts or tool output, never blocks, and always exits 0.
set -uo pipefail
command -v jq >/dev/null 2>&1 || exit 0
input=$(cat)
printf '%s' "$input" | jq -e 'type == "object"' >/dev/null 2>&1 || exit 0
# shellcheck source=/dev/null
. "$(dirname "$0")/usage-lib.sh" 2>/dev/null || exit 0

event=$(printf '%s' "$input" | jq -r '.hook_event_name // ""')
session=$(printf '%s' "$input" | jq -r '.session_id // "unknown"')
cwd=$(printf '%s' "$input" | jq -r '.cwd // ""')
project_dir="${CLAUDE_PROJECT_DIR:-$cwd}"
project=$(basename "${project_dir:-unknown}")

case "$event" in
  PostToolUse)
    tool=$(printf '%s' "$input" | jq -r '.tool_name // ""')
    case "$tool" in
      Skill)
        name=$(printf '%s' "$input" | jq -r '.tool_input.skill // .tool_input.command // .tool_input.name // ""')
        [ -n "$name" ] && usage_log skill "$name" invoked model "$session" "$project" ;;
      Task|Agent)
        name=$(printf '%s' "$input" | jq -r '.tool_input.subagent_type // ""')
        [ -n "$name" ] && usage_log subagent "$name" invoked model "$session" "$project" ;;
    esac ;;
  UserPromptSubmit)
    first=$(printf '%s' "$input" | jq -r '.prompt // ""' | head -n 1 | awk '{print $1}')
    case "$first" in
      /[A-Za-z0-9]*)
        name="${first#/}"
        # Only names that exist as a skill or a project/user command; built-ins like /clear are ignored.
        case "$name" in *[!A-Za-z0-9_:.-]*|"") exit 0 ;; esac
        base="${name##*:}"
        if [ -f "$project_dir/.claude/skills/$base/SKILL.md" ] || [ -f "$HOME/.claude/skills/$base/SKILL.md" ]; then
          usage_log skill "$name" invoked user "$session" "$project"
        elif [ -f "$project_dir/.claude/commands/$base.md" ] || [ -f "$HOME/.claude/commands/$base.md" ]; then
          usage_log slash-command "$name" invoked user "$session" "$project"
        fi ;;
    esac ;;
esac
exit 0
```

What it does and does not do:

- **Names only.** The skill's `args`, the subagent's prompt and your prompt text are never read into the log. The tests check that an argument string does not appear.
- **A slash command is logged only if it exists.** `/clear` and friends, and prompts that merely start with a slash (`/etc/hosts please`), are ignored. A name counts if `.claude/skills/<name>/SKILL.md` or `.claude/commands/<name>.md` exists in the project or under `~/.claude/`. A plugin prefix (`plugin:skill`) is kept in the logged name and stripped only for the existence check.
- **It cannot fail a session.** No `jq`, bad JSON, an unwritable log folder and an empty payload all exit 0 without output.
- **No lock.** Each event is one short line, and an append under the pipe-buffer size is atomic, so parallel hooks do not interleave. This is different from the audit log, whose lines can be large.

### The rollup script

`~/.claude/hooks/usage-rollup.sh`:

```bash
#!/usr/bin/env bash
# ~/.claude/hooks/usage-rollup.sh
# Copies new usage-log lines into the notes folder as a CSV that the dashboard reads.
# Safe to run any time and as often as you like: it remembers how many lines it has already copied.
#   AGENTIC_VAULT_DIR  the notes folder (required)
#   CLAUDE_USAGE_LOG   the log to read (default ~/.claude/usage/usage.jsonl)
set -euo pipefail
log="${CLAUDE_USAGE_LOG:-$HOME/.claude/usage/usage.jsonl}"
vault="${AGENTIC_VAULT_DIR:?set AGENTIC_VAULT_DIR to the notes folder}"
csv="$vault/assets/agentic-usage.csv"
mark="$log.copied"
command -v jq >/dev/null 2>&1 || { echo "jq is required" >&2; exit 1; }
[ -f "$log" ] || { echo "no usage log yet"; exit 0; }

done_lines=$(cat "$mark" 2>/dev/null || echo 0)
total=$(wc -l < "$log" | tr -d ' ')          # complete lines only; a half-written last line is left for next time
[ "$total" -lt "$done_lines" ] && done_lines=0   # the log was rotated or replaced: start over
[ "$total" -eq "$done_lines" ] && { echo "nothing new ($total lines)"; exit 0; }

mkdir -p "$(dirname "$csv")"
[ -s "$csv" ] || echo 'date,time,kind,component,event,via,project,session' > "$csv"
head -n "$total" "$log" | tail -n +"$((done_lines + 1))" \
  | jq -R -r 'fromjson? | select(type == "object")
      | [(.ts // "")[0:10], (.ts // "")[11:19], .kind, .component, .event, .via, .project, .session] | @csv' \
  >> "$csv"
echo "$total" > "$mark"
echo "copied $((total - done_lines)) lines to $csv"
```

It copies only the lines it has not copied before (it keeps a line count next to the log), skips a half-written last line until the next run, starts over if the log was rotated, and ignores lines that are not JSON. Run it by hand, or from a scheduled task, whenever you want the dashboard to catch up.

### Where things live

| What | Where | Notes |
|---|---|---|
| Usage log | `~/.claude/usage/usage.jsonl` (override with `CLAUDE_USAGE_LOG`) | Local to the machine, across all projects. Append-only. |
| Rollup marker | `usage.jsonl.copied` beside the log | One number: lines already copied. |
| Dashboard data | `assets/agentic-usage.csv` in the notes folder | Columns `date,time,kind,component,event,via,project,session`. Stays in the private notes folder, not in the published one. |

`via` is `model` (Claude chose it), `user` (you typed `/name`) or `hook` (a hook reported itself). `event` is `invoked` for skills, subagents and commands, and `fired`, `blocked` or `warned` for hooks.

## Usage

Register it once, at user level, so it sees every project. `~/.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Skill|Task|Agent",
        "hooks": [
          { "type": "command", "command": "$HOME/.claude/hooks/usage-log.sh", "timeout": 5 }
        ]
      }
    ],
    "UserPromptSubmit": [
      {
        "hooks": [
          { "type": "command", "command": "$HOME/.claude/hooks/usage-log.sh", "timeout": 5 }
        ]
      }
    ]
  }
}
```

Then, before trusting any numbers, run one real session that uses a skill and a subagent and look at the log:

```bash
tail -n 5 ~/.claude/usage/usage.jsonl
```

If a skill ran and nothing was logged, compare the real payload with the field names the script reads. Turn on [[Tool Use Audit Log Hook]] for a minute and look at the `tool_input` of the `Skill` and `Task`/`Agent` calls.

**Reporting from other hooks.** To track how often a hook fires or blocks, source the helper and add one line where the hook acts. This is meant to be added when a hook enters `incubating`, not to all hooks at once:

```bash
. "$HOME/.claude/hooks/usage-lib.sh"
# ... where the hook denies an edit:
usage_log hook "branch-guard" blocked "$session_id"
```

Use the hook's `componentId` as the name so the dashboard can match it to its note.

**Getting the numbers into the notes.** Set `AGENTIC_VAULT_DIR` to the notes folder and run the rollup:

```bash
AGENTIC_VAULT_DIR="/path/to/your/notes-folder" ~/.claude/hooks/usage-rollup.sh
```

The dashboard matches each logged `component` to a note through the note's `componentId` field (see *Note format* in `CONTRIBUTING.md`). A name with no matching note shows up in the dashboard's "unmatched" table, which is how a typo or a renamed skill gets noticed.

## Notes

- **The payload field names are unverified.** The script reads `tool_input.skill` for a skill and `tool_input.subagent_type` for a subagent, and falls back to `command` and `name` for older skill payloads. They match the tool descriptions available when this was written, but no live Claude session has run it. The first-run check above is not optional.
- **Never run against a real session yet.** It was tested with the 49 checks below, using made-up payloads in a throwaway home folder: 40 parallel writes, a missing `jq`, an unwritable log, a half-written line, a rotated log, a CSV value containing a comma and quotes. That says the scripts are sound, not that Claude Code sends what they expect.
- **A skill you type may be counted twice.** If Claude Code also calls the `Skill` tool after you type `/name`, the same skill shows up once as `user` and once as `model`. The use count (one per session) absorbs this; the raw event count does not.
- **`PostToolUse` fires only after a tool finishes.** A skill call that errors is not logged. A subagent that is started and then fails is logged once it returns.
- **Hooks are only counted if they report themselves.** The silent majority of hooks log nothing, so a zero for a hook means "not instrumented" until it calls `usage_log`. The dashboard shows instrumented hooks only.
- **Project names are logged in clear.** The log and the CSV stay on your machine and in your private notes folder. Don't publish either. If a project name is itself sensitive, set `CLAUDE_PROJECT_DIR` to a neutral alias for that session, or edit the helper to hash it.
- **User-level versus project-level.** User-level registration sees every project but applies to everyone who uses that machine account. A project-level registration only sees that project, which defeats the "at least 2 projects" check.
- **Cost is small.** One `jq` call to validate, a few to extract fields, and one to write, on a matcher that only fires for three tools. `UserPromptSubmit` fires on every prompt, so its checks exit early for anything that does not start with a slash.
- **Rotate the log when it gets big.** At a few hundred bytes per event it takes a long time to matter. The rollup handles a replaced log; rename the old file and carry on.

### Test script

The checks behind the claims above. Run it with `bash test.sh` next to the three scripts; it works in a temporary home folder and deletes it afterwards.

```bash
#!/usr/bin/env bash
set -u
SRC="$(cd "$(dirname "$0")" && pwd)"
D=$(mktemp -d); export HOME="$D/home"; mkdir -p "$HOME/.claude/skills/my-skill" "$D/proj/.claude/commands" "$D/proj/.claude/skills/proj-skill"
touch "$HOME/.claude/skills/my-skill/SKILL.md" "$D/proj/.claude/skills/proj-skill/SKILL.md" "$D/proj/.claude/commands/deploy-check.md"
export CLAUDE_PROJECT_DIR="$D/proj"
cp "$SRC"/usage-lib.sh "$SRC"/usage-log.sh "$SRC"/usage-rollup.sh "$D/"; H="$D/usage-log.sh"; R="$D/usage-rollup.sh"
LOG="$HOME/.claude/usage/usage.jsonl"; pass=0; fail=0
ok(){ if [ "$2" = "$3" ]; then pass=$((pass+1)); echo "PASS $1"; else fail=$((fail+1)); echo "FAIL $1: expected [$3] got [$2]"; fi; }
run(){ printf '%s' "$1" | "$H"; echo $?; }
lines(){ [ -f "$LOG" ] && wc -l < "$LOG" | tr -d ' ' || echo 0; }

ok "skill via Skill tool exits 0" "$(run '{"hook_event_name":"PostToolUse","session_id":"s1","cwd":"/x/proj","tool_name":"Skill","tool_input":{"skill":"reviewing-code-changes","args":"secret args"}}')" 0
ok "1 line logged" "$(lines)" 1
ok "component name" "$(jq -r .component "$LOG" | tail -1)" reviewing-code-changes
ok "kind skill, via model" "$(jq -r '.kind+"/"+.via' "$LOG" | tail -1)" skill/model
ok "project from CLAUDE_PROJECT_DIR" "$(jq -r .project "$LOG" | tail -1)" proj
ok "args never logged" "$(grep -c 'secret args' "$LOG")" 0
ok "subagent via Task" "$(run '{"hook_event_name":"PostToolUse","session_id":"s1","tool_name":"Task","tool_input":{"subagent_type":"canvas-reviewer","prompt":"do things"}}')" 0
ok "subagent logged" "$(jq -r '.kind+"/"+.component' "$LOG" | tail -1)" subagent/canvas-reviewer
ok "subagent via Agent" "$(run '{"hook_event_name":"PostToolUse","session_id":"s1","tool_name":"Agent","tool_input":{"subagent_type":"Explore"}}')" 0
ok "3 lines" "$(lines)" 3
ok "other tool ignored" "$(run '{"hook_event_name":"PostToolUse","session_id":"s1","tool_name":"Bash","tool_input":{"command":"ls"}}')" 0
ok "still 3 lines" "$(lines)" 3
ok "Skill with no name ignored" "$(run '{"hook_event_name":"PostToolUse","session_id":"s1","tool_name":"Skill","tool_input":{}}')" 0
ok "slash on user skill" "$(run '{"hook_event_name":"UserPromptSubmit","session_id":"s2","cwd":"/x","prompt":"/my-skill do the thing\nmore"}')" 0
ok "user skill logged via user" "$(jq -r '.kind+"/"+.via+"/"+.component' "$LOG" | tail -1)" skill/user/my-skill
ok "slash on project skill" "$(run '{"hook_event_name":"UserPromptSubmit","session_id":"s2","prompt":"/proj-skill"}')" 0
ok "slash command logged" "$(run '{"hook_event_name":"UserPromptSubmit","session_id":"s2","prompt":"/deploy-check now"}')" 0
ok "command kind" "$(jq -r .kind "$LOG" | tail -1)" slash-command
ok "plugin-prefixed name resolves" "$(run '{"hook_event_name":"UserPromptSubmit","session_id":"s2","prompt":"/plug:my-skill"}')" 0
ok "plugin component keeps prefix" "$(jq -r .component "$LOG" | tail -1)" plug:my-skill
N=$(lines)
ok "built-in slash ignored" "$(run '{"hook_event_name":"UserPromptSubmit","session_id":"s2","prompt":"/clear"}')" 0
ok "plain prompt ignored" "$(run '{"hook_event_name":"UserPromptSubmit","session_id":"s2","prompt":"fix the bug in /etc/hosts"}')" 0
ok "path-like slash ignored" "$(run '{"hook_event_name":"UserPromptSubmit","session_id":"s2","prompt":"/etc/hosts please"}')" 0
ok "no new lines from ignored input" "$(lines)" "$N"
ok "garbage stdin exits 0" "$(run 'not json at all')" 0
ok "empty stdin exits 0" "$(run '')" 0
ok "array JSON exits 0" "$(run '[1,2]')" 0
ok "every line is valid JSON" "$(jq -c . "$LOG" | wc -l | tr -d ' ')" "$(lines)"
# no jq on PATH: must exit 0 silently
out=$(printf '{}' | PATH=/nonexistent /usr/bin/bash "$H" 2>&1); ok "no jq: exit 0" "$?" 0; ok "no jq: silent" "$out" ""
# unwritable log dir: must not fail
out=$(printf '%s' '{"hook_event_name":"PostToolUse","session_id":"s","tool_name":"Skill","tool_input":{"skill":"x"}}' | CLAUDE_USAGE_LOG=/proc/nope/usage.jsonl "$H" 2>&1); ok "unwritable log: exit 0" "$?" 0; ok "unwritable log: silent" "$out" ""
# parallel appends keep lines intact
before=$(lines); for i in $(seq 1 40); do run '{"hook_event_name":"PostToolUse","session_id":"p","tool_name":"Skill","tool_input":{"skill":"parallel-skill"}}' >/dev/null & done; wait
ok "40 parallel writes all landed" "$(( $(lines) - before ))" 40
ok "still all valid JSON" "$(jq -c . "$LOG" | wc -l | tr -d ' ')" "$(lines)"
# helper used by another hook
( . "$D/usage-lib.sh"; usage_log hook "Branch Guard Hook" blocked hook s9 proj; usage_log hook "" blocked )
ok "helper logs a hook event" "$(jq -r '.kind+"/"+.component+"/"+.event' "$LOG" | tail -1)" "hook/Branch Guard Hook/blocked"

# rollup
export AGENTIC_VAULT_DIR="$D/vault"; mkdir -p "$D/vault"
out=$("$R"); ok "rollup first run" "$(echo "$out" | head -1 | cut -c1-9)" "copied $(lines)"
CSV="$D/vault/assets/agentic-usage.csv"
ok "csv header" "$(head -1 "$CSV")" "date,time,kind,component,event,via,project,session"
ok "csv rows = log lines + header" "$(wc -l < "$CSV" | tr -d ' ')" "$(( $(lines) + 1 ))"
ok "csv row shape" "$(sed -n 2p "$CSV" | awk -F, '{print NF}')" 8
out=$("$R"); ok "second run copies nothing" "$out" "nothing new ($(lines) lines)"
run '{"hook_event_name":"PostToolUse","session_id":"s3","tool_name":"Skill","tool_input":{"skill":"later-skill"}}' >/dev/null
"$R" >/dev/null; ok "incremental run adds one row" "$(grep -c later-skill "$CSV")" 1
ok "rows match log lines after incremental run (no re-copies)" "$(( $(wc -l < "$CSV" | tr -d ' ') - 1 ))" "$(lines)"
# half-written last line is left for next time
printf '{"ts":"2026-12-07T01:02:03Z","session":"half","project":"p","kind":"skill","component":"half-skill","event":"invoked","via":"model"' >> "$LOG"
"$R" >/dev/null; ok "partial line not copied" "$(grep -c half-skill "$CSV")" 0
printf '}\n' >> "$LOG"; "$R" >/dev/null; ok "completed line copied once" "$(grep -c half-skill "$CSV")" 1
# a garbage line in the log is skipped, not fatal
printf 'garbage line\n' >> "$LOG"; "$R" >/dev/null; ok "garbage line tolerated" "$?" 0
# rotation: log replaced by a shorter one
mv "$LOG" "$LOG.1"; printf '{"ts":"2026-12-08T00:00:00Z","session":"r","project":"p","kind":"skill","component":"after-rotation","event":"invoked","via":"model"}\n' > "$LOG"
"$R" >/dev/null; ok "rotation: new log copied from line 1" "$(grep -c after-rotation "$CSV")" 1
# csv quoting of a component containing a comma or quote
usage_comp='odd,"name"'; ( . "$D/usage-lib.sh"; usage_log skill "$usage_comp" invoked model s p ); "$R" >/dev/null
ok "csv parses a quoted value" "$(python3 -c "import csv,sys;print([r for r in csv.DictReader(open('$CSV')) if 'odd' in r['component']][0]['component'])")" 'odd,"name"'
ok "python csv reads every row" "$(python3 -c "import csv;print(sum(1 for _ in csv.DictReader(open('$CSV'))))")" "$(( $(wc -l < "$CSV" | tr -d ' ') - 1 ))"
# no log yet
rm -f "$LOG" "$LOG.copied"; out=$("$R"); ok "no log: friendly message" "$out" "no usage log yet"
echo; echo "passed=$pass failed=$fail"
rm -rf "$D"
```

## Promotion log

- 2026-12-14: idea → incubating. Registered on a React Native app; it wrote usage log entries there on 2026-12-11. Incubating because it is installed. The idea-to-candidate checks have not been run, and no evaluation note exists yet.
