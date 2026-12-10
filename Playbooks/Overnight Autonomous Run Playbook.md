---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
related:
  - "[[Overnight Mode Hook]]"
  - "[[Hook]]"
  - "[[Destructive Command Guard Hook]]"
  - "[[Test Gate Hook - TypeScript]]"
  - "[[Test Gate Hook - Java]]"
  - "[[GraphQL Schema Check Hook - GraphQL]]"
  - "[[Notification Hook]]"
  - "[[Tool Use Audit Log Hook]]"
  - "[[Auto-Commit Checkpoint Hook]]"
appliesTo: "Any repo using this vault's hook set (Java or TypeScript/React Native), run unattended on a Mac overnight"
summary: "Set up requirements during the day; a launchd job runs one headless Claude session per requirement overnight on a fresh branch on your Mac, with every hook set to never ask. In the morning an Obsidian report note (linked from the daily note) and a Slack summary list what was done, what gave up, and what needs you."
updated: 2026-10-02
tags:
  - type/agentic-playbook
  - agentic-dev
---

> [!summary]
> **Day:** write requirement files into the repo's queue. **Night (11 p.m.):** launchd starts `overnight-run.sh` on your Mac. It creates a fresh `overnight/<date>` branch, records what's already failing, then runs one headless `claude -p` session per requirement with every hook in never-ask mode. **Morning:** a report note in `Agentic Development/Overnight Reports/` (shown in that day's daily note) and a Slack message with the headline numbers and anything that needs you.

## TODO

Salesforce follow-ups added 2026-10-02, rolled up on the index note.

- [ ] Salesforce variant: one scratch org per requirement from a pool created in the daytime checklist, [[Deploy Validate Gate Hook - Salesforce]] in place of the local test gate for Apex, and never an authenticated production org on the Mac running overnight.

## How a night works

```text
23:00  launchd ─► caffeinate ─► overnight-run.sh <repo>
         │  refuses to start on a dirty working tree (your uncommitted work is never mixed in)
         │  git fetch · new branch overnight/<run-id> from origin/main
         │  install deps (frozen lockfile) · test-gate.sh --baseline   ← what's already red
         │
         ├─ for each .claude/overnight/queue/*.md (sorted):
         │     claude -p "<requirement>" --permission-mode bypassPermissions --max-turns 150
         │        SessionStart: overnight rules (never ask; journal instead)
         │        every hook: block/allow/warn → run journal (never waits on a human)
         │        Stop gates: retry while progressing, give up → journal "gave-up"
         │     leftover changes → WIP commit · report section · queue file → done/
         │     (re-baseline if a gate gave up, so the next requirement isn't blocked by it)
         │
         └─ push the branch · morning report → Obsidian note + Slack
```

The pieces that make this hands-off are in [[Overnight Mode Hook]]: the run journal, the journal CLI, the Stop-gate policy, the overnight rules, and self-protection. This playbook is the setup and daily routine around them.

## Decisions baked in (2026-09-29)

| Question | Decision | Where it lives |
|---|---|---|
| Destructive commands that used to *ask* | **Allowed for everything that isn't production**, and logged. Production and irreversible commands are denied and logged. | [[Destructive Command Guard Hook]] |
| A Stop gate that can't get to green | **Baseline + retry, then report.** Failures that existed before the run never block. New ones block while Claude is making progress. It gives up after 3 blocks, or 1 attempt with no changes, and goes to the top of the report. | [[Overnight Mode Hook]] `stop-gate.sh`, both Test Gates, the GraphQL gate |
| Where the report goes | **Obsidian vault note + Slack message** | `morning-report.sh` |
| Where it runs | **Your Mac**, so native iOS/Android builds can run overnight. Only on-device *feel* checks wait for the morning. | [[Native Rebuild Reminder Hook - React Native]] |

## One-time setup checklist

- [.] **Claude Code CLI on the Mac, logged in.** Running `claude -p "say hi"` in Terminal should work without any prompt. The launchd job runs as you (a LaunchAgent), so it uses the same login.
- [.] **Hooks in the repo.** Copy `.claude/hooks/**` (every script from this vault's hook notes) and `.claude/overnight/` (the two scripts below). Commit them on `main`.
- [.] **`.claude/settings.json`**: the overnight-ready file below. For a Java repo, swap in the Java hook entries (format/lint, test-on-edit, protected-file guard, dependency scan) and the Java `test-gate.sh`.
- [.] **`.gitignore`**: `.claude/hooks/state/`
- [.] **Each JS workspace has `typecheck` and `test` scripts**, plus `test:int` where integration tests exist (see [[Test Gate Hook - TypeScript]]).
- [.] **Personal settings file**, `~/.config/claude-overnight.env`. It's never committed, and the launcher reads it:
  ```bash
  OVERNIGHT_VAULT_DIR="/path/to/your/notes-folder"
  OVERNIGHT_VAULT_NAME="My Notes"
  CLAUDE_NOTIFICATION_SLACK_WEBHOOK="https://hooks.slack.com/services/…"   # your own channel / DM
  OVERNIGHT_MAX_TURNS=150      # per requirement
  GATE_MAX_BLOCKS=3            # Stop-gate attempts before giving up
  ```
- [.] **The launchd job**: save the plist below as `~/Library/LaunchAgents/com.example.overnight.my-project.plist`, then run `launchctl load ~/Library/LaunchAgents/com.example.overnight.my-project.plist`. Use one plist per repo.
- [.] **Keep the Mac available at night.** Leave it plugged in with the lid open. In System Settings → Battery → Options, turn on "Prevent automatic sleeping on power adapter when the display is off". Optionally, wake it for the run with `sudo pmset repeat wakeorpoweron MTWRFSU 22:55:00`. `caffeinate` in the plist keeps it awake for exactly as long as the run lasts.
- [.] **Dry run in the daytime.** Queue one small requirement plus one that deliberately runs `npm publish --dry-run` and then `npm publish`, and start it by hand:
  ```bash
  CLAUDE_OVERNIGHT_RUN_ID=dryrun ./.claude/overnight/overnight-run.sh "$PWD"
  ```
  **Check that the report shows the real `npm publish` under 🛑 Blocked by hooks.** That confirms the hooks enforce under `bypassPermissions` on this Mac and this Claude Code version.

## Daytime checklist (each day)

- [.] Write one file per requirement into `.claude/overnight/queue/`, named `NN-slug.md` (they run in name order). Use the template below. **Acceptance criteria and "decisions already made" are what keep Claude from having to guess overnight.**
- [.] Commit or stash your own work before you stop. The launcher refuses to run on a dirty tree, and that shows up as a 🙋 item rather than a mess.
- [.] Keep production publish steps out of package scripts that Claude might run (see [[Destructive Command Guard Hook]]'s note on script wrappers).

Requirement template (`.claude/overnight/requirement-template.md`):

```markdown
# <Short title — becomes the commit prefix and the report heading>

## Goal
One or two sentences: what should exist tomorrow morning that doesn't today, and why.

## Context
- Where it lives: apps/mobile/src/canvas/…, apps/api/src/…
- Related notes / tickets / prior decisions:
- Constraints (performance, Pencil vs finger, offline, iPad only, …):

## Acceptance criteria
- [ ] Observable behavior 1
- [ ] Observable behavior 2
- [ ] Tests: which unit tests should exist or pass

## Decisions already made
- Things Claude should NOT decide again (library choice, naming, API shape).

## Out of scope tonight
- What NOT to touch, so the night stays focused.

## If you get stuck
- Acceptable fallback (e.g. "ship it behind a feature flag", "stub the RevenueCat call").
```

## Morning checklist

- [.] Open today's daily note. The 🌙 Overnight section links the report, or open it from the Slack message.
- [.] **🙋 Needs you** first: credentials, product decisions, requested breaking API changes, and on-device checks (gesture feel, Apple Pencil, rendering).
- [.] **⚠️ Needs attention**: gates that gave up, requirements that ran out of turns, and "stuck" notifications (which point to a gap in the setup, not a decision).
- [.] Review the branch (`git log --oneline origin/main..overnight/<run-id>`, `git diff origin/main...overnight/<run-id>`). Then merge it, open a PR from it, or delete it. Each requirement's commits are prefixed `overnight: <title>`.
- [.] Anything half-done? Re-queue it with a sharper requirement file (the done copy is in `.claude/overnight/done/`).

## The scripts

### `overnight-run.sh`: the launcher

```bash
#!/usr/bin/env bash
# .claude/overnight/overnight-run.sh <project-dir>
# Started by launchd at night. One fresh branch, one headless Claude session per
# queued requirement, then the morning report. Never waits on a human.
set -uo pipefail

proj_dir="$(cd "${1:?usage: overnight-run.sh <project-dir>}" && pwd)" || exit 1
cd "$proj_dir" || exit 1
export CLAUDE_PROJECT_DIR="$proj_dir" CLAUDE_OVERNIGHT=1
export CLAUDE_OVERNIGHT_RUN_ID="${CLAUDE_OVERNIGHT_RUN_ID:-$(date +%Y-%m-%d)-$(basename "$proj_dir")}"
# The report is dated for the morning you read it (a run starting at 23:00 is "tomorrow's").
export OVERNIGHT_REPORT_DATE="${OVERNIGHT_REPORT_DATE:-$(date -v+8H +%Y-%m-%d 2>/dev/null || date -d '+8 hours' +%Y-%m-%d)}"
export PATH="/opt/homebrew/bin:/usr/local/bin:$HOME/.local/bin:$PATH"   # launchd starts with a bare PATH
# Personal settings live outside the repo: Slack webhook, vault path, limits.
# shellcheck disable=SC1091
[[ -f "$HOME/.config/claude-overnight.env" ]] && set -a && source "$HOME/.config/claude-overnight.env" && set +a

source .claude/hooks/lib/run-journal.sh
source .claude/hooks/lib/detect-package-manager.sh 2>/dev/null || true
queue="$proj_dir/.claude/overnight/queue"; done_dir="$proj_dir/.claude/overnight/done"
logs="$proj_dir/.claude/hooks/state/overnight/$CLAUDE_OVERNIGHT_RUN_ID"
mkdir -p "$queue" "$done_dir" "$logs"
exec >> "$logs/launcher.log" 2>&1
echo "== $(date) starting $CLAUDE_OVERNIGHT_RUN_ID"

finalize() { bash "$proj_dir/.claude/overnight/morning-report.sh" --finalize; }
trap finalize EXIT

if ! command -v claude >/dev/null 2>&1; then
  journal launcher needs-you "The claude CLI isn't on PATH for launchd ($PATH); nothing ran."
  exit 0
fi

reqs=$(find "$queue" -maxdepth 1 -name '*.md' | sort)
if [[ -z "$reqs" ]]; then
  journal launcher note "Queue was empty; nothing to do."
  exit 0
fi

# --- 1. Never mix in your own uncommitted work ---
if [[ -n "$(git status --porcelain --untracked-files=no)" ]]; then
  journal launcher needs-you "Run skipped: the working tree had uncommitted changes at start. Commit or stash them before tonight's run."
  exit 0
fi

# --- 2. Fresh branch off the shared branch ---
git fetch --quiet origin 2>/dev/null || journal launcher warning "git fetch failed; branching from the local copy of main."
base=""
for ref in origin/main origin/master main master; do
  git rev-parse --verify -q "$ref" >/dev/null && { base="$ref"; break; }
done
export CLAUDE_OVERNIGHT_BRANCH="overnight/$CLAUDE_OVERNIGHT_RUN_ID"
git switch -q -c "$CLAUDE_OVERNIGHT_BRANCH" "$base" 2>/dev/null || git switch -q "$CLAUDE_OVERNIGHT_BRANCH" || {
  journal launcher needs-you "Couldn't create or switch to $CLAUDE_OVERNIGHT_BRANCH; run skipped."; exit 0; }

# --- 3. Dependencies, then a baseline of what's already failing ---
install_deps() {
  [[ -f package.json ]] || return 0
  case "$(detect_package_manager "$proj_dir" 2>/dev/null)" in
    pnpm) pnpm install --frozen-lockfile ;;
    yarn) [[ "$(yarn_flavor "$proj_dir")" == berry ]] && yarn install --immutable || yarn install --frozen-lockfile ;;
    bun)  bun install --frozen-lockfile ;;
    npm)  npm ci ;;
  esac
}
install_deps >> "$logs/install.log" 2>&1 || journal launcher warning "Dependency install failed (see $logs/install.log); gates may report failures that aren't Claude's."
baseline() { [[ -x .claude/hooks/test-gate.sh ]] && bash .claude/hooks/test-gate.sh --baseline >> "$logs/baseline.log" 2>&1; }
baseline

# --- 4. One headless session per requirement ---
for req in $reqs; do
  id="$(basename "$req" .md)"
  export CLAUDE_OVERNIGHT_REQ="$id"
  CLAUDE_OVERNIGHT_REQ_TITLE="$(grep -m1 -E '^# ' "$req" | sed 's/^# *//')"; export CLAUDE_OVERNIGHT_REQ_TITLE="${CLAUDE_OVERNIGHT_REQ_TITLE:-$id}"
  CLAUDE_OVERNIGHT_REQ_START_SHA="$(git rev-parse HEAD)"; export CLAUDE_OVERNIGHT_REQ_START_SHA
  echo "== $(date) requirement $id: $CLAUDE_OVERNIGHT_REQ_TITLE"

  prompt="You are implementing one requirement during an unattended overnight run (the SessionStart context lists the rules).

Requirement file: .claude/overnight/queue/$id.md
---
$(cat "$req")
---
Implement it completely, with tests. Commit your work on this branch as you go."

  claude -p "$prompt" \
    --permission-mode bypassPermissions \
    --max-turns "${OVERNIGHT_MAX_TURNS:-150}" \
    --output-format json \
    > "$logs/$id.json" 2> "$logs/$id.err"
  echo "   claude exited $?"

  # Anything left uncommitted is kept, as a clearly labelled WIP commit, so nothing is
  # lost and the next requirement starts from a clean tree.
  if [[ -n "$(git status --porcelain)" ]]; then
    git add -A && git commit -q -m "overnight: WIP — $CLAUDE_OVERNIGHT_REQ_TITLE (left uncommitted at session end)"
    journal launcher note "Committed leftover uncommitted work as a WIP commit."
  fi

  bash .claude/overnight/morning-report.sh --section "$id" "$logs/$id.json"
  mv "$req" "$done_dir/$OVERNIGHT_REPORT_DATE-$id.md"

  # If this requirement gave up, its failures would block every later one: re-baseline.
  if jq -e --arg r "$id" 'select(.requirement == $r and .kind == "gave-up")' "$(journal_file)" >/dev/null 2>&1; then
    baseline
  fi
done

# --- 5. Back the branch up (never main; Destructive Command Guard only governs Claude) ---
if [[ "${OVERNIGHT_PUSH:-1}" == "1" ]]; then
  git push -q -u origin "$CLAUDE_OVERNIGHT_BRANCH" 2>/dev/null || journal launcher warning "Couldn't push $CLAUDE_OVERNIGHT_BRANCH; it's only on this Mac."
fi
echo "== $(date) done"
```

### `morning-report.sh`: per-requirement sections and the final note + Slack post

Each requirement's section is built from four sources:

- `claude -p --output-format json`: Claude's final summary, the subtype (`success` or `error_max_turns`), the turn count, and the cost;
- the git log since that requirement started;
- `git diff --shortstat`;
- that requirement's journal entries, grouped by kind.

The final note has `type/overnight-report` frontmatter (`date`, `project`, `branch`, `requirements`, `done`, `attention`, `needsYou`, `summary`) with counts, so Dataview can query it.

```bash
#!/usr/bin/env bash
# .claude/overnight/morning-report.sh --section <req-id> <claude-json-log>
#                                     --finalize
# Called by overnight-run.sh (not a hook). --section appends one requirement's
# outcome after its session ends; --finalize assembles the night's Obsidian note
# and posts the Slack summary. Both read the run journal the hooks wrote.
set -uo pipefail

proj_dir="${CLAUDE_PROJECT_DIR:?}"
run="${CLAUDE_OVERNIGHT_RUN_ID:?}"
source "$proj_dir/.claude/hooks/lib/run-journal.sh"
jfile=$(journal_file)
work="$proj_dir/.claude/hooks/state/overnight/$run"; mkdir -p "$work"
sections="$work/sections.md"; status_file="$work/status.tsv"
touch "$jfile" "$sections" "$status_file"

# journal lines for one requirement (or all) and kind(s), as "- [hook] message"
entries() {  # $1 = requirement ('' = all), $2 = kinds regex
  jq -r --arg r "$1" --arg k "$2" '
    select(($r == "" or .requirement == $r) and (.kind | test("^(" + $k + ")$")))
    | "- " + (if $r == "" and .requirement != "" then "**" + .requirement + "** " else "" end)
      + "[" + .hook + "] " + (.message | gsub("\n"; " ") | .[0:400])' "$jfile" 2>/dev/null
}

if [[ "${1:-}" == "--section" ]]; then
  req="$2"; log="${3:-}"
  title="${CLAUDE_OVERNIGHT_REQ_TITLE:-$req}"
  start="${CLAUDE_OVERNIGHT_REQ_START_SHA:-HEAD}"
  commits=$(git -C "$proj_dir" log --reverse --format='- `%h` %s' "$start"..HEAD 2>/dev/null)
  n_commits=$(echo -n "$commits" | grep -c . || true)
  stat=$(git -C "$proj_dir" diff --shortstat "$start" HEAD 2>/dev/null | sed 's/^ //')
  result=""; subtype=""; turns=""; cost=""
  if jq -e . "$log" >/dev/null 2>&1; then
    result=$(jq -r '.result // empty' "$log"); subtype=$(jq -r '.subtype // empty' "$log")
    turns=$(jq -r '.num_turns // empty' "$log"); cost=$(jq -r '.total_cost_usd // empty' "$log")
  fi
  gave_up=$(entries "$req" 'gave-up|stuck')
  if [[ -z "$subtype" ]]; then icon="⛔"; outcome="Session failed to run (no result from claude -p; see $log)"
  elif [[ "$subtype" == error_max_turns ]]; then icon="⏱"; outcome="Ran out of turns"
  elif [[ -n "$gave_up" ]]; then icon="⚠️"; outcome="Finished with a gate that gave up"
  elif (( n_commits == 0 )); then icon="➖"; outcome="No changes committed"
  else icon="✅"; outcome="Done"
  fi
  printf '%s\t%s\t%s\n' "$req" "$icon" "$title" >> "$status_file"
  {
    echo "### $icon $title"
    meta="$outcome · $n_commits commit(s)${stat:+ · $stat}${turns:+ · $turns turns}"
    [[ -n "$cost" ]] && meta+=" · \$$(printf '%.2f' "$cost")"
    echo "**$meta** · requirement \`$req\`"
    echo
    if [[ -n "$result" ]]; then
      echo "> [!summary]- Claude's summary"
      echo "$result" | head -c 2500 | sed 's/^/> /'
      echo
    fi
    for pair in "needs-you|🙋 Needs you" "gave-up|stuck|⚠️ Gave up / stuck" "skipped|⏭ Skipped" "blocked|🛑 Blocked by hooks" "allowed-risky|☢️ Risky commands allowed (non-production)" "warning|⚡ Warnings" "note|done|📝 Notes"; do
      label="${pair##*|}"; kinds="${pair%|*}"
      items=$(entries "$req" "$kinds"); [[ -n "$items" ]] && { echo "**$label**"; echo "$items"; echo; }
    done
    [[ -n "$commits" ]] && { echo "**Commits**"; echo "$commits"; echo; }
  } >> "$sections"
  exit 0
fi

[[ "${1:-}" == "--finalize" ]] || { echo "usage: morning-report.sh --section <req> <log> | --finalize" >&2; exit 1; }

project="$(basename "$proj_dir")"
report_date="${OVERNIGHT_REPORT_DATE:-$(date +%Y-%m-%d)}"
branch="${CLAUDE_OVERNIGHT_BRANCH:-$(git -C "$proj_dir" branch --show-current)}"
total=$(grep -c . "$status_file" || true)
done_n=$(awk -F'\t' '$2=="✅"' "$status_file" | grep -c . || true)
gave_n=$(awk -F'\t' '$2!="✅" && $2!="➖"' "$status_file" | grep -c . || true)
needs=$(entries "" 'needs-you')
needs_n=$(echo -n "$needs" | grep -c . || true)
summary="$done_n of $total requirement(s) done, $gave_n need attention, $needs_n item(s) need you"
started=$(jq -r '.ts' "$jfile" 2>/dev/null | head -n1)

note=$(cat <<NOTE
---
date: $report_date
project: "$project"
branch: "$branch"
requirements: $total
done: $done_n
attention: $gave_n
needsYou: $needs_n
summary: "$summary"
tags:
  - type/overnight-report
  - agentic-dev
---

> [!summary]
> Overnight run on **$project**, branch \`$branch\` (started ${started:-?}, finished $(date -u +%Y-%m-%dT%H:%M:%SZ)). $summary.

## 🙋 Needs you
${needs:-_Nothing — no decisions or credentials were requested._}

## ⚠️ Needs attention
$(entries "" 'gave-up|stuck' || true)
$(awk -F'\t' '$2!="✅" && $2!="➖" {print "- " $2 " " $3}' "$status_file")
$( [[ "$gave_n" == 0 ]] && echo "_Every requirement finished cleanly._")

## Requirements
$(cat "$sections")

## Baseline (already broken before the run)
$(entries "" 'note' | grep -i 'baseline' || echo "_Nothing was failing at the start._")

## Morning checklist
- [ ] Review the branch: \`git log --oneline origin/main..$branch\` and \`git diff origin/main...$branch\`
- [ ] Deal with everything under 🙋 Needs you
- [ ] Merge, open a PR from, or delete \`$branch\`
NOTE
)

if [[ -n "${OVERNIGHT_VAULT_DIR:-}" && -d "$OVERNIGHT_VAULT_DIR" ]]; then
  rel_note="Agentic Development/Overnight Reports/$report_date $project.md"
  mkdir -p "$OVERNIGHT_VAULT_DIR/Agentic Development/Overnight Reports"
  printf '%s\n' "$note" > "$OVERNIGHT_VAULT_DIR/$rel_note"
  link="obsidian://open?vault=$(jq -rn --arg v "${OVERNIGHT_VAULT_NAME:-My Notes}" '$v|@uri')&file=$(jq -rn --arg f "${rel_note%.md}" '$f|@uri')"
else
  rel_note="$work/report.md"; printf '%s\n' "$note" > "$rel_note"; link="$rel_note"
  journal morning-report warning "OVERNIGHT_VAULT_DIR not set or missing; report written to $rel_note"
fi
echo "Report: $rel_note"

if [[ -n "${CLAUDE_NOTIFICATION_SLACK_WEBHOOK:-}" ]]; then
  top=$(echo "$needs" | head -n 5 | sed 's/^- /• /; s/\*\*//g')
  text="🌙 *Overnight run — $project* ($report_date)
✅ $done_n done · ⚠️ $gave_n need attention · 🙋 $needs_n need you${top:+
$top}
<$link|Open the report in Obsidian> · branch \`$branch\`"
  jq -n --arg t "$text" '{text: $t}' | curl -fsS -X POST -H 'Content-Type: application/json' -d @- \
    "$CLAUDE_NOTIFICATION_SLACK_WEBHOOK" >/dev/null 2>&1 || journal morning-report warning "Slack post failed."
fi
exit 0
```

### launchd plist

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<!-- ~/Library/LaunchAgents/com.example.overnight.my-project.plist
     A LaunchAgent (not a LaunchDaemon) so it runs as you, with your Keychain login for the claude CLI. -->
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.example.overnight.my-project</string>

  <!-- caffeinate keeps the Mac awake for exactly as long as the run lasts -->
  <key>ProgramArguments</key>
  <array>
    <string>/usr/bin/caffeinate</string>
    <string>-ims</string>
    <string>/bin/bash</string>
    <string>/Users/<you>/code/my-project/.claude/overnight/overnight-run.sh</string>
    <string>/Users/<you>/code/my-project</string>
  </array>

  <!-- 11:00 PM every night. If the Mac was asleep, launchd runs it at the next wake. -->
  <key>StartCalendarInterval</key>
  <dict>
    <key>Hour</key><integer>23</integer>
    <key>Minute</key><integer>0</integer>
  </dict>

  <key>StandardOutPath</key>
  <string>/Users/<you>/Library/Logs/claude-overnight.log</string>
  <key>StandardErrorPath</key>
  <string>/Users/<you>/Library/Logs/claude-overnight.log</string>
</dict>
</plist>
```

### `.claude/settings.json`: the overnight-ready hook set (TypeScript / React Native repo)

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/session-start-context.sh",
            "timeout": 10
          },
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/overnight-session-start.sh",
            "timeout": 10
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/destructive-command-guard.sh",
            "timeout": 10
          },
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/dependency-vuln-scan.sh pre",
            "timeout": 60
          }
        ]
      },
      {
        "matcher": "Read|Grep|Bash|mcp__.*",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/secret-guard-context-entry.sh",
            "timeout": 15
          }
        ]
      },
      {
        "matcher": "Edit|MultiEdit|Write|NotebookEdit",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/secret-guard-write.sh",
            "timeout": 10
          }
        ]
      },
      {
        "matcher": "Edit|MultiEdit|Write|NotebookEdit|Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/protected-file-guard-ts.sh",
            "timeout": 10
          },
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/overnight-guard.sh",
            "timeout": 10
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|MultiEdit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/format-and-lint-eslint.sh",
            "timeout": 60
          },
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/type-check.sh",
            "timeout": 120
          },
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/test-on-edit.sh",
            "timeout": 150
          },
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/graphql-schema-check.sh edit",
            "timeout": 180
          },
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/worklet-lint.sh",
            "timeout": 30
          }
        ]
      },
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/dependency-vuln-scan.sh post",
            "timeout": 60
          }
        ]
      },
      {
        "matcher": "Bash|Edit|MultiEdit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/native-rebuild-reminder.sh",
            "timeout": 15
          }
        ]
      },
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/audit-log.sh",
            "timeout": 10
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/test-gate.sh",
            "timeout": 300
          },
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/graphql-schema-check.sh gate",
            "timeout": 60
          },
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/auto-commit-checkpoint.sh",
            "timeout": 15
          },
          {
            "type": "agent",
            "timeout": 300,
            "prompt": "You review React Native canvas/gesture code (Reanimated, react-native-worklets, Gesture Handler, Skia) for UI-thread vs JS-thread mistakes before Claude finishes its turn. Hook input: $ARGUMENTS\n\n1. From the project root, run: bash .claude/hooks/worklet-review-scope.sh <session_id from the hook input> — if it prints nothing, respond {\"ok\": true} immediately. Otherwise its first line is base=<sha> and the rest are files.\n2. For each listed file, read it and `git diff <sha> -- <file>` (untracked files: the whole file is new). Judge ONLY the changed code against:\n   a. JS-thread work called from a worklet without scheduleOnRN (Reanimated 4) / runOnJS (Reanimated 3): state setters, navigation, network, RevenueCat/IAP calls, anything async.\n   b. Shared values read or written during React render instead of in useAnimatedStyle / useDerivedValue.\n   c. Large objects captured into worklets (whole sticker arrays, page documents, store objects) when only a few numbers are needed — every capture is copied to the UI thread.\n   d. Skia objects (paths, paints, images, runtime effects) created per render or per gesture frame when they could be memoized or derived.\n   e. Pinch + rotate + pan on the same sticker without simultaneous composition (useSimultaneousGestures / Gesture.Simultaneous), or competing gestures with no explicit exclusive/competing relationship.\n   f. Transform math: scale/rotation around the wrong origin, or a translate/rotate/scale order that makes a sticker drift while it is pinched or rotated.\n   g. useAnimatedReaction / useDerivedValue writing to a value it also reads (feedback loop).\n   h. Animations left running (no cancelAnimation) when a new gesture starts or the component unmounts.\n3. If nothing is a real bug or visible jank, respond {\"ok\": true}.\n4. Otherwise first run: bash .claude/hooks/worklet-review-scope.sh <session_id> --block <each flagged file path, space-separated, nothing else>. If it prints GIVE-UP, respond {\"ok\": true} (the shared retry policy has recorded the unresolved review for the maintainer). If it prints BLOCK, respond {\"ok\": false, \"reason\": \"<file:line — problem — concrete fix>\"} with at most 5 items, most severe first.\nDo not edit files yourself."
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
    ],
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

This uses the ESLint variant. For Biome, swap in `format-and-lint-biome.sh`. The `Stop` agent entry is [[Worklet Lint Hook - React Native]]'s review. Leave it out in repos without canvas code.

## Tested end-to-end (2026-09-29)

A throwaway monorepo with a bare git remote, a fake `claude` that behaved differently per requirement, and a fake Slack endpoint:

- **Req 1:** committed its work and requested an on-device check → ✅ in the report, 🙋 item in the report and in Slack.
- **Req 2:** ran out of turns with uncommitted changes → a labelled WIP commit, ⏱ in the report.
- **Req 3:** broke a test, the gate blocked, then gave up when the next attempt changed nothing → ⚠️ at the top of the report, then **re-baselined**, so it wouldn't block anything after it.
- **Pre-existing failure** in the mobile workspace at the start → listed under "Baseline", never blocked.
- **Branch pushed** to the remote. Queue files moved to `done/`. Obsidian note written, with a working `obsidian://` link in the Slack text.
- **A second night started on a dirty tree** → nothing ran, and a single 🙋 item said why.

What wasn't tested here: the real `claude` CLI under launchd on macOS, `caffeinate`/`pmset`, and bash 3.2. That's what the daytime dry run above is for.

## Notes

- **One session per requirement, on purpose.** Each requirement gets a fresh context: no carry-over confusion, and a clean attribution line in the report. The branch is shared, so later requirements build on earlier ones in queue order.
- **`bypassPermissions` + hooks is the permission model.** No permission prompt can appear, so nothing can stall. The hooks are the guardrails. [[Destructive Command Guard Hook]], both Protected File Guards, [[Secret & PII Exposure Guard Hook]], and the overnight guard all deny with exit 2 regardless of permission mode. If an organization policy disables bypass mode, fall back to `--permission-mode acceptEdits` plus an `--allowedTools` list. In print mode there's nobody to approve anything else, so anything unapproved is refused or stalls, and [[Notification Hook]] journals it as `stuck`.
- **The launcher does what Claude isn't allowed to:** creating the branch, WIP commits, moving queue files, pushing. Destructive Command Guard and the overnight guard only apply to Claude's own tool calls. The launcher never touches `main` and only pushes `overnight/*`.
- **Cost and time limits** are `OVERNIGHT_MAX_TURNS` per requirement, plus the gates' give-up rule. Every section shows turns and cost from `claude -p`'s JSON output, so an expensive night is visible the next morning.
- **Java repos** use the same launcher. `test-gate.sh --baseline` is the Java version from [[Test Gate Hook - Java]] (per-test-case baseline from JUnit XML). The dependency install step is skipped when there's no `package.json`; Maven or Gradle resolve dependencies during the baseline test run.
- **[[Auto-Commit Checkpoint Hook]] still runs**, but overnight it matters less. A headless session is mostly one long turn, so the real safety net is Claude's per-piece commits plus the launcher's end-of-session WIP commit.
- **[[Tool Use Audit Log Hook]]** keeps the full tool-by-tool trail in `.claude/audit.log` for the rare morning where the report isn't enough to tell what happened.
- **Next candidates**: a skill that turns a rough daytime idea into a requirement file (the template above); a `SubagentStop`-based reviewer for the IAP/entitlement code (the reviewer itself now exists: [[Purchases Reviewer Subagent - React Native]]; the hook wiring does not); and a weekly roll-up of overnight reports on the index note.
