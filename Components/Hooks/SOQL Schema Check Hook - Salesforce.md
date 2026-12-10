---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: hook
language: Salesforce
status: stub
related:
  - "[[Hook]]"
  - "[[SOQL and Data Model Skill - Salesforce]]"
  - "[[Org Schema Contract Snapshot Skill - Salesforce]]"
  - "[[Java Client Skill - Salesforce]]"
summary: "Checks the objects and fields in a SOQL query against a cached sObject describe before the query runs (sf data query) or after an edit to a .soql file, inline Apex SOQL or a Java query string, so a misspelled or deleted field shows up immediately instead of at deploy or runtime."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Checks the objects and fields in a SOQL query against a cached sObject describe before the query runs (sf data query) or after an edit to a .soql file, inline Apex SOQL or a Java query string, so a misspelled or deleted field shows up immediately instead of at deploy or runtime.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**. Finish it the way the other hooks were built: a script tested in a throwaway SFDX project, never-ask behavior under [[Overnight Mode Hook]], then set `status: built`.

## Build brief

- **Event and matcher:** `PreToolUse` on `sf data query`; `PostToolUse` on `*.soql`, `*.cls` and `*.java` edits.
- **Purpose:** Field names are the most common integration failure: the query compiles in Java, then fails at runtime with INVALID_FIELD.
- **Core behaviors:**
  - Cache `sf sobject describe --json` per org and object under `.claude/cache/` and share it with [[Org Schema Contract Snapshot Skill - Salesforce]].
  - Parse simple SELECT ... FROM queries (skip dynamic SOQL with a note).
  - Optionally call the Query Plan API (`query/?explain=`) and warn on non-selective queries against large objects, or queries with no WHERE or LIMIT.
- **Where it fits:** Directly protects the Java client.
- **Lineage:** Original. Prior art: the just-in-time describe validator and live query plan checks in Jaganpro/sf-skills and agentgill/sf-skills-public.
- **Open questions:**
  - Which org's describe is the reference (dev sandbox, or a production metadata retrieve)?
  - When does the cache expire?
