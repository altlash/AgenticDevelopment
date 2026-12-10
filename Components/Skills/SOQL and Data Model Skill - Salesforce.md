---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: skill
language: Salesforce
status: stub
phase: implementation
origin: adapt
wave: 4
upstream: "Jaganpro/sf-skills (archived; active development moved to forcedotcom/afv-library), sf-soql skill"
license: "MIT (confirm when building)"
related:
  - "[[Skill]]"
  - "[[SOQL Schema Check Hook - Salesforce]]"
  - "[[Bulk Data Load and Sync Skill - Salesforce]]"
  - "[[Java Client Skill - Salesforce]]"
summary: "Writes selective SOQL and reasons about the Salesforce data model: relationship queries, indexed and external ID fields, the Query Plan API, large-data-volume and data-skew risks, and how lookups versus master-detail affect sharing and deletes."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Writes selective SOQL and reasons about the Salesforce data model: relationship queries, indexed and external ID fields, the Query Plan API, large-data-volume and data-skew risks, and how lookups versus master-detail affect sharing and deletes.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**; finish it with *Finishing a skill note* in [[Skill]].

## Build brief

- **Lifecycle phase:** implementation
- **Purpose:** SOQL looks like SQL but behaves differently at scale; the Java client's queries are subject to the same selectivity rules.
- **When it should trigger:** Writing SOQL in Apex or Java; designing new objects or relationships; a query times out.
- **Inputs:** The object describes, record counts, the query.
- **Output:** The query, a selectivity note from the Query Plan API when an org is available, and data-model recommendations.
- **Core behaviors:**
  - Prefers indexed filters and external IDs.
  - Flags data skew (more than 10,000 children on one parent, or one owner).
  - Uses `queryMore` or `nextRecordsUrl` paging for large results instead of OFFSET.
- **Where it fits:** Shared by the Apex and Java sides.
- **Lineage:** Adapt the community sf-soql skill.
- **Open questions:**
  - Record counts for the main objects in the org.
