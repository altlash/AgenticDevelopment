---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: hook
language: Salesforce
status: stub
related:
  - "[[Hook]]"
  - "[[Flow Design and Review Skill - Salesforce]]"
  - "[[Apex Format & Lint Hook - Salesforce]]"
summary: "A PostToolUse hook on .flow-meta.xml changes that runs Code Analyzer's Flow Scanner engine and reports missing fault paths, DML or queries inside loops, hardcoded IDs and other Flow design problems."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A PostToolUse hook on .flow-meta.xml changes that runs Code Analyzer's Flow Scanner engine and reports missing fault paths, DML or queries inside loops, hardcoded IDs and other Flow design problems.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**. Finish it the way the other hooks were built: a script tested in a throwaway SFDX project, never-ask behavior under [[Overnight Mode Hook]], then set `status: built`.

## Build brief

- **Event and matcher:** `PostToolUse` on `*.flow-meta.xml` edits, and on `sf project retrieve` commands whose output includes flows.
- **Purpose:** Flows are often built by admins in the UI and arrive in the repo through a retrieve, so the check has to run on retrieved files, not only on Claude's edits.
- **Core behaviors:**
  - Run the Flow engine of Code Analyzer v5 on the changed flow files; report new findings only.
  - Name the flow, the element and the rule, so the finding can go to whoever owns the flow.
- **Where it fits:** Automation collisions between Flows, triggers and the Java integration are a common source of integration bugs.
- **Lineage:** Original. Prior art: the Flow validators in Jaganpro/sf-skills.
- **Open questions:**
  - Runtime prerequisites of the Flow engine (it may need Python); verify when building.
  - Report findings on flows the team doesn't own, or only on flows changed in this branch?
