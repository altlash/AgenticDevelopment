---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: hook
language: Salesforce
status: stub
related:
  - "[[Hook]]"
  - "[[Org Target Guard Hook - Salesforce]]"
  - "[[Destructive Command Guard Hook]]"
  - "[[Metadata Change Impact Skill - Salesforce]]"
  - "[[Migration Safety Skill]]"
summary: "A PreToolUse hook that catches metadata deletions and data-losing changes before they ship: destructiveChanges manifests, the pre/post destructive-changes deploy flags, deleted field or object metadata files and field type changes that lose data. Deleting a field in an org deletes its data."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A PreToolUse hook that catches metadata deletions and data-losing changes before they ship: destructiveChanges manifests, the pre/post destructive-changes deploy flags, deleted field or object metadata files and field type changes that lose data. Deleting a field in an org deletes its data.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**. Finish it the way the other hooks were built: a script tested in a throwaway SFDX project, never-ask behavior under [[Overnight Mode Hook]], then set `status: built`.

## Build brief

- **Event and matcher:** `PreToolUse` on `Edit|MultiEdit|Write` (manifests and `*-meta.xml`) and `Bash` (`sf project deploy start`, `git rm`, `rm`).
- **Purpose:** Salesforce has no migration scripts: the metadata is the schema. A deleted `*.field-meta.xml` that gets deployed with source tracking, or a `destructiveChanges.xml`, removes the field and its data from the org. This is the Salesforce counterpart of [[Migration Safety Skill]]'s concerns, enforced instead of advised.
- **Core behaviors:**
  - Flag writes to `destructiveChanges*.xml` and deploys using `--pre-destructive-changes`, `--post-destructive-changes` or `--purge-on-delete`.
  - Flag deletions of `*.field-meta.xml`, `*.object-meta.xml`, `*.recordType-meta.xml` and other data-bearing metadata.
  - Warn on field edits that can lose data: type changes (text to picklist, number precision down), length decreases, removing picklist values that records still use.
  - Policy: deny when the target org resolves to production (shared resolver with [[Org Target Guard Hook - Salesforce]]); journal and allow elsewhere; point Claude at [[Metadata Change Impact Skill - Salesforce]].
- **Where it fits:** Admins and developers on the Salesforce team change metadata in parallel; the Java client depends on fields that a deletion would break silently.
- **Lineage:** Original.
- **Open questions:**
  - Should data-losing field type changes block at Stop rather than warn per edit?
  - How do field deletions flow through the team's release tool (DevOps Center, Copado, Gearset)?
