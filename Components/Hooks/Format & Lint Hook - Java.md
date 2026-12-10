---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: format-and-lint
category: hook
language: Java
related:
  - "[[Hook]]"
  - "[[Format on Edit Hook - Java (google-java-format)]]"
  - "[[Lint Feedback Hook - Java]]"
  - "[[Format on Edit Hook - Java (jfmt)]]"
summary: "A single sequential PostToolUse hook that runs google-java-format then Checkstyle, in that explicit order, because Claude Code runs same-event hooks in parallel with no ordering guarantee — replaces registering Format on Edit Hook - Java (google-java-format) and Lint Feedback Hook - Java as two separate hook entries, plus the Checkstyle config changes needed so the linter stops flagging things the formatter is correct to do."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> One `PostToolUse` hook script that runs **`google-java-format`, then Checkstyle**, explicitly in that order, on every `Edit`/`Write` to a `.java` file — because Claude Code runs multiple hooks matched to the same event **in parallel, with no ordering guarantee**, so registering [[Format on Edit Hook - Java (google-java-format)]] and [[Lint Feedback Hook - Java]] as two separate hook entries does not reliably format-then-lint. This note also covers the Checkstyle config changes needed so the linter stops flagging things the formatter is correct to do.

## What it's for

[[Format on Edit Hook - Java (google-java-format)]] and [[Lint Feedback Hook - Java]] look like they'd naturally chain — format, then lint the result — but per Claude Code's own hooks reference, **"all matching hooks run in parallel."** Two separate `PostToolUse` entries both matched on `Edit|Write` fire at the same moment, off the same starting snapshot; there's no config lever (no priority field, no sequencing key) to make one wait for the other. In practice the formatter (a near-instant single-file jar call) usually finishes before the linter (a whole-module Gradle/Maven task with JVM/daemon startup) gets around to reading that file — but "usually" is a race won by relative speed, not a guarantee, and it's exactly the kind of thing that looks fine in testing and misbehaves once on a cold daemon or a slow machine.

There's a second, independent problem that ordering alone doesn't fix: Checkstyle's own official Google-style ruleset (`google_checks.xml` — the config that exists specifically to match `google-java-format`'s output) has real, acknowledged disagreements with what `google-java-format` actually produces:

- **`Indentation` module vs. nested annotations**: `google-java-format` line-wraps annotation parameters at 2 spaces; `google_checks.xml`'s `Indentation` module (`lineWrappingIndentation=4`) expects 4 and flags the difference as a violation ([checkstyle/checkstyle#5171](https://github.com/checkstyle/checkstyle/issues/5171)).
- **`Indentation` module vs. switch-case blocks with braces**: `google-java-format` indents `case FOO: { ... }` one way, `Indentation`'s `caseIndent` property expects another — acknowledged by Google's own style-guide maintainers as "a known inconsistency in the style guide" with no resolution ([checkstyle/checkstyle#3899](https://github.com/checkstyle/checkstyle/issues/3899)).
- **`SingleLineJavadoc` vs. inline tags**: `google-java-format` collapses a Javadoc comment to one line when it fits, including inline tags like `{@link}`; `SingleLineJavadoc` flags that as a violation because it doesn't distinguish inline tags from block tags ([checkstyle/checkstyle#3762](https://github.com/checkstyle/checkstyle/issues/3762)).
- A broader report found running `google_checks.xml` against `google-java-format`-formatted code produced roughly 20 indentation-related violations on a single test file ([checkstyle/checkstyle#6527](https://github.com/checkstyle/checkstyle/issues/6527)).

So even with perfect ordering, Lint Feedback could hand Claude a set of "violations" that are actually just the formatter doing its job — contradictory signal on the same turn. This note fixes both problems: a script that enforces the order explicitly, and a Checkstyle config that stops fighting the formatter over things the formatter, not the linter, should own.

## Setup

### 1. One sequential hook script instead of two hook entries

`.claude/hooks/format-and-lint.sh` — runs the format step and only then reads the file for linting, so the lint pass always sees the final, post-format state:

```bash
#!/usr/bin/env bash
# .claude/hooks/format-and-lint.sh
# Consolidates Format on Edit Hook - Java (google-java-format) and
# Lint Feedback Hook - Java into ONE hook so "format, then lint" is an
# actual guarantee rather than a hope about two parallel-firing hooks.
set -uo pipefail

proj_dir="${CLAUDE_PROJECT_DIR:-}"; proj_dir="${proj_dir%/}"
[[ -n "$proj_dir" ]] || exit 0
# shellcheck source=/dev/null
source "$proj_dir/.claude/hooks/lib/detect-build-tool.sh" || exit 0

input="$(cat)"
file_path=$(hook_file_path "$input")
[[ "$file_path" == *.java && -f "$file_path" ]] || exit 0

# --- Step 1: format, synchronously, before anything else runs ---
jar="$proj_dir/.claude/hooks/lib/google-java-format-all-deps.jar"
if [[ -f "$jar" ]] && command -v java >/dev/null 2>&1; then
  if ! err=$(java -jar "$jar" --replace "$file_path" 2>&1); then
    # Doesn't parse: linting it would only add noise. Tell Claude (exit 2 -> stderr to Claude).
    { echo "google-java-format could not format $file_path (file left as written) — it usually means the file doesn't parse:"
      echo "$err" | tail -n 20; } >&2
    exit 2
  fi
else
  echo "format-and-lint: java or $jar not found — linting without formatting." >&2
fi

# --- Step 2: lint, now guaranteed to see the formatted file ---
# --- lint the edited file's module, then read Checkstyle's XML report for just that file ---
rel="${file_path#"$proj_dir"/}"
[[ "$rel" != "$file_path" ]] || exit 0            # outside the project: nothing to lint
mod=$(java_module "$rel") || exit 0               # not under a src/ tree (e.g. a stray script)
mod_dir="$proj_dir${mod:+/$mod}"
side="main"; case "/$rel" in */src/test/*) side="test" ;; esac

cd "$proj_dir" || exit 0
marker=$(mktemp); trap 'rm -f "$marker"' EXIT
case "$(detect_build_tool "$proj_dir")" in
  gradle)
    task=checkstyleMain; [[ "$side" == test ]] && task=checkstyleTest
    report="$mod_dir/build/reports/checkstyle/$side.xml"
    lint_output=$("$(gradle_cmd "$proj_dir")" -q "$(gradle_path "$mod"):$task" 2>&1); code=$?
    ;;
  maven)
    pl=(); [[ -n "$mod" ]] && pl=(-pl "$mod")
    tests=(); [[ "$side" == test ]] && tests=(-Dcheckstyle.includeTestSourceDirectory=true)
    report="$mod_dir/target/checkstyle-result.xml"
    lint_output=$("$(mvn_cmd "$proj_dir")" -B -q ${pl[@]+"${pl[@]}"} checkstyle:check \
                    -Dcheckstyle.failOnViolation=false ${tests[@]+"${tests[@]}"} 2>&1); code=$?
    ;;
  *)
    exit 0  # Unrecognized project layout — nothing to run.
    ;;
esac

# Fresh report = written by this run, or untouched because Gradle found the task UP-TO-DATE.
if [[ ! -f "$report" ]] || { [[ "$report" -ot "$marker" ]] && (( code != 0 )); }; then
  if (( code != 0 )); then
    # Checkstyle itself didn't run (bad config, missing plugin): a setup problem — tell the user.
    { echo "lint: Checkstyle failed to run for $rel (no report):"; echo "$lint_output" | tail -n 15; } >&2
    exit 1
  fi
  exit 0
fi

# Exact-path match on the report's <file name="..."> block — no basename collisions.
violations=$(awk -v want="$file_path" '
  function dec(v) { gsub(/&apos;/, "\047", v); gsub(/&quot;/, "\"", v); gsub(/&lt;/, "<", v)
                    gsub(/&gt;/, ">", v); gsub(/&amp;/, "\\&", v); return v }
  function attr(n,   v) { if (!match($0, n "=\"[^\"]*\"")) return ""
                          v = substr($0, RSTART + length(n) + 2, RLENGTH - length(n) - 3); return dec(v) }
  /<file / { infile = (attr("name") == want); next }
  /<\/file>/ { infile = 0 }
  infile && /<error / { src = attr("source"); sub(/.*\./, "", src); sub(/Check$/, "", src)
                        printf "line %s:%s [%s] %s\n", attr("line"), attr("column"), src, attr("message") }
' "$report" | head -n 40)

if [[ -n "$violations" ]]; then
  jq -n \
    --arg file "$rel" \
    --arg violations "$violations" \
    '{
      hookSpecificOutput: {
        hookEventName: "PostToolUse",
        additionalContext: ("Checkstyle violations in " + $file + " (checked after formatting):\n" + $violations)
      }
    }'
fi

exit 0
```

The lint half is exactly [[Lint Feedback Hook - Java]]'s script (same shared `detect-build-tool.sh` helper from [[Session Start Context Hook - Java]], same module-scoped Checkstyle run, same exact-path read of the XML report) — keep the two in sync if either changes. The format half is [[Format on Edit Hook - Java (google-java-format)]]'s, with one difference: if the file doesn't parse, the hook reports that to Claude (exit 2) and **skips linting**, since Checkstyle on an unparsable file only adds noise. That replaced an earlier "warn and lint anyway" branch whose warning went to stderr on an exit-0 path, where Claude never sees it.

### 2. A Checkstyle config that agrees with google-java-format

> [!note] Check whether you still need this (tested 2026-10-01)
> With **current versions — Checkstyle 10.21.0's stock `google_checks.xml` and google-java-format 1.28.0** — a sample deliberately built to hit all three issues below (wrapped nested annotation parameters, a braced `case` block, a one-line Javadoc with `{@link}`) formatted and then checked with **zero** `Indentation` or `SingleLineJavadoc` violations. Upstream has since shipped its own fixes: the stock config now carries an XPath suppression for the braced-`case` indentation, and `SingleLineJavadoc` ignores inline tags by default (`ignoreInlineTags=true`). So on a current Checkstyle, start from the **unmodified** `google_checks.xml`; the changes below are for projects pinned to an older Checkstyle that still shows the conflicts. Either way, the stock file's own `SuppressionFilter` already looks for an optional `checkstyle-suppressions.xml`, so a second filter isn't strictly needed.

Checkstyle has no "extends" mechanism — a config file is a fully self-contained module tree, so there's no way to layer a small override on top of the stock `google_checks.xml` from the classpath. The practical setup is to keep a **local copy** of `google_checks.xml` as the project's `checkstyle.xml`, with two targeted changes:

**a. Suppress the `Indentation` module entirely**, rather than trying to tune its properties to match `google-java-format`. Both of its documented disagreements (annotation line-wrap, switch-case brace indent) are described upstream as unresolved style-guide ambiguities, not bugs with a clean property fix — and indentation is exactly and only what the formatter is responsible for, so there's no value in a second tool re-litigating it. Add a `SuppressionFilter` module (a sibling of `TreeWalker`, near the top of the file) pointing at a small suppressions file:

```xml
<module name="SuppressionFilter">
  <property name="file" value="${config_loc}/checkstyle-suppressions.xml"/>
  <property name="optional" value="true"/>
</module>
```

`${config_loc}` is set automatically by **Gradle's** Checkstyle plugin (to the config file's directory). **Maven's `maven-checkstyle-plugin` does not set it** — without `<propertyExpansion>config_loc=${project.basedir}/config/checkstyle</propertyExpansion>` in the plugin's `<configuration>`, Checkstyle aborts with `Property ${config_loc} has not been set` (confirmed with the Checkstyle 10.21.0 CLI), even though the filter is marked `optional`. In a Maven multi-module build, point it at the directory holding the shared config rather than each module's `basedir`.

`checkstyle-suppressions.xml` (alongside `checkstyle.xml`, so `config_loc` resolves to the same directory):

```xml
<?xml version="1.0"?>
<!DOCTYPE suppressions PUBLIC
    "-//Checkstyle//DTD SuppressionFilter Configuration 1.2//EN"
    "https://checkstyle.org/dtds/suppressions_1_2.xsd">
<suppressions>
  <!-- google-java-format's line-wrap indentation for nested annotations and
       switch-case blocks with braces is a known, unresolved disagreement
       with this module's interpretation of the Google style guide;
       see checkstyle/checkstyle#5171 and #3899. Formatting is the
       formatter's job; don't double-enforce it here. -->
  <suppress checks="Indentation" files=".*\.java"/>
</suppressions>
```

Keep `--` out of XML comments: the first version of this file had one (`style guide --`), which is invalid XML, so Checkstyle refused to load the suppressions file and failed the whole run. In the hook that meant Checkstyle produced a stack trace instead of a report — and the original basename-grep script found no violations in it, so lint feedback silently stopped. (The current script reports a failed Checkstyle run to the user instead.)

**b. Let `SingleLineJavadoc` ignore inline tags**, since `google-java-format` collapses a Javadoc block to one line whenever it fits — including one with an inline `{@link}` — and the stock module doesn't distinguish an inline tag from a block tag like `@return`. In the project's `checkstyle.xml`, inside the existing `<module name="SingleLineJavadoc">` block:

```xml
<module name="SingleLineJavadoc">
  <property name="ignoredTags" value="@link"/>
</module>
```

(Extend `ignoredTags` to other inline tags — `@code`, `@literal` — if the same false positive shows up on those; only `@link` is confirmed against the upstream issue.)

Everything else in `google_checks.xml` — naming conventions, non-formatting Javadoc requirements, complexity checks, unused-import handling as a backstop, whitespace rules that aren't indentation — stays intact and still useful. This isn't "turn off Checkstyle for style," it's "stop the one module that's structurally guaranteed to disagree with a tool that isn't configurable enough to be tuned to match it."

## Usage

`.claude/settings.json` — **one** `PostToolUse` entry, not two:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|MultiEdit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/format-and-lint.sh",
            "timeout": 150
          }
        ]
      }
    ]
  }
}
```

The timeout needs to cover both steps — comfortably past [[Format on Edit Hook - Java (google-java-format)]]'s 30s and [[Lint Feedback Hook - Java]]'s 120s combined, since they now run back-to-back in the same process instead of concurrently.

## Notes

- **This replaces, it doesn't add to, the other two.** Register this hook instead of [[Format on Edit Hook - Java (google-java-format)]] and [[Lint Feedback Hook - Java]] as separate entries — registering all three would format and lint the same file redundantly (and the two originals would still race each other in parallel exactly as before).
- **The parallel-execution fact is general, not specific to this pair.** Any two hooks the maintainer registers on the same event/matcher in this vault's set have the same property — order isn't guaranteed unless it's enforced inside one script. Worth remembering if a similar "A should see B's result" need comes up between other hooks later (e.g. a future test-gate-after-lint combination).
- **`jfmt` is a live alternative to `google-java-format` here, and might sidestep the Checkstyle disagreement at the source.** [[Format on Edit Hook - Java (jfmt)]]'s Eclipse JDT formatter is genuinely configurable — indentation, brace placement, wrap width are all settings, not fixed behavior. In principle that means the Eclipse formatter profile could be tuned to actually match whatever Checkstyle enforces (or vice versa), rather than suppressing `Indentation` to paper over a gap between two tools that were never designed to agree. Untested here — swapping the format step for `jfmt --config-file=...` in place of the `java -jar google-java-format...` call above is the shape it would take, but the actual Eclipse-profile-vs-Checkstyle alignment work hasn't been done.
- **Still just a warn/annotate pattern for the lint half.** Consolidating into one script doesn't change that the lint step is `PostToolUse` feedback, not a block — see [[Lint Feedback Hook - Java]]'s own Notes on that.
- **Module-level lint is still slow.** Combining the two doesn't remove [[Lint Feedback Hook - Java]]'s existing caveat about whole-module Checkstyle passes being expensive on every edit — the debounce/scoping ideas mentioned there still apply, just inside one script now instead of two.
