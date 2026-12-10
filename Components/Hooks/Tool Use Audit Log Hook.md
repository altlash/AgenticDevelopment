---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: audit-log
category: hook
related:
  - "[[Hook]]"
summary: "A PostToolUse hook with no matcher that appends one JSONL line per tool call (tool name, tool input, session id, timestamp) to a log file, building a forensic/compliance trail of everything Claude touched — independent of git history and build-tool-agnostic."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **`PostToolUse`** hook with **no `matcher`** (fires on *every* tool call, not just file edits) that appends a structured JSON line to a log file recording what Claude did and when — a forensic/compliance record for "what did the AI touch" that survives independent of git history.

## TODO

Salesforce follow-ups added 2026-10-02, rolled up on the index note.

- [ ] Record the resolved target org (alias and org type) for every `sf` command and Salesforce MCP call, so the log answers 'what did Claude do in which org'.

## What it's for

Git history shows the end state of what Claude changed, but not every tool call along the way — a `Bash` command that ran and produced no diff, a `Read` that inspected a sensitive file, an `Edit` that was later reverted before commit. On a client engagement, "what did the AI change and why" needs to be answerable after the fact, and git alone can't answer it: it has no record of tool calls that didn't leave a file-diff footprint, and no timestamp-level granularity of *when* each action happened during a session.

This hook closes that gap by logging every tool call as it completes, unconditionally. Because it operates purely on the hook payload (`tool_name`, `tool_input`, `session_id`) rather than anything about the project's build system, it's **build-tool-agnostic** — it applies identically whether the project is Maven, Gradle, or something else entirely, since it's recording tool calls, not build actions the way [[Lint Feedback Hook - Java]] does.

Like [[Lint Feedback Hook - Java]], this is a `PostToolUse` hook, so per [[Hook]] it fires after the action already happened — it can only observe and record, never block or undo.

## Setup

### The hook script

`.claude/hooks/audit-log.sh`:

```bash
#!/usr/bin/env bash
# .claude/hooks/audit-log.sh
set -uo pipefail
# Best-effort: a missing jq or an odd payload must not turn every tool call into a hook error.
command -v jq >/dev/null 2>&1 || exit 0

input=$(cat)
printf '%s' "$input" | jq -e 'type == "object"' >/dev/null 2>&1 || exit 0

tool_name=$(printf '%s' "$input" | jq -r '.tool_name // "unknown"')
tool_input=$(printf '%s' "$input" | jq -c '.tool_input // {}')
tool_use_id=$(printf '%s' "$input" | jq -r '.tool_use_id // ""')
session_id=$(printf '%s' "$input" | jq -r '.session_id // "unknown"')
timestamp=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

log_file="${CLAUDE_PROJECT_DIR:-.}/.claude/audit.log"
mkdir -p "$(dirname "$log_file")"

# Build the log line with jq rather than string concatenation, so a
# command containing quotes or newlines (tool_input.command for Bash,
# especially) can't produce broken JSON.
line=$(jq -n -c \
  --arg ts "$timestamp" \
  --arg session "$session_id" \
  --arg tool "$tool_name" \
  --arg id "$tool_use_id" \
  --argjson input "$tool_input" \
  '{timestamp: $ts, session_id: $session, tool_use_id: $id, tool_name: $tool, tool_input: $input}') || exit 0

# Parallel tool calls run this hook in parallel, and a long line (a Write's whole content) can
# be written in several chunks, so take a short mkdir lock (portable; macOS has no flock).
# After ~2s it writes anyway rather than lose the line to a stale lock.
lock="$log_file.lock"
for _ in $(seq 1 40); do mkdir "$lock" 2>/dev/null && break; sleep 0.05; done
printf '%s\n' "$line" >> "$log_file" 2>/dev/null
rmdir "$lock" 2>/dev/null
exit 0
```

One JSON object per line (JSONL) — the file is only ever appended to, never rewritten, so it's safe to `tail -f` during a live session and trivial to `grep`/parse with `jq` afterward, e.g. `jq 'select(.tool_name == "Bash")' .claude/audit.log`.

### Where the log lives

`.claude/audit.log` at the project root is the natural default, but decide up front whether it's committed. A per-session audit log usually isn't something a team needs checked into the repo — it's noisy, grows continuously, and is really a personal/session artifact rather than project state — so the likely default is to add it to `.gitignore`:

```gitignore
.claude/audit.log
```

If the compliance need is "this record must survive even if the repo is reset or the `.claude/` directory is wiped," point `log_file` somewhere outside the repo instead (e.g. under `~/.claude/audit-logs/<project-name>.log`) so it's independent of the working tree entirely.

## Usage

`.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/audit-log.sh",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

Note there's no `matcher` key in the `PostToolUse` entry at all — per [[Hook]], omitting it means it matches every tool for that event, which is the point here: a partial audit trail (say, file edits only) defeats the "what did the AI touch" purpose the moment a `Bash` call or an MCP tool call falls outside it.

## Notes

- **This can grow large.** Over a long-running project or a session-heavy engagement, an unconditional per-tool-call log accumulates fast — this is a real operational concern, not a footnote. Plan for log rotation or periodic archiving (a simple `logrotate` config, or a scheduled job that gzips and timestamps the file past a size threshold) rather than letting a single `audit.log` grow unbounded for the life of the project.
- **`tool_input` for a `Bash` call includes the literal command text.** If Claude (or the maintainer, prompting it) ever runs something like `curl -H "Authorization: Bearer sk-..."`, that secret lands verbatim in the log line. Don't treat this file as safe to hand to someone else or paste into a ticket without first checking it for anything sensitive — the log is exactly as trustworthy as the commands that were run.
- **"Every tool call" means every call that ran.** `PostToolUse` fires after a tool completes, so a call a `PreToolUse` guard denied ([[Destructive Command Guard Hook]], the Protected File Guards, the overnight guard) never reaches this log. Those denials are in the run journal from [[Overnight Mode Hook]] instead (`kind: blocked`).
- **Parallel tool calls append in parallel.** Hooks for parallel calls run at the same time, and a large line (a `Write` carries the file's whole `content`) is written in more than one chunk, so two of them could interleave and corrupt both lines (reproduced 2026-10-01 with 20 parallel 20 KB writes). The script takes a short `mkdir` lock around the append; after about 2 seconds it writes anyway, so a lock left by a killed run can't stop logging.
- **Fixed 2026-10-01:** the script used `set -e` and a bare `$CLAUDE_PROJECT_DIR`, so a missing variable, a missing `jq` or malformed input made it exit non-zero on every tool call (a hook error each time). It now exits 0 in those cases, and records `tool_use_id`.
- **Purely observational — low risk to add.** This hook never blocks or modifies anything (it can't; see [[Hook]] on `PostToolUse`'s "can't undo anything"), so unlike [[Protected File Guard Hook - Java]] or a test gate, adding it alongside other hooks in the set carries no risk of breaking Claude's workflow — worst case it's a slow write to a log file.
