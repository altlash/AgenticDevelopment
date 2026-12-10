---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: skill
language: Salesforce
status: stub
phase: review
origin: adapt
wave: 4
upstream: "Jaganpro/sf-skills (archived; active development moved to forcedotcom/afv-library), sf-permissions skill"
license: "MIT (confirm when building)"
related:
  - "[[Skill]]"
  - "[[Auth and Integration User Skill - Salesforce]]"
  - "[[Lightweight Threat Model Skill]]"
  - "[[Release Readiness Skill - Salesforce]]"
summary: "Reviews the access a change needs and grants: org-wide defaults, sharing rules, permission sets and permission set groups, field-level security and object permissions. Catches the most common deploy miss, new fields with no permission-set entry, and over-broad integration-user access."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Reviews the access a change needs and grants: org-wide defaults, sharing rules, permission sets and permission set groups, field-level security and object permissions. Catches the most common deploy miss, new fields with no permission-set entry, and over-broad integration-user access.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**; finish it with *Finishing a skill note* in [[Skill]].

## Build brief

- **Lifecycle phase:** review
- **Purpose:** 'Works for the admin, fails for the integration user' is the classic Salesforce integration bug.
- **When it should trigger:** New objects or fields; a new integration or integration user; an access error in testing.
- **Inputs:** The changed metadata, permission sets in source, the integration user's assignments.
- **Output:** A table of what each persona (including the integration user) can see and do, and the permission-set changes needed.
- **Core behaviors:**
  - Prefers permission sets and groups over profiles.
  - Checks every new field has FLS in the right permission sets.
  - Least privilege for the integration user: only the objects and fields the Java client uses.
- **Lineage:** Adapt the community sf-permissions skill.
- **Open questions:**
  - Is the team on permission sets only, or still profile-based?
