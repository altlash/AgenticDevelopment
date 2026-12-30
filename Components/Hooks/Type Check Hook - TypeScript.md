---
maturity: incubating
maturitySince: 2026-12-14
version: "0.1"
componentId: type-check
category: hook
language: TypeScript
related:
  - "[[Hook]]"
  - "[[Session Start Context Hook - TypeScript]]"
  - "[[Format & Lint Hook - TypeScript (Prettier + ESLint)]]"
  - "[[Format & Lint Hook - TypeScript (Biome)]]"
  - "[[Test on Edit Hook - TypeScript]]"
  - "[[Test Gate Hook - TypeScript]]"
  - "[[GraphQL Schema Check Hook - GraphQL]]"
summary: "A PostToolUse hook that runs tsc --noEmit (incremental) for the edited file's nearest tsconfig and reports only the type errors this edit introduced, in that file or in files that depend on it. It compares against a rolling baseline keyed without line numbers, and it exists because neither Metro nor babel-based Jest type-checks anything."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **`PostToolUse`** hook (matcher `Edit|MultiEdit|Write`, filtered to `*.ts`/`*.tsx`/`*.mts`/`*.cts`) that runs `tsc --noEmit` for the `tsconfig.json` that owns the edited file. It sends back **only the type errors this edit introduced**, including errors in *other* files the change spread to, as `additionalContext`. The Java set has no equivalent, because there every build and test run compiles first.

## What it's for

In this stack **nothing type-checks by default**:

- **Metro** (the React Native bundler) removes type annotations and ships whatever remains.
- **Jest with `babel-jest`**, the RN default, also just removes types. This was checked directly on 2026-09-28: a file containing `const oops: string = 5` passed its Jest test (exit 0), and `tsc --noEmit` rejected it with `TS2322`.
- On the Node side, `tsx`, `ts-node --transpile-only`, esbuild, and Vitest all transpile without checking types.

So Claude can end a turn with green tests and a broken type contract. In a canvas app like this, types carry a lot of the correctness burden: GraphQL-generated resolver and operation types, the JSONB sticker-state shape (`position`/`rotation`/`scale`), and the entitlement types that decide whether someone owns a pack. The compiler is the main safety net for all of those, so it should run on the edit, not only at the end of the turn.

## Setup

### "Only new errors," settled by a baseline

The stub listed two options: (a) compare against a before-state, or (b) keep the repo at zero errors and report everything. The script below uses **(a), which covers (b)**. In a repo held at zero errors every error is new, so both behave the same, and a repo that picks up legacy errors keeps working without a policy change.

| Situation | What Claude sees |
|---|---|
| First run for a tsconfig (no baseline yet) | Errors in the **edited file** only. Everything else becomes the baseline and isn't reported. |
| Edit adds errors anywhere in that tsconfig's program | **"This edit introduced N new type error(s)"**, with the full `file(line,col): error TSxxxx` lines, including errors in other files |
| Edited file has errors, none of them new | One low-key line: "still has N pre-existing type error(s)" |
| Edit clears errors | "This edit cleared N type error(s)." |
| Nothing changed | Silent |
| `tsc` can't run at all (bad config, TypeScript not installed) | "Type check could not run" plus the tail of the output |

The baseline rolls forward: after every run, the current error set *becomes* the baseline for the next run.

### Keyed without line numbers

Errors are compared by **file + TS code + message**, not by position. Otherwise, inserting two lines at the top of a file would shift every existing error and make them all look new. (Checked: adding blank lines above a pre-existing error still reported "still has 1 pre-existing".) The line numbers are kept only in the text shown to Claude.

### Why `.graphql` edits are skipped

A schema edit triggers codegen in [[GraphQL Schema Check Hook - GraphQL]], which regenerates the TypeScript types. If this hook also ran on that edit, the two would run **in parallel** (see [[Hook]]), and `tsc` would check against the *old* generated types and report errors that disappear once codegen finishes. So this hook ignores `.graphql` files, and the schema hook runs `tsc` itself after codegen, in one script. That's the same "one script when order matters" rule as [[Format & Lint Hook - Java]].

### The hook script

`.claude/hooks/type-check.sh` (sources the shared helper from [[Session Start Context Hook - TypeScript]]):

```bash
#!/usr/bin/env bash
# .claude/hooks/type-check.sh
# PostToolUse (Edit|MultiEdit|Write): run tsc for the edited file's tsconfig and report
# type errors this edit introduced — in this file or anywhere it ripples to.
set -uo pipefail

source "${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/lib/detect-package-manager.sh"

input="$(cat)"
file_path="$(echo "$input" | jq -r '.tool_input.file_path // empty')"
proj_dir="${CLAUDE_PROJECT_DIR:-.}"

[[ -z "$file_path" || ! -f "$file_path" ]] && exit 0
[[ "$file_path" == */node_modules/* ]] && exit 0
in_project "$file_path" || exit 0
# Canonical paths, so they compare cleanly with find_up's result and tsc's file lists.
proj_dir=$(project_root); file_path=$(abs_path "$file_path")
case "$file_path" in
  *.ts|*.tsx|*.mts|*.cts) ;;
  *) exit 0 ;;   # .graphql edits belong to GraphQL Schema Check Hook (it runs tsc after codegen)
esac

tsconfig=$(find_up "$file_path" tsconfig.json) || exit 0

# Solution-style tsconfig ("files": [] + "references", the Vite / Nx / project-references
# layout): `tsc -p` on it checks nothing, so pick the referenced project whose program
# actually contains the edited file. Only costs extra when the tsconfig has references.
if refs=$(pm_exec "$(dirname "$tsconfig")" tsc -p "$tsconfig" --showConfig 2>/dev/null \
            | jq -r '.references[]?.path' 2>/dev/null) && [[ -n "$refs" ]] \
   && ! pm_exec "$(dirname "$tsconfig")" tsc -p "$tsconfig" --listFilesOnly 2>/dev/null | grep -qxF "$file_path"; then
  while IFS= read -r ref; do
    ref="$(dirname "$tsconfig")/$ref"; [[ -d "$ref" ]] && ref="$ref/tsconfig.json"
    [[ -f "$ref" ]] || continue
    if pm_exec "$(dirname "$ref")" tsc -p "$ref" --listFilesOnly 2>/dev/null | grep -qxF "$file_path"; then
      tsconfig="$ref"; break
    fi
  done <<< "$refs"
fi

ts_dir=$(dirname "$tsconfig")
rel_ts="${ts_dir#"$proj_dir"}"; rel_ts="${rel_ts#/}"
ts_name=$(basename "$tsconfig" .json); [[ "$ts_name" == tsconfig ]] && ts_name="" # tsconfig.app.json -> "tsconfig.app"
slug=$(echo "${rel_ts:-root}${ts_name:+-$ts_name}" | tr -c 'A-Za-z0-9\n' '_')

state_dir="$proj_dir/.claude/hooks/state"
mkdir -p "$state_dir"
baseline="$state_dir/tsc-baseline-$slug.txt"
buildinfo="$state_dir/tsc-$slug.tsbuildinfo"
lock="$state_dir/tsc-$slug.lock"

# One tsc run per tsconfig at a time — Claude can issue parallel edits, and two
# runs would race on the same buildinfo and baseline files.
find "$lock" -maxdepth 0 -mmin +5 -exec rmdir {} \; 2>/dev/null   # stale lock from a killed run
got_lock=false
for _ in $(seq 1 120); do mkdir "$lock" 2>/dev/null && { got_lock=true; break; }; sleep 0.5; done
# Only remove the lock if this run took it; after a 60s wait, run anyway without it.
$got_lock && trap 'rmdir "$lock" 2>/dev/null' EXIT INT TERM

output=$(pm_exec "$ts_dir" tsc --noEmit --pretty false --incremental \
           --tsBuildInfoFile "$buildinfo" -p "$tsconfig" 2>&1)
code=$?

# tsc prints one "file(line,col): error TSxxxx: message" line per error.
error_lines=$(echo "$output" | grep -E '^[^ ].*\([0-9]+,[0-9]+\): error TS[0-9]+: ' || true)

if [[ $code -ne 0 && -z "$error_lines" ]]; then
  jq -n --arg tail "$(echo "$output" | tail -n 20)" '{hookSpecificOutput: {hookEventName: "PostToolUse",
    additionalContext: ("Type check could not run (tsc failed before reporting any type errors — check tsconfig / that typescript is installed):\n" + $tail)}}'
  exit 0
fi

# Comparison key = project-relative file + code + message, WITHOUT line/column,
# so an edit that only shifts lines doesn't make old errors look new.
to_keys() {
  sed -E 's/^(.*)\([0-9]+,[0-9]+\): error (TS[0-9]+): (.*)$/\1|\2|\3/' \
    | while IFS= read -r k; do [[ -n "$k" ]] && echo "${rel_ts:+$rel_ts/}$k"; done | sort
}
current=$(echo "$error_lines" | to_keys)
rel_file="${file_path#"$proj_dir"/}"
# tsc prints paths relative to ts_dir; match the edited file's path exactly at line start
# (a plain substring match would also count src/foo/src/a.ts for src/a.ts).
file_in_ts="${file_path#"$ts_dir"/}("
only_this_file() { awk -v p="$file_in_ts" 'index($0, p) == 1'; }
in_file=$(echo "$error_lines" | only_this_file | grep -c . || true)

if [[ ! -f "$baseline" ]]; then
  # First run for this tsconfig: nothing to compare against. Report only this file's
  # errors — the rest of the project's pre-existing errors become the baseline.
  echo "$current" > "$baseline"
  if (( in_file > 0 )); then
    shown=$(echo "$error_lines" | only_this_file | head -n 30)
    others=$(( $(echo "$current" | grep -c . || true) - in_file ))
    jq -n --arg f "$rel_file" --arg e "$shown" --arg o "$others" '{hookSpecificOutput: {hookEventName: "PostToolUse",
      additionalContext: ("Type errors in " + $f + " (first type-check run, no baseline yet; " + $o + " other pre-existing error(s) in this project not shown):\n" + $e)}}'
  fi
  exit 0
fi

new_keys=$(comm -13 "$baseline" <(echo "$current") | grep . || true)
fixed_count=$(comm -23 "$baseline" <(echo "$current") | grep -c . || true)
echo "$current" > "$baseline"

msg=""
if [[ -n "$new_keys" ]]; then
  # Map new keys back to the full tsc lines (with line numbers) for display.
  shown=""
  while IFS= read -r line; do
    k=$(echo "$line" | to_keys)
    grep -qxF "$k" <<< "$new_keys" && shown+="$line"$'\n'
  done <<< "$error_lines"
  n_new=$(echo "$new_keys" | grep -c .)
  msg="This edit to $rel_file introduced $n_new new type error(s) (including any in files that depend on it):"$'\n'"$(echo "$shown" | head -n 30)"
elif (( in_file > 0 )); then
  msg="$rel_file still has $in_file pre-existing type error(s); nothing new was introduced by this edit."
fi
(( fixed_count > 0 )) && msg="${msg:+$msg$'\n'}This edit cleared $fixed_count type error(s)."

if [[ -n "$msg" ]]; then
  jq -n --arg m "$msg" '{hookSpecificOutput: {hookEventName: "PostToolUse", additionalContext: $m}}'
fi
exit 0
```

State lives under `.claude/hooks/state/`, which should be gitignored (see [[Session Start Context Hook - TypeScript]]). There's one baseline file and one `.tsbuildinfo` per tsconfig, so an `apps/mobile` edit and an `apps/api` edit never share state.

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
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/type-check.sh",
            "timeout": 120
          }
        ]
      }
    ]
  }
}
```

It fires in parallel with [[Format & Lint Hook - TypeScript (Prettier + ESLint)]] (or [[Format & Lint Hook - TypeScript (Biome)]]) and [[Test on Edit Hook - TypeScript]] on the same event. There's no ordering problem: formatting never changes types, and test results don't depend on the type check.

## Notes

- **A new error is reported once.** Because the baseline rolls forward, if Claude ignores a reported error and makes another edit, that error is now "pre-existing" and only shows up in the low-key count for its file. That's deliberate, since repeating the same list after every edit is noise. The hard stop is [[Test Gate Hook - TypeScript]], whose `typecheck` step runs a full `tsc` and blocks the end of the turn if anything is still red.
- **Cross-workspace seam.** This hook checks the edited file's *own* tsconfig. Editing `packages/shared/src/stickerState.ts` type-checks the `shared` package, but `apps/mobile` has its own tsconfig and isn't rechecked here, unless the repo uses project references that pull `shared` into the app's program. A change in `shared` that breaks the app is caught by [[Test Gate Hook - TypeScript]], which runs `typecheck` on changed workspaces *and their dependents*. This is the same "narrow hook, broad gate" split as [[Test on Edit Hook - Java]] and [[Test Gate Hook - Java]].
- **Parallel edits are serialized per tsconfig.** Claude can issue several `Edit` calls at once. A `mkdir`-based lock (atomic, and it works on macOS, which has no `flock`) makes the second run wait for the first rather than race on the same baseline and `.tsbuildinfo`. A lock older than 5 minutes is treated as left over from a killed run and removed. If the lock still isn't free after 60 seconds the run goes ahead without it, and in that case it doesn't remove the other run's lock on exit.
- **Files outside the project are skipped**, and paths are compared in canonical (symlink-resolved) form, so a `CLAUDE_PROJECT_DIR` reached through a symlink still gets project-relative keys.
- **`--incremental` with `--noEmit` keeps repeat runs fast.** Only files affected since the last run are rechecked. First-run cost on a large RN app can still be several seconds. If it's consistently too slow per edit, move this hook to `Stop` and rely on the gate, rather than weakening the check.
- **Project references / solution-style tsconfigs.** If the nearest `tsconfig.json` has `references` and its own program doesn't contain the edited file (the `"files": []` solution layout Vite, Nx and many RN templates use), the hook checks the referenced tsconfig that does, found with `tsc --listFilesOnly`, and keeps a separate baseline for it. Checked 2026-10-01 on TypeScript 5.9: before this, `tsc -p` on the solution file checked nothing and the hook was silent on real errors; `--noEmit` with a `composite: true` referenced project reports errors normally. Cross-project errors that only `tsc -b` would surface (a referenced project's declarations going stale) are still left to [[Test Gate Hook - TypeScript]]'s `typecheck` script.
- **The baseline can go stale** after a branch switch or changes made outside Claude. Deleting `.claude/hooks/state/tsc-baseline-*.txt` is always safe: the next run is a "first run" again and reports only the edited file.
- **tsconfig errors show up as "new" errors.** A broken `tsconfig.json` produces `TS6046`-style diagnostics in the same format, so they're reported as new errors introduced by the edit. That's accurate enough, since the edit did break the check.
- **Tested 2026-09-28** on TypeScript 5.9 and 7.0 (the native Go compiler, which uses the same `file(line,col): error TSxxxx:` output format under `--pretty false`) on a Babel/Jest project: first run, a signature change that broke a *caller* in another file (reported against `src/transform.ts` while `src/util.ts` was the file edited), revert (reported as "cleared"), line shift (not reported as new), broken tsconfig, and non-TS files (ignored).

## Promotion log

- 2026-12-14: idea → incubating. Registered on a React Native app; its state files from 2026-12-11 show it ran. Incubating because it is installed. The idea-to-candidate checks have not been run, and no evaluation note exists yet.
