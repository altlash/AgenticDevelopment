---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: hook
language: Salesforce
status: stub
related:
  - "[[Hook]]"
  - "[[Java Client Skill - Salesforce]]"
  - "[[Session Start Context Hook - Salesforce]]"
  - "[[Library Docs Lookup Skill]]"
summary: "A hook that flags metadata apiVersion values that differ from sfdx-project.json's sourceApiVersion, deprecated sfdx-style commands, and hardcoded REST paths such as /services/data/vNN.0 in the Java client that are retired or close to it."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A hook that flags metadata apiVersion values that differ from sfdx-project.json's sourceApiVersion, deprecated sfdx-style commands, and hardcoded REST paths such as /services/data/vNN.0 in the Java client that are retired or close to it.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**. Finish it the way the other hooks were built: a script tested in a throwaway SFDX project, never-ask behavior under [[Overnight Mode Hook]], then set `status: built`.

## Build brief

- **Event and matcher:** `PostToolUse` on `*-meta.xml`, `*.java` and `application*.yml` edits; `PreToolUse` on `Bash` for old CLI commands.
- **Purpose:** Salesforce ships three releases a year and retires old API versions (versions 21 to 30 were retired in Summer '25; confirm against current release notes when building). Drift shows up as odd behavior long before it fails.
- **Core behaviors:**
  - Compare `<apiVersion>` in edited metadata with `sourceApiVersion`.
  - Find `/services/data/v(\d+)\.0` in Java and config files and compare it with a configurable floor.
  - Warn on `sfdx force:*` commands and suggest the `sf` v2 equivalent.
- **Where it fits:** Covers both sides of the integration in one hook.
- **Lineage:** Original. Prior art: the advisory PreToolUse hook in Jaganpro/sf-skills warning about sfdx deprecation and old API versions.
- **Open questions:**
  - Where does the version floor live: config file in the repo, or derived from the org?
