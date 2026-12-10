---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: hook
language: Salesforce
status: stub
related:
  - "[[Hook]]"
  - "[[Systematic Debugging Skill]]"
  - "[[Apex Testing Skill - Salesforce]]"
summary: "A hook on sf apex get log and sf apex tail log that saves the raw Apex debug log to a file and gives Claude a short summary instead: exceptions, governor-limit usage, SOQL and DML counts and the slowest units, so a multi-megabyte log never floods the context window."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A hook on sf apex get log and sf apex tail log that saves the raw Apex debug log to a file and gives Claude a short summary instead: exceptions, governor-limit usage, SOQL and DML counts and the slowest units, so a multi-megabyte log never floods the context window.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**. Finish it the way the other hooks were built: a script tested in a throwaway SFDX project, never-ask behavior under [[Overnight Mode Hook]], then set `status: built`.

## Build brief

- **Event and matcher:** `PreToolUse` on `Bash` (rewrite the command through `updatedInput`), since a `PostToolUse` hook is too late: by then the raw output is already in context.
- **Purpose:** Debug logs are huge and repetitive, and only a few lines matter.
- **Core behaviors:**
  - Rewrite the command to write the log to a file and pipe it through a summarizer script.
  - Summary: exceptions with line numbers, LIMIT_USAGE lines near the limits, SOQL and DML counts, the slowest code units, and the path to the full log.
  - Optional agent-hook mode (a small model reads the log) for logs the script can't summarize.
- **Where it fits:** Integration debugging: the Java client's call shows up as one transaction in a log full of triggers and flows.
- **Lineage:** Original. Prior art: the Haiku agent hook for debug-log analysis in Jaganpro/sf-skills.
- **Open questions:**
  - Script-only, or script plus agent hook?
  - Rewriting the command is invisible to Claude unless the hook says so; how should it say so?
