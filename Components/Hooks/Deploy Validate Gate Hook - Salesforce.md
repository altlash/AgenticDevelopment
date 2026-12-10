---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: hook
language: Salesforce
status: stub
related:
  - "[[Hook]]"
  - "[[Test Gate Hook - Java]]"
  - "[[Org Target Guard Hook - Salesforce]]"
  - "[[Apex Testing Skill - Salesforce]]"
  - "[[Overnight Mode Hook]]"
summary: "A Stop hook that runs a check-only deploy (sf project deploy validate) of the changed source against a scratch org or dev sandbox, with the tests that cover the change, and blocks on compile errors, failing tests or per-class coverage under 75%. The real compiler and test runner only exist in an org."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A Stop hook that runs a check-only deploy (sf project deploy validate) of the changed source against a scratch org or dev sandbox, with the tests that cover the change, and blocks on compile errors, failing tests or per-class coverage under 75%. The real compiler and test runner only exist in an org.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**. Finish it the way the other hooks were built: a script tested in a throwaway SFDX project, never-ask behavior under [[Overnight Mode Hook]], then set `status: built`.

## Build brief

- **Event and matcher:** `Stop` (and `SubagentStop`).
- **Purpose:** The Salesforce version of [[Test Gate Hook - Java]]. Apex compiles and tests only run inside an org, so the gate is a validation deploy, not a local build.
- **Core behaviors:**
  - Work out changed metadata from the git diff (sfdx-git-delta or a `--source-dir` list).
  - `sf project deploy validate --test-level RunSpecifiedTests --tests ...` with JSON output; parse compile errors, test failures and per-class coverage.
  - Use the baseline and retry policy from [[Test Gate Hook - Java]]: baseline existing failures, keep blocking while Claude makes progress, give up into the run journal.
  - Only target scratch or dev orgs, through the resolver shared with [[Org Target Guard Hook - Salesforce]]; never production.
- **Where it fits:** Without this, 'done' on Apex work means nothing was verified.
- **Lineage:** Original.
- **Open questions:**
  - Validate against a scratch-org pool or a dedicated dev sandbox?
  - Mapping classes to tests: naming convention, Apex test suites, or a coverage query?
  - Time per Stop: if it is several minutes, run only when Apex or metadata changed this turn.
