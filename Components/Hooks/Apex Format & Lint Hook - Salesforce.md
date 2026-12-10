---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: hook
language: Salesforce
status: stub
related:
  - "[[Hook]]"
  - "[[Format & Lint Hook - Java]]"
  - "[[Apex Compile Check Hook - Salesforce]]"
  - "[[Apex Authoring Skill - Salesforce]]"
  - "[[Code Review Skill]]"
summary: "A single sequential PostToolUse hook on .cls and .trigger edits that runs Prettier with prettier-plugin-apex, then Salesforce Code Analyzer's PMD rules on just that file, and feeds the violations back to Claude."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A single sequential PostToolUse hook on .cls and .trigger edits that runs Prettier with prettier-plugin-apex, then Salesforce Code Analyzer's PMD rules on just that file, and feeds the violations back to Claude.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**. Finish it the way the other hooks were built: a script tested in a throwaway SFDX project, never-ask behavior under [[Overnight Mode Hook]], then set `status: built`.

## Build brief

- **Event and matcher:** `PostToolUse`, matcher `Edit|MultiEdit|Write`, filtered to `*.cls` and `*.trigger`.
- **Purpose:** Fast per-edit style and static-analysis feedback for Apex, the same job [[Format & Lint Hook - Java]] does for Java.
- **Core behaviors:**
  - One script, formatter first then linter, for the same reason as the Java hook (same-event hooks run in parallel with no ordering).
  - `npx prettier --write` with `prettier-plugin-apex`, using the repo's `.prettierrc` if present.
  - Code Analyzer v5 (`sf code-analyzer run`) with the PMD engine targeted at the one file; respect the project's `code-analyzer.yml`; report-only. Verify exact flags against the v5 docs when building.
  - Skip with a one-time notice when Prettier or Code Analyzer is missing; point at [[Project Setup Skill]].
- **Lineage:** Original. Prior art: the validator dispatchers in Jaganpro/sf-skills (MIT) and agentgill/sf-skills-public (Prettier + PMD per Apex edit).
- **Open questions:**
  - PMD rule set: Code Analyzer's Recommended, or the project's own?
  - Include the Regex engine (hardcoded IDs, trailing whitespace)?
  - JVM start time per edit: is Code Analyzer fast enough per file, or does PMD need to run directly?
