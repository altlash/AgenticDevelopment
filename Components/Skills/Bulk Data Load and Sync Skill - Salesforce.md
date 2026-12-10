---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: skill
language: Salesforce
status: stub
phase: implementation
origin: new
wave: 4
upstream: "none - original skill"
license: "n/a (original)"
related:
  - "[[Skill]]"
  - "[[Java Client Skill - Salesforce]]"
  - "[[SOQL and Data Model Skill - Salesforce]]"
  - "[[API Limits Budget Check Skill - Salesforce]]"
  - "[[Org Target Guard Hook - Salesforce]]"
summary: "Plans and runs large data loads and syncs with Bulk API 2.0: job lifecycle and polling, serial versus parallel and lock contention, ownership and parent skew, load order for related objects, bypassing automation during loads with a custom permission, External ID upserts and handling failed-record results."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Plans and runs large data loads and syncs with Bulk API 2.0: job lifecycle and polling, serial versus parallel and lock contention, ownership and parent skew, load order for related objects, bypassing automation during loads with a custom permission, External ID upserts and handling failed-record results.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**; finish it with *Finishing a skill note* in [[Skill]].

## Build brief

- **Lifecycle phase:** implementation
- **Purpose:** Large loads fail on locks, triggers and limits in ways small API calls never show.
- **When it should trigger:** An initial data migration, a nightly sync, or a backfill.
- **Inputs:** Volumes per object, relationships, automation on the target objects, the target org.
- **Output:** A load plan (order, mode, batch sizes, automation bypass, rollback), the Java or CLI implementation, and a reconciliation report.
- **Core behaviors:**
  - Never loads into an org that [[Org Target Guard Hook - Salesforce]] treats as production without a written plan and sign-off.
  - Loads parents before children using External IDs.
  - Reconciles counts and failed-record files after every job.
- **Lineage:** Original.
- **Open questions:**
  - Is there an initial migration in scope?
  - Is a custom-permission bypass for automation already in the org?
