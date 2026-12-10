---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: skill
language: Salesforce
status: stub
phase: implementation
origin: new
wave: 3
upstream: "none - original skill"
license: "n/a (original)"
related:
  - "[[Skill]]"
  - "[[Repo Orientation Skill]]"
  - "[[Convention Extractor Skill]]"
  - "[[Metadata Change Impact Skill - Salesforce]]"
  - "[[Integration Pattern Selection Skill - Salesforce]]"
summary: "Builds a read-only map of a Salesforce project and its org: package directories, metadata by type, the trigger framework and an automation inventory per object (triggers, record-triggered Flows, validation rules, workflow and process leftovers), plus integrations already in place. The Salesforce counterpart of Repo Orientation."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Builds a read-only map of a Salesforce project and its org: package directories, metadata by type, the trigger framework and an automation inventory per object (triggers, record-triggered Flows, validation rules, workflow and process leftovers), plus integrations already in place. The Salesforce counterpart of Repo Orientation.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**; finish it with *Finishing a skill note* in [[Skill]].

## Build brief

- **Lifecycle phase:** implementation
- **Purpose:** Get a newcomer (or Claude) productive on an unfamiliar org, and above all show what fires when a record is saved, the thing that surprises integration code.
- **When it should trigger:** Joining a Salesforce project, opening an SFDX repo for the first time, or before designing an integration against an object.
- **Inputs:** The SFDX repo (`sfdx-project.json`, `force-app/`), read-only org access (describe and Tooling API queries), and any existing docs.
- **Output:** A one-to-two-page orientation document: layout, objects that matter, an automation-per-object table in order-of-execution order, existing integrations (connected apps, Named Credentials, Platform Events, Apex REST), test and deploy commands, questions for the team.
- **Core behaviors:**
  - Read-only: retrieve and query, never deploy.
  - Builds the automation inventory from metadata and Tooling API queries, and says which parts it could not see.
  - Separates what is in source control from what exists only in the org (metadata drift).
  - Hands Java-side orientation to [[Repo Orientation Skill]].
- **Lineage:** Original; structure borrowed from [[Repo Orientation Skill]].
- **Open questions:**
  - Is the whole org in source control, or only part of it?
  - Which org can be queried read-only on day one?
