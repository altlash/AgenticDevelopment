---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: skill
language: Salesforce
status: stub
phase: design
origin: adapt
wave: 4
upstream: "Jaganpro/sf-skills (archived; active development moved to forcedotcom/afv-library), sf-flow skill; also check forcedotcom/afv-library for a Flow skill"
license: "MIT (confirm when building); afv-library is Apache-2.0"
related:
  - "[[Skill]]"
  - "[[Flow Scanner Hook - Salesforce]]"
  - "[[Apex Authoring Skill - Salesforce]]"
  - "[[Org Orientation Skill - Salesforce]]"
  - "[[Design Review Skill]]"
summary: "Decides between a record-triggered Flow and Apex for a piece of automation, and reviews Flows for bulk safety, fault paths, before-save versus after-save choice, entry criteria and collisions with other automation on the same object."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Decides between a record-triggered Flow and Apex for a piece of automation, and reviews Flows for bulk safety, fault paths, before-save versus after-save choice, entry criteria and collisions with other automation on the same object.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**; finish it with *Finishing a skill note* in [[Skill]].

## Build brief

- **Lifecycle phase:** design
- **Purpose:** Most orgs mix declarative and code automation; integration bugs often come from a Flow nobody on the code side knew about.
- **When it should trigger:** New automation on an object; reviewing a Flow that touches an object the integration writes to.
- **Inputs:** The requirement, the object's automation inventory from [[Org Orientation Skill - Salesforce]], the Flow XML.
- **Output:** A recommendation (Flow or Apex, with reasons), or review findings with element names.
- **Core behaviors:**
  - Uses the team's own rule for Flow versus Apex if there is one.
  - Checks every DML and query element sits outside loops and has a fault path.
  - Checks entry criteria so the integration user's updates don't trigger work they shouldn't.
- **Lineage:** Adapt; compare community and official versions first.
- **Open questions:**
  - Does the team have a written Flow-versus-Apex standard?
