---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: branch-guard
related: []
summary: PreToolUse hook that blocks file edits while on main/master, forcing a feature branch and a PR.
updated: 2026-10-03
tags:
  - type/agentic-component
  - agentic-dev
---
# Branch Guard Hook

**File:** `.claude/hooks/branch-guard.sh` (PreToolUse, matcher `Edit|MultiEdit|Write|NotebookEdit|Bash`, registered before the overnight guard).

## Rule
While the checkout is on a protected branch (`main`, `master`; override with `CLAUDE_PROTECTED_BRANCHES`), deny:
- Edit/Write/NotebookEdit of any tracked or untracked non-ignored file inside the repo.
- Bash commands that change files or history (redirects, `tee`, `sed -i`, `rm/mv/cp`, `git add/commit/merge/reset/pull`, `npm install`, ...).

Always allowed: `git switch`/`checkout`/`worktree add` (the way out), gitignored paths, files outside the repo, redirects to `/dev/null` or `/tmp`, detached HEAD, non-git folders. Fails closed without `jq`. Blocks are journaled.

## Workflow it enforces
1. `git switch -c <type>/<slug>` before the first change.
2. Commit on the branch.
3. When done and verified: push the branch, open a **draft** PR into `main` ([[PR Description Skill]]).
4. The owner merges. `destructive-command-guard` now also denies `gh pr merge`, `gh pr ready` and API merges, plus commit/push on main and force pushes.

Overnight runs are unchanged: the launcher creates `overnight/<run-id>`, and the owner opens the PR.
