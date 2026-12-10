---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: format-on-edit
category: hook
language: Java
related:
  - "[[Hook]]"
  - "[[Format on Edit Hook - Java (jfmt)]]"
  - "[[Lint Feedback Hook - Java]]"
  - "[[Format & Lint Hook - Java]]"
summary: "A PostToolUse hook (matcher `Edit|MultiEdit|Write`, filtered to `*.java`) that reformats a Java file the instant Claude edits it via google-java-format, so style is never a manual step or a back-and-forth."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **`PostToolUse`** hook that runs `google-java-format` on a `.java` file the moment Claude finishes an `Edit`, `MultiEdit` or `Write` to it, so formatting is fixed in place before Claude — or a human reviewer — ever sees the diff.

## What it's for

Style bikeshedding — brace placement, import ordering, wrapping — is exactly the kind of thing a hook should own instead of a person or a prompt. Without this hook, an unformatted diff either gets flagged by a human in review, or waits for a CI lint job to fail the build and bounce it back. Both cost a round trip. With this hook, the file is reformatted synchronously right after the edit lands, so by the time Claude (or anyone) looks at the result, it's already in house style. There's nothing to remember, nothing to ask Claude to "please also run the formatter" for — it's not a decision at all.

See [[Hook]] for the general mechanics (event types, config schema, matcher syntax, exit-code semantics) — this note only covers what's specific to this hook.

> [!note] Want configurable rules instead?
> `google-java-format` is **deliberately non-configurable** — its own FAQ calls supporting individual style preferences "an explicit non-goal." The only real style choice it exposes is `--aosp` (Android's 4-space convention) vs. the 2-space Google default; indentation, brace placement, wrap width, and blank-line rules are all fixed. If that's not acceptable, see [[Format on Edit Hook - Java (jfmt)]] — same hook shape, built on the fully-configurable Eclipse JDT formatter instead.

## Setup

### Fastest option: the standalone formatter (recommended default)

The hook itself should **not** shell out to Maven or Gradle at all — invoking a build tool per edit is slow (JVM/daemon startup, dependency resolution, task graph evaluation) for something that only needs to touch one file. Instead, run the standalone `google-java-format` CLI/jar directly against just the file that was touched:

```bash
java -jar /path/to/google-java-format-<version>-all-deps.jar --replace "$FILE_PATH"
```

This is near-instant, has no dependency on which build tool the project uses, and is the right choice for a per-edit `PostToolUse` hook regardless of whether the project is Maven- or Gradle-based.

### Also keeping the build config in sync

The standalone jar formats the file, but it's worth also keeping the project's own build-integrated formatter plugin configured and passing, so a teammate (or CI) running the normal build command gets the same result. Client projects use both Maven and Gradle, so both need to be covered — don't assume one:

**Gradle**

Projects use the [Spotless Gradle plugin](https://github.com/diffplug/spotless) (`com.diffplug.spotless`), configured with the `googleJavaFormat()` step. Applying it project-wide is:

```bash
./gradlew spotlessApply
```

Caveat: Spotless's Gradle task doesn't support scoping to a single file out of the box — it reformats whatever target set is configured in `build.gradle`/`build.gradle.kts` (typically all of `src/**/*.java`). That's fine as an occasional "sync the whole tree" step, but it's not a substitute for the per-file standalone jar in the hook itself.

**Maven**

Projects use the [`spotless-maven-plugin`](https://github.com/diffplug/spotless) (`com.diffplug.spotless:spotless-maven-plugin`), same underlying `googleJavaFormat` step. Applying it project-wide is:

```bash
mvn spotless:apply
```

Same file-scoping caveat as Gradle: this reformats the plugin's configured target set, not just one file. Check the plugin's own documentation for any file-scoping option before assuming one exists — don't invent a `-D` flag here that hasn't actually been verified against the plugin version in use.

### The hook script

```bash
#!/usr/bin/env bash
# .claude/hooks/format-on-edit.sh
set -uo pipefail

proj_dir="${CLAUDE_PROJECT_DIR:-$PWD}"
jar="$proj_dir/.claude/hooks/lib/google-java-format-all-deps.jar"

input="$(cat)"
file_path="$(printf '%s' "$input" | jq -r '.tool_input.file_path // empty' 2>/dev/null)"
[[ "$file_path" == *.java ]] || exit 0
if [[ "$file_path" != /* ]]; then   # relative path: resolve against the session's cwd
  cwd="$(printf '%s' "$input" | jq -r '.cwd // empty' 2>/dev/null)"
  file_path="${cwd:-$proj_dir}/$file_path"
fi
[[ -f "$file_path" ]] || exit 0

# A missing jar/JVM is a setup problem for the maintainer, not something Claude should "fix":
# non-blocking error (exit 1), shown to the user, edit stands unformatted.
if ! command -v java >/dev/null 2>&1 || [[ ! -f "$jar" ]]; then
  echo "format-on-edit: java or $jar not found — skipping formatting." >&2
  exit 1
fi

# google-java-format exits non-zero when it can't parse the file (and leaves it untouched).
# That's worth telling Claude: PostToolUse exit 2 feeds stderr back to it.
if ! err=$(java -jar "$jar" --replace "$file_path" 2>&1); then
  {
    echo "google-java-format could not format $file_path (file left as written) — it usually means the file doesn't parse:"
    echo "$err" | tail -n 20
  } >&2
  exit 2
fi
exit 0
```

What it does on the edge cases (tested 2026-10-01 against the real google-java-format 1.28.0 all-deps jar on JDK 21 — `java -jar` works as-is, the jar's manifest carries the `--add-exports` it needs):

- **Not a `.java` file, no `file_path`, or the file is gone** → exit 0, nothing happens.
- **Relative `file_path`** → resolved against the payload's `cwd` (Claude Code normally sends absolute paths; this just stops a relative one from silently missing). Paths with spaces are fine.
- **The file doesn't parse** → google-java-format leaves it untouched and exits non-zero; the hook passes the parse error back to Claude with **exit 2** (the `PostToolUse` way to feed stderr to Claude), so a syntax error Claude just wrote doesn't go unnoticed. The original `set -e` version exited 1 here, which Claude never sees.
- **Jar or `java` missing** → exit 1 with a one-line message: a non-blocking error the user sees, not something Claude is asked to fix.

If a hook script in this set ever needs to branch on which build tool a project uses (e.g. to also invoke `spotlessApply`/`spotless:apply`), keep that logic in one shared helper rather than duplicating a detection snippet in every script — the pattern used elsewhere in this hook set is `.claude/hooks/lib/detect-build-tool.sh` (canonical copy in [[Session Start Context Hook - Java]]), which checks for `pom.xml` vs `build.gradle`/`build.gradle.kts`/`settings.gradle*` at the project root and echoes back `maven` or `gradle`.

## Usage

`.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|MultiEdit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/format-on-edit.sh",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

## Combining with a lint hook

It's tempting to register this alongside [[Lint Feedback Hook - Java]] and assume "format, then lint" happens in that order because that's the sensible sequence — it doesn't. Claude Code runs multiple hooks matched to the same event **in parallel**, with no ordering guarantee between separate `PostToolUse` entries, even when both match `Edit|Write` on the same file. If both are registered independently, the lint pass isn't guaranteed to see this hook's output, and older Checkstyle releases' stock Google-style config had real disagreements with what this formatter outputs regardless of ordering (a 2026-10-01 test with Checkstyle 10.21.0 + google-java-format 1.28.0 found none — see the version note there). See [[Format & Lint Hook - Java]] for a single consolidated script that enforces the order explicitly, plus the specific Checkstyle config changes needed so the linter doesn't flag things this formatter is correct to do.

## Notes

- **Idempotent by design.** `google-java-format` re-running on an already-formatted file is a no-op — this hook can fire on every matching edit without worrying about running it "too many times."
- **Keep it fast.** This is `PostToolUse` on every `Edit`/`Write` to a `.java` file — don't upgrade it to a full build task (`spotlessApply`/`spotless:apply`, let alone `compile`/`test`) inside the hook itself. That belongs in a separate, less-frequent check (e.g. a pre-commit step or CI), not in the per-edit loop.
- **This can only fix, not prevent.** Because it's `PostToolUse`, the edit has already landed by the time the hook runs — it cannot stop a badly formatted write from happening, only correct it immediately after. If the goal were to block a write outright (e.g. rejecting an edit to a generated file), that needs a `PreToolUse` hook instead.
