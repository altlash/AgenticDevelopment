---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: skill
language: Salesforce
status: stub
phase: testing
origin: new
wave: 3
upstream: "none - original skill"
license: "n/a (original)"
related:
  - "[[Skill]]"
  - "[[Contract Testing with Pact Skill]]"
  - "[[Cross-Repo Contract Change Skill]]"
  - "[[SOQL Schema Check Hook - Salesforce]]"
  - "[[Metadata Change Impact Skill - Salesforce]]"
  - "[[Java Client Skill - Salesforce]]"
summary: "Treats the Salesforce org's schema as a contract: records the describe results for the objects, fields, picklist values and Platform Event schemas the Java client depends on into a committed snapshot, and compares a live org against it to catch admin changes (renamed or deleted fields, new required fields, changed picklists, type changes) before they break the integration. Replaces Pact for the Salesforce side."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Treats the Salesforce org's schema as a contract: records the describe results for the objects, fields, picklist values and Platform Event schemas the Java client depends on into a committed snapshot, and compares a live org against it to catch admin changes (renamed or deleted fields, new required fields, changed picklists, type changes) before they break the integration. Replaces Pact for the Salesforce side.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**; finish it with *Finishing a skill note* in [[Skill]].

## Build brief

- **Lifecycle phase:** testing
- **Purpose:** Pact can't verify Salesforce as a provider, and admins change the org without touching any repo. This makes those changes visible.
- **When it should trigger:** Setting up an integration; before a release; on a schedule; when a field error shows up in the Java logs.
- **Inputs:** The list of objects and fields the Java client uses (derived from DTOs and queries), read-only org access.
- **Output:** A committed snapshot file per object, a diff report (breaking, risky, harmless) and the fields used in code but missing from the snapshot.
- **Core behaviors:**
  - Derives the field list from the Java code, then asks for confirmation.
  - Classifies differences by impact on the Java client.
  - Can run as a SessionStart or Stop check through the shared describe cache with [[SOQL Schema Check Hook - Salesforce]], or as a CI job.
- **Lineage:** Original.
- **Open questions:**
  - Which org is the reference: production metadata, or the integration sandbox?
  - Run on a schedule (scheduled task) or only in CI?
