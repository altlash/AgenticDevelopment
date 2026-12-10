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
upstream: "none - original skill (reference: forcedotcom Pub/Sub API docs and the pozil/pub-sub-api-java-client sample)"
license: "n/a (original); check the sample's license before copying code"
related:
  - "[[Skill]]"
  - "[[Java Client Skill - Salesforce]]"
  - "[[Integration Pattern Selection Skill - Salesforce]]"
  - "[[Incident Triage and Runbook Skill]]"
summary: "Builds a Java consumer (and publisher) for the Salesforce Pub/Sub API: gRPC with flow control, Avro schema fetch and caching, replay-ID persistence so restarts resume where they stopped, gap and overflow events for Change Data Capture, at-least-once delivery with deduplication, and the 72-hour retention window."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Builds a Java consumer (and publisher) for the Salesforce Pub/Sub API: gRPC with flow control, Avro schema fetch and caching, replay-ID persistence so restarts resume where they stopped, gap and overflow events for Change Data Capture, at-least-once delivery with deduplication, and the 72-hour retention window.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**; finish it with *Finishing a skill note* in [[Skill]].

## Build brief

- **Lifecycle phase:** implementation
- **Purpose:** Event-driven integration is the right default when Salesforce is the source of change, but every one of these details causes data loss or duplicates if missed.
- **When it should trigger:** Subscribing to Platform Events or Change Data Capture from Java, or publishing Platform Events.
- **Inputs:** The channels and events, delivery guarantees needed, where replay IDs can be stored.
- **Output:** Consumer code, replay storage, a recovery runbook (what to do after more than 72 hours down) and tests.
- **Core behaviors:**
  - Stores the replay ID only after the event is processed.
  - Handles gap events by re-reading the record, not by trusting the event.
  - Treats every event as possibly delivered twice.
  - Watches the event delivery allocation.
- **Lineage:** Original.
- **Open questions:**
  - Platform Events, CDC or both?
  - Replay storage: database table, Redis, something else?
