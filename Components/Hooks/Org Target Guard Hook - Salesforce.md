---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: hook
language: Salesforce
status: stub
related:
  - "[[Hook]]"
  - "[[Destructive Command Guard Hook]]"
  - "[[Destructive Metadata Guard Hook - Salesforce]]"
  - "[[Session Start Context Hook - Salesforce]]"
  - "[[Tool Use Audit Log Hook]]"
  - "[[Overnight Mode Hook]]"
summary: "A PreToolUse hook on Bash and Salesforce MCP tools that works out which org an sf command or MCP call targets, requires the org to be named explicitly on anything that changes data or metadata, and decides by org type: deny production, allow and journal shared sandboxes, pass scratch orgs. Never asks."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A PreToolUse hook on Bash and Salesforce MCP tools that works out which org an sf command or MCP call targets, requires the org to be named explicitly on anything that changes data or metadata, and decides by org type: deny production, allow and journal shared sandboxes, pass scratch orgs. Never asks.

> [!info] Status
> Stub created 2026-10-02 from the Salesforce research pass. It holds only a **Build brief**. Finish it the way the other hooks were built: a script tested in a throwaway SFDX project, never-ask behavior under [[Overnight Mode Hook]], then set `status: built`.

## Build brief

- **Event and matcher:** `PreToolUse`, matcher `Bash` (commands starting with `sf` or `sfdx`) plus the Salesforce DX MCP server's tools (`mcp__salesforce.*` or whatever name the server is registered under).
- **Purpose:** In Salesforce the org is shared, mutable state: other developers and admins work in the same sandboxes, and full-copy sandboxes hold real customer data. Pointing a command at the wrong org is the Salesforce equivalent of `rm -rf`, and the default org (`target-org` config) makes that easy to do by accident.
- **Core behaviors:**
  - **Explicit target required** on mutating commands (`sf project deploy start`, `sf data delete/upsert/import/update`, `sf data * bulk`, `sf apex run`, `sf org delete`, `sf package install`): a command that relies on the default org is denied with a message telling Claude to add `--target-org`.
  - **Resolve alias to org type** from a cached map built from `sf org list --json` (scratch flag, sandbox flag, instance URL), plus `SELECT IsSandbox FROM Organization` when the CLI output is ambiguous. **Unknown means production.**
  - **Policy (never asks, same as [[Destructive Command Guard Hook]]):** production is denied (exit 2); shared sandboxes are allowed and written to the run journal; scratch orgs pass silently. Read-only commands (retrieve, query, describe, list) pass but the target is logged.
  - **MCP calls** get the same check on their username or alias argument. The DX MCP server's own org allowlist (`--orgs`) is the second layer, not a replacement.
- **Lineage:** Original. Policy copied from [[Destructive Command Guard Hook]]. Prior art: the PreToolUse guardrails in agentgill/sf-skills-public (blocking dangerous DML) and the DX MCP server's org allowlist.
- **Open questions:**
  - How does the team name org aliases, and should any sandbox (UAT, full copy, staging) be treated as production?
  - Where does the alias cache refresh: here, or in [[Session Start Context Hook - Salesforce]]?
  - Share one org-resolver script with [[Destructive Metadata Guard Hook - Salesforce]] and [[Deploy Validate Gate Hook - Salesforce]]?
  - `sf` calls hidden inside npm or shell scripts: inspect the script, or deny unknown wrappers?
