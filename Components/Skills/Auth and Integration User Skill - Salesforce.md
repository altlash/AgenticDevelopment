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
upstream: "none - original skill (prior art: sf-connected-apps in Jaganpro/sf-skills)"
license: "n/a (original)"
related:
  - "[[Skill]]"
  - "[[Java Client Skill - Salesforce]]"
  - "[[Permission Model Review Skill - Salesforce]]"
  - "[[Lightweight Threat Model Skill]]"
  - "[[Secret & PII Exposure Guard Hook]]"
summary: "Sets up server-to-server authentication from a Java service to Salesforce: OAuth 2.0 JWT bearer or client-credentials flow, an External Client App or connected app with minimal scopes, a dedicated integration user (Salesforce Integration license, API-only permission set), certificate and key handling and rotation, token caching and refresh."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Sets up server-to-server authentication from a Java service to Salesforce: OAuth 2.0 JWT bearer or client-credentials flow, an External Client App or connected app with minimal scopes, a dedicated integration user (Salesforce Integration license, API-only permission set), certificate and key handling and rotation, token caching and refresh.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**; finish it with *Finishing a skill note* in [[Skill]].

## Build brief

- **Lifecycle phase:** design
- **Purpose:** Auth is where Salesforce integrations most often get stuck in week one, and where shortcuts (a person's login, broad scopes, keys in config) become security findings later.
- **When it should trigger:** A new Java-to-Salesforce integration; moving between sandboxes and production; rotating a certificate.
- **Inputs:** Which orgs (sandboxes and production use different login URLs), the secret store in use (AWS Secrets Manager, etc.), the objects the integration needs.
- **Output:** A setup checklist per org, the Java configuration (without secrets), the integration user's permission set and a rotation runbook.
- **Core behaviors:**
  - Never puts keys or tokens in the repo or in Claude's context.
  - Uses `test.salesforce.com` or the My Domain URL correctly per org type.
  - Caches the access token and handles `INVALID_SESSION_ID` with one re-auth, not a loop.
  - Least-privilege scopes and permission set.
- **Lineage:** Original; review the community sf-connected-apps skill for anything missed.
- **Open questions:**
  - Where does the team keep secrets?
  - External Client Apps or classic connected apps on the project?
