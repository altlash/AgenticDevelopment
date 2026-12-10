---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: auto-commit-checkpoint
category: hook
related:
  - "[[Hook]]"
  - "[[Destructive Command Guard Hook]]"
summary: "A Stop hook that snapshots the working tree after every turn via git stash create + a dedicated refs/claude-checkpoints/ ref (never touching the working tree, index, or the maintainer's own git stash list), plus a plain-text log — so a bad turn is one git stash apply away from recoverable without cluttering commit history or colliding with manual stash usage."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **`Stop`** hook that runs `git stash create` after every turn — which snapshots the current index + working tree as a commit object **without touching the working tree, the index, or `git stash list`** — and points a dedicated `refs/claude-checkpoints/<branch>/<timestamp>` ref at it so the object survives garbage collection. A bad turn is one `git stash apply <hash>` away from recoverable, and the maintainer's own manual `git stash` usage never sees Claude's checkpoints mixed in.

## What it's for

[[Destructive Command Guard Hook]] stops the specific commands known to be catastrophic, but it's a denylist — "pattern-matching a shell string can't enumerate every way to express 'delete everything'" per its own Notes. This hook is the backstop underneath that: regardless of *what* went wrong in a turn — a bad edit, a command the guard didn't think to block, Claude going down the wrong path entirely — there's a snapshot of exactly where things stood right before that turn's `Stop`, and it costs nothing to have taken it.

The design goal that makes this more than "just commit a WIP snapshot to the branch" is **non-disruption**: the checkpoint has to exist without changing anything Claude or the maintainer would otherwise see. A plain `git commit -m "WIP"` on every `Stop` would work, but it litters real history with commits nobody wants to read later, and needs `--no-verify` to skip any commit hooks that expect real messages. `git stash create` solves this properly — per its own documentation it behaves like `git stash push` but **returns the object's hash and leaves the working tree, index, and `refs/stash` completely untouched**. Claude's very next turn sees exactly the same uncommitted state it had a moment ago; nothing was stashed away, reset, or committed anywhere visible.

## Setup

### Why a dedicated ref namespace instead of the normal stash list

`git stash create` only *creates* the object — it doesn't reference it anywhere, so left alone it's unreachable and eligible for garbage collection the moment `git gc` runs. The obvious fix is `git stash store`, but that puts it in the same `refs/stash` reflist the maintainer's own manual `git stash` commands use — meaning `git stash list`/`git stash pop` would start mixing Claude's automatic per-turn checkpoints in with the maintainer's own intentional stashes, and popping the wrong one becomes an easy mistake. Instead, this hook points its own ref at the object directly with `git update-ref`, under a namespace (`refs/claude-checkpoints/`) that never shows up in `git stash list`, `git branch`, or anywhere else the maintainer would normally be looking — it's reachable (so it survives GC) and fully inert until someone deliberately goes looking for it.

### The hook script

`.claude/hooks/auto-commit-checkpoint.sh`:

```bash
#!/usr/bin/env bash
# .claude/hooks/auto-commit-checkpoint.sh
set -uo pipefail

cat > /dev/null   # stdin isn't needed; read it so Claude Code's pipe doesn't block
proj_dir="${CLAUDE_PROJECT_DIR:-.}"

# Not a git repo at all — nothing to checkpoint.
git -C "$proj_dir" rev-parse --is-inside-work-tree >/dev/null 2>&1 || exit 0

# --show-current prints nothing (and still exits 0) on a detached HEAD.
branch="$(git -C "$proj_dir" branch --show-current 2>/dev/null)"
branch="${branch:-detached}"

# Snapshots the current index+worktree as a commit object without touching
# the working tree, the index, or the visible stash list. Prints nothing
# (empty stdout) if the tree is clean — nothing to checkpoint that turn.
hash="$(git -C "$proj_dir" stash create 2>/dev/null || true)"
[[ -z "$hash" ]] && exit 0

timestamp="$(date -u +"%Y%m%dT%H%M%SZ")"
# The hash suffix keeps two checkpoints taken in the same second (a blocked Stop re-fires
# quickly) from overwriting each other's ref and losing the first snapshot.
ref="refs/claude-checkpoints/${branch}/${timestamp}-${hash:0:12}"

# Deliberately update-ref, not `git stash store` — see Setup above on why
# this namespace stays separate from the maintainer's own stash usage.
git -C "$proj_dir" update-ref "$ref" "$hash" 2>/dev/null || exit 0   # no ref, no log line

log_file="${proj_dir}/.claude/checkpoints.log"
mkdir -p "$(dirname "$log_file")"
echo "${timestamp}  ${hash}  ${branch}  ${ref}" >> "$log_file"

exit 0
```

### Recovering a checkpoint

```bash
# See recent checkpoints (or read .claude/checkpoints.log directly)
git for-each-ref --sort=-committerdate --format='%(refname) %(objectname:short) %(committerdate:relative)' refs/claude-checkpoints/

# Reapply one on top of the current working tree
git stash apply <hash>

# Or check out its full state on a fresh branch, if the working tree has
# since moved on and applying directly would conflict
git stash branch claude-recovery-<name> <hash>
```

Both commands work on a raw commit hash from `git stash create`/`update-ref`, not just named `stash@{N}` entries — `git stash show`/`apply`/`pop`/`branch` all accept any commit-ish shaped like a stash entry, which is exactly what this hook produces.

### Pruning old checkpoints

Refs accumulate forever unless something removes them — there's no automatic expiry the way `refs/stash` itself has. A periodic manual (or scheduled) cleanup:

```bash
# Delete checkpoint refs older than 14 days
git for-each-ref --format='%(refname) %(committerdate:unix)' refs/claude-checkpoints/ | \
  while read -r ref ts; do
    (( $(date +%s) - ts > 14*86400 )) && git update-ref -d "$ref"
  done
```

## Usage

`.claude/settings.json`:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/auto-commit-checkpoint.sh",
            "timeout": 15
          }
        ]
      }
    ]
  }
}
```

If [[Test Gate Hook - Java]] is also registered on `Stop`, both fire in parallel per [[Hook]]'s same-event-races-in-parallel rule — but unlike [[Format & Lint Hook - Java]], there's no dependency between them worth enforcing an order for. This checkpoint should be taken *regardless* of whether the test suite is currently green or red — a red state right before Claude tries to fix something is exactly when a recovery point is most valuable, not less. Two independent `Stop` entries with no ordering guarantee is fine here, not a bug waiting to happen.

## Notes

- **Untracked files aren't captured.** `git stash create` only snapshots files git already knows about (tracked, modified, or staged) — as far as its documented options go, unlike `git stash push`, it has no `--include-untracked`/`-u` equivalent. A brand-new file Claude created this turn that was never `git add`ed is invisible to this checkpoint entirely. Fixing that would mean `git add -A` before the checkpoint, but that mutates the index — which changes what `git status`/Claude's own next `git diff` sees — trading away the "completely non-disruptive" property this design is built around. Treat this hook as protecting modifications to files git already knows about, not new files that haven't been staged even once.
- **Gitignore `.claude/checkpoints.log`.** It changes on every `Stop`, and the Stop gates' progress check ([[Overnight Mode Hook]]'s `tree_fingerprint`) counts untracked files. That check now skips `.claude/*.log` itself, but ignoring the log keeps it out of `git status` too.
- **Fixed 2026-10-01:** on a detached HEAD the old script built `refs/claude-checkpoints//<ts>`, which `update-ref` rejects, and still wrote a log line for it; and two checkpoints in the same second shared one ref, so the first snapshot lost its ref and could be garbage-collected. Refs are now `<branch or detached>/<timestamp>-<hash prefix>`, and a failed `update-ref` writes no log line.
- **This complements [[Destructive Command Guard Hook]], it doesn't compete with it.** That hook stops the specific known-catastrophic commands from running at all; this hook is the safety net underneath *everything else* — including a mistake neither hook's denylist thought to cover, or a command that's legitimately allowed but turns out to have been a bad idea in context.
- **Refs accumulate — plan for pruning**, same caution [[Tool Use Audit Log Hook]] gives about its own log file growing unbounded. Nothing in this hook expires an old checkpoint on its own; use the pruning snippet above periodically, or wire it into a scheduled task rather than letting `refs/claude-checkpoints/` grow for the life of the project.
- **A blocked `Stop` (e.g. from [[Test Gate Hook - Java]]) re-triggers this hook too**, since Claude's next stop attempt fires every registered `Stop` hook again — harmless, just an extra checkpoint object for effectively the same turn, not a bug to work around.
- **Never blocks.** This hook always exits `0`; it has no opinion on whether Claude should actually be allowed to stop, only on making sure the current state is recoverable regardless of the answer.
- **Overnight runs lean on commits instead.** A headless `claude -p` session is mostly one long turn, so `Stop`, and with it this checkpoint, fires only a handful of times per requirement. In [[Overnight Autonomous Run Playbook]] the real safety net is Claude's per-piece commits on the night's branch (the overnight rules tell it to commit as pieces finish) plus the launcher's end-of-session WIP commit. This hook stays registered as a cheap extra layer, and nothing about it needs a human.
