---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: graphql-schema-check
category: hook
language: GraphQL
related:
  - "[[Hook]]"
  - "[[Type Check Hook - TypeScript]]"
  - "[[Protected File Guard Hook - TypeScript]]"
  - "[[Test Gate Hook - TypeScript]]"
  - "[[Session Start Context Hook - TypeScript]]"
  - "[[Overnight Mode Hook]]"
summary: "For the schema-first API. On every .graphql edit, a PostToolUse hook diffs the schema against origin/main (or GRAPHQL_BASELINE_REF) with @graphql-inspector/core and warns about breaking and dangerous changes, then runs graphql-codegen and type-checks the regenerated types, in that order. A Stop hook blocks the turn while any breaking change remains that isn't deprecation-first or allowlisted, using the shared retry/give-up policy, so an unattended run records a needed break for the maintainer instead of stalling."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Two hooks sharing one script:
> - **`edit`** (`PostToolUse`, `*.graphql`/`*.gql`): **warn** about breaking and dangerous schema changes, then **regenerate the TypeScript types and type-check them**, in that order.
> - **`gate`** (`Stop`): **block** the end of the turn while the schema has a breaking change compared with the baseline, unless the change went through deprecation first or the maintainer allowlisted it. If Claude can't make it additive, the gate gives up after a few attempts and the break goes to the top of the morning report.

## What it's for

Breaking schema changes are worse for a mobile app than for a web app. **Old app versions stay installed on users' devices** for weeks or months: App Store review takes time, and many people never update. Removing a field, adding a required argument, or narrowing a type breaks sync for every installed version that still sends the old query. Here that sync carries planner documents and pack entitlements, so a break can make paid sticker packs look missing to paying users.

So the policy is **warn on the edit, block at the end of the turn**:

- Claude hears about the break immediately, while the change is still what it's working on.
- It can't finish the turn with the break in place.
- The two acceptable ways out are the normal ones:
  - **make it additive or deprecate first:** add the new field, mark the old one `@deprecated(reason: ...)`, remove it in a later release;
  - **have the maintainer allowlist a deliberate break**, e.g. for a field no released app ever queried. During an unattended run Claude can't do that, so it keeps the schema additive and records the request with `journal-cli.sh needs-you` (see [[Overnight Mode Hook]]). The maintainer decides in the morning.

The second job is **keeping generated types honest**. In a schema-first setup, resolver types (API) and operation types (RN app) come from `graphql-codegen`. If they fall behind the schema, TypeScript checks against an old contract and misses real breaks. That's why codegen and the type check live in this hook, run in sequence, rather than in [[Type Check Hook - TypeScript]] running in parallel. That hook deliberately skips `.graphql` edits for exactly this reason.

## Setup

### Packages (API workspace)

```bash
pnpm add -D graphql @graphql-inspector/core @graphql-codegen/cli \
  @graphql-codegen/typescript @graphql-codegen/typescript-resolvers \
  @graphql-codegen/client-preset @graphql-codegen/add
```

The script finds whichever workspace has `@graphql-inspector/core` installed and loads `graphql` and the inspector from there. That keeps them the same `graphql` instance, which the inspector requires.

### Codegen config and output location

Use `codegen.ts` at the repo root, and put output under `__generated__/` so [[Protected File Guard Hook - TypeScript]] blocks hand-edits to it (that note has the full config, including the `@generated` header). Also gitignore `**/__generated__/`, or commit it, but be consistent about which.

### Breaking compared with what: the baseline

- **Default: `origin/main`.** Anything already merged is assumed to be what shipped.
- **`GRAPHQL_BASELINE_REF`** overrides it. Once the app has real releases and a minimum supported version, point this at that release's tag (e.g. `GRAPHQL_BASELINE_REF=app-v1.4.0`), so "breaking" means breaking *for the oldest app still allowed to connect*. The stub raised this as an open question. It's now a setting, not a decision.
- **A ref that doesn't exist isn't silently ignored.** A typo'd `GRAPHQL_BASELINE_REF`, or a tag that was never fetched, used to switch the check off without a word. Now the edit message says the check was skipped, the gate shows the maintainer a `systemMessage`, and one `warning` is journaled per session.

### Deprecation-first is built in

The diff runs with `@graphql-inspector/core`'s `suppressRemovalOfDeprecatedField` rule. Removing a field that's **already `@deprecated` in the baseline** is reported as *dangerous*, not *breaking*, and doesn't block. So the two-step path Claude is told to take actually clears the gate.

### Schema vs operations, by content

Each `.graphql` file is sorted by what it contains, with no config needed: type, enum, input, scalar, interface, union, and directive definitions, plus `extend` extensions, count as **schema**; `query`/`mutation`/`subscription`/`fragment` documents are **client operations**. Schema definitions from every file are merged and built with `graphql`'s `buildASTSchema` (checked: `extend type Query` in a second file merged correctly).

If the repo holds a **second schema** (an Apollo client-only schema in the app, a vendored third-party SDL), its types collide with the API's (`There can be only one type named "Query"`). Set `GRAPHQL_SCHEMA_RE` to an extended regex on the repo-relative path, e.g. `GRAPHQL_SCHEMA_RE='^apps/api/'`, to limit the diff to the API's files. Operations elsewhere are unaffected; codegen still validates them. When the *baseline* schema doesn't build, there's nothing to diff against and nothing Claude can fix, so the gate journals a `warning` and passes instead of blocking. An edit that only touches operations skips the diff but still runs codegen, which validates every operation against the schema.

### The allowlist: `.graphql-breaking-allow`

One schema path per line (`Type.field` or `Type.field.argument`), with a `#` comment giving the reason:

```text
# path                # reason
Query.pack.locale     # pack() not shipped in any released app yet
```

Allowlisted breaks are still reported on edit, labeled as allowlisted, but they don't block. [[Protected File Guard Hook - TypeScript]] blocks Claude from editing this file. The gate's message tells Claude to record the request as a `needs-you` journal item and keep the additive version, so a deliberate break always gets a human decision, just not one that anyone has to be awake for.

### The scripts

`.claude/hooks/lib/graphql-diff.cjs` builds both schemas and runs the inspector:

```js
// .claude/hooks/lib/graphql-diff.cjs
// Usage: node graphql-diff.cjs <dir-that-has-@graphql-inspector/core> < input.json
// input.json = { old: [{path, sdl}], new: [{path, sdl}], allow: ["Query.x", ...] }
// Prints JSON: { breaking: [...], allowed: [...], dangerous: [...], error?: "...", baseline_error?: "..." }
//   error          = the working-tree schema doesn't parse/build (Claude's to fix)
//   baseline_error = the baseline schema doesn't build (nothing to diff against; not Claude's to fix)
const { createRequire } = require("module");
const path = require("path");

const req = createRequire(path.join(process.argv[2], "package.json"));
const { parse, buildASTSchema, Kind } = req("graphql");
const { diff, DiffRule, CriticalityLevel } = req("@graphql-inspector/core");

const SCHEMA_KINDS = new Set([
  Kind.SCHEMA_DEFINITION, Kind.SCHEMA_EXTENSION, Kind.DIRECTIVE_DEFINITION,
  Kind.SCALAR_TYPE_DEFINITION, Kind.OBJECT_TYPE_DEFINITION, Kind.INTERFACE_TYPE_DEFINITION,
  Kind.UNION_TYPE_DEFINITION, Kind.ENUM_TYPE_DEFINITION, Kind.INPUT_OBJECT_TYPE_DEFINITION,
  Kind.SCALAR_TYPE_EXTENSION, Kind.OBJECT_TYPE_EXTENSION, Kind.INTERFACE_TYPE_EXTENSION,
  Kind.UNION_TYPE_EXTENSION, Kind.ENUM_TYPE_EXTENSION, Kind.INPUT_OBJECT_TYPE_EXTENSION,
]);

// Keep only the schema definitions (type/enum/input/... and extensions) from each
// file; query/mutation/fragment documents are client operations, not schema.
function schemaFrom(files, label) {
  const defs = [];
  for (const f of files) {
    let doc;
    try { doc = parse(f.sdl); } catch (e) {
      throw new Error(`${label} ${f.path} does not parse: ${e.message}`);
    }
    for (const d of doc.definitions) if (SCHEMA_KINDS.has(d.kind)) defs.push(d);
  }
  if (defs.length === 0) return null;
  return buildASTSchema({ kind: Kind.DOCUMENT, definitions: defs });
}

(async () => {
  const input = JSON.parse(require("fs").readFileSync(0, "utf8"));
  const out = { breaking: [], allowed: [], dangerous: [] };
  let oldSchema, newSchema;
  try { oldSchema = schemaFrom(input.old, "baseline"); } catch (e) {
    out.baseline_error = String(e.message || e); console.log(JSON.stringify(out)); return;
  }
  try {
    newSchema = schemaFrom(input.new, "working-tree");
    if (!newSchema || !oldSchema) { console.log(JSON.stringify(out)); return; }
    const allow = new Set(input.allow || []);
    // Removing a field that was already @deprecated is DANGEROUS, not BREAKING:
    // deprecate first, remove in a later release.
    const changes = await diff(oldSchema, newSchema, [DiffRule.suppressRemovalOfDeprecatedField]);
    for (const c of changes) {
      const item = { path: c.path || "", message: c.message };
      if (c.criticality.level === CriticalityLevel.Breaking) {
        (allow.has(item.path) ? out.allowed : out.breaking).push(item);
      } else if (c.criticality.level === CriticalityLevel.Dangerous) {
        out.dangerous.push(item);
      }
    }
  } catch (e) {
    out.error = String(e.message || e);
  }
  console.log(JSON.stringify(out));
})();
```

`.claude/hooks/graphql-schema-check.sh` (sources the shared helper from [[Session Start Context Hook - TypeScript]], and calls `type-check.sh` from [[Type Check Hook - TypeScript]] once per affected tsconfig):

```bash
#!/usr/bin/env bash
# .claude/hooks/graphql-schema-check.sh edit|gate
#   edit (PostToolUse, Edit|Write on *.graphql/*.gql): breaking-change diff vs the
#        baseline ref -> codegen -> type-check the regenerated types. Warns only.
#   gate (Stop): blocks (exit 2) while the working schema has breaking changes
#        vs the baseline that aren't in .graphql-breaking-allow.
set -uo pipefail

mode="${1:-edit}"
input="$(cat)"
proj_dir="${CLAUDE_PROJECT_DIR:-$(pwd)}"
source "$proj_dir/.claude/hooks/lib/detect-package-manager.sh"
source "$proj_dir/.claude/hooks/lib/run-journal.sh"
source "$proj_dir/.claude/hooks/lib/stop-gate.sh"
cd "$proj_dir" 2>/dev/null || exit 0
git rev-parse --is-inside-work-tree >/dev/null 2>&1 || exit 0
export FORCE_COLOR=0 NO_COLOR=1
# Without these the check can't run at all. Say so (to the maintainer) instead of passing silently.
if ! command -v jq >/dev/null 2>&1 || ! command -v node >/dev/null 2>&1 || ! declare -F gate_should_block >/dev/null; then
  [[ "$mode" == "gate" ]] && printf '{"systemMessage":"GraphQL schema gate skipped: jq, node or .claude/hooks/lib/stop-gate.sh is missing."}\n'
  exit 0
fi

journal_init "$input"
if [[ "$mode" == "gate" ]]; then
  :   # no stop_hook_active shortcut — lib/stop-gate.sh decides when to give up
else
  file_path="$(echo "$input" | jq -r '.tool_input.file_path // empty')"
  case "$file_path" in *.graphql|*.gql) ;; *) exit 0 ;; esac
  [[ "$file_path" == */node_modules/* || "$file_path" == */__generated__/* ]] && exit 0
  rel_file="${file_path#"$proj_dir"/}"
fi

# --- Baseline: GRAPHQL_BASELINE_REF (e.g. the oldest supported release tag), else origin/main ---
base="${GRAPHQL_BASELINE_REF:-}"
if [[ -z "$base" ]]; then
  for ref in origin/main origin/master; do
    git rev-parse --verify -q "$ref" >/dev/null 2>&1 && { base="$ref"; break; }
  done
fi
# A typo'd GRAPHQL_BASELINE_REF (or an unfetched tag) must not silently switch the check off.
base_missing=""
if [[ -n "$base" ]] && ! git rev-parse --verify -q "$base^{commit}" >/dev/null 2>&1; then
  base_missing="$base"; base=""
fi

# Which package can load graphql + @graphql-inspector/core (usually the API workspace)?
inspector_dir=""
for dir in . $(list_workspaces "$proj_dir"); do
  [[ -d "$dir/node_modules/@graphql-inspector/core" ]] && { inspector_dir="$(cd "$dir" && pwd)"; break; }
done

is_graphql() { grep -E '\.(graphql|gql)$' | grep -vE '(^|/)(node_modules|__generated__)/'; }
# GRAPHQL_SCHEMA_RE (ERE on the repo-relative path, e.g. '^apps/api/') limits which files feed the
# schema diff. Needed when the repo holds a second schema (a client-only schema, a vendored
# third-party SDL) whose types would collide with the API's ("There can be only one type named Query").
schema_files() { if [[ -n "${GRAPHQL_SCHEMA_RE:-}" ]]; then grep -E "$GRAPHQL_SCHEMA_RE"; else cat; fi; }

# Returns the diff result JSON, or empty if there's nothing to compare.
run_diff() {
  [[ -n "$base" && -n "$inspector_dir" ]] || return 0
  local new_files old_files allow payload
  new_files=$( { git ls-files; git ls-files -o --exclude-standard; } | is_graphql | schema_files | sort -u)
  old_files=$(git ls-tree -r --name-only "$base" 2>/dev/null | is_graphql | schema_files)
  allow=$( [[ -f .graphql-breaking-allow ]] && sed -E 's/#.*//; s/[[:space:]]+$//; /^[[:space:]]*$/d' .graphql-breaking-allow || true)
  payload=$(jq -n \
    --argjson old "$(while IFS= read -r f; do [[ -n "$f" ]] && jq -n --arg p "$f" --arg s "$(git show "$base:$f")" '{path:$p, sdl:$s}'; done <<< "$old_files" | jq -s .)" \
    --argjson new "$(while IFS= read -r f; do [[ -n "$f" && -f "$f" ]] && jq -n --arg p "$f" --rawfile s "$f" '{path:$p, sdl:$s}'; done <<< "$new_files" | jq -s .)" \
    --argjson allow "$(echo "$allow" | jq -R . | jq -s 'map(select(length > 0))')" \
    '{old:$old, new:$new, allow:$allow}')
  echo "$payload" | node "$proj_dir/.claude/hooks/lib/graphql-diff.cjs" "$inspector_dir"
}

format_items() { jq -r --arg k "$2" '.[$k][] | "- \(.path): \(.message)"' <<< "$1"; }

# ================= gate =================
if [[ "$mode" == "gate" ]]; then
  # Every passing exit goes through gate_passed, so blocks from an earlier turn that Claude
  # fixed by reverting don't carry over and shorten the next break's retry budget.
  pass() { gate_passed graphql-gate; exit 0; }
  if [[ -n "$base_missing" ]]; then
    marker="$proj_dir/.claude/hooks/state/graphql-nobase-${JOURNAL_SESSION:-nosession}"
    [[ -f "$marker" ]] || { mkdir -p "$(dirname "$marker")"; touch "$marker"; journal graphql-gate warning "Schema gate not running: baseline ref '$base_missing' doesn't exist here (typo, or the tag isn't fetched)."; }
    printf '%s\n' "$(jq -nc --arg m "GraphQL schema gate skipped: baseline ref '$base_missing' not found." '{systemMessage:$m}')"
    exit 0
  fi
  [[ -z "$base" ]] && pass
  changed=$( { git diff --name-only "$base"; git ls-files -o --exclude-standard; } 2>/dev/null | is_graphql)
  [[ -z "$changed" ]] && pass            # no GraphQL changes on this branch — nothing to gate
  result=$(run_diff); [[ -z "$result" ]] && pass
  if [[ -n "$(jq -r '.baseline_error // empty' <<< "$result")" ]]; then
    journal graphql-gate warning "Schema gate skipped: the baseline ($base) schema doesn't build: $(jq -r .baseline_error <<< "$result")"
    pass                                 # nothing Claude can fix; set GRAPHQL_SCHEMA_RE if it's a second schema
  fi
  if [[ -n "$(jq -r '.error // empty' <<< "$result")" ]]; then
    summary="working-tree schema doesn't build: $(jq -r .error <<< "$result")"
    gate_should_block graphql-gate "$summary" || exit 0
    { echo "GraphQL schema gate: $summary"; gate_block_hint; } >&2
    exit 2
  fi
  if [[ "$(jq '.breaking | length' <<< "$result")" -gt 0 ]]; then
    items=$(format_items "$result" breaking)
    gate_should_block graphql-gate "breaking changes vs $base: $(echo "$items" | sed 's/^- //' | paste -sd';' -)" || exit 0
    {
      echo "GraphQL schema gate: breaking changes vs $base. Installed app versions still query the old shape."
      echo "$items"
      echo "Fix: make it additive, or deprecate first (@deprecated now, remove in a later release)."
      echo "If a break is truly needed, keep the additive version for now and record the request for the maintainer:"
      echo "  bash .claude/hooks/journal-cli.sh needs-you \"GraphQL: want to <change> because <reason>; needs an entry in .graphql-breaking-allow\""
    } >&2
    exit 2
  fi
  pass
fi

# ================= edit =================
msg=""
result=$(run_diff)
if [[ -n "$result" ]]; then
  err=$(jq -r '.error // empty' <<< "$result")
  base_err=$(jq -r '.baseline_error // empty' <<< "$result")
  if [[ -n "$base_err" ]]; then
    msg+="(Breaking-change check skipped: the baseline schema at $base doesn't build (${base_err%.}); if the repo has a second schema, set GRAPHQL_SCHEMA_RE.)"$'\n'
  elif [[ -n "$err" ]]; then
    msg+="Schema doesn't build: $err"$'\n'
  else
    n_break=$(jq '.breaking | length' <<< "$result")
    (( n_break > 0 )) && journal graphql-check warning "Breaking schema change(s) introduced in $rel_file: $(format_items "$result" breaking | sed 's/^- //' | paste -sd';' -)"
    (( n_break > 0 )) && msg+="BREAKING schema changes vs $base (installed app versions still use the old shape; this hook's Stop gate will block the turn until they're fixed or allowlisted):"$'\n'"$(format_items "$result" breaking)"$'\n'
    [[ "$(jq '.dangerous | length' <<< "$result")" -gt 0 ]] && msg+="Dangerous (not breaking, but old clients may mishandle):"$'\n'"$(format_items "$result" dangerous)"$'\n'
    [[ "$(jq '.allowed | length' <<< "$result")" -gt 0 ]] && msg+="Breaking but allowlisted in .graphql-breaking-allow:"$'\n'"$(format_items "$result" allowed)"$'\n'
  fi
elif [[ -n "$base_missing" ]]; then
  msg+="(Breaking-change check skipped: baseline ref '$base_missing' doesn't exist here — check GRAPHQL_BASELINE_REF / fetch the tag.)"$'\n'
elif [[ -z "$inspector_dir" ]]; then
  msg+="(Breaking-change check skipped: @graphql-inspector/core isn't installed in any workspace.)"$'\n'
fi

# --- Codegen, then type-check what it wrote (in that order — see note) ---
codegen_cfg=""
for name in codegen.ts codegen.js codegen.mjs codegen.cjs codegen.yml codegen.yaml codegen.json .graphqlrc.ts .graphqlrc.yml; do
  [[ -f "$proj_dir/$name" ]] && { codegen_cfg="$proj_dir/$name"; break; }
done
if [[ -n "$codegen_cfg" && -z "$(jq -r '.error // empty' <<< "${result:-{\}}")" ]]; then
  marker=$(mktemp); trap 'rm -f "$marker"' EXIT
  sleep 1   # make sure codegen output is strictly newer than the marker
  if ! cg_out=$(pm_exec "$proj_dir" graphql-codegen --config "$codegen_cfg" 2>&1); then
    esc=$(printf '\033')   # BSD sed has no \x1b escape
    msg+="graphql-codegen failed (schema or an operation document is invalid):"$'\n'"$(echo "$cg_out" | sed -E "s/${esc}\\[[0-9;]*m//g" | grep -vE '^[[:space:]]*(✔|❯|→)' | awk '!seen[$0]++' | tail -n 15)"$'\n'
  else
    # One representative regenerated file per tsconfig -> Type Check Hook's baseline logic.
    if [[ -x "$proj_dir/.claude/hooks/type-check.sh" ]]; then
      seen=""
      while IFS= read -r gen; do
        [[ -z "$gen" ]] && continue
        tsc_cfg=$(find_up "$gen" tsconfig.json) || continue
        grep -qxF "$tsc_cfg" <<< "$seen" && continue
        seen+="$tsc_cfg"$'\n'
        tc=$(jq -n --arg f "$gen" '{tool_input:{file_path:$f}}' | "$proj_dir/.claude/hooks/type-check.sh" \
               | jq -r '.hookSpecificOutput.additionalContext // empty')
        [[ -n "$tc" ]] && msg+="After codegen — $tc"$'\n'
      done < <(find "$proj_dir" \( -name node_modules -o -name .git -o -name .claude -o -name Pods \) -prune \
                 -o -newer "$marker" -type f \( -name '*.ts' -o -name '*.tsx' \) -print 2>/dev/null)
    fi
  fi
fi

if [[ -n "$msg" ]]; then
  jq -n --arg m "GraphQL check for $rel_file:"$'\n'"$msg" '{hookSpecificOutput: {hookEventName: "PostToolUse", additionalContext: $m}}'
fi
exit 0
```

## Usage

`.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write|MultiEdit",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/graphql-schema-check.sh edit",
            "timeout": 180
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/graphql-schema-check.sh gate",
            "timeout": 60
          }
        ]
      }
    ]
  }
}
```

The `gate` runs in parallel with [[Test Gate Hook - TypeScript]] on `Stop`. That's fine: two independent checks, and either one blocking keeps Claude working. It exits immediately when nothing `.graphql` differs from the baseline, so most turns cost nothing.

What Claude sees on a rename (`Pack.title` → `Pack.name`) while the RN app still queries `title`:

```text
GraphQL check for apps/api/src/schema/packs.graphql:
BREAKING schema changes vs origin/main (installed app versions still use the old shape; this hook's Stop gate will block the turn until they're fixed or allowlisted):
- Pack.title: Field 'title' was removed from object type 'Pack'
graphql-codegen failed (schema or an operation document is invalid):
✖ Generate [FAILED: GraphQL Document Validation failed with 1 errors;
  Error 0: Cannot query field "title" on type "Pack".
```

## Notes

- **Review fixes (2026-10-01).** Every passing gate run now calls `gate_passed`, including the early exits (no `.graphql` changes left after a revert). Before, a break Claude fixed by reverting left its block count behind, so the next break in the same session got fewer attempts and was journaled as "gave up after 3 attempts" after only one or two. Also: a missing `jq`/`node`/`stop-gate.sh` is reported to the maintainer at Stop instead of passing silently; the `CLAUDE_PROJECT_DIR`-unset crash is gone; the `find` for regenerated files prunes `node_modules`, `.git` and `Pods` instead of walking them; ANSI stripping and `\s` were made BSD-safe; the edit hook also matches `MultiEdit`. Tested 2026-10-01 with graphql 17.0.2, @graphql-inspector/core 8.0.0, @graphql-codegen/cli 7.4.3 and TypeScript 7.0.2.
- **The gate doesn't re-run codegen.** An operation document that no longer validates (but with no breaking *schema* change) is reported on the edit, not blocked at Stop. [[Test Gate Hook - TypeScript]]'s `typecheck` catches the stale generated types it leaves behind.
- **Unattended behavior (2026-09-29).** The `gate` no longer lets Claude stop on its second try (`stop_hook_active`). It uses the shared policy in [[Overnight Mode Hook]]: it keeps blocking while each attempt changes something, and gives up after `GATE_MAX_BLOCKS` (default 3) or an attempt with no change, journaling `gave-up` with the breaking paths for the morning report. Breaking changes introduced on edit are also journaled as warnings. Tested with a rename left in place: blocked once, gave up on the unchanged retry, and passed after the schema was restored.

- **Checked end-to-end on 2026-09-28** (graphql 17.0, @graphql-inspector/core 8.0, graphql-codegen 7.4, TypeScript 7.0) against a test monorepo with an API and an RN app:
  - a rename was reported as breaking, codegen failed on the app's operation, and the gate blocked;
  - deprecate-first (keep `title @deprecated`, add `name`) was not breaking, the gate passed, and the type check caught the resolver that didn't return `name` yet;
  - adding a required argument was breaking and blocked, then passed once allowlisted;
  - invalid SDL was reported, with codegen skipped and the gate blocked.
- **Type errors after codegen follow Type Check's rules:** only *new* errors are reported, and each is reported once (see [[Type Check Hook - TypeScript]]). The full `typecheck` in [[Test Gate Hook - TypeScript]] is what finally blocks on anything still red.
- **"Dangerous" isn't blocked, but read it.** Adding an enum value is the classic case: old app versions receiving a value they don't know about can crash or mis-render if the client code switches over the enum exhaustively. Clients should handle unknown enum values.
- **Allowlist paths are exact.** They're matched against the inspector's change path (`Pack.title`, `Query.pack.locale`). Entries don't expire, so prune them once the baseline moves past them.
- **`sleep 1` before codegen** makes codegen's output strictly newer than the marker file, so `find -newer` reliably identifies what codegen wrote on filesystems with one-second timestamp resolution. That adds one second to schema edits only.
- **Warn-then-block, not block-before-edit.** A `PreToolUse` version would have to apply the `Edit`'s `old_string` → `new_string` to a temporary copy before diffing. That was the stricter option offered and not chosen. The Stop gate gives the same guarantee (a breaking change can't end a turn) without slowing down every schema edit.
- **Schema design judgment isn't covered here:** nullability choices, pagination shape, and how entitlements are exposed (the entitlement record shape is in [[Purchases Skill - React Native]]). Those are candidates for a GraphQL skill. This hook only enforces the mechanical contract.
