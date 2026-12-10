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
upstream: "forcedotcom/afv-library, authoring-apex skill (described on the Salesforce Developers blog, 2026-05)"
license: "Apache-2.0"
related:
  - "[[Skill]]"
  - "[[Apex Testing Skill - Salesforce]]"
  - "[[Apex Format & Lint Hook - Salesforce]]"
  - "[[Apex Compile Check Hook - Salesforce]]"
  - "[[Code Review Skill]]"
summary: "Writes Apex that is bulk-safe, stays inside governor limits and enforces CRUD, FLS and sharing, following the project's own trigger framework and layering. Adapted from Salesforce's official authoring-apex skill."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Writes Apex that is bulk-safe, stays inside governor limits and enforces CRUD, FLS and sharing, following the project's own trigger framework and layering. Adapted from Salesforce's official authoring-apex skill.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**; finish it with *Finishing a skill note* in [[Skill]].

## Build brief

- **Lifecycle phase:** implementation
- **Purpose:** Make Claude's Apex look like a senior Salesforce developer wrote it, not a Java developer.
- **When it should trigger:** Writing or changing Apex classes, triggers, Apex REST endpoints, callouts, Queueable or Batch jobs.
- **Inputs:** The project's conventions (from [[Convention Extractor Skill]]), existing trigger handlers and selectors, the org's API version.
- **Output:** Apex and its tests, checked by Code Analyzer and a validation deploy.
- **Core behaviors:**
  - No SOQL or DML in loops; collections and maps throughout.
  - `with sharing` or `inherited sharing` by default; `WITH USER_MODE` or `AccessLevel.USER_MODE` for queries and DML unless a reason is written down.
  - One trigger per object through the project's handler framework.
  - Chooses async (Queueable, Batch, future, Platform Event) deliberately and says why.
  - Phase order from the upstream skill: discover conventions, author, run Code Analyzer and tests, report.
- **Lineage:** Adapt afv-library's authoring-apex; record every change under *Diff from upstream*.
- **Open questions:**
  - Fetch the upstream SKILL.md (robots.txt blocked the web fetch; use git clone) and confirm the license file.
  - Does the team use fflib or its own framework?
