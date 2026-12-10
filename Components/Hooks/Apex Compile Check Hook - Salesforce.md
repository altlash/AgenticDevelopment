---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: hook
language: Salesforce
status: stub
related:
  - "[[Hook]]"
  - "[[Type Check Hook - TypeScript]]"
  - "[[Apex Format & Lint Hook - Salesforce]]"
  - "[[Deploy Validate Gate Hook - Salesforce]]"
summary: "A PostToolUse hook that gives Claude local compile feedback on Apex edits through the Apex language server, because Apex only truly compiles inside an org."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A PostToolUse hook that gives Claude local compile feedback on Apex edits through the Apex language server, because Apex only truly compiles inside an org.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**. Finish it the way the other hooks were built: a script tested in a throwaway SFDX project, never-ask behavior under [[Overnight Mode Hook]], then set `status: built`.

## Build brief

- **Event and matcher:** `PostToolUse` on `*.cls` and `*.trigger` edits.
- **Purpose:** There is no local `javac` for Apex. Without this, Claude finds a typo or wrong method signature only at deploy time, minutes later. The language server (the `apex-jorje-lsp.jar` used by the VS Code Salesforce extensions) gives diagnostics locally.
- **Core behaviors:**
  - Talk to the Apex language server and collect diagnostics for the edited file; report errors only, the same way [[Type Check Hook - TypeScript]] reports only errors this edit introduced.
  - The server only knows the org's schema through generated sObject definitions in `.sfdx/tools`; flag when those are stale (refresh from the org), since stale definitions cause false errors.
  - If the server is unavailable, say so once and rely on [[Deploy Validate Gate Hook - Salesforce]].
- **Where it fits:** Shortens the feedback loop that makes Apex work slower than Java work.
- **Lineage:** Original. Prior art: the LSP integration with up to three auto-fix attempts in Jaganpro/sf-skills and agentgill/sf-skills-public.
- **Open questions:**
  - Run the server headless per call, or keep a daemon?
  - Redistribution terms of the language server jar (it ships inside the VS Code extension).
  - Does Claude Code's own LSP plugin support make this a plugin instead of a hook?
