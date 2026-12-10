---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: hook
language: Salesforce
status: stub
related:
  - "[[Hook]]"
  - "[[Format & Lint Hook - TypeScript (Prettier + ESLint)]]"
  - "[[LWC Test on Edit Hook - Salesforce]]"
  - "[[Frontend Design Skill]]"
summary: "A port of the Prettier + ESLint TypeScript hook for Lightning Web Components: Prettier, then ESLint with @salesforce/eslint-config-lwc, on the one edited file under lwc/."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A port of the Prettier + ESLint TypeScript hook for Lightning Web Components: Prettier, then ESLint with @salesforce/eslint-config-lwc, on the one edited file under lwc/.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**. Finish it the way the other hooks were built: a script tested in a throwaway SFDX project, never-ask behavior under [[Overnight Mode Hook]], then set `status: built`.

## Build brief

- **Event and matcher:** `PostToolUse`, matcher `Edit|MultiEdit|Write`, filtered to `**/lwc/**/*.{js,html,css}`.
- **Purpose:** Same job as [[Format & Lint Hook - TypeScript (Prettier + ESLint)]] for the Salesforce UI layer.
- **Core behaviors:**
  - Prettier (including the HTML templates), then ESLint with `@salesforce/eslint-config-lwc` and `@lwc/eslint-plugin-lwc`, report-only.
  - Optionally the SLDS linter for styling-hook and SLDS 2 issues.
- **Where it fits:** Lower priority: LWC work will mostly sit with the team's Salesforce developers.
- **Lineage:** Port of the TypeScript hook.
- **Open questions:**
  - Are there Aura components still in the org? Out of scope, or a separate hook?
  - Include the SLDS linter?
