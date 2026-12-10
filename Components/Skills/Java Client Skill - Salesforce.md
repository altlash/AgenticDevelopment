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
  - "[[Auth and Integration User Skill - Salesforce]]"
  - "[[Integration Pattern Selection Skill - Salesforce]]"
  - "[[Pub-Sub and CDC Consumer Skill - Salesforce]]"
  - "[[Bulk Data Load and Sync Skill - Salesforce]]"
  - "[[SOQL Schema Check Hook - Salesforce]]"
  - "[[API Version Drift Hook - Salesforce]]"
summary: "Implements Java (Spring) code that talks to Salesforce well: idempotent upserts by External ID, Composite and sObject Collections requests with allOrNone chosen on purpose and partial failures handled, retries with backoff on UNABLE_TO_LOCK_ROW and REQUEST_LIMIT_EXCEEDED, one re-auth on INVALID_SESSION_ID, Sforce-Limit-Info monitoring, a pinned API version, and tests with WireMock stubs recorded from real responses."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Implements Java (Spring) code that talks to Salesforce well: idempotent upserts by External ID, Composite and sObject Collections requests with allOrNone chosen on purpose and partial failures handled, retries with backoff on UNABLE_TO_LOCK_ROW and REQUEST_LIMIT_EXCEEDED, one re-auth on INVALID_SESSION_ID, Sforce-Limit-Info monitoring, a pinned API version, and tests with WireMock stubs recorded from real responses.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**; finish it with *Finishing a skill note* in [[Skill]].

## Build brief

- **Lifecycle phase:** implementation
- **Purpose:** The Java side of the integration is your code; this skill is the checklist of things Salesforce punishes.
- **When it should trigger:** Writing or changing Java code that calls Salesforce REST, Composite, Bulk or SOAP APIs.
- **Inputs:** The pattern decision, the object describes, the project's HTTP client conventions (RestClient, WebClient, Feign).
- **Output:** Client code, error mapping, configuration and tests.
- **Core behaviors:**
  - Chooses the library deliberately: plain REST client, Force.com WSC for SOAP, Apache Camel's Salesforce component, the Pub/Sub gRPC client; states why.
  - Every write is idempotent (External ID upsert or a dedupe key).
  - Maps Salesforce error codes to retryable versus permanent.
  - Logs the Salesforce record ID and request ID for every call; never logs PII or tokens.
  - Tests use recorded WireMock stubs; live-sandbox tests are tagged and opt-in.
- **Lineage:** Original.
- **Open questions:**
  - Spring Boot version and HTTP client in use on the project?
  - Is there an existing Salesforce client library in the codebase?
