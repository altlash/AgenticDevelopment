---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: format-on-edit-jfmt
category: hook
language: Java
related:
  - "[[Hook]]"
  - "[[Format on Edit Hook - Java (google-java-format)]]"
summary: "A PostToolUse hook (matcher `Edit|MultiEdit|Write`, filtered to `*.java`) that runs jfmt — a standalone CLI built on the Eclipse JDT formatter — so Java formatting is fully configurable, unlike the fixed style enforced by [[Format on Edit Hook - Java (google-java-format)]]."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **`PostToolUse`** hook, same shape as [[Format on Edit Hook - Java (google-java-format)]], that runs **jfmt** — a standalone command-line Java formatter built on the real Eclipse JDT formatter engine — on a `.java` file the moment Claude finishes an `Edit` or `Write` to it. Unlike `google-java-format`, jfmt's formatting rules are fully configurable via an Eclipse formatter XML profile.

## What it's for

[[Format on Edit Hook - Java (google-java-format)]] uses `google-java-format`, which is **deliberately non-configurable** — its own FAQ states that supporting individual style preferences is "an explicit non-goal." It only offers one real style choice (`--aosp` for Android's 4-space convention vs. the 2-space Google default); everything else — indentation, brace placement, wrap width, blank-line rules, spacing — is fixed.

This hook is the alternative for when that's not good enough: **jfmt** wraps the Eclipse JDT formatter — the same formatting engine behind Eclipse's own IDE formatter and build-tool integrations like `formatter-maven-plugin` and Spotless's `eclipse()` step — but ships as a single dependency-free CLI (JAR or native binary), so it drops into the exact same per-edit `PostToolUse` hook shape as the google-java-format jar. The Eclipse JDT formatter exposes hundreds of individually configurable settings (`org.eclipse.jdt.core.formatter.*` IDs), giving real control instead of a single fixed house style.

See [[Hook]] for the general hook mechanics (event types, config schema, matcher syntax, exit-code semantics) and [[Format on Edit Hook - Java (google-java-format)]] for the non-configurable baseline this is an alternative to.

## Setup

### Getting jfmt

- Project: [bmarwell/jfmt](https://github.com/bmarwell/jfmt) (dual-licensed Apache-2.0 OR EUPL-1.2; actively maintained; also forked/maintained at jqno/jfmt).
- Two distribution shapes, same as choosing between a jar and a native tool for any other hook script:
  - **Native binary** (via GraalVM) — no JVM needed, ~57ms startup. Grab the platform build from GitHub Releases.
  - **JAR** — needs a Java 21+ runtime, ~860ms startup. Build with `mvn verify` or grab a release artifact.
- No Eclipse installation or workspace is required at runtime — jfmt bundles the JDT formatter as a library, the same way google-java-format bundles javac's tree API. This is what makes it usable in a fast per-edit hook, unlike invoking `eclipse -application org.eclipse.jdt.core.JavaCodeFormatter` directly, which needs a full IDE install and a workspace directory.

### Building the configuration

Two independent layers of configurability:

1. **Import ordering** — named presets (`defaultorder`, `equalsverifier`, `google`, `eclipse`, `intellij`, `enterprise`) via `--import-order=<preset>`, or a fully custom grouping via `--import-order-file=<path>`.
2. **The actual formatting rules** — `--config-file=<path>` pointing at an **Eclipse JDT formatter XML profile**. This is the same profile format Eclipse's own IDE uses, and the same one `formatter-maven-plugin` and Spotless's `eclipse()` step accept — so one XML file can drive per-edit formatting (this hook), a build-time formatting pass, and Eclipse's IDE formatter, all in sync.

Fastest way to build that XML without memorizing setting IDs: open (or temporarily install) Eclipse, dial in the style under **Window > Preferences > Java > Code Style > Formatter** against a sample file until it looks right, then **Export...** the profile to XML. Point the hook at that exported file and never touch Eclipse again. (The setting IDs are also documented directly in the [Eclipse JDT API](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.isv/reference/api/org/eclipse/jdt/core/formatter/package-summary.html), for hand-editing specific rules later.)

There's also a `--config=<name>` option for a couple of named built-in profiles (`builtin` default, `equalsverifier`) if a full custom XML isn't needed yet.

### The hook script

Same structure as [[Format on Edit Hook - Java (google-java-format)]]'s script — only the formatter invocation changes:

```bash
#!/usr/bin/env bash
# .claude/hooks/format-on-edit-jfmt.sh
set -uo pipefail

proj_dir="${CLAUDE_PROJECT_DIR:-$PWD}"
jfmt="$proj_dir/.claude/hooks/lib/jfmt"

input="$(cat)"
file_path="$(printf '%s' "$input" | jq -r '.tool_input.file_path // empty' 2>/dev/null)"
[[ "$file_path" == *.java ]] || exit 0
if [[ "$file_path" != /* ]]; then   # relative path: resolve against the session's cwd
  cwd="$(printf '%s' "$input" | jq -r '.cwd // empty' 2>/dev/null)"
  file_path="${cwd:-$proj_dir}/$file_path"
fi
[[ -f "$file_path" ]] || exit 0

# Missing formatter = setup problem for the maintainer: non-blocking error (exit 1), shown to the user.
if [[ ! -x "$jfmt" ]]; then
  echo "format-on-edit-jfmt: $jfmt not found — skipping formatting." >&2
  exit 1
fi

# A non-zero exit (typically a file that doesn't parse) goes back to Claude via exit 2.
if ! err=$("$jfmt" \
      --config-file="$proj_dir/.claude/hooks/lib/eclipse-formatter.xml" \
      --import-order=google \
      "$file_path" 2>&1); then
  {
    echo "jfmt could not format $file_path (file left as written):"
    echo "$err" | tail -n 20
  } >&2
  exit 2
fi
exit 0
```

Same edge-case behavior as the google-java-format script: relative paths resolve against the payload's `cwd`, a missing binary is a non-blocking exit 1 for the user, and a formatter failure goes back to Claude with exit 2 instead of being swallowed.

> [!warning] Verify jfmt's CLI shape before enabling
> Not run against a real jfmt (its GitHub release downloads weren't reachable from the 2026-10-01 test sandbox; tested with a stub). Two things to check with `jfmt --help` on the pinned release: whether formatting is a **subcommand** (e.g. `jfmt format …`) rather than bare options, and whether it **writes the file in place by default** or only prints/diffs unless given a write flag. If either is off, this hook runs "successfully" and changes nothing — the failure mode is silent, so check it once on a deliberately mis-formatted file.

(Use the native binary path here if the machine running the hook doesn't reliably have a JVM; fall back to `java -jar "$CLAUDE_PROJECT_DIR/.claude/hooks/lib/jfmt.jar" ...` if only the JAR is being pinned for a given release.)

## Usage

`.claude/settings.json` registration is identical in shape to [[Format on Edit Hook - Java (google-java-format)]] — same `PostToolUse` event, same `Edit|MultiEdit|Write` matcher — only the `command` path differs:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|MultiEdit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/format-on-edit-jfmt.sh",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

**Only register one Java formatter hook per project** — this one or [[Format on Edit Hook - Java (google-java-format)]], not both. Two formatters fighting over the same file on every edit is worse than either alone.

## Notes

- **Same "fix, not prevent" limitation as [[Format on Edit Hook - Java (google-java-format)]].** It's `PostToolUse`, so the edit has already landed by the time this runs — it corrects, it doesn't block.
- **Idempotent**, same as the google-java-format version — safe to fire on every matching edit.
- **The config doubles as your build-time formatter config.** Because jfmt's `--config-file` takes a real Eclipse JDT formatter profile, the same XML also configures `formatter-maven-plugin` (Maven) or Spotless's `eclipse()` step (Gradle) for a whole-project pass — so per-edit and build-time formatting stay genuinely in sync, across both build tools the maintainer works with, from one config file.
- **Native binary vs. JAR tradeoff.** The native binary starts roughly 15x faster than the JAR, which matters since this fires on every matching edit — but distribution is direct-from-GitHub-Releases only (no Homebrew/apt/rpm yet as of this writing), so pin a specific release rather than tracking "latest."
- **Middle-ground option, if full configurability is more than needed:** [`palantir-java-format`](https://github.com/palantir/palantir-java-format) is also a standalone jar in the google-java-format mold, but only adds one real knob (120-character line width instead of Google's 100) rather than the full Eclipse JDT settings surface — worth knowing about, but doesn't solve the "I want real control over style" case this hook is for.
