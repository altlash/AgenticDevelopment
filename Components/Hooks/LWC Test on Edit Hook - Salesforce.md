---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: hook
language: Salesforce
status: stub
related:
  - "[[Hook]]"
  - "[[Test on Edit Hook - TypeScript]]"
  - "[[LWC Format & Lint Hook - Salesforce]]"
summary: "A port of the TypeScript test-on-edit hook for Lightning Web Components: runs sfdx-lwc-jest with --findRelatedTests for the edited component file, flagging only fresh green-to-red transitions."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A port of the TypeScript test-on-edit hook for Lightning Web Components: runs sfdx-lwc-jest with --findRelatedTests for the edited component file, flagging only fresh green-to-red transitions.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**. Finish it the way the other hooks were built: a script tested in a throwaway SFDX project, never-ask behavior under [[Overnight Mode Hook]], then set `status: built`.

## Build brief

- **Event and matcher:** `PostToolUse` on `**/lwc/**` edits.
- **Purpose:** LWC Jest tests are the one Salesforce test layer that runs locally, so they can give per-edit feedback the way Java and TypeScript tests do.
- **Core behaviors:**
  - `sfdx-lwc-jest -- --findRelatedTests <file>`; reuse the pass/fail cache from [[Test on Edit Hook - Java]] so an intentional red phase isn't flagged.
  - Expect Jest mocks for `@salesforce/apex/*` imports and `lightning/*` base components; report a missing mock as a setup problem, not a test failure.
- **Where it fits:** Lower priority, same as the LWC lint hook.
- **Lineage:** Port of [[Test on Edit Hook - TypeScript]].
- **Open questions:**
  - Does the project's repo have LWC Jest set up at all?
