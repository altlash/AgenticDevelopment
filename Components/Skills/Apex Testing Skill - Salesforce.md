---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: skill
language: Salesforce
status: stub
phase: testing
origin: adapt
wave: 4
upstream: "Jaganpro/sf-skills (archived; active development moved to forcedotcom/afv-library), sf-testing skill"
license: "MIT (confirm when building)"
related:
  - "[[Skill]]"
  - "[[Apex Authoring Skill - Salesforce]]"
  - "[[Test-Driven Development Skill]]"
  - "[[Deploy Validate Gate Hook - Salesforce]]"
  - "[[Test Gap Analysis Skill]]"
summary: "Writes and runs Apex tests that prove behavior rather than chase the 75% coverage line: a test data factory, @TestSetup, Test.startTest and stopTest around the action, HttpCalloutMock for callouts, bulk (200-record) cases and real assertions with the Assert class."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Writes and runs Apex tests that prove behavior rather than chase the 75% coverage line: a test data factory, @TestSetup, Test.startTest and stopTest around the action, HttpCalloutMock for callouts, bulk (200-record) cases and real assertions with the Assert class.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**; finish it with *Finishing a skill note* in [[Skill]].

## Build brief

- **Lifecycle phase:** testing
- **Purpose:** Coverage is required to deploy, so teams write tests that only cover lines. This skill makes the tests mean something.
- **When it should trigger:** Adding or changing Apex; a deploy fails on coverage; reviewing test classes.
- **Inputs:** The class under test, the project's test data factory, a scratch org or dev sandbox to run in.
- **Output:** Test classes, the run result (`sf apex run test`), per-class coverage and the gaps that matter.
- **Core behaviors:**
  - No `SeeAllData=true`.
  - Bulk, single-record and negative paths; runs as a restricted user with `System.runAs` where sharing matters.
  - Callout tests use `HttpCalloutMock` or `StaticResourceCalloutMock`, never real endpoints.
  - Says plainly when coverage is reached without meaningful assertions.
- **Where it fits:** Pairs with [[Deploy Validate Gate Hook - Salesforce]].
- **Lineage:** Adapt the community sf-testing skill; check whether afv-library has a newer equivalent first.
- **Open questions:**
  - Does Apex TDD live here or in [[Test-Driven Development Skill]]?
