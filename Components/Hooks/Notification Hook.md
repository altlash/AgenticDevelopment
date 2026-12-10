---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: notification-alert
category: hook
related:
  - "[[Hook]]"
summary: "A Notification-event hook (can't block, per Hook) that relays Claude's own notification text — needs a permission decision, idle waiting on input, task completed — out to a macOS desktop alert and, if configured, a Slack webhook, so nobody has to watch the terminal to know a session needs attention."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **`Notification`** hook — no `matcher` needed, it isn't tool-scoped — that takes whatever notification text Claude Code itself generates (needs a permission decision, has been idle waiting on input, finished a task) and relays it out of the terminal: a native macOS desktop notification always, and a Slack message if a webhook URL is configured. Purely observational per [[Hook]] — there's nothing to block or inject here, only a side effect to trigger.

## What it's for

A `Notification` event fires exactly when Claude needs something from you or has reached a stopping point — and per [[Hook]]'s events table, it's one of the events that can't block or inject context back; its entire value is the side effect a hook attached to it can trigger. Without this hook, that moment is invisible unless you happen to be looking at the terminal — during a long unattended run, or one running in the background while you're doing something else, a "needs your permission" or "waiting on input" notification can sit unseen for a long time, during which Claude is simply stalled. This hook makes that moment audible/visible outside the terminal window: a desktop notification always fires, and an optional Slack message reaches you even if you're away from the machine entirely.

## Setup

### The hook script

`.claude/hooks/notification-alert.sh`:

```bash
#!/usr/bin/env bash
# .claude/hooks/notification-alert.sh
set -uo pipefail

input="$(cat)"
message="$(printf '%s' "$input" | jq -r '.message // empty' 2>/dev/null)"
message="${message:-Claude Code needs your attention.}"
ntype="$(printf '%s' "$input" | jq -r '.notification_type // empty' 2>/dev/null)"
cwd="$(printf '%s' "$input" | jq -r '.cwd // empty' 2>/dev/null)"
project_name="$(basename "${cwd:-unknown}")"

# --- Unattended overnight run: nobody is there to answer, so a notification means the
# run is stuck (waiting on a permission prompt or on input). Journal it for the morning
# report instead of alerting a sleeping person.
if [[ "${CLAUDE_OVERNIGHT:-}" == "1" ]]; then
  export CLAUDE_PROJECT_DIR="${CLAUDE_PROJECT_DIR:-${cwd:-.}}"
  if [[ -f "$CLAUDE_PROJECT_DIR/.claude/hooks/lib/run-journal.sh" ]]; then
    source "${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/lib/run-journal.sh"
    journal_init "$input"
    journal notification stuck "Claude Code waited on a human${ntype:+ ($ntype)}: $message"
  fi
  exit 0
fi

# --- Desktop notification (macOS) ---
# Text goes in as arguments, never spliced into the AppleScript source: a quote in the message
# would otherwise break the script, and a crafted one could run AppleScript (do shell script …).
if command -v osascript >/dev/null 2>&1; then
  osascript -e 'on run argv' -e 'display notification (item 1 of argv) with title (item 2 of argv)' -e 'end run' \
    "$message" "Claude Code — $project_name" >/dev/null 2>&1 || true
fi

# --- Optional Slack alert, only if a webhook URL is configured ---
if [[ -n "${CLAUDE_NOTIFICATION_SLACK_WEBHOOK:-}" ]]; then
  jq -n --arg text "*Claude Code — ${project_name}*: ${message}" '{text: $text}' \
    | curl -fsS -X POST -H 'Content-Type: application/json' -d @- \
        "${CLAUDE_NOTIFICATION_SLACK_WEBHOOK}" >/dev/null 2>&1 || true
fi

exit 0
```

Rather than branching on *why* the notification fired (needs a permission decision vs. idle vs. task complete), the script just relays `message` verbatim — Claude Code already writes a self-describing string for each case, so there's no separate structured "reason" field this script needs to parse to be useful. `osascript` is used over a third-party tool like `terminal-notifier` specifically because it ships with macOS already, so there's nothing to install; `terminal-notifier` is a reasonable upgrade later if click-to-focus or a custom sound is ever wanted.

### The Slack webhook, if used

This is a **separate credential from the Slack MCP connector** Claude uses conversationally in this vault — that connector lets Claude *call* Slack as a tool during a session; a hook script runs outside that tool-calling loop entirely, as a plain shell process, so it needs its own way to reach Slack. A Slack Incoming Webhook (Slack App settings → Incoming Webhooks → Add New Webhook to Workspace) gives a single POST-able URL scoped to one channel — that's what `CLAUDE_NOTIFICATION_SLACK_WEBHOOK` should hold.

Set it as a real environment variable in the shell profile (`~/.zshrc`), not inside `.claude/settings.json` — a personal Slack webhook URL posting to your own channel isn't something to check into a shared, team-visible settings file, the same reasoning [[Protected File Guard Hook - Java]]'s Notes give for a personal override belonging in `.claude/settings.local.json` rather than the shared config.

## Usage

Since this is a personal alerting preference rather than a team-wide requirement, register it in `.claude/settings.local.json` (gitignored) rather than the shared `.claude/settings.json`:

```json
{
  "hooks": {
    "Notification": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/notification-alert.sh",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

No `matcher` key — `Notification` isn't tool-scoped, so per [[Hook]] omitting it just means every notification fires this hook, which is the point.

## Notes

- **Purely observational — there's genuinely nothing to return here.** Per [[Hook]]'s events table, `Notification` can't block, and it isn't one of the events (`UserPromptSubmit`, `SessionStart`) whose plain-text stdout gets injected into context either. Exit code and stdout are both irrelevant beyond "did the side effect fire" — this script's entire job is the `osascript`/`curl` calls, not anything it returns.
- **Keep this personal, not shared.** A desktop-notification preference is fine to share; a Slack webhook posting into your own channel isn't something to force on a teammate who clones the same repo. `.claude/settings.local.json` over `.claude/settings.json`, same call [[Protected File Guard Hook - Java]] makes for a personal override.
- **Can get noisy on a long unattended run.** If a session ends up idle-waiting or asking permission repeatedly in a short span, this fires every single time with no de-duplication. A simple debounce — a timestamp file, skip firing again within some window (say 60s) of the last alert — is a cheap addition if that turns out to matter in practice; the script above doesn't build it in, to keep the common case simple.
- **The message is passed to `osascript` as an argument** (`on run argv`), not pasted into the AppleScript source. The earlier version built the script by string interpolation, so a `"` in the message broke the alert and a crafted message could run AppleScript, including `do shell script`. (Fixed 2026-10-01.)
- **`osascript`/`curl` failures are swallowed on purpose (`|| true`).** A machine without `osascript` (this is a macOS-specific script) or a bad/missing webhook URL shouldn't turn a best-effort alert into a hook error Claude Code has to report — better to silently fail to notify than to make noise about the notifier itself failing.
- **Overnight runs don't alert anyone.** With `CLAUDE_OVERNIGHT=1` (set by the launcher in [[Overnight Autonomous Run Playbook]]), the hook journals the notification as a `stuck` event (with its `notification_type`, e.g. `permission_prompt` or `idle_prompt`) instead of pinging the desktop or Slack. In a properly configured unattended run (see that playbook's permission setup) no permission prompt should ever appear, so a `stuck` entry in the morning report means the setup has a gap to fix, not that something needed a decision. The morning Slack summary from [[Overnight Autonomous Run Playbook]] replaces the per-event pings.
