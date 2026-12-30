---
maturity: incubating
maturitySince: 2026-12-14
version: "0.1"
componentId: native-rebuild-reminder
category: hook
language: React Native
related:
  - "[[Hook]]"
  - "[[Session Start Context Hook - TypeScript]]"
  - "[[Dependency Vulnerability Scan Hook - TypeScript]]"
  - "[[Protected File Guard Hook - TypeScript]]"
  - "[[Destructive Command Guard Hook]]"
  - "[[Overnight Mode Hook]]"
summary: "A remind-only PostToolUse hook that notices changes a Metro reload can't pick up (a newly installed package with native code, native/Expo config, or Swift/ObjC/Kotlin source such as a Pencil module) and tells Claude the exact pod install / expo prebuild / rebuild step for that app's setup (bare, Expo CNG, or Expo with committed native folders), once per kind per session."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **`PostToolUse`** hook on `Bash` (install commands) and `Edit|Write` (native files) that tells Claude when a change **can't take effect through a JS reload**, and which native step is needed for this app's setup. It only reminds; it never runs `pod install` or `prebuild` itself.

## What it's for

This is the most common way an agent loses an hour in React Native. It installs a package with native code, or edits native config, then reloads and sees "native module not found" or undefined behavior, and keeps editing JS to fix what is actually **a missing rebuild**. A canvas app has plenty of native pieces: Skia, Reanimated and Worklets, Gesture Handler, RevenueCat's SDK, and possibly a custom Swift module for Apple Pencil pressure and tilt. So this will come up.

**Remind only**, as decided on 2026-09-28. The hook itself never runs `pod install` or `expo prebuild`. Those take tens of seconds or more and change `Podfile.lock` (and with prebuild, whole native folders), so it's Claude that runs them, knowingly, when told to. What changed on 2026-09-29, for unattended runs on a Mac: **the reminder checks whether this machine can build natively.** If `xcodebuild` + `pod` are available (and/or `ANDROID_HOME` is set), it tells Claude to run the steps now and confirm the native build compiles. If not, it tells Claude to record a `needs-you` item and carry on with the JS side. Either way, a person has to check **on-device feel** (gestures, Pencil, rendering), so every native reminder also writes a `needs-you` entry to the run journal ([[Overnight Mode Hook]]) for the morning report.

## Setup

### What triggers a reminder

| Trigger | Detected by | Reminder |
|---|---|---|
| Install / upgrade via `Bash` (`pnpm add`, `npm i`, `yarn workspace mobile add`, `npx expo install`, …) | each RN workspace's `package.json` compared with `HEAD` → the packages that were added or had their version changed → does the installed package ship native code (`*.podspec`, `ios/`, `android/`, or `expo-module.config.json`)? | Native rebuild |
| `Podfile`, `Podfile.properties.json`, `*.podspec`, `expo-module.config.json`, `react-native.config.js` | filename | Native rebuild (autolinking) |
| `app.json` / `app.config.*` | filename, **Expo apps only** (in bare RN it's just the app name) | Prebuild + rebuild |
| `Info.plist`, `*.entitlements`, `AndroidManifest.xml`, `build.gradle(.kts)`, `gradle.properties`, `*.xcconfig`, `project.pbxproj` | filename | Native rebuild |
| `*.swift`, `*.m`, `*.mm`; `.h`/`.c`/`.cpp` under `ios/`, `modules/`, `cpp/`; `.kt`/`.java` under `android/` or `modules/` | extension + location. This covers an Expo local module like `modules/pencil/ios/PencilModule.swift`. | Native rebuild |
| `babel.config.*`, `metro.config.*` | filename | **Restart Metro with a cleared cache** (not a rebuild) |

Checked 2026-09-28 against the real npm packages for Skia 2.13, Reanimated 4.7, Gesture Handler 3.3, and Worklets 0.13. All four ship a root `*.podspec` and an `android/` folder, which is exactly what the check looks for. In the test repo, installing Skia into the Expo app triggered the reminder, and a pure-JS package (`zod`) added to the bare app did not.

### The right steps for the app's setup

The setup is detected, not configured, using the same `.gitignore` rule as [[Protected File Guard Hook - TypeScript]]:

| Setup | How it's detected | Steps given to Claude |
|---|---|---|
| **Expo CNG** | `expo` dependency, and `ios/` is gitignored | `npx expo prebuild` (add `--clean` if config plugins changed) → rebuild the dev client (`npx expo run:ios` / `run:android`, or a new EAS development build) |
| **Expo, native folders committed** | `expo` dependency, `ios/` tracked | `cd <app>/ios && pod install` → `npx expo run:ios` / `run:android`. For an `app.json` / `app.config.*` change, first either `npx expo prebuild` (reviewing the native diff it makes) or the same change by hand in `ios/`/`android/`, since committed native folders don't pick up config plugins on their own. |
| **Bare React Native** | no `expo` dependency | `cd <app>/ios && pod install` → `npx react-native run-ios` / `run-android`, or Xcode / Android Studio |

Every native reminder ends with the same three points:

- a Metro reload won't pick this up;
- **on a machine that can build** (a working Xcode, checked with `xcodebuild -version` because the `/usr/bin/xcodebuild` shim exists even without Xcode, plus CocoaPods; or the Android SDK): run the steps now and confirm the build compiles (an `xcodebuild … -sdk iphonesimulator build` / `./gradlew assembleDebug` line is included); **otherwise** record `needs-you` with the journal CLI and continue with the JS side. Nobody is asked either way;
- any EAS Update that relies on this change needs a new binary first, because OTA updates can't deliver native code.

### Once per kind, per session

Ten Swift edits in a row while building the Pencil module shouldn't produce ten identical reminders. The script records `(kind, workspace)` keys in `.claude/hooks/state/native-reminders-<session_id>.txt` and reminds once per key per session. The install reminder is keyed on the exact package list, so a *different* native package installed later still triggers a new one. Session files older than 7 days are cleaned up automatically.

### The hook script

`.claude/hooks/native-rebuild-reminder.sh` (sources the shared helper from [[Session Start Context Hook - TypeScript]]):

```bash
#!/usr/bin/env bash
# .claude/hooks/native-rebuild-reminder.sh
# PostToolUse on Bash (installs) and Edit|Write (native config/source): tell Claude
# when a change can't take effect through a Metro reload, and exactly which native
# step is needed. Remind-only — never runs pod install / prebuild itself.
set -uo pipefail

# Canonical (symlink-resolved) project root, so prefix-stripping below works when the
# project is reached through a symlink (macOS /tmp -> /private/tmp, synced folders).
proj_dir="$(cd "${CLAUDE_PROJECT_DIR:-.}" 2>/dev/null && pwd -P)" || exit 0
export CLAUDE_PROJECT_DIR="$proj_dir"
source "$proj_dir/.claude/hooks/lib/detect-package-manager.sh"
source "$proj_dir/.claude/hooks/lib/run-journal.sh"
cd "$proj_dir" || exit 0

input="$(cat)"
journal_init "$input"
tool="$(echo "$input" | jq -r '.tool_name // empty' 2>/dev/null)"
session="$(echo "$input" | jq -r '.session_id // "nosession"' 2>/dev/null | tr -cd 'A-Za-z0-9_-')"
session="${session:-nosession}"

state_dir="$proj_dir/.claude/hooks/state"; mkdir -p "$state_dir"
reminded="$state_dir/native-reminders-$session.txt"; touch "$reminded"
find "$state_dir" -name 'native-reminders-*.txt' -mtime +7 -delete 2>/dev/null   # old sessions

msgs=""; native_msg=false
# One reminder per (kind, workspace) per session — repeating it on every Swift edit is noise.
remind_once() {   # $1 = key, $2 = message, $3 = "native" if it needs a rebuild
  grep -qxF "$1" "$reminded" && return 0
  echo "$1" >> "$reminded"
  msgs+="$2"$'\n'
  if [[ "${3:-}" == native ]]; then
    native_msg=true
    # Builds can prove it compiles; only a person can check how it feels on a device.
    journal native-rebuild needs-you "On-device check (gestures, Pencil, rendering): ${2%% Run *}"
  fi
  return 0
}

is_rn() { jq -e '[(.dependencies // {}), (.devDependencies // {})] | add | has("react-native")' "$1/package.json" >/dev/null 2>&1; }

# bare | expo-cng | expo-committed — the same .gitignore rule Protected File Guard uses.
app_style() {
  local ws="$1"
  if jq -e '[(.dependencies // {}), (.devDependencies // {})] | add | has("expo")' "$ws/package.json" >/dev/null 2>&1; then
    if git check-ignore -q --no-index "${ws#./}/ios/x" 2>/dev/null; then echo expo-cng; else echo expo-committed; fi
  else
    echo bare
  fi
}

rebuild_steps() {
  local ws="${1#./}" style; style=$(app_style "$1"); [[ -z "$ws" || "$ws" == "." ]] && ws="."
  case "$style" in
    expo-cng)       echo "Run 'npx expo prebuild' in $ws (add --clean if config plugins changed), then rebuild the dev client ('npx expo run:ios' / 'run:android', or a new EAS development build)." ;;
    expo-committed)
      if [[ "${2:-}" == expo-config ]]; then   # committed native folders don't pick up app config on their own
        echo "The native folders are committed, so this config change isn't applied to them until you either run 'npx expo prebuild' in $ws and review the native diff it makes (it regenerates ios/ and android/; commit only what you meant), or make the matching change in ios/ and android/ by hand. Then 'cd $ws/ios && pod install' and rebuild ('npx expo run:ios' / 'run:android')."
      else
        echo "Run 'cd $ws/ios && pod install', then rebuild ('npx expo run:ios' / 'run:android')."
      fi ;;
    bare)           echo "Run 'cd $ws/ios && pod install', then rebuild ('npx react-native run-ios' / 'run-android', or Xcode / Android Studio)." ;;
  esac
}
# Can this session build natively? True on a Mac with Xcode / the Android SDK.
# `command -v xcodebuild` alone isn't enough: every Mac has the /usr/bin/xcodebuild shim, which
# fails ("requires Xcode") when only the Command Line Tools are installed. -version is fast.
can_ios=false; command -v pod >/dev/null 2>&1 && xcodebuild -version >/dev/null 2>&1 && can_ios=true
can_android=false; [[ -n "${ANDROID_HOME:-${ANDROID_SDK_ROOT:-}}" ]] && can_android=true
if [[ "$can_ios" == true || "$can_android" == true ]]; then
  footer="A Metro reload / Fast Refresh will NOT pick this up. This machine can build natively: run the steps above now, then confirm it compiles without launching anything —$([[ "$can_ios" == true ]] && echo " iOS: xcodebuild -workspace <app>/ios/<App>.xcworkspace -scheme <App> -configuration Debug -sdk iphonesimulator -destination 'generic/platform=iOS Simulator' build;")$([[ "$can_android" == true ]] && echo " Android: (cd <app>/android && ./gradlew assembleDebug);") and fix any native build error before moving on. Any EAS Update that relies on this needs a new binary first."
else
  footer="A Metro reload / Fast Refresh will NOT pick this up, and this session can't build natively: record it with bash .claude/hooks/journal-cli.sh needs-you \"native rebuild needed: <what changed>\" and carry on with the JS side. Any EAS Update that relies on this needs a new binary first."
fi

# Does an installed package ship native code?
has_native() {
  local d="$1"
  [[ -d "$d" ]] || return 1
  compgen -G "$d/*.podspec" >/dev/null || [[ -d "$d/ios" || -d "$d/android" || -f "$d/expo-module.config.json" ]]
}

rn_workspaces() {
  { is_rn . && echo .; list_workspaces "$proj_dir"; } | while IFS= read -r ws; do
    [[ -n "$ws" ]] && is_rn "$ws" && echo "$ws"
  done | sort -u
}

if [[ "$tool" == "Bash" ]]; then
  command="$(echo "$input" | jq -r '.tool_input.command // empty')"
  echo "$command" | grep -qE '\b(npm|pnpm|yarn|bun)\b[^;&|]*[[:space:]](add|install|i|up|update|upgrade)\b|\bexpo[[:space:]]+install\b|\byarn[[:space:]]*($|[;&|])' || exit 0
  while IFS= read -r ws; do
    [[ -z "$ws" ]] && continue
    pj="${ws#./}/package.json"; pj="${pj#./}"
    before=$(git show "HEAD:$pj" 2>/dev/null || echo '{}')
    # Dependencies that are new, or whose version spec changed, since HEAD.
    changed=$(jq -rn --argjson a "$(echo "$before" | jq '(.dependencies // {}) + (.devDependencies // {})')" \
                     --argjson b "$(jq '(.dependencies // {}) + (.devDependencies // {})' "$ws/package.json")" \
                     '$b | to_entries[] | select($a[.key] != .value) | .key')
    native=""
    while IFS= read -r pkg; do
      [[ -z "$pkg" ]] && continue
      if has_native "$ws/node_modules/$pkg" || has_native "$proj_dir/node_modules/$pkg"; then native+="$pkg "; fi
    done <<< "$changed"
    native="${native% }"
    [[ -n "$native" ]] && remind_once "deps:$ws:$native" \
      "Native code added or changed in ${ws#./} (${native// /, }). $(rebuild_steps "$ws")" native
  done < <(rn_workspaces)
else
  file_path="$(echo "$input" | jq -r '.tool_input.file_path // empty')"
  [[ -z "$file_path" || "$file_path" == */node_modules/* ]] && exit 0
  [[ "$file_path" == /* ]] || file_path="$proj_dir/$file_path"
  # Same canonical form as proj_dir and find_package_root, so the ${…#prefix} strips below match.
  file_path="$(cd "$(dirname "$file_path")" 2>/dev/null && pwd -P)/$(basename "$file_path")" || exit 0
  ws_abs=$(find_package_root "$file_path") || exit 0
  ws_abs="$(cd "$ws_abs" && pwd -P)"
  ws="${ws_abs#"$proj_dir"/}"; [[ "$ws_abs" == "$proj_dir" ]] && ws="."
  is_rn "$ws" || exit 0
  rel="${file_path#"$ws_abs"/}"
  base="$(basename "$file_path")"
  style=$(app_style "$ws")
  kind=""; what=""
  case "$base" in
    Podfile|Podfile.properties.json|*.podspec|expo-module.config.json|react-native.config.js)
      kind="autolink"; what="native dependency / autolinking config ($base)" ;;
    app.json|app.config.js|app.config.ts|app.config.mjs|app.config.cjs)
      [[ "$style" == bare ]] && exit 0   # bare RN's app.json is just the app name
      kind="expo-config"; what="the Expo app config ($base); plugins, permissions and Info.plist/manifest entries only reach the app through prebuild" ;;
    Info.plist|*.entitlements|AndroidManifest.xml|build.gradle|build.gradle.kts|gradle.properties|*.xcconfig|project.pbxproj)
      kind="native-config"; what="native project config ($base)" ;;
    babel.config.js|babel.config.cjs|metro.config.js|metro.config.cjs)
      remind_once "bundler:$ws" "Bundler config changed ($base). Restart Metro with a cleared cache ('npx expo start -c' or 'npx react-native start --reset-cache') — a plain reload keeps the old transform. No native rebuild needed."
      ;;
  esac
  if [[ -z "$kind" ]]; then
    case "$rel" in
      *.swift|*.m|*.mm) kind="native-source"; what="native iOS source ($base)" ;;
      ios/*.h|ios/*.c|ios/*.cpp|modules/*.h|modules/*.c|modules/*.cpp|cpp/*) kind="native-source"; what="native source ($base)" ;;
      android/*.kt|android/*.java|modules/*.kt|modules/*.java) kind="native-source"; what="native Android source ($base)" ;;
    esac
  fi
  [[ -n "$kind" ]] && remind_once "$kind:$ws" "In ${ws#./}: changed $what. $(rebuild_steps "$ws" "$kind")" native
fi

if [[ -n "$msgs" ]]; then
  [[ "$native_msg" == true ]] && msgs+="$footer"
  jq -n --arg m "$msgs" '{hookSpecificOutput: {hookEventName: "PostToolUse", additionalContext: $m}}'
fi
exit 0
```

## Usage

`.claude/settings.json`: one script, two matchers (it branches on `tool_name`):

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Bash|Edit|Write|MultiEdit",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/native-rebuild-reminder.sh",
            "timeout": 15
          }
        ]
      }
    ]
  }
}
```

Example, after `pnpm --filter mobile add @shopify/react-native-skia` in an Expo CNG app:

```text
Native code added or changed in apps/mobile (@shopify/react-native-skia). Run 'npx expo prebuild' in apps/mobile (add --clean if config plugins changed), then rebuild the dev client ('npx expo run:ios' / 'run:android', or a new EAS development build).
A Metro reload / Fast Refresh will NOT pick this up. ...
```

It runs in parallel with [[Dependency Vulnerability Scan Hook - TypeScript]]'s `post` phase on the same install commands. Both only read state and report, so nothing conflicts.

## Notes

- **Review fixes (2026-10-01).** Paths are canonicalized (`pwd -P`) before the workspace prefix is stripped. A project reached through a symlink, or a relative `file_path`, used to make `.h`/`.c`/`.cpp`, `android/*.kt` and Podfile-adjacent edits fall through silently, because the shared helper's `find_package_root` returns symlink-resolved paths. "Can build iOS" now needs `xcodebuild -version` to succeed, so a Mac with only the Command Line Tools isn't told to build now. Expo apps with committed native folders get prebuild-or-by-hand steps for `app.json` changes instead of a bare `pod install`. A bare `yarn` (install) is now recognized, and `MultiEdit` is matched. Retested 2026-10-01 against the real Skia 2.14, Reanimated 4.7, Gesture Handler 3.3 and Worklets 0.13 packages.
- **Unattended runs (2026-09-29).** Every native reminder also journals an on-device check as `needs-you` for the morning report, because a compile proves the build works, not that dragging a sticker with the Pencil *feels* right. Tested both branches: without `xcodebuild`/`pod` the message says to record `needs-you` and carry on; with them on `PATH` it says to build now and includes the `xcodebuild` line.

- **Once per session means a real rebuild mid-session isn't noticed.** If a developer rebuilds halfway through and Claude then edits Swift again, there's no second reminder for that kind. That's a deliberate trade against noise. Delete the session's file in `.claude/hooks/state/` to reset it.
- **Comparing with `HEAD`, not the previous install.** A native package installed earlier in the session and not yet committed has already been reminded about, and the dedupe key stops it repeating. After a commit, `HEAD` includes it, so it stops counting as "changed."
- **Removing a native package isn't detected.** Once a package is uninstalled, its folder is gone, so there's nothing left to inspect. A removal also needs `pod install` and a rebuild so autolinking drops it. That's worth mentioning to Claude in a project playbook.
- **Hoisted and non-hoisted installs both work.** The package is looked for in the workspace's own `node_modules` and at the repo root. That covers pnpm's per-workspace symlinks as well as npm/Yarn hoisting.
- **With Expo CNG, native-file edits are usually blocked first.** Files under a gitignored `ios/`/`android/` are hard-blocked by [[Protected File Guard Hook - TypeScript]] before this hook would ever see them. The reminders that matter in CNG are for installs, `app.json` / `app.config.*`, and local-module source under `modules/`.
- **Tested 2026-09-28** on an Expo CNG app, a bare RN app, and a Node API in one repo: a native install (reminded, with Expo steps), a repeat install (deduped), bare Swift edits (reminded once, with the bare steps), Expo `app.json` (reminded) vs bare `app.json` (ignored), `babel.config.js` (Metro restart, no rebuild footer), an Expo local-module Swift file (reminded), plain `.tsx` and API files (silent), and a non-install `Bash` command (silent).

## Promotion log

- 2026-12-14: idea → incubating. Registered on a React Native app; its per-session state files from 2026-12-11 show it ran. Incubating because it is installed. The idea-to-candidate checks have not been run, and no evaluation note exists yet.
