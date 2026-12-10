---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: skill
language: Salesforce
status: stub
phase: release
origin: new
wave: 4
upstream: "none - original skill"
license: "n/a (original)"
related:
  - "[[Skill]]"
  - "[[Release Readiness Skill]]"
  - "[[Deploy Validate Gate Hook - Salesforce]]"
  - "[[Permission Model Review Skill - Salesforce]]"
  - "[[Metadata Change Impact Skill - Salesforce]]"
summary: "Checks a Salesforce metadata release before it goes to production: the manifest or delta (sfdx-git-delta), destructive changes, the test level, a successful validation and quick-deploy window, permission-set changes, manual pre- and post-deploy steps, data loads and the sandbox promotion path."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Checks a Salesforce metadata release before it goes to production: the manifest or delta (sfdx-git-delta), destructive changes, the test level, a successful validation and quick-deploy window, permission-set changes, manual pre- and post-deploy steps, data loads and the sandbox promotion path.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**; finish it with *Finishing a skill note* in [[Skill]].

## Build brief

- **Lifecycle phase:** release
- **Purpose:** Salesforce releases fail for reasons a code release does not: missing permissions, manual steps nobody wrote down, a validation that expired.
- **When it should trigger:** Preparing a production or UAT deploy of Salesforce metadata.
- **Inputs:** The branch or manifest, the release tool in use (DevOps Center, Copado, Gearset or CLI), the validation result.
- **Output:** A go or no-go checklist with evidence, the manual steps in order and a rollback note.
- **Core behaviors:**
  - Never deploys; it reads results.
  - Lists manual steps (settings that are not metadata, data loads, user assignments) explicitly.
  - Sequences joint releases: metadata and permissions first, then the Java client.
- **Where it fits:** Extends [[Release Readiness Skill]], which stays the general one.
- **Lineage:** Original. Prior art: the sf-deploy skill in Jaganpro/sf-skills.
- **Open questions:**
  - Which release tool does the team use?
  - Is quick deploy (validate earlier, deploy within 10 days) part of their process?
