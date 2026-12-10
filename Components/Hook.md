---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: hook
related:
  - "[[Format on Edit Hook - Java (google-java-format)]]"
  - "[[Format on Edit Hook - Java (jfmt)]]"
  - "[[Lint Feedback Hook - Java]]"
  - "[[Format & Lint Hook - Java]]"
  - "[[Protected File Guard Hook - Java]]"
  - "[[Destructive Command Guard Hook]]"
  - "[[Test Gate Hook - Java]]"
  - "[[Session Start Context Hook - Java]]"
  - "[[Tool Use Audit Log Hook]]"
  - "[[Secret & PII Exposure Guard Hook]]"
  - "[[Notification Hook]]"
  - "[[Dependency Vulnerability Scan Hook - Java]]"
  - "[[Auto-Commit Checkpoint Hook]]"
  - "[[Test on Edit Hook - Java]]"
  - "[[Overnight Mode Hook]]"
  - "[[Format & Lint Hook - TypeScript (Prettier + ESLint)]]"
  - "[[Format & Lint Hook - TypeScript (Biome)]]"
  - "[[Type Check Hook - TypeScript]]"
  - "[[Test on Edit Hook - TypeScript]]"
  - "[[Test Gate Hook - TypeScript]]"
  - "[[Session Start Context Hook - TypeScript]]"
  - "[[Protected File Guard Hook - TypeScript]]"
  - "[[Dependency Vulnerability Scan Hook - TypeScript]]"
  - "[[GraphQL Schema Check Hook - GraphQL]]"
  - "[[Native Rebuild Reminder Hook - React Native]]"
  - "[[Worklet Lint Hook - React Native]]"
  - "[[Org Target Guard Hook - Salesforce]]"
  - "[[Destructive Metadata Guard Hook - Salesforce]]"
  - "[[Apex Format & Lint Hook - Salesforce]]"
  - "[[Apex Compile Check Hook - Salesforce]]"
  - "[[LWC Format & Lint Hook - Salesforce]]"
  - "[[LWC Test on Edit Hook - Salesforce]]"
  - "[[Flow Scanner Hook - Salesforce]]"
  - "[[Deploy Validate Gate Hook - Salesforce]]"
  - "[[Protected File Guard Hook - Salesforce]]"
  - "[[Session Start Context Hook - Salesforce]]"
  - "[[API Version Drift Hook - Salesforce]]"
  - "[[SOQL Schema Check Hook - Salesforce]]"
  - "[[Debug Log Summarizer Hook - Salesforce]]"
summary: "Lifecycle callbacks that run a deterministic script around Claude Code's own actions (tool calls, session start/stop, prompts) — config schema, what a hook receives, and how it can block an action or inject context back into Claude."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **hook** is a script Claude Code runs automatically around a specific point in its own lifecycle — before/after a tool call, at session start/stop, when a prompt is submitted, etc. Hooks are how you get *deterministic, non-negotiable* behavior (formatting, test gates, guardrails) instead of relying on Claude remembering to do something every time.

## What it's for

Claude will usually do what a `CLAUDE.md` or a prompt asks — but "usually" isn't good enough for things that must happen every single time: reformatting a file after every edit, refusing to touch a migration file, or blocking a task from being marked done if the test suite is red. A hook turns that into ordinary code that runs whether or not Claude "remembers," and — depending on the event — can outright block an action rather than just suggest against it.

The specific hooks in [[Format on Edit Hook - Java (google-java-format)]] (and its configurable alternative, [[Format on Edit Hook - Java (jfmt)]]), [[Lint Feedback Hook - Java]] (the two combined, with a Checkstyle-alignment fix, in [[Format & Lint Hook - Java]]), [[Protected File Guard Hook - Java]], [[Destructive Command Guard Hook]], [[Test Gate Hook - Java]], [[Session Start Context Hook - Java]], [[Tool Use Audit Log Hook]], [[Secret & PII Exposure Guard Hook]], [[Notification Hook]], [[Dependency Vulnerability Scan Hook - Java]], [[Auto-Commit Checkpoint Hook]], and [[Test on Edit Hook - Java]] are concrete patterns built on the mechanics below — read this note first, then those for the actual scripts. The last of those, [[Test on Edit Hook - Java]], carried an open design question when it was first stubbed — telling an intentional TDD red-phase failure apart from a real regression — that's now resolved in its own Notes via a local pass/fail cache keyed on a fresh green-to-red transition, rather than a bare pass/fail check.

A second set, written on 2026-09-28 for a mobile stack (React Native + Node, both TypeScript, a schema-first GraphQL API, and Postgres/Redis on AWS), ports the Java patterns and adds hooks specific to that stack. All are now fully built out and tested: [[Session Start Context Hook - TypeScript]] (which also holds the shared `detect-package-manager.sh` helper), two interchangeable Format & Lint variants ([[Format & Lint Hook - TypeScript (Prettier + ESLint)]] and [[Format & Lint Hook - TypeScript (Biome)]]; register one), [[Type Check Hook - TypeScript]], [[Test on Edit Hook - TypeScript]], [[Test Gate Hook - TypeScript]], [[Protected File Guard Hook - TypeScript]], [[Dependency Vulnerability Scan Hook - TypeScript]], [[GraphQL Schema Check Hook - GraphQL]] (warn on edit, block at `Stop`), [[Native Rebuild Reminder Hook - React Native]] (remind only), and [[Worklet Lint Hook - React Native]] (AST checks per edit plus an `agent`-type review at `Stop`). Their suffixes follow the naming rule in CONTRIBUTING.md (*Note format*). [[Destructive Command Guard Hook]] now covers the same stack: it denies anything aimed at production, allows and logs other destructive commands, and passes local dev.

### Running hooks unattended

Every hook in this set is built to run with **nobody watching**, as in [[Overnight Autonomous Run Playbook]]:

- **No hook asks.** There's no `permissionDecision: "ask"` anywhere, because an ask stalls an unattended run until morning. Hooks deny, allow, or warn.
- **Hooks record their own outcomes.** Blocks, give-ups, risky-but-allowed commands, and requests for the maintainer all go to a run journal ([[Overnight Mode Hook]]), and from there into the morning report. None of it depends on Claude mentioning it.
- **Stop gates don't use `stop_hook_active`.** That flag lets Claude stop on the second attempt, so a gate built on it only blocks once. Gates use a shared retry/give-up policy instead: keep blocking while each attempt changes something, and give up (journaled) after a few blocks or an attempt with no change.

## Setup

### Where hooks live

Hooks are configured as JSON under a `"hooks"` key, in one of several files (checked in this precedence order):

| Scope | File | Notes |
|---|---|---|
| Global | `~/.claude/settings.json` | Applies to every project |
| Project (shared) | `.claude/settings.json` | Committed to the repo — team-wide |
| Project (local) | `.claude/settings.local.json` | Gitignored — personal overrides |
| Org-managed | managed policy settings | Set by an org admin |
| Plugin | `hooks/hooks.json` inside an installed plugin | Active while the plugin is enabled |
| Skill / subagent | frontmatter of the skill/subagent file | Session-scoped to that skill/subagent |

### Config shape

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/my-script.sh",
            "timeout": 60
          }
        ]
      }
    ]
  }
}
```

- **`matcher`** filters which tool/event fires this hook: an exact name or `|`-separated list (`Edit|Write`, case-sensitive), or a regex when it contains special characters (`mcp__.*`). Omit it to match everything for that event.
- **`type`** picks the handler: `command` (a shell script — the common case), `http` (POST the hook payload to a URL), `mcp_tool` (call an MCP tool directly — unavailable during `SessionStart`/`Setup`, before MCP servers connect), `prompt` (one cheap-model call returning `{"ok": true/false, "reason": "..."}`, 30s default timeout), or the experimental `agent` type (a real subagent with Read/Grep/Glob/Bash, up to 50 tool turns, 60s default timeout — the right choice when the decision needs actual judgment rather than a fixed script).
- Store scripts under `.claude/hooks/` in the repo and reference them with the `$CLAUDE_PROJECT_DIR` env var so the path is correct regardless of Claude's current working directory.
- Default timeout is 600s for `command`/`http`/`mcp_tool` hooks — generous, but a slow hook still blocks Claude's loop, so keep scripts fast (see Notes).

### Events worth knowing

The full list is large; these are the ones that matter for a dev workflow:

| Event | Fires | Can block? |
|---|---|---|
| `SessionStart` | Session begins/resumes/clears | No — but stdout text is added to context |
| `UserPromptSubmit` | Before each prompt is processed | Yes |
| `PreToolUse` | Before a tool call executes | Yes |
| `PostToolUse` | After a tool call succeeds | No — action already happened |
| `PostToolUseFailure` | After a tool call fails | No |
| `Notification` | Claude sends a notification — needs a permission decision, is idle waiting on input, a task completed, etc. | No — observational only |
| `Stop` | Claude finishes responding | Yes (with a retry cap — see Notes) |
| `SubagentStop` | A subagent finishes | Yes |
| `PreCompact` / `PostCompact` | Around context compaction | No |
| `SessionEnd` | The whole session terminates (not the same as `Stop`, which fires once per turn) | No |

Only a subset of events (`PreToolUse`, `UserPromptSubmit`, `Stop`/`SubagentStop`, a few others) can actually **block** — `PostToolUse` is feedback-only, since the action already happened by the time it fires. `Notification` and `SessionEnd` are two more that can't: both are purely observational, which is exactly what makes them a fit for things like a desktop/Slack alert (see [[Notification Hook]]) or a closing session summary, never for stopping or altering anything.

## Usage

### What a hook receives

Every hook gets JSON on **stdin**. Common fields: `session_id`, `cwd`, `hook_event_name`. Tool-related events add `tool_name` and `tool_input` (e.g. for `Edit`/`Write`, `tool_input.file_path`; for `Bash`, `tool_input.command`).

```json
{
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": { "command": "git push --force", "description": "..." },
  "cwd": "/path/to/project"
}
```

### How a hook responds

- **Exit code `0`** — proceed. Stdout is parsed as JSON if it's valid JSON; on a few events (`UserPromptSubmit`, `SessionStart`, `PostModelSwitch`) plain-text stdout is instead injected straight into Claude's context.
- **Exit code `2`** — **block** the action (only honored on blocking-capable events). The reason shown to Claude comes from stderr, or from a JSON payload's `permissionDecisionReason`.
- **Any other exit code** — treated as a non-blocking error if stdout isn't valid JSON; the action proceeds.

JSON output form (more control than a bare exit code):

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Migration files are immutable once applied.",
    "additionalContext": "Extra text to inject into Claude's context."
  }
}
```

`permissionDecision` is one of `allow` | `deny` | `ask` | `defer`. If several hooks fire on the same event, the most restrictive decision wins (`deny` beats `ask` beats `allow`), and their `additionalContext` values are concatenated.

## Notes

- **Hooks run with full user permissions.** Anything checked into `.claude/settings.json` runs unreviewed the moment the project loads — treat a hook script with the same scrutiny as a build script, and don't commit one that shells out to something you haven't read.
- **Scope hooks to what actually changed.** A `PostToolUse` hook that reformats or lints the *entire* project on every single edit will make Claude noticeably slower to work with. Read `tool_input.file_path` and act on just that file (or, for test gates, just the affected module).
- **`Stop` hooks have a block-cap.** If a `Stop` hook keeps returning "not done yet" without real progress, Claude Code overrides it after roughly 8 consecutive blocks rather than looping forever — don't rely on it as the *only* backstop for correctness.
- **`PostToolUse` can't undo anything.** By the time it fires, the edit/command already happened — it's for feedback (surface lint violations, log activity), not prevention. Use `PreToolUse` when the point is to stop something from happening at all.
- **Idempotency matters.** A hook may end up running more than once for the same state; prefer operations that are safe to repeat (a formatter is idempotent, a raw `rm` is not).
- **MCP-tool hooks aren't available at `SessionStart`/`Setup`** — the MCP servers haven't connected yet at that point in the lifecycle.
- **Hooks matched to the same event run in parallel, not in sequence.** Two separate entries (or two commands under one matcher) both firing on, say, `PostToolUse`/`Edit|Write` start from the same snapshot with no guaranteed order and no priority/sequencing lever between them. If "A must see B's result" actually matters, the fix is to consolidate both steps into one script rather than rely on registration order — see [[Format & Lint Hook - Java]] for the worked example.
