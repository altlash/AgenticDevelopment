---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: hook
language: Salesforce
status: stub
related:
  - "[[Hook]]"
  - "[[Protected File Guard Hook - Java]]"
  - "[[Protected File Guard Hook - TypeScript]]"
  - "[[Secret & PII Exposure Guard Hook]]"
summary: "A PreToolUse hook that blocks hand edits to Salesforce files a tool or another party owns: .sf/ and .sfdx/ (auth and source tracking), managed-package namespaced components and package aliases in sfdx-project.json, and warns on Profile XML."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A PreToolUse hook that blocks hand edits to Salesforce files a tool or another party owns: .sf/ and .sfdx/ (auth and source tracking), managed-package namespaced components and package aliases in sfdx-project.json, and warns on Profile XML.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**. Finish it the way the other hooks were built: a script tested in a throwaway SFDX project, never-ask behavior under [[Overnight Mode Hook]], then set `status: built`.

## Build brief

- **Event and matcher:** `PreToolUse` on `Edit|MultiEdit|Write|NotebookEdit`, plus file writes made through Bash.
- **Purpose:** The Salesforce counterpart of the Java and TypeScript protected-file guards.
- **Core behaviors:**
  - Hard block `.sf/**` and `.sfdx/**` (they hold auth and source-tracking state).
  - Block components from installed managed packages (namespace prefix; list from `sf package installed list`), since they can't be changed in the org anyway.
  - Block hand edits to `packageAliases` in `sfdx-project.json`.
  - Warn but allow `*.profile-meta.xml`: partial retrieves overwrite permissions, and permission sets are the safer place.
- **Where it fits:** Generated and tool-owned state differs from the Java stack, so this needs its own list.
- **Lineage:** Port of [[Protected File Guard Hook - Java]].
- **Open questions:**
  - Are profiles kept in source on the project?
  - Which managed packages are installed?
