---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: skill
language: Salesforce
status: stub
phase: design
origin: new
wave: 4
upstream: "none - original skill"
license: "n/a (original)"
related:
  - "[[Skill]]"
  - "[[Destructive Metadata Guard Hook - Salesforce]]"
  - "[[Migration Safety Skill]]"
  - "[[Org Schema Contract Snapshot Skill - Salesforce]]"
  - "[[Cross-Repo Contract Change Skill]]"
summary: "Answers 'what uses this?' before a field, object, picklist value or Apex class is renamed, retyped or deleted, using the Tooling API's MetadataComponentDependency plus a code search of Apex, Flows, LWC and the Java client, and reports what would break."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Answers 'what uses this?' before a field, object, picklist value or Apex class is renamed, retyped or deleted, using the Tooling API's MetadataComponentDependency plus a code search of Apex, Flows, LWC and the Java client, and reports what would break.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**; finish it with *Finishing a skill note* in [[Skill]].

## Build brief

- **Lifecycle phase:** design
- **Purpose:** Salesforce's equivalent of a migration safety review: the dependency API knows most of the org, a search of source covers what it misses, and the Java client is invisible to both unless it is searched too.
- **When it should trigger:** Before changing or removing metadata; when [[Destructive Metadata Guard Hook - Salesforce]] fires.
- **Inputs:** The component to change, read-only org access, the SFDX repo and the Java integration repo.
- **Output:** A list of dependents (org metadata, source files, Java code, reports and dashboards), a risk rating and a safe sequence (deprecate, migrate data, remove).
- **Core behaviors:**
  - States the known gaps of MetadataComponentDependency (dynamic references, some metadata types) and covers them with text search.
  - Always searches the Java client for the API name.
  - Proposes expand-then-contract changes, the same pattern as [[Migration Safety Skill]].
- **Where it fits:** Protects the Java client from org changes made by other people.
- **Lineage:** Original.
- **Open questions:**
  - Is MetadataComponentDependency enabled and complete enough in the project's org?
