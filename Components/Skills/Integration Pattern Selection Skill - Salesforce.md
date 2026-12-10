---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: skill
language: Salesforce
status: stub
phase: design
origin: new
wave: 3
upstream: "none - original skill (draws on Salesforce's Integration Patterns and Practices guide)"
license: "n/a (original)"
related:
  - "[[Skill]]"
  - "[[API Limits Budget Check Skill - Salesforce]]"
  - "[[Java Client Skill - Salesforce]]"
  - "[[Pub-Sub and CDC Consumer Skill - Salesforce]]"
  - "[[Bulk Data Load and Sync Skill - Salesforce]]"
  - "[[Design Brainstorm Skill]]"
  - "[[Spike and Decision Record Skill]]"
summary: "Matches an integration requirement to Salesforce's integration patterns (request-reply, fire-and-forget, batch data sync, remote call-in, UI update from data changes, data virtualization) and then to the right mechanism: REST or Composite, sObject Collections, Bulk API 2.0, Pub/Sub API with Platform Events or Change Data Capture, Apex REST, or outbound callouts through Named Credentials. Ends in a decision record."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Matches an integration requirement to Salesforce's integration patterns (request-reply, fire-and-forget, batch data sync, remote call-in, UI update from data changes, data virtualization) and then to the right mechanism: REST or Composite, sObject Collections, Bulk API 2.0, Pub/Sub API with Platform Events or Change Data Capture, Apex REST, or outbound callouts through Named Credentials. Ends in a decision record.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**; finish it with *Finishing a skill note* in [[Skill]].

## Build brief

- **Lifecycle phase:** design
- **Purpose:** Most bad Salesforce integrations picked the wrong API for the volume or direction. This forces the choice to be made on purpose, with numbers.
- **When it should trigger:** Designing a new data flow between the Java system and Salesforce, or when an existing one hits limits.
- **Inputs:** Direction, volume and frequency, latency needs, which side is the system of record, error-handling expectations.
- **Output:** The chosen pattern and API with the alternatives rejected and why, the API-call budget (from [[API Limits Budget Check Skill - Salesforce]]) and a decision record.
- **Core behaviors:**
  - Asks for volume, direction and latency before recommending anything.
  - Considers which side owns the data, and how conflicts and deletes are handled.
  - Prefers events (Pub/Sub, CDC) over polling when Salesforce is the source.
  - Writes the decision with [[Spike and Decision Record Skill]].
- **Lineage:** Original.
- **Open questions:**
  - Is MuleSoft or another middleware in the picture on the project?
