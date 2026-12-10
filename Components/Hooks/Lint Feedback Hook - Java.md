---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: lint-feedback
category: hook
language: Java
related:
  - "[[Hook]]"
  - "[[Format on Edit Hook - Java (google-java-format)]]"
  - "[[Format & Lint Hook - Java]]"
summary: "A PostToolUse hook that runs the project's Java linter (Checkstyle, PMD, or SpotBugs, via Maven or Gradle) after every Edit/MultiEdit/Write to a *.java file — scoped to the module that owns the file — and feeds any violations in that exact file back into Claude's context as additionalContext."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **`PostToolUse`** hook (matcher `Edit|MultiEdit|Write`, filtered to `*.java`) that runs the project's static analysis tool after Claude edits a Java file and injects any violations touching that file straight back into Claude's context via `additionalContext` — so Claude sees and can fix them on its very next turn instead of a separate CI run or human review catching them later.

## What it's for

Without this hook, a lint violation Claude introduces sits undetected until CI runs or a human reviews the diff — by then Claude has moved on to other work and the fix costs a context switch. This hook closes that loop immediately: the moment Claude finishes an `Edit` or `Write` on a `.java` file, the matching lint task runs, and if it flags anything in that file, the violation text is handed straight back to Claude as `additionalContext` so it can fix it on its very next turn.

This is a **warn/annotate pattern, not a block**. `PostToolUse` fires after the edit has already happened (see [[Hook]] — `PostToolUse` "can't undo anything"), so there's no exit-code-2 blocking semantics to reach for here; the hook's only job is to surface information, not to stop the edit.

## Setup

### Detecting the build tool

Client projects use either **Maven or Gradle** — never assume one. The hook script needs to detect which build tool a project uses before it can pick the right lint command. Every Java hook in this set sources one shared helper for that, `.claude/hooks/lib/detect-build-tool.sh` — **canonical copy in [[Session Start Context Hook - Java]]**; don't keep a second copy here (an earlier copy in this note checked Gradle before Maven while the others checked Maven first, so a repo with both build files detected differently depending on which note was copied last). Besides `detect_build_tool`, this hook uses its path helpers: `hook_file_path` (absolute `file_path`), `java_module` (which module of a multi-module build owns the file), `gradle_path`, and `mvn_cmd`/`gradle_cmd` (prefer the project's `./mvnw`/`./gradlew`).

### Lint commands by tool and build system

These tools analyze a whole module, not a single file — there's no "lint just this file" mode the way a formatter has. Both build-tool variants, for all three common Java lint tools (run from the project root; in a multi-module build, scope to the module that owns the file — Gradle `:<module>:checkstyleMain`, Maven `-pl <module>` — and use `checkstyleTest` / `-Dcheckstyle.includeTestSourceDirectory=true` when the edited file is under `src/test`):

| Tool | Gradle | Maven |
|---|---|---|
| Checkstyle | `./gradlew checkstyleMain -q` | `mvn checkstyle:check` (via `maven-checkstyle-plugin`) |
| PMD | `./gradlew pmdMain -q` | `mvn pmd:check` (via `maven-pmd-plugin`) |
| SpotBugs | `./gradlew spotbugsMain -q` | `mvn com.github.spotbugs:spotbugs-maven-plugin:check` |

Because these run against the whole module, the hook must narrow the result down to the one file it just touched — otherwise the context injected back to Claude is the entire module's violation list. The script reads Checkstyle's **XML report** (Gradle `build/reports/checkstyle/main.xml`/`test.xml`, Maven `target/checkstyle-result.xml`) and takes only the `<file name="...">` block whose path equals the edited file. That replaced an earlier `grep -F "$(basename …)"` over console output, which (tested 2026-10-01 on a real two-module Gradle build) pulled in violations from a same-named `Util.java` in the other module, would match `StringUtil.java` for `Util.java`, and printed nothing at all when Gradle reported the task `UP-TO-DATE` or `FROM-CACHE` (no console output, but the report is still there and still accurate). PMD and SpotBugs also write XML reports, so swapping tools means swapping the report path and the `awk` field names.

### The hook script

`.claude/hooks/lint-feedback.sh` (this example runs Checkstyle; swap in PMD's or SpotBugs's command per the table above, or try more than one):

```bash
#!/usr/bin/env bash
# .claude/hooks/lint-feedback.sh
set -uo pipefail

proj_dir="${CLAUDE_PROJECT_DIR:-}"; proj_dir="${proj_dir%/}"
[[ -n "$proj_dir" ]] || exit 0
# shellcheck source=/dev/null
source "$proj_dir/.claude/hooks/lib/detect-build-tool.sh" || exit 0

input=$(cat)
file_path=$(hook_file_path "$input")

# Only care about Java files that still exist.
[[ "$file_path" == *.java && -f "$file_path" ]] || exit 0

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
        additionalContext: ("Checkstyle violations in " + $file + ":\n" + $violations)
      }
    }'
fi

exit 0
```

### Config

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
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/lint-feedback.sh",
            "timeout": 120
          }
        ]
      }
    ]
  }
}
```

The matcher is intentionally broad (`Edit|MultiEdit|Write`, no file-extension filtering at the matcher level) — the script itself checks `tool_input.file_path` for a `.java` suffix and exits 0 immediately for anything else, per [[Hook]]'s guidance to scope hooks to what actually changed.

## Combining with a formatting hook

Running this alongside [[Format on Edit Hook - Java (google-java-format)]] doesn't guarantee "format, then lint" — Claude Code runs multiple hooks matched to the same event **in parallel**, with no ordering lever between two separate `PostToolUse` entries. Beyond the ordering question, Checkstyle's own official Google-style ruleset (`google_checks.xml`) has real, acknowledged disagreements with what `google-java-format` actually outputs — its `Indentation` module disagrees on nested-annotation line-wrapping and switch-case brace indentation, and `SingleLineJavadoc` flags formatter-collapsed Javadoc containing inline tags like `{@link}` as a violation (see [checkstyle/checkstyle#5171](https://github.com/checkstyle/checkstyle/issues/5171), [#3899](https://github.com/checkstyle/checkstyle/issues/3899), [#3762](https://github.com/checkstyle/checkstyle/issues/3762)). So even with perfect ordering, this hook can hand Claude "violations" that are really just the formatter doing its job. See [[Format & Lint Hook - Java]] for a consolidated hook script that enforces the order explicitly, and the specific Checkstyle config changes (suppressing `Indentation`, tuning `SingleLineJavadoc`) that stop the two tools from disagreeing.

## Notes

- **This only warns — it never blocks.** `PostToolUse` can't undo the edit and this script never emits `permissionDecision`. If Claude ignores the injected context, nothing stops the edit from standing; pair this with a real gate (e.g. a pre-commit or CI lint check) if a hard requirement is needed.
- **Module-level analysis is slow.** Unlike a formatter that only touches the file just edited, Checkstyle/PMD/SpotBugs compile and analyze the whole module every time this fires. Running it on *every* edit can make Claude noticeably slower to work with. Consider only running it every Nth edit, debouncing (skip if it last ran within some window), or scoping it to changed-files-since-last-commit rather than the whole module.
- **A `prompt`- or `agent`-type hook is an alternative** if raw tool output is too noisy to paste back verbatim — either can summarize the violations into a shorter, more actionable note for Claude instead of dumping the tool's raw stdout.
- **Bump the timeout.** A full module compile-and-lint pass is much slower than a formatter; the config above raises `timeout` well past the 60s a lighter hook might use.
