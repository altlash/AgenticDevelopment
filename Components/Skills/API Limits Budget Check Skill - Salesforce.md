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
  - "[[Cloud Cost Check Skill]]"
  - "[[Integration Pattern Selection Skill - Salesforce]]"
  - "[[Java Client Skill - Salesforce]]"
summary: "Estimates what an integration uses of the org's limits before it ships: daily API request allocation, concurrent long-running requests, Bulk API job and batch limits, Platform Event publish and delivery allocations, and storage. Gives a low, likely and high daily figure against the org's real limits, and what to monitor (the /limits resource and the Sforce-Limit-Info header)."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Estimates what an integration uses of the org's limits before it ships: daily API request allocation, concurrent long-running requests, Bulk API job and batch limits, Platform Event publish and delivery allocations, and storage. Gives a low, likely and high daily figure against the org's real limits, and what to monitor (the /limits resource and the Sforce-Limit-Info header).

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**; finish it with *Finishing a skill note* in [[Skill]].

## Build brief

- **Lifecycle phase:** design
- **Purpose:** Salesforce's 'bill' is its limits: an integration that exhausts the daily API allocation stops every other integration in the org too.
- **When it should trigger:** A new integration or a volume change; [[Integration Pattern Selection Skill - Salesforce]] calls it.
- **Inputs:** Expected volumes and frequencies, the API mechanism, the org's edition and current usage (`sf limits api display`).
- **Output:** A budget table with assumptions, headroom, top drivers, cheaper options (Composite, Collections, Bulk, events) and alarms to set.
- **Core behaviors:**
  - Reads current limits from the org or asks for them; never quotes limits from memory without a docs link.
  - Counts calls per record per sync, including retries and auth calls.
  - Same output shape as [[Cloud Cost Check Skill]].
- **Lineage:** Original; format from [[Cloud Cost Check Skill]].
- **Open questions:**
  - Will other integrations share the same org allocation?
