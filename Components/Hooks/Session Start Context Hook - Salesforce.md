---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: hook
language: Salesforce
status: stub
related:
  - "[[Hook]]"
  - "[[Session Start Context Hook - Java]]"
  - "[[Session Start Context Hook - TypeScript]]"
  - "[[Org Target Guard Hook - Salesforce]]"
summary: "A SessionStart hook that prints the default org alias and type, scratch-org expiry, sourceApiVersion, package directories and the sf CLI and Code Analyzer versions before Claude's first turn."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A SessionStart hook that prints the default org alias and type, scratch-org expiry, sourceApiVersion, package directories and the sf CLI and Code Analyzer versions before Claude's first turn.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**. Finish it the way the other hooks were built: a script tested in a throwaway SFDX project, never-ask behavior under [[Overnight Mode Hook]], then set `status: built`.

## Build brief

- **Event and matcher:** `SessionStart`.
- **Purpose:** Give Claude the org context before it runs anything, the way the Java and TypeScript session-start hooks give it the build tool and branch.
- **Core behaviors:**
  - Read `sf config get target-org --json`, `sf org display --json` (cached, with a short timeout) and `sfdx-project.json`.
  - Warn loudly when the default org is production, or a scratch org expires within two days.
  - Refresh the alias cache that [[Org Target Guard Hook - Salesforce]] uses.
  - In a repo holding both Java and Salesforce source, run next to [[Session Start Context Hook - Java]].
- **Where it fits:** Cheap, and it prevents the most common wrong-org mistake.
- **Lineage:** Port of the Java and TypeScript hooks.
- **Open questions:**
  - `sf org display` needs the network; what should print when it times out?
