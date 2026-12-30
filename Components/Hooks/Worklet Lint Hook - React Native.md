---
maturity: incubating
maturitySince: 2026-12-14
version: "0.1"
componentId: worklet-lint
category: hook
language: React Native
related:
  - "[[Hook]]"
  - "[[Format & Lint Hook - TypeScript (Prettier + ESLint)]]"
  - "[[Format & Lint Hook - TypeScript (Biome)]]"
  - "[[Test on Edit Hook - TypeScript]]"
  - "[[Native Rebuild Reminder Hook - React Native]]"
  - "[[Session Start Context Hook - TypeScript]]"
  - "[[Overnight Mode Hook]]"
  - "[[Canvas Skill - React Native]]"
  - "[[Canvas Reviewer Subagent - React Native]]"
  - "[[Purchases Skill - React Native]]"
summary: "Two layers for Reanimated / worklets / Gesture Handler / Skia code. On every edit, a PostToolUse hook runs deterministic AST checks (JS-thread calls from worklets, shared values read during render, Skia objects rebuilt per render, APIs deprecated in the installed Reanimated major, babel plugin order). Once per turn, a Stop agent hook reviews the changed canvas and gesture files against a judgment checklist."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Two layers, as decided on 2026-09-28:
> 1. **On every edit** (`PostToolUse`, command hook): fast, deterministic checks on files that import `react-native-reanimated`, `react-native-worklets`, `react-native-gesture-handler`, or `@shopify/react-native-skia`, plus `babel.config.*`.
> 2. **Once per turn** (`Stop`, `agent` hook): a judgment review of the canvas and gesture files changed this turn, against a checklist the mechanical checks can't cover.

## What it's for

The sticker canvas (drag, resize, and rotate on a Skia surface) is where this app is most likely to break, and it breaks in ways that neither tests nor the type checker catch. The code runs on **two threads**: React on the JS thread, and worklets (gesture callbacks, animated styles, derived values) on the UI thread. Mixing them up causes crashes, silent no-ops, or dropped frames while a sticker is being dragged. [[Test on Edit Hook - TypeScript]] can't see that, because gestures and rendering don't meaningfully run in Jest.

The two layers split the work by what each is good at. Mechanical mistakes get caught on the edit, deterministically, in milliseconds. Things that need judgment (gesture composition, transform math, what gets captured into a worklet) get one review per turn, and only when canvas code actually changed.

## Setup

### Layer 1: deterministic checks (per edit)

These are AST checks, not grep. The stub's "pattern checks" became a small Node script using `@babel/parser` and `@babel/traverse`, because grep can't tell whether a line is *inside a worklet*, and every rule below depends on that. Babel is always present in a React Native project. The script resolves it through the workspace's `@babel/core`, so it works under pnpm's non-hoisted layout too.

**What counts as a worklet** (i.e. runs on the UI thread):

- functions with a `'worklet'` directive;
- callbacks passed to `useAnimatedStyle`, `useAnimatedProps`, `useDerivedValue`, `useAnimatedReaction`, `useAnimatedScrollHandler` (a function or an object of handlers such as `{ onScroll }`), `useFrameCallback`, `runOnUI`, or `scheduleOnUI`;
- the completion callback (last argument) of `withTiming`, `withSpring`, `withDecay`, and `withRepeat`;
- **Gesture Handler 3's hook API**: `onBegin` / `onActivate` / `onUpdate` / `onDeactivate` / `onFinalize` / `onTouches*` inside `usePanGesture({...})`, `usePinchGesture`, `useRotationGesture`, and the other `use…Gesture` hooks, **unless** the config has `runOnJS: true`;
- the older `Gesture.Pan().onUpdate(...)` builder chains (deprecated in Gesture Handler 3 but still supported), unless the chain includes `.runOnJS(true)`.

Everything else is ordinary JS.

| Rule | Flags | Example message |
|---|---|---|
| `js-call-in-worklet` | a React state setter (`set[A-Z]…`, excluding `setTimeout`/`setInterval`), `fetch`, or `navigation.*` / `router.*` / `Alert.*` / `AsyncStorage.*` / `Purchases.*` (RevenueCat) called directly in a worklet | `setSelected() runs on the JS thread but is called from a worklet (UI thread). Call it through scheduleOnRN(setSelected, ...args).` |
| `shared-value-read-in-render` | `sv.value` read or written in a component's or hook's render body, where `sv` came from `useSharedValue` / `useDerivedValue`. Reads inside event handlers, worklets, and `useMemo` are fine. | `scale.value used during render — React won't re-render when it changes…` |
| `skia-object-in-render` | `Skia.*(...)` constructors (`Skia.Path.Make()`, `Skia.Paint()`, `Skia.Path.MakeFromSVGString()`, …) directly in a component or hook body, not in `useMemo` / `useCallback` / `useDerivedValue` | `Skia object created directly in the render body — it's rebuilt on every render…` |
| `deprecated-api` | `runOnJS` / `runOnUI` when the **installed Reanimated is 4+** | `runOnJS is deprecated in Reanimated 4 (react-native-worklets). Use scheduleOnRN(fn, ...args)…` |
| `babel-plugin-order` | in `babel.config.*`, the worklets/Reanimated plugin not listed **last**; on Reanimated 4, still using `react-native-reanimated/plugin` | `'react-native-reanimated/plugin' must be the LAST entry in plugins…` |

**The Reanimated version is detected, not pinned.** The stub said to pin the Reanimated major before writing rules. Instead, the script reads the installed `react-native-reanimated/package.json` (falling back to the declared range) and adjusts its advice:

- **Reanimated 4:** suggests `scheduleOnRN(fn, ...args)` / `scheduleOnUI`, and flags `runOnJS` / `runOnUI` as deprecated.
- **Reanimated 3:** suggests `runOnJS(fn)(...args)`.

This was checked against the real packages on 2026-09-28. `react-native-worklets` 0.13 marks `runOnJS` as `@deprecated Use scheduleOnRN instead`, and `scheduleOnRN(fun, ...args)` takes the arguments directly rather than returning a function. Reanimated 4.7's `plugin/index.js` is just `require('react-native-worklets/plugin')`. Gesture Handler 3.3 marks the `Gesture` builder `@deprecated … migrate to the new, hook-based API`.

`.claude/hooks/lib/worklet-check.cjs`:

```js
// .claude/hooks/lib/worklet-check.cjs
// Usage: node worklet-check.cjs <workspace-dir> <file> <reanimated-major|0>
// Deterministic checks for UI-thread / JS-thread mistakes in Reanimated, Gesture
// Handler and Skia code. Prints one finding per line: "line:col [rule] message".
const { createRequire } = require("module");
const path = require("path");
const fs = require("fs");

const [wsDir, file, majorArg] = process.argv.slice(2);
// One readable line on failure (e.g. a syntax error mid-edit), not a stack trace.
process.on("uncaughtException", (e) => { console.error(String((e && e.message) || e).split("\n")[0]); process.exit(1); });
const reanimatedMajor = Number(majorArg) || 0;

// Babel is always present in a React Native project, but pnpm doesn't hoist it,
// so resolve parser/traverse relative to the workspace's @babel/core.
function load(name) {
  const req = createRequire(path.join(wsDir, "package.json"));
  try { return req(name); } catch {}
  const core = path.dirname(req.resolve("@babel/core/package.json"));
  return createRequire(path.join(core, "package.json"))(name);
}
const { parse } = load("@babel/parser");
const traverse = load("@babel/traverse").default;

// [babel-plugin-order] babel.config.*: the worklets / Reanimated plugin must be listed last.
if (/^babel\.config\.c?js$/.test(path.basename(file))) {
  let cfg = require(path.resolve(file));
  if (typeof cfg === "function") {
    const cache = Object.assign(() => {}, { forever() {}, never() {}, using() {}, invalidate() {} });
    // Mirror Babel's api.env(): no arg -> the env name; a string/array/function -> a boolean.
    // (Returning the name for api.env("production") made every env check truthy.)
    const envName = process.env.BABEL_ENV || process.env.NODE_ENV || "development";
    const env = (v) => v === undefined ? envName : typeof v === "function" ? v(envName)
      : Array.isArray(v) ? v.includes(envName) : v === envName;
    cfg = cfg({ cache, env, caller: () => undefined, version: "7.0.0", assertVersion() {} });
  }
  const names = (cfg.plugins || []).map((p) => (Array.isArray(p) ? p[0] : p)).map(String);
  const idx = names.findIndex((n) => /react-native-(worklets|reanimated)\/plugin/.test(n));
  if (idx !== -1 && idx !== names.length - 1) {
    console.log(`1:1 [babel-plugin-order] '${names[idx]}' must be the LAST entry in plugins (it's at position ${idx + 1} of ${names.length}). Otherwise worklets break at runtime. Restart Metro with --reset-cache after fixing.`);
  }
  if (reanimatedMajor >= 4 && idx !== -1 && names[idx].includes("react-native-reanimated/plugin")) {
    console.log("1:1 [babel-plugin-order] Reanimated 4 moved the plugin to 'react-native-worklets/plugin'. 'react-native-reanimated/plugin' still re-exports it, but switch to the worklets one.");
  }
  process.exit(0);
}

const code = fs.readFileSync(file, "utf8");
const ast = parse(code, { sourceType: "module", plugins: ["typescript", "jsx"], errorRecovery: true });
const findings = [];
const report = (node, rule, msg) =>
  findings.push(`${node.loc.start.line}:${node.loc.start.column + 1} [${rule}] ${msg}`);

// Callbacks the Reanimated / worklets Babel plugin turns into worklets.
const WORKLET_HOOKS = new Set(["useAnimatedStyle", "useAnimatedProps", "useDerivedValue",
  "useAnimatedReaction", "useAnimatedScrollHandler", "useFrameCallback", "useAnimatedGestureHandler",
  "runOnUI", "scheduleOnUI", "runOnUISync", "runOnUIAsync"]);
// Gesture Handler 3 hook API and the (deprecated) Gesture builder API.
const GESTURE_HOOKS = /^use(Pan|Pinch|Rotation|Tap|LongPress|Fling|Hover|Manual|Native)Gesture$/;
const GESTURE_CALLBACKS = new Set(["onBegin", "onStart", "onActivate", "onUpdate", "onChange", "onEnd",
  "onDeactivate", "onFinalize", "onTouchesDown", "onTouchesMove", "onTouchesUp", "onTouchesCancel",
  "onTouchesCancelled"]);
const MEMO_HOOKS = new Set(["useMemo", "useCallback", "useDerivedValue", "useAnimatedReaction", "useImage"]);
// Animation completion callbacks (the last argument) run on the UI thread too.
const ANIMATION_FNS = new Set(["withTiming", "withSpring", "withDecay", "withRepeat"]);
// Hooks whose object-of-callbacks argument is entirely workletized.
const WORKLET_HANDLER_OBJECTS = new Set(["useAnimatedScrollHandler", "useAnimatedGestureHandler"]);
const JS_SCHEDULERS = new Set(["runOnJS", "scheduleOnRN"]);

const calleeName = (c) => c.type === "Identifier" ? c.name
  : c.type === "MemberExpression" && c.property.type === "Identifier" ? c.property.name : null;
const isFn = (n) => n && ["FunctionExpression", "ArrowFunctionExpression", "FunctionDeclaration", "ObjectMethod"].includes(n.type);
const hasDirective = (fn) => fn.body && fn.body.directives && fn.body.directives.some((d) => d.value.value === "worklet");
const isComponentOrHook = (fnPath) => {
  const n = fnPath.node;
  let name = n.id && n.id.name;
  let decl = fnPath.parentPath;
  // const Badge = memo(() => ...) / React.forwardRef((props, ref) => ...)
  if (decl.isCallExpression() && ["memo", "forwardRef"].includes(calleeName(decl.node.callee))) decl = decl.parentPath;
  if (!name && decl.isVariableDeclarator() && decl.node.id.type === "Identifier") name = decl.node.id.name;
  return !!name && (/^[A-Z]/.test(name) || /^use[A-Z]/.test(name));
};

// Does a builder chain like Gesture.Pan().runOnJS(true).onUpdate(...) opt out of worklets?
function chainRunsOnJS(member) {
  let n = member;
  while (n) {
    if (n.type === "CallExpression") {
      if (calleeName(n.callee) === "runOnJS" && n.arguments[0] && n.arguments[0].value === true) return true;
      n = n.callee;
    } else if (n.type === "MemberExpression") n = n.object;
    else break;
  }
  return false;
}
function chainIsGestureBuilder(member) {
  let n = member;
  while (n) {
    if (n.type === "MemberExpression") { if (n.object.type === "Identifier" && n.object.name === "Gesture") return true; n = n.object; }
    else if (n.type === "CallExpression") n = n.callee;
    else break;
  }
  return false;
}

// Is this function node something that will run on the UI thread?
function isWorkletFn(fnPath) {
  const fn = fnPath.node;
  if (hasDirective(fn)) return true;
  const parent = fnPath.parentPath;
  if (parent.isCallExpression() && parent.node.arguments.includes(fn)) {
    const name = calleeName(parent.node.callee);
    if (WORKLET_HOOKS.has(name)) return true;
    if (ANIMATION_FNS.has(name) && parent.node.arguments[parent.node.arguments.length - 1] === fn) return true;
    if (GESTURE_CALLBACKS.has(name) && parent.node.callee.type === "MemberExpression"
        && chainIsGestureBuilder(parent.node.callee) && !chainRunsOnJS(parent.node.callee)) return true;
  }
  // useXGesture({ onUpdate: (e) => {...} }) — unless the config says runOnJS: true
  const prop = fnPath.parentPath;
  const keyName = prop.isObjectProperty() ? (prop.node.key.name || prop.node.key.value)
    : fnPath.isObjectMethod() ? (fn.key.name || fn.key.value) : null;
  const obj = prop.isObjectProperty() ? prop.parentPath : fnPath.isObjectMethod() ? fnPath.parentPath : null;
  if (keyName && obj && obj.isObjectExpression() && obj.parentPath.isCallExpression()) {
    const hook = calleeName(obj.parentPath.node.callee);
    if (WORKLET_HANDLER_OBJECTS.has(hook)) return true;   // useAnimatedScrollHandler({ onScroll, onEndDrag, ... })
    const runsOnJS = obj.node.properties.some((p) => p.key && (p.key.name === "runOnJS") && p.value && p.value.value === true);
    if (GESTURE_CALLBACKS.has(keyName) && GESTURE_HOOKS.test(hook || "") && !runsOnJS) return true;
  }
  return false;
}

// Names bound to useSharedValue / useDerivedValue results in this file.
const sharedValues = new Set();
// Names of functions in this file that are themselves worklets ('worklet' directive), e.g.
// const setClamped = (v) => { 'worklet'; ... }. Calling them from a worklet is correct.
const workletNames = new Set();

traverse(ast, {
  FunctionDeclaration(p) { if (p.node.id && hasDirective(p.node)) workletNames.add(p.node.id.name); },
  VariableDeclarator(p) {
    const init = p.node.init;
    if (p.node.id.type === "Identifier" && isFn(init) && hasDirective(init)) workletNames.add(p.node.id.name);
    if (p.node.id.type === "Identifier" && init && init.type === "CallExpression"
        && ["useSharedValue", "useDerivedValue", "makeMutable"].includes(calleeName(init.callee))) {
      sharedValues.add(p.node.id.name);
    }
  },
});

traverse(ast, {
  CallExpression(p) {
    const name = calleeName(p.node.callee);

    // [deprecated-api] Reanimated 4 / react-native-worklets
    if (reanimatedMajor >= 4 && p.node.callee.type === "Identifier" && (name === "runOnJS" || name === "runOnUI")) {
      report(p.node, "deprecated-api", name === "runOnJS"
        ? "runOnJS is deprecated in Reanimated 4 (react-native-worklets). Use scheduleOnRN(fn, ...args) — note it takes the args directly, it doesn't return a function."
        : "runOnUI is deprecated in Reanimated 4 (react-native-worklets). Use scheduleOnUI(worklet, ...args).");
    }

    // [js-call-in-worklet] React state setters / JS-only APIs called straight from a worklet
    const worklet = p.findParent((q) => isFn(q.node) && isWorkletFn(q));
    if (worklet) {
      const wrapped = p.findParent((q) => q.isCallExpression() && JS_SCHEDULERS.has(calleeName(q.node.callee)));
      const inner = p.findParent((q) => isFn(q.node));
      if (!wrapped && inner === worklet) {
        const c = p.node.callee;
        const obj = c.type === "MemberExpression" && c.object.type === "Identifier" ? c.object.name : null;
        const sched = reanimatedMajor >= 4 ? "scheduleOnRN(fn, ...args)" : "runOnJS(fn)(...args)";
        if (c.type === "Identifier" && !workletNames.has(c.name)
            && ((/^set[A-Z]/.test(c.name) && !/^set(Timeout|Interval|Immediate)$/.test(c.name)) || c.name === "fetch")) {
          report(p.node, "js-call-in-worklet", `${c.name}() runs on the JS thread but is called from a worklet (UI thread). Call it through ${sched.replace("fn", c.name)}.`);
        } else if (["navigation", "router", "Alert", "AsyncStorage", "Purchases"].includes(obj)) {
          const target = `${obj}.${c.property.name}`;
          report(p.node, "js-call-in-worklet", `${target}() is a JS-thread API called from a worklet (UI thread). Put the call in a plain function in the component (e.g. const onDone = () => ${target}(...)) and invoke it with ${sched.replace("fn", "onDone")}.`);
        }
      }
    }

    // [skia-object-in-render] Skia objects rebuilt on every render
    if (p.node.callee.type === "MemberExpression") {
      let root = p.node.callee; while (root.type === "MemberExpression") root = root.object;
      if (root.type === "Identifier" && root.name === "Skia") {
        const fn = p.findParent((q) => isFn(q.node));
        const memo = p.findParent((q) => q.isCallExpression() && MEMO_HOOKS.has(calleeName(q.node.callee)));
        if (fn && !memo && !isWorkletFn(fn) && isComponentOrHook(fn)) {
          report(p.node, "skia-object-in-render", "Skia object created directly in the render body — it's rebuilt on every render (and every drag frame that re-renders). Wrap in useMemo, or build it in useDerivedValue if it depends on shared values.");
        }
      }
    }
  },

  // [shared-value-read-in-render] sv.value read/written during React render
  MemberExpression(p) {
    const n = p.node;
    if (n.property.type !== "Identifier" || n.property.name !== "value" || n.computed) return;
    if (n.object.type !== "Identifier" || !sharedValues.has(n.object.name)) return;
    const fn = p.findParent((q) => isFn(q.node));
    if (fn && !isWorkletFn(fn) && isComponentOrHook(fn) && !p.findParent((q) => q.isCallExpression() && MEMO_HOOKS.has(calleeName(q.node.callee)))) {
      report(n, "shared-value-read-in-render", `${n.object.name}.value used during render — React won't re-render when it changes, and it forces a UI/JS thread sync. Read it inside useAnimatedStyle / useDerivedValue, or pass the shared value itself to Skia props.`);
    }
  },
});

for (const f of findings) console.log(f);
```

`.claude/hooks/worklet-lint.sh` (sources the shared helper from [[Session Start Context Hook - TypeScript]]):

```bash
#!/usr/bin/env bash
# .claude/hooks/worklet-lint.sh
# PostToolUse (Edit|Write): deterministic UI-thread / JS-thread checks on files that
# use Reanimated, worklets, Gesture Handler or Skia (and on babel.config.*).
set -uo pipefail

source "${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/lib/detect-package-manager.sh"

input="$(cat)"
file_path="$(echo "$input" | jq -r '.tool_input.file_path // empty')"
proj_dir="${CLAUDE_PROJECT_DIR:-.}"

[[ -z "$file_path" || ! -f "$file_path" || "$file_path" == */node_modules/* ]] && exit 0
command -v node >/dev/null 2>&1 || exit 0

case "$(basename "$file_path")" in
  babel.config.js|babel.config.cjs) ;;
  *.ts|*.tsx|*.js|*.jsx)
    # Cheap import check first — the vast majority of files exit here.
    grep -qE "from ['\"](react-native-reanimated|react-native-worklets|react-native-gesture-handler|@shopify/react-native-skia)(/[^'\"]*)?['\"]" "$file_path" || exit 0 ;;
  *) exit 0 ;;
esac

ws=$(find_package_root "$file_path") || exit 0
rel_file="${file_path#"$proj_dir"/}"

# Installed Reanimated major decides which API is current (runOnJS vs scheduleOnRN).
major=0
for dir in "$ws" "$proj_dir"; do
  pj="$dir/node_modules/react-native-reanimated/package.json"
  [[ -f "$pj" ]] && { major=$(jq -r '.version' "$pj" | cut -d. -f1); break; }
done
if [[ "$major" == 0 ]]; then   # not installed yet — fall back to the declared range
  major=$(jq -r '[(.dependencies // {}), (.devDependencies // {})] | add | ."react-native-reanimated" // "0"' "$ws/package.json" | grep -oE '[0-9]+' | head -n1)
fi

errfile=$(mktemp); trap 'rm -f "$errfile"' EXIT
findings=$(node "$proj_dir/.claude/hooks/lib/worklet-check.cjs" "$ws" "$file_path" "${major:-0}" 2>"$errfile")
if [[ $? -ne 0 ]]; then
  msg="Worklet checks couldn't run on $rel_file: $(head -n 3 "$errfile")"
elif [[ -n "$findings" ]]; then
  msg="Worklet/Skia checks for $rel_file (Reanimated ${major:-?}):"$'\n'"$findings"
else
  exit 0
fi
jq -n --arg m "$msg" '{hookSpecificOutput: {hookEventName: "PostToolUse", additionalContext: $m}}'
exit 0
```

### Layer 2: agent review (once per turn, at Stop)

An `agent`-type hook is a real subagent with file and command tools. It returns `{"ok": true}` or `{"ok": false, "reason": "..."}`. On `Stop`, `ok: false` keeps Claude working, with the `reason` as its next instruction. The hook's JSON input is substituted for `$ARGUMENTS` in the prompt. See [[Hook]].

A `Stop` hook **can't be made conditional** in config (the `if` field only works on tool events), so the agent always starts. To keep that cheap, its first step is a scope script. The script lists only canvas/gesture files changed on this branch (against the merge-base with `origin/main`, or `WORKLET_REVIEW_BASE`, so a file Claude already **committed** this turn is still reviewed) that **haven't already been reviewed in their current form** (it tracks content hashes in `.claude/hooks/state/worklet-reviewed.txt`), plus any file the previous round flagged. At most `WORKLET_MAX_FILES` (default 5) are listed per round, so one review fits the timeout; the rest come up at the next `Stop`. When there's nothing new, the agent answers `ok` right away.

When the agent finds a problem, it calls the scope script again with `--block <files>` before answering. That runs the **shared Stop-gate policy** from [[Overnight Mode Hook]] (`gate_should_block worklet-review …`): it journals `gate-blocked`, keeps blocking while Claude changes things, and gives up (journaling `gave-up` for the morning report) after `GATE_MAX_BLOCKS` or a round with no change. A flagged file is re-listed even if unchanged, so "Claude stopped again without touching it" is seen as no progress rather than slipping through as already reviewed. A round with nothing to review calls `gate_passed`.

`.claude/hooks/worklet-review-scope.sh`:

```bash
#!/usr/bin/env bash
# .claude/hooks/worklet-review-scope.sh <session_id>                 -> files to review
# .claude/hooks/worklet-review-scope.sh <session_id> --block <file>...  -> BLOCK | GIVE-UP
# Called by the Stop agent review.
#   Listing: prints "base=<sha>" then the Reanimated/worklets/Gesture Handler/Skia files changed
#   on this branch (vs the merge-base with origin/main, so files Claude already committed this
#   turn still count; plus uncommitted and untracked) that haven't been reviewed in their current
#   form, plus any file the last round flagged. Prints nothing when there's nothing to review.
#   --block: the agent found problems. Runs the shared Stop-gate policy (lib/stop-gate.sh):
#   prints BLOCK (respond ok:false) or GIVE-UP (respond ok:true; it's journaled for the morning).
set -uo pipefail
proj_dir="${CLAUDE_PROJECT_DIR:-$(pwd)}"
cd "$proj_dir" 2>/dev/null || exit 0
git rev-parse --is-inside-work-tree >/dev/null 2>&1 || exit 0
journal() { :; }
source "$proj_dir/.claude/hooks/lib/run-journal.sh" 2>/dev/null
source "$proj_dir/.claude/hooks/lib/stop-gate.sh" 2>/dev/null
JOURNAL_SESSION="$(printf '%s' "${1:-nosession}" | tr -cd 'A-Za-z0-9_-')"; JOURNAL_SESSION="${JOURNAL_SESSION:-nosession}"
state_dir="$proj_dir/.claude/hooks/state"; mkdir -p "$state_dir"
state="$state_dir/worklet-reviewed.txt"; touch "$state"
flagged="$state_dir/worklet-flagged-$JOURNAL_SESSION.txt"
CANVAS_IMPORT_RE="from ['\"](react-native-reanimated|react-native-worklets|react-native-gesture-handler|@shopify/react-native-skia)(/[^'\"]*)?['\"]"

if [[ "${2:-}" == "--block" ]]; then
  shift 2
  printf '%s\n' "$@" > "$flagged"          # re-listed next round even if unchanged
  # Stable summary (sorted, de-duplicated paths): the shared policy compares it after a give-up,
  # so the agent listing the same files in another order mustn't look like a new problem.
  flagged_list=$(printf '%s\n' "$@" | grep . | sort -u | paste -sd' ' -)
  if declare -F gate_should_block >/dev/null && ! gate_should_block worklet-review "review flagged: $flagged_list"; then
    : > "$flagged"; echo "GIVE-UP"; exit 0
  fi
  echo "BLOCK"; exit 0
fi

base=$(git merge-base HEAD "${WORKLET_REVIEW_BASE:-origin/main}" 2>/dev/null || git rev-parse -q --verify HEAD 2>/dev/null)
prev_flagged=$(cat "$flagged" 2>/dev/null); : > "$flagged"
files=""; n=0
while IFS= read -r f; do
  [[ -f "$f" ]] || continue
  grep -qE "$CANVAS_IMPORT_RE" "$f" || continue
  key="$f $(git hash-object -- "$f")"
  # Already reviewed in this exact form, and the last round didn't flag it: skip.
  if grep -qxF "$key" "$state" && ! grep -qxF "$f" <<< "$prev_flagged"; then continue; fi
  (( n >= ${WORKLET_MAX_FILES:-5} )) && break   # the rest stay unreviewed and are listed next round
  grep -qxF "$key" "$state" || echo "$key" >> "$state"
  files+="$f"$'\n'; n=$((n + 1))
done < <( { [[ -n "$base" ]] && git diff --name-only "$base"; git ls-files -o --exclude-standard; } 2>/dev/null \
            | grep -E '\.(tsx?|jsx?)$' | grep -v node_modules | sort -u)
if [[ -z "$files" ]]; then
  declare -F gate_passed >/dev/null && gate_passed worklet-review
  exit 0
fi
echo "base=$base"
printf '%s' "$files"
```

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
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/worklet-lint.sh",
            "timeout": 30
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "agent",
            "timeout": 300,
            "prompt": "You review React Native canvas/gesture code (Reanimated, react-native-worklets, Gesture Handler, Skia) for UI-thread vs JS-thread mistakes before Claude finishes its turn. Hook input: $ARGUMENTS\n\n1. From the project root, run: bash .claude/hooks/worklet-review-scope.sh <session_id from the hook input> — if it prints nothing, respond {\"ok\": true} immediately. Otherwise its first line is base=<sha> and the rest are files.\n2. For each listed file, read it and `git diff <sha> -- <file>` (untracked files: the whole file is new). Judge ONLY the changed code against:\n   a. JS-thread work called from a worklet without scheduleOnRN (Reanimated 4) / runOnJS (Reanimated 3): state setters, navigation, network, RevenueCat/IAP calls, anything async.\n   b. Shared values read or written during React render instead of in useAnimatedStyle / useDerivedValue.\n   c. Large objects captured into worklets (whole sticker arrays, page documents, store objects) when only a few numbers are needed — every capture is copied to the UI thread.\n   d. Skia objects (paths, paints, images, runtime effects) created per render or per gesture frame when they could be memoized or derived.\n   e. Pinch + rotate + pan on the same sticker without simultaneous composition (useSimultaneousGestures / Gesture.Simultaneous), or competing gestures with no explicit exclusive/competing relationship.\n   f. Transform math: scale/rotation around the wrong origin, or a translate/rotate/scale order that makes a sticker drift while it is pinched or rotated.\n   g. useAnimatedReaction / useDerivedValue writing to a value it also reads (feedback loop).\n   h. Animations left running (no cancelAnimation) when a new gesture starts or the component unmounts.\n3. If nothing is a real bug or visible jank, respond {\"ok\": true}.\n4. Otherwise first run: bash .claude/hooks/worklet-review-scope.sh <session_id> --block <each flagged file path, space-separated, nothing else>. If it prints GIVE-UP, respond {\"ok\": true} (the shared retry policy has recorded the unresolved review for the maintainer). If it prints BLOCK, respond {\"ok\": false, \"reason\": \"<file:line — problem — concrete fix>\"} with at most 5 items, most severe first.\nDo not edit files yourself."
          }
        ]
      }
    ]
  }
}
```

What Layer 1 sent back on the test component used to build it:

```text
Worklet/Skia checks for src/StickerCanvas.tsx (Reanimated 4):
12:19 [skia-object-in-render] Skia object created directly in the render body — it's rebuilt on every render (and every drag frame that re-renders). Wrap in useMemo, or build it in useDerivedValue if it depends on shared values.
18:5 [js-call-in-worklet] setSelected() runs on the JS thread but is called from a worklet (UI thread). Call it through scheduleOnRN(setSelected, ...args).
22:25 [js-call-in-worklet] navigation.navigate() is a JS-thread API called from a worklet (UI thread). Put the call in a plain function in the component (e.g. const onDone = () => navigation.navigate(...)) and invoke it with scheduleOnRN(onDone, ...args).
30:26 [shared-value-read-in-render] scale.value used during render — React won't re-render when it changes, ...
```

## Notes

- **Layer 1 was tested 2026-09-28** on a component with deliberate mistakes alongside correct patterns. Every intended finding was reported, and every correct pattern stayed silent:
  - flagged: a setter inside a `Gesture.Pan().onUpdate`, `navigation.navigate` inside a `usePanGesture` `onActivate`, `scale.value` in a template string and `x.value` in an inline style during render, `Skia.Path.Make()` in a component body and in a custom hook, and `runOnJS` on Reanimated 4;
  - silent: `useMemo(() => Skia.Path.Make())`, a path built in `useDerivedValue`, `scheduleOnRN(setSelected, null)`, `usePanGesture({ runOnJS: true, ... })`, `Gesture.Tap().runOnJS(true)`, `x.value` inside `useAnimatedStyle`, and `x.value` in an `onPress` handler.
  - The Reanimated 3 wording was checked too, as was the Babel plugin order for both function and object configs.
- **It's heuristic by design.** `js-call-in-worklet` recognizes JS-thread calls *by shape* (setter naming, known JS-only objects). A custom JS function with an unremarkable name, called from a worklet, isn't caught; that's what Layer 2's item (a) covers. Extend the object list (`navigation`, `router`, `Alert`, `AsyncStorage`, `Purchases`) as the app adds JS-only services.
- **Findings are feedback, not blocks.** Layer 1 is `PostToolUse`, so it can't block (see [[Hook]]). Layer 2 can keep Claude working. It doesn't use `stop_hook_active` (which only allowed one review round); it uses the shared retry/give-up policy through `--block`, as described above, so an unattended run can't loop and unresolved concerns reach the morning report.
- **Review fixes (2026-10-01).**
  - Layer 2 used its own per-file round counter instead of the shared policy. If Claude simply stopped again without changing a flagged file, the file was "already reviewed", the agent answered `ok`, and nothing was journaled. Blocks weren't journaled at all. Both now go through `lib/stop-gate.sh`.
  - The scope compared with `HEAD`, so canvas code Claude **committed** before stopping (overnight runs commit as they go) was never reviewed. It now uses the merge-base with `origin/main`.
  - The scope script recorded files as reviewed when it *listed* them, so a review that timed out still counted. The timeout went from 120 s to 300 s, and at most 5 files are listed per round. (A timed-out agent hook is a non-blocking error, and the files listed in that round still count as reviewed.)
  - Layer 1 false positive: calling a local `'worklet'` helper named `set…` (e.g. `setClamped`) from a gesture callback was flagged. Fixed.
  - Layer 1 misses: a state setter in a `withTiming`/`withSpring`/`withDecay`/`withRepeat` completion callback (it runs on the UI thread), callbacks in `useAnimatedScrollHandler({ onScroll })`, and components wrapped in `memo(() => …)` / `forwardRef`. All fixed.
  - The `babel.config.js` check's fake `api.env("production")` returned the env *name* (always truthy), so production-only plugins were treated as always on and the plugin-order rule misfired. It now returns a boolean like Babel's.
  - Parse failures report Babel's one-line message instead of the first lines of a stack trace. Subpath imports (`react-native-reanimated/…`) count as canvas files.
  - Retested 2026-10-01 with Babel 7.29 and 8.0 (resolved through `@babel/core` only, as with pnpm), Reanimated 4.7, and react-native-worklets 0.13.
- **Agent hooks are marked experimental** in the Claude Code docs, so config fields may change. The prompt tells the agent not to edit files: it reviews, and Claude fixes.
- **Cost:** Layer 2 starts a small subagent on every `Stop`. Most turns end at step 1 (nothing new to review), and the reviewed-hash state means an unchanged file is only reviewed again when the last round flagged it.
- **If the project uses Biome**, the mechanical `deprecated-api` check could also be written as a GritQL plugin inside [[Format & Lint Hook - TypeScript (Biome)]]. That was verified with a one-line `runOnJS` rule. The AST script stays the source of truth because the other rules need worklet-scope awareness that a pattern match doesn't have.
- **Relationship to the canvas skill and reviewer (built 2026-10-02):** this hook is the always-on trigger and enforcement point. Deeper guidance (canvas architecture, gesture state machines, sticker transform math, ink, export) lives in [[Canvas Skill - React Native]], and [[Canvas Reviewer Subagent - React Native]] is a read-only reviewer the Layer 2 reasons can point Claude to.

## TODO

- [ ] **`skia-object-in-render` wording.** The message and rule name `Skia.Path.Make()` as the example, but in the installed Skia (2.14.0) `SkPath` is immutable and paths are built with `Skia.PathBuilder.Make()` and `.build()`. Check whether the rule still catches `PathBuilder` in a render body and update the message (found while writing [[Canvas Skill - React Native]]).
- [ ] **Point Layer 2 at the canvas skill and reviewer.** Change the Stop agent's `reason` text so a flagged file says to follow [[Canvas Skill - React Native]] and to run the `canvas-reviewer` subagent on it. Not done yet; the hook was left unchanged.
- [ ] **Rule ideas from the canvas review checklist** that are mechanical enough for Layer 1: a commit call in an `onEnd` of a gesture that is part of a simultaneous group; a `useFonts` call inside a component rendered per item; `makeImageSnapshot` used in a function named like an export. Decide whether they are worth the false-positive risk.
- [ ] **Purchases skill and reviewer.** The hook already flags `Purchases.*` calls inside worklets. Point that finding's reason at [[Purchases Skill - React Native]] and, for purchase files, at [[Purchases Reviewer Subagent - React Native]].

## Promotion log

- 2026-12-14: idea → incubating. Registered on a React Native app; its state files from 2026-12-11 show it ran. Incubating because it is installed. The idea-to-candidate checks have not been run, and no evaluation note exists yet.
