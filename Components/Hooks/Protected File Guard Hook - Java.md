---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: protected-file-guard
category: hook
language: Java
related:
  - "[[Hook]]"
summary: "PreToolUse hook (Edit|MultiEdit|Write|NotebookEdit, plus file writes made through Bash) that hard-blocks edits to generated code, build lockfiles, and .git internals unconditionally, plus database migrations specifically once they're merged into main/master (checked via git, not just by path) across Maven and Gradle projects."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A `PreToolUse` hook on `Edit|MultiEdit|Write|NotebookEdit` and `Bash` (for commands that write a file: `>`, `tee`, `sed -i`, `cp`, `mv`, …) that hard-blocks edits to a fixed list of sensitive paths — generated code, build lockfiles, `.git/` internals — before they happen, unconditionally. Database migrations get a narrower, git-aware version of the same block: only once a migration file has actually reached `origin/main`/`origin/master` (the point where CI/CD typically runs it against dev) is it protected — a migration still being iterated on locally or on a feature branch stays freely editable. Exit code 2 stops the edit outright; there's nothing to undo afterward.

## TODO

Salesforce follow-ups added 2026-10-02, rolled up on the index note.

- [ ] Confirm generated Pub/Sub API gRPC stubs (from `pubsub_api.proto`) and Avro-generated classes are covered by the generated-code block (Maven `target/generated-sources`, Gradle `build/generated`), and block hand edits to the vendored `.proto` file.

## What it's for

Some categories of file damage are hard or impossible to cleanly undo, and are exactly the kind of thing that's easy to trigger by accident mid-edit:

- Hand-editing a database migration **that's already reached a shared environment** — the migration history and the actual schema disagree, and Liquibase/Flyway will refuse to proceed (a loud checksum-validation error, not silent corruption) until someone manually reconciles it.
- Hand-editing **generated code** that the next build silently overwrites — the fix looks like it worked until someone runs the build and it vanishes.
- Corrupting a **lockfile** that's supposed to pin exact dependency versions for reproducible builds.

**Migrations are the one item on this list where "recently touched" and "unsafe to touch" aren't the same thing.** A migration still being drafted — not yet merged into the shared branch — hasn't reached anything that matters yet, and hand-editing it a dozen times while it's still in flight is completely normal iterative work, not a mistake. The moment it merges into `main`/`master`, CI/CD typically runs it against a real (if shared/dev) database on the next pipeline run, and from that point on it's exactly as dangerous as any other applied migration. So this hook treats "on the shared branch" as the trigger, not "lives in the migrations folder."

None of these are "warn and let Claude decide" situations — they're should-never-happen situations. So this hook is a hard block, not a nudge. It relies on `PreToolUse` specifically (see [[Hook]] for the general event/blocking mechanics): the equivalent `PostToolUse` hook could only notice the damage after the edit already landed on disk, which is too late for anything on this list.

## Setup

### Protected paths

Projects use both Maven and Gradle (Maven is the author's preference, but a given client repo may be either) and generated-code locations differ by build tool. The hook doesn't need to detect which build tool a project uses — it's cheap enough to just check both conventions' path prefixes unconditionally. Two different protection strategies apply, though:

**Unconditional — blocked regardless of git state:**

- **Generated code** — build-tool-specific output directory:
  - Maven convention: `target/generated-sources/`
  - Gradle convention: `build/generated/`
- **Build lockfiles / reproducibility files**:
  - Gradle: `gradle.lockfile` and `gradle/wrapper/gradle-wrapper.properties`
  - Maven: committed `.mvn/wrapper/maven-wrapper.properties`
- **`.git/` internals** — anything under `.git/`; Claude should operate on the repo through `git` commands, never by hand-editing its internals.

**Conditional on git state — blocked only once merged into the shared branch:**

- **Database migrations** — same path regardless of build tool:
  - Flyway: `src/main/resources/db/migration/`, plus Java/Kotlin-based migrations in `src/main/java/db/migration/` and `src/main/kotlin/db/migration/` (also Flyway's default `db/migration` location)
  - Liquibase: wherever the changelog lives, often `src/main/resources/db/changelog/`

A migration under either path is only protected once it already exists on `origin/main` (or `origin/master`) — checked against the ref's file list (`git ls-tree`, case-insensitively) rather than a path match alone, in the file's own repo, so it also works when the project folder is a subfolder of the repo. A file that's brand new, uncommitted, or only on a feature branch isn't there yet, so it's still freely editable. This distinguishes "iterating on a migration before it's final" (normal, expected, happens several times per migration) from "editing a migration CI/CD has already run against dev" (the actual should-never-happen case) — see What it's for above.

**One known carve-out**: a Liquibase master/root changelog file (e.g. `db.changelog-master.xml`) that just `<include>`s individual changeset files gets a legitimate one-line edit every time a *new* migration is added — even long after that file itself is on main. It shouldn't be swept up in the same "already on main" block as the changesets it references. List any such index/master files in the script's `migration_index_exceptions` array (see below) so they're exempt from the migration check entirely.

### Hook script

Reads `tool_input.file_path` (or `notebook_path`) from the stdin JSON, or for `Bash`, the files the command would write. It resolves each path (`..`, symlinks, a symlinked project folder) to a project-relative one, and checks it against the protected list **case-insensitively**: macOS file systems are, so `.GIT/config` is `.git/config` there. It fails closed: missing `jq` or unreadable input is a deny with a reason, not a crash. Claude Code treats a crash (any exit other than 2) as a non-blocking error and lets the edit through.

```bash
#!/usr/bin/env bash
# .claude/hooks/protected-file-guard.sh
# PreToolUse (Edit|MultiEdit|Write|NotebookEdit|Bash): hard-block hand-edits to generated
# code, lockfiles, .git internals, and migrations already on origin/main/master.
# Fails CLOSED: a crash or any exit other than 2 would let the edit through. bash 3.2-safe.
set -uo pipefail

journal() { :; }; journal_init() { :; }; NO_WAIT=""   # no-ops unless the run journal is installed
[[ -f "${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/lib/run-journal.sh" ]] && source "${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/lib/run-journal.sh"
fail_closed() { echo "Blocked: protected-file-guard couldn't check this ($1), so it wasn't done. $NO_WAIT" >&2; exit 2; }
command -v jq >/dev/null 2>&1 || fail_closed "jq is not installed"

input="$(cat)"
tool_name="$(jq -r '.tool_name // empty' <<< "$input" 2>/dev/null)" || fail_closed "unreadable hook input"
cwd="$(jq -r '.cwd // empty' <<< "$input")"; [[ -n "$cwd" ]] || cwd="$PWD"
journal_init "$input"
proj_dir="$(cd "${CLAUDE_PROJECT_DIR:-$cwd}" 2>/dev/null && pwd -P)" || proj_dir="${CLAUDE_PROJECT_DIR:-$cwd}"

# ---------------------------------------------------------------------------------
# Path helpers. Paths are resolved (.., symlinks, a symlinked project dir) and compared
# lower-cased, because macOS file systems are case-insensitive: .GIT/config is .git/config.
# ---------------------------------------------------------------------------------
lc() { printf '%s' "$1" | tr '[:upper:]' '[:lower:]'; }

# Absolute, symlink-free path with . and .. resolved; works for files that don't exist yet.
canon_path() {
  local p="$1" dir rest="" out seg k=0 link parts
  [[ "$p" == /* ]] || p="$cwd/$p"
  while [[ -L "$p" && $k -lt 20 ]]; do          # Write/Edit write through a symlink
    link=$(readlink "$p"); k=$((k + 1))
    if [[ "$link" == /* ]]; then p="$link"; else p="$(dirname "$p")/$link"; fi
  done
  dir="$p"
  while [[ ! -d "$dir" ]]; do rest="/$(basename "$dir")$rest"; dir=$(dirname "$dir"); done
  out=$(cd "$dir" 2>/dev/null && pwd -P) || out="$dir"
  out="${out%/}"
  if [[ -n "$rest" ]]; then
    parts=(); IFS=/ read -ra parts <<< "${rest#/}"
    for (( k = 0; k < ${#parts[@]}; k++ )); do
      seg="${parts[k]}"
      case "$seg" in ''|.) ;; ..) out="${out%/*}" ;; *) out="$out/$seg" ;; esac
    done
  fi
  printf '%s\n' "${out:-/}"
}

# Prints the ref (origin/main or origin/master) that already contains this file, if any.
# Uses the file's own repo, so it works when the project dir is a subfolder of the repo.
on_shared_branch() {
  local abs="$1" dir top path ref
  dir=$(dirname "$abs"); while [[ ! -d "$dir" ]]; do dir=$(dirname "$dir"); done
  top=$(git -C "$dir" rev-parse --show-toplevel 2>/dev/null) || return 1
  top=$(cd "$top" && pwd -P) || return 1
  [[ "$(lc "$abs")" == "$(lc "$top")"/* ]] || return 1
  path="${abs:${#top}+1}"
  for ref in origin/main origin/master; do
    git -C "$top" rev-parse --verify -q "$ref" >/dev/null 2>&1 || continue
    git -C "$top" ls-tree -r -z --name-only --full-tree "$ref" 2>/dev/null | tr '\0' '\n' \
      | grep -qixF -- "$path" && { echo "$ref"; return 0; }
    return 1
  done
  return 1
}

# Files a shell command would write or move away: > / >> targets, tee, sed/perl -i,
# cp/mv/install/ln/rsync destinations, mv sources, dd of=, truncate. Running a tool
# (./gradlew --write-locks, mvn, git) isn't a hand edit and isn't listed.
bash_write_targets() {
  local part tok toks n i j c cmd last inplace
  while IFS= read -r part; do
    toks=(); n=0
    while IFS= read -r tok; do toks[n]="$tok"; n=$((n + 1)); done \
      < <(printf '%s\n' "$part" | sed -E 's/[0-9]*>+/ > /g' | xargs -n1 printf '%s\n' 2>/dev/null)
    (( n )) || continue
    c=0; cmd=""
    for (( i = 0; i < n; i++ )); do
      if [[ "${toks[i]}" == ">" ]]; then
        tok="${toks[i+1]:-}"; [[ -n "$tok" && "$tok" != \&* ]] && echo "$tok"
      fi
    done
    while (( c < n )); do case "${toks[c]}" in *=*|sudo|command|env|nice|time) c=$((c + 1)) ;; *) break ;; esac; done
    (( c < n )) && cmd="${toks[c]##*/}"
    case "$cmd" in
      tee)
        for (( j = c + 1; j < n; j++ )); do [[ "${toks[j]}" == ">" ]] && break; [[ "${toks[j]}" == -* ]] || echo "${toks[j]}"; done ;;
      sed|gsed|perl|ruby)
        inplace=0
        for (( j = c + 1; j < n; j++ )); do case "${toks[j]}" in --in-place*|-i*|-[a-zA-Z]*i*) inplace=1 ;; esac; done
        (( inplace )) && for (( j = c + 1; j < n; j++ )); do
          [[ "${toks[j]}" == ">" ]] && break
          [[ "${toks[j]}" != -* && -f "${toks[j]}" || "${toks[j]}" != -* && -f "$cwd/${toks[j]}" ]] && echo "${toks[j]}"
        done ;;
      cp|mv|install|ln|rsync|gcp|gmv)
        last=""
        for (( j = c + 1; j < n; j++ )); do [[ "${toks[j]}" == ">" ]] && break; [[ "${toks[j]}" == -* ]] || last="${toks[j]}"; done
        [[ -n "$last" ]] && echo "$last"
        for (( j = c + 1; j < n; j++ )); do
          tok="${toks[j]}"; [[ "$tok" == ">" ]] && break; [[ "$tok" == -* || "$tok" == "$last" ]] && continue
          [[ "$cmd" == mv || "$cmd" == gmv ]] && echo "$tok"                    # mv removes its sources
          [[ "$last" == */ || -d "$last" || -d "$cwd/$last" ]] && echo "${last%/}/${tok##*/}"
        done ;;
      dd) for (( j = c + 1; j < n; j++ )); do [[ "${toks[j]}" == of=* ]] && echo "${toks[j]#of=}"; done ;;
      truncate) for (( j = c + 1; j < n; j++ )); do [[ "${toks[j]}" == -* ]] || echo "${toks[j]}"; done ;;
    esac
  done < <(printf '%s\n' "$1" | tr ';&|()' '\n\n\n\n\n')
}

# --- Migrations: protected only once merged into the shared branch ---
# (git-checked, not a static path block — see "Protected paths" above)
migration_patterns=(
  "src/main/resources/db/migration/"   # Flyway (SQL)
  "src/main/java/db/migration/"        # Flyway (Java-based migrations)
  "src/main/kotlin/db/migration/"      # Flyway (Kotlin-based migrations)
  "src/main/resources/db/changelog/"   # Liquibase (common location)
)

# Master/index changelog files that legitimately get a new line added on
# every migration, even long after they're on main — exempt from the
# git-state check entirely. Extend per project.
migration_index_exceptions=(
  # "src/main/resources/db/changelog/db.changelog-master.xml"
)

# --- Everything else: unconditional, static protection ---
protected_patterns=(
  "target/generated-sources/"               # Maven generated code
  "build/generated/"                        # Gradle generated code
  "gradle.lockfile"                         # Gradle dependency lockfile
  "gradle/wrapper/gradle-wrapper.properties"
  ".mvn/wrapper/maven-wrapper.properties"
  ".git/"                                   # git internals
)

block() {
  journal protected-file-guard blocked "$1"
  echo "$1" >&2
  exit 2
}

check_path() {  # $1 = path as given (absolute or relative to cwd)
  local shown="$1" abs normalized lnorm pattern exception ref
  abs=$(canon_path "$1")
  # Project-relative when inside the project (however the path was spelled), else absolute.
  if [[ "$(lc "$abs")" == "$(lc "$proj_dir")"/* ]]; then normalized="${abs:${#proj_dir}+1}"; else normalized="$abs"; fi
  lnorm=$(lc "$normalized")

  for pattern in "${migration_patterns[@]}"; do
    if [[ "$lnorm" == *"$pattern"* ]]; then
      if (( ${#migration_index_exceptions[@]} )); then
        for exception in "${migration_index_exceptions[@]}"; do
          [[ "$lnorm" == "$(lc "$exception")" ]] && return 0
        done
      fi
      if ref=$(on_shared_branch "$abs"); then
        block "Blocked: '$shown' already exists on ${ref} — CI/CD runs migrations against dev on merge, so treat it as applied. Add a new migration instead of editing this one. See Protected File Guard Hook - Java."
      fi
      return 0  # New, uncommitted, or feature-branch-only — still safe to edit.
    fi
  done

  for pattern in "${protected_patterns[@]}"; do
    if [[ "$lnorm" == *"$pattern"* ]]; then
      block "Blocked: '$shown' matches protected pattern '$pattern' — this file is generated or otherwise unsafe to hand-edit. See Protected File Guard Hook - Java."
    fi
  done
}

case "$tool_name" in
  Edit|MultiEdit|Write)
    file_path="$(jq -r '.tool_input.file_path // empty' <<< "$input")"
    [[ -n "$file_path" ]] && check_path "$file_path" ;;
  NotebookEdit)
    file_path="$(jq -r '.tool_input.notebook_path // empty' <<< "$input")"
    [[ -n "$file_path" ]] && check_path "$file_path" ;;
  Bash)
    command="$(jq -r '.tool_input.command // empty' <<< "$input")"
    while IFS= read -r target; do
      [[ -n "$target" ]] && check_path "$target"
    done < <(bash_write_targets "$command") ;;
esac

exit 0
```

## Usage

`.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|MultiEdit|Write|NotebookEdit|Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/protected-file-guard.sh",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

Because this fires on `PreToolUse`, a match's exit code `2` stops the `Edit`/`MultiEdit`/`Write`/`NotebookEdit` call, or the `Bash` command, before it executes — Claude sees the stderr reason and the protected file is left untouched on disk, rather than needing to be reverted after the fact.

## Notes

- **This path list is a starting point, not exhaustive.** It covers common Flyway/Liquibase/Maven/Gradle conventions, but a given client engagement may use a different migration tool with its own directory, a nonstandard generated-code output path, or a monorepo layout where these live somewhere else entirely. Extend `protected_patterns` (and `migration_patterns`) per project rather than treating this list as universal.
- **The git-branch check is a proxy for "applied," not a guarantee.** It reads the local `origin/main`/`origin/master` ref (a repo whose shared branch is `develop`, or whose remote isn't `origin`, gets no migration protection at all; add the ref to the loop in `on_shared_branch`), which the hook doesn't fetch itself — if the local clone is stale, a migration that just merged upstream might not show as blocked until the next `git fetch`. It also can't see a migration that was applied straight off a feature branch without ever merging (a narrower gap than blocking nothing, but a real one). And conversely, it'll sometimes block a migration that reached main but that no environment has actually run yet — a mild inconvenience whose fix (write a new migration) is the correct move anyway, so the check errs in the safer direction.
- **Both Liquibase and Flyway already defend themselves against this, loudly.** Editing an applied changeset doesn't cause silent corruption on its own — the tool records a checksum at apply time and refuses to proceed on a mismatch (a checksum-validation failure in Liquibase, `FlywayValidateException` in Flyway) until someone runs `clearCheckSums`/`--force` or `flyway repair`. This hook exists to catch the mistake before that error and the wasted round trip, not because there's no other safety net underneath it.
- **A higher-assurance alternative exists, but isn't the default here.** Actually querying `DATABASECHANGELOG`/`flyway_schema_history` in whichever database matters would be more precise than the git-branch proxy, but it needs DB credentials and connectivity from a `PreToolUse` hook that's supposed to stay fast and dependency-light — worth adding only if the git heuristic proves too loose for a specific project.
- **A hard block here complements reviewing diffs — it doesn't replace it.** This hook only stops Claude from touching files it structurally shouldn't touch. It says nothing about whether the rest of a changeset is actually correct. Still review what Claude changed before merging.
- Keep the script fast and dependency-light (this one only needs `jq` and `git`), since it runs on every edit and every `Bash` call project-wide. It takes about 50 ms a call.
- **Bash writes are read from the command line, not inferred.** Blocked: `>`/`>>` redirects, `tee`, `sed -i`/`perl -pi`, `cp`/`install`/`ln`/`rsync` destinations, `mv` sources and destinations, `dd of=`, `truncate`. Not blocked: a tool that writes the file itself (`./gradlew dependencies --write-locks`, `mvn`, `git`), which is the intended split, and reading (`cat`, `sed -n`, `grep`). Also not caught: a write hidden inside a script or `python -c`, or one made after a `cd` into another folder (relative paths are resolved against the session's `cwd`).
- **Unattended runs:** every block is also written to the run journal (see [[Overnight Mode Hook]]), so the morning report lists what Claude was stopped from touching. The messages already tell Claude what to do instead (write a new migration, regenerate), so no human is needed in the moment. If the journal library isn't installed, the calls are no-ops.
- For a genuine one-off exception (e.g. manually resolving a lockfile conflict), prefer a personal override in `.claude/settings.local.json` (gitignored) over editing the shared script, so the team-wide protection doesn't quietly loosen for everyone.
- **Tested 2026-10-01** with 48 table-driven cases, all passing (the original passed 30). Newly blocked: `src/../…`, a symlinked project folder, `.GIT/config` and `SRC/…` case variants, a symlink inside the project pointing at `.git/config`, NotebookEdit, Flyway Java migrations, a project opened at a subfolder of its repo, and `sed -i`/`>>`/`>`/`tee`/`cp`/`mv`/`perl -pi` writes from `Bash`. Still allowed: feature-branch and new migrations, `.github/`, `.gitignore`, reads, `rm -rf target`, and `| tee build.log`. The original also failed open when `jq` was missing (exit 127) or the input was malformed (exit 5), because `set -e` turned those errors into a non-blocking exit.
