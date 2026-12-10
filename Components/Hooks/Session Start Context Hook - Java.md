---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: session-start-context-java
category: hook
language: Java
related:
  - "[[Hook]]"
summary: "A SessionStart hook that detects the project's build tool (Maven or Gradle), then prints that, the current git branch, and the uncommitted-file count as short plain-text context injected before Claude's first turn."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **`SessionStart`** hook that primes Claude with a few lines of project context — detected build tool and its commands, current git branch, uncommitted-file count — the instant a session begins or resumes, injected as plain text per [[Hook]]'s `SessionStart` semantics.

## TODO

Salesforce follow-ups added 2026-10-02, rolled up on the index note.

- [ ] In integration repos, print which Salesforce instance the active Spring profile points at (from `application-*.yml`, never credentials), so Claude knows which org the Java client would hit.

## What it's for

Without this hook, Claude starts a session blind to anything that isn't in `CLAUDE.md` or the first prompt, and spends its first turn or two rediscovering basics — or worse, guessing wrong. The two recurring failure modes this closes:

- Claude tries `npm install` (or reaches for the wrong build command) in a project it hasn't inspected yet, because nothing told it whether the project is Maven- or Gradle-based.
- Claude starts making changes without realizing a previous session left uncommitted work sitting in the tree, and either conflicts with it or silently builds on top of an unreviewed diff.

This hook puts that context in front of Claude *before* the first prompt is even processed, so both are avoided by default rather than by Claude happening to check.

See [[Hook]] for the general mechanics (event types, config schema, matcher syntax, exit-code/blocking semantics) — this note only covers what's specific to this hook.

## Setup

### Detecting the build tool

Client projects use either **Maven or Gradle** — this script must not assume one over the other (personal preference for Maven aside, plenty of client projects are Gradle). This is the **canonical** copy of the shared helper every Java hook in this set sources (`Test Gate Hook - Java`, `Test on Edit Hook - Java`, `Lint Feedback Hook - Java`, `Format & Lint Hook - Java`, `Dependency Vulnerability Scan Hook - Java`) — the other notes point here instead of carrying their own copy, because two copies of the same file had already drifted (one checked Gradle first, the other Maven first, so a repo with both build files detected differently depending on which note was copied last). Besides detection it holds the small path helpers the per-edit hooks share: making `tool_input.file_path` absolute, finding the module that owns a file in a multi-module build, and preferring a project's `./mvnw`/`./gradlew` wrapper over a global binary:

`.claude/hooks/lib/detect-build-tool.sh`:

```bash
#!/usr/bin/env bash
# .claude/hooks/lib/detect-build-tool.sh — source this; don't run it. bash 3.2-safe.
# Shared by every Java hook in this set, so build-tool detection and path handling live in ONE place.

# detect_build_tool [root] -> "maven", "gradle", or "unknown", from the files at the project root.
detect_build_tool() {
  local root="${1:-${CLAUDE_PROJECT_DIR:-.}}"
  if [[ -f "$root/pom.xml" ]]; then
    echo "maven"
  elif [[ -f "$root/build.gradle" || -f "$root/build.gradle.kts" \
       || -f "$root/settings.gradle" || -f "$root/settings.gradle.kts" ]]; then
    echo "gradle"
  else
    echo "unknown"
  fi
}

# mvn_cmd / gradle_cmd [root] -> the project's wrapper (./mvnw, ./gradlew) if it has one, else the global binary.
mvn_cmd()    { local r="${1:-${CLAUDE_PROJECT_DIR:-.}}"; if [[ -x "$r/mvnw" ]]; then echo "$r/mvnw"; else echo mvn; fi; }
gradle_cmd() { local r="${1:-${CLAUDE_PROJECT_DIR:-.}}"; if [[ -x "$r/gradlew" ]]; then echo "$r/gradlew"; else echo gradle; fi; }

# hook_file_path "$input" -> tool_input.file_path from a hook payload, made absolute (a relative
# path resolves against the payload's cwd, else the project dir). Empty if there is none.
hook_file_path() {
  local f base
  f=$(printf '%s' "$1" | jq -r '.tool_input.file_path // empty' 2>/dev/null) || return 0
  [[ -z "$f" ]] && return 0
  if [[ "$f" != /* ]]; then
    base=$(printf '%s' "$1" | jq -r '.cwd // empty' 2>/dev/null)
    f="${base:-${CLAUDE_PROJECT_DIR:-$PWD}}/$f"
  fi
  echo "$f"
}

# java_module <path relative to the project root> -> the module dir that owns it ("" = root
# module), i.e. everything before the first /src/. Returns 1 if the file isn't under a src/ tree.
java_module() {
  case "$1" in
    src/*)   echo "" ;;
    */src/*) echo "${1%%/src/*}" ;;
    *)       return 1 ;;
  esac
}

# gradle_path <module dir> -> Gradle project path (services/api -> :services:api; "" -> "", the root).
# Assumes the default layout where the project path mirrors the directory.
gradle_path() { [[ -n "$1" ]] && echo ":${1//\//:}"; return 0; }
```

Checking `pom.xml` first is just a fixed, arbitrary order for the check — it does not encode a preference for Maven; a project with only a Gradle build file still correctly detects as `gradle` (including a multi-module Gradle build whose root has only a `settings.gradle`). Detection looks at the project root only — a Java project nested in a subdirectory of the repo detects as `unknown`.

### The hook script

`.claude/hooks/session-start-context.sh`:

```bash
#!/usr/bin/env bash
# .claude/hooks/session-start-context.sh
set -uo pipefail

proj_dir="${CLAUDE_PROJECT_DIR:-$PWD}"
cd "$proj_dir" 2>/dev/null || exit 0
# shellcheck source=/dev/null
source "$proj_dir/.claude/hooks/lib/detect-build-tool.sh" 2>/dev/null || exit 0

case "$(detect_build_tool "$proj_dir")" in
  maven)
    mvn=$(mvn_cmd "$proj_dir"); mvn="${mvn#"$proj_dir"/}"
    [[ "$mvn" == mvnw ]] && mvn=./mvnw
    echo "Build tool: Maven (use $mvn)"
    echo "  $mvn compile"
    echo "  $mvn test"
    echo "  $mvn -pl <module> -am test   # one module (plus what it depends on) in a multi-module reactor"
    ;;
  gradle)
    gradle=$(gradle_cmd "$proj_dir"); gradle="${gradle#"$proj_dir"/}"
    [[ "$gradle" == gradlew ]] && gradle=./gradlew
    echo "Build tool: Gradle (use $gradle)"
    echo "  $gradle build"
    echo "  $gradle test"
    echo "  $gradle :<module>:test   # one module, e.g. :services:api:test"
    ;;
  *)
    : # Not a recognized Java project layout — skip the build-tool section entirely.
    ;;
esac

if git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  branch=$(git branch --show-current 2>/dev/null)
  [[ -n "$branch" ]] || branch="detached at $(git rev-parse --short HEAD 2>/dev/null)"
  changed=$(git status --porcelain 2>/dev/null | wc -l | tr -d ' ')
  echo "Git branch: $branch ($changed uncommitted file(s))"
fi

exit 0
```

Both the build-tool detection and the `git` calls are wrapped so a failure (no build file, not a git repo, missing helper, `CLAUDE_PROJECT_DIR` unset) just skips that line rather than erroring the whole script — see Notes. The commands printed use the project's wrapper when it has one, since that's what Claude should run; a detached HEAD prints `detached at <sha>` instead of dropping the git line.

### Keep the output short

Per [[Hook]], exit-0 plain-text stdout from a `SessionStart` hook is injected **directly** into Claude's context — there's no summarization step. A wall of text here is pure context tax on every single session start, so the script above intentionally caps itself at a build-tool block (4 lines max) plus one git line, never a full `git status` dump or build output.

## Usage

`.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/session-start-context.sh",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

The `matcher` is omitted here, so this fires on every start reason (`startup`, `resume`, `clear`, `compact`). That's usually right — the context (build tool, branch, dirty-file count) is just as useful when resuming or after `/clear` as on a brand-new session. If you only want this on a genuinely fresh session — e.g. to avoid re-injecting the same lines into a `resume`d session that already has them in its transcript — scope it with `"matcher": "startup"` instead, trading that redundancy-avoidance for not being reminded of the branch/dirty-count after a `/clear` wipes context.

## Notes

- **Must be a `command` hook.** Per [[Hook]], `mcp_tool`-type hooks aren't usable at `SessionStart` because MCP servers haven't connected yet at that point in the lifecycle — this has to be a plain shell script, not a call to an MCP tool.
- **Keep it fast.** This script runs before Claude can do anything else — every session start is blocked on it finishing. Stick to cheap, local checks (file existence, `git branch`, `git status --short`) and never anything that shells out to a build tool itself (`mvn compile`, `./gradlew build`) or hits the network.
- **Fail gracefully, not silently wrong.** If the project has neither `pom.xml` nor a Gradle build file (e.g. it isn't a Java project at all), `detect_build_tool` echoes `unknown` and the script's `case` statement just skips the build-tool section — no error, no misleading guess, no line at all. The same graceful-skip applies if the directory isn't a git repo (`git rev-parse --is-inside-work-tree` fails and the whole git line is omitted).
- **This only informs — it can't block.** Per [[Hook]]'s events table, `SessionStart` isn't a blocking-capable event; there's no `permissionDecision` to reach for here even in JSON-output form. If the goal were ever to *stop* a session from starting under some condition, that isn't something this hook (or this event) can do.
