---
maturity: incubating
maturitySince: 2026-12-14
version: "0.1"
componentId: secret-pii-guard
category: hook
related:
  - "[[Hook]]"
  - "[[Destructive Command Guard Hook]]"
  - "[[Protected File Guard Hook - Java]]"
summary: "A PreToolUse hook guarding secrets/PII on two sides — a guard on Read|Grep|Bash|mcp__.* that blocks a real secret already on disk (or already embedded in a command/tool call) from ever entering Claude's context, and a guard on Edit|MultiEdit|Write|NotebookEdit that blocks Claude from hardcoding a new one — both hard denies via exit 2, built on one shared grep-based pattern library."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Two `PreToolUse` hooks sharing one pattern library: a guard matched on **`Read|Grep|Bash|mcp__.*`** that blocks (exit 2) a tool call from pulling a real secret into Claude's context, and a guard matched on **`Edit|MultiEdit|Write|NotebookEdit`** that blocks Claude from hardcoding a new one into a file. Both are hard denies, not warnings — the whole point is that the secret never lands in the transcript or on disk in the first place.

## TODO

Salesforce follow-ups added 2026-10-02, rolled up on the index note.

- [ ] Add Salesforce secret patterns: access and session tokens (org ID prefix `00D` followed by `!`), sfdx auth URLs (`force://...`), connected-app and External Client App consumer secrets, refresh tokens, JWT private keys (`server.key`).
- [ ] Treat `.sf/`, `.sfdx/` and `~/.sfdx` auth files as secret paths on the read side.
- [ ] Keep customer PII out of context: CSV and JSON from `sf data export`, `sf data query --result-format csv` and Bulk API result files. Full-copy sandboxes hold production data.

## What it's for

[[Protected File Guard Hook - Java]] blocks by **path** (this file is generated, don't touch it) and [[Destructive Command Guard Hook]] blocks by **command shape** (this exact operation is irreversible) — this hook blocks by **content**: does the actual text about to move (into context, or onto disk) look like a real credential or a piece of PII, regardless of which file or command it's riding in on. That's a different, complementary axis, and it matters on two separate occasions:

- **Coming in.** Claude reads a file, greps a directory, runs a shell command, or calls an MCP tool — and something that was already sitting on disk or already typed into that call (an `.env` file, a cached credentials file, a `curl` command with a bearer token pasted into it) is about to become part of Claude's context. Once that happens, the secret is in the transcript, possibly in a summary, possibly quoted back in a later turn — there's no clean way to un-see it.
- **Going out.** Claude writes or edits a file and hardcodes something that looks like a real credential directly into source — the single most common way a secret ends up committed to a repo.

Both need to be a **hard block**, not a warning, for the same reason [[Protected File Guard Hook - Java]] and [[Destructive Command Guard Hook]] are hard blocks and not nudges: by the time a `PostToolUse` hook could warn about either of these, the secret has already either entered the context (Side 1) or landed on disk (Side 2) — too late. Both guards run on `PreToolUse` specifically so exit code `2` stops the tool call before either of those happens (see [[Hook]] on `PreToolUse` being the only point that can actually prevent something rather than just react to it).

## Setup

### One shared pattern library, two thin guards

Both sides of this hook need the exact same "does this text look like a secret" check — factor it into one sourced library rather than maintaining two copies that drift apart, the same reasoning [[Session Start Context Hook - Java]] and [[Lint Feedback Hook - Java]] already apply to `detect-build-tool.sh`.

`.claude/hooks/lib/secret-patterns.sh`:

```bash
#!/usr/bin/env bash
# Shared secret/PII regex patterns for Secret & PII Exposure Guard Hook.
# Each entry is "label|regex" — split on the FIRST "|" only, so a regex
# containing its own "|" alternations (most of these do) still parses
# correctly as long as the label itself never contains one.
# Portable ERE only (BSD grep on macOS): no \b, \d, \s; word edges are
# written as bracket classes like (^|[^A-Za-z0-9]).

# Matched case-SENSITIVELY: these prefixes are case-exact, and matching them
# case-insensitively only adds false positives.
SECRET_PATTERNS=(
  "AWS Access Key ID|(^|[^A-Za-z0-9])(AKIA|ASIA)[0-9A-Z]{16}([^A-Za-z0-9]|$)"
  "GitHub Token|gh[pousr]_[A-Za-z0-9]{36,}|github_pat_[A-Za-z0-9_]{50,}"
  "Google API Key|AIza[0-9A-Za-z_-]{35}"
  "Slack Token|xox[baprs]-[A-Za-z0-9-]{10,}"
  "Stripe Live Key|(sk|rk)_live_[0-9a-zA-Z]{24,}"
  "OpenAI/Anthropic-style API Key|(^|[^A-Za-z0-9_-])sk-(ant-[a-z0-9]+-|proj-|svcacct-|admin-)?[A-Za-z0-9_-]{20,}"
  "Private Key Block|-----BEGIN ([A-Z0-9]+ )*PRIVATE KEY( BLOCK)?-----"
  "JWT|eyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}"
)

# Matched case-insensitively, and only counted when the matched text isn't
# an obvious non-secret (NOT_A_SECRET_RE): a placeholder, a reference to an
# env var / config property, or a code expression like req.body.password.
SECRET_PATTERNS_CI=(
  "AWS Secret Access Key (heuristic)|aws_secret_access_key[[:space:]]*[:=][[:space:]]*[\"']?[A-Za-z0-9/+=]{40}"
  "Generic hardcoded secret (quoted literal)|(secret|password|passwd|api_?key|access_?token|auth_?token|private_?key)[A-Za-z0-9_]*[\"']?[[:space:]]*[:=][[:space:]]*[\"'][^\"'[:space:]\$]{12,}[\"']"
  "Generic hardcoded secret (config line)|^[[:space:]]*(export[[:space:]]+)?[A-Za-z0-9_.-]*(secret|password|passwd|api_?key|access_?token|auth_?token|private_?key)[A-Za-z0-9_.-]*[[:space:]]*[:=][[:space:]]*[^\"'[:space:]\$<{(%][^[:space:]()]{11,}[[:space:]]*$"
)
NOT_A_SECRET_RE='your|example|changeme|change_me|placeholder|replace|dummy|sample|xxxx|redacted|<|\*\*\*|process\.env|os\.environ|getenv|[:=][[:space:]]*["'\'']?[A-Za-z_$][A-Za-z0-9_$]*(\.[A-Za-z_$][A-Za-z0-9_$]*)+["'\'']?[[:space:]]*[;,]?$|[:=][[:space:]]*["'\'']?[A-Za-z_]+["'\'']?[[:space:]]*[;,]?$'

# Luhn check, so a random 16-digit id or timestamp isn't read as a card number.
luhn() {
  local s="$1" sum=0 i d alt=0
  [[ -z "${s//${s:0:1}/}" ]] && return 1          # 0000…, 1111… aren't cards
  for (( i = ${#s} - 1; i >= 0; i-- )); do
    d=${s:i:1}
    if (( alt )); then d=$(( d * 2 )); (( d > 9 )) && d=$(( d - 9 )); fi
    sum=$(( sum + d )); alt=$(( 1 - alt ))
  done
  (( sum % 10 == 0 ))
}

# Prints matched labels, one per line — never the matched text itself, so
# a denial reason (which Claude sees) can't re-leak the secret it's
# denying.
scan_for_secrets() {
  local text="$1" entry label regex c
  for entry in "${SECRET_PATTERNS[@]}"; do
    label="${entry%%|*}"; regex="${entry#*|}"
    printf '%s\n' "$text" | grep -qE -e "$regex" && echo "$label"
  done
  for entry in "${SECRET_PATTERNS_CI[@]}"; do
    label="${entry%%|*}"; regex="${entry#*|}"
    [[ -n "$(printf '%s\n' "$text" | grep -oiE -e "$regex" | grep -viE -e "$NOT_A_SECRET_RE")" ]] && echo "$label"
  done
  # SSN-shaped: 3-2-4 digits not inside a longer number or dash-separated id.
  printf '%s\n' "$text" | grep -qE '(^|[^0-9-])[0-9]{3}-[0-9]{2}-[0-9]{4}([^0-9-]|$)' \
    && echo "US Social Security Number (heuristic)"
  # Card-shaped: a standalone 15–16 digit run (optionally grouped in 4s) that passes Luhn.
  while IFS= read -r c; do
    [[ -n "$c" ]] && luhn "$c" && { echo "Credit Card Number (Luhn-valid)"; break; }
  done < <(printf '%s\n' "$text" | grep -oE '(^|[^0-9])[0-9]{4}([- ]?[0-9]{4}){2}[- ]?[0-9]{3,4}([^0-9]|$)' | tr -cd '0-9\n')
}
```

This is a **denylist of known shapes, not a guarantee** — same honest limitation [[Destructive Command Guard Hook]] already states about pattern-matching a shell string: a secret that doesn't match one of these fixed formats (an internally-issued token with no recognizable prefix, a base64 blob with no surrounding `KEY=`/`SECRET=` context) slips through untouched. A dedicated tool like `gitleaks` or `detect-secrets` has a much larger, maintained pattern set and entropy-based detection on top of fixed regexes — worth swapping in if this list proves too narrow for a given engagement, but not done here since this vault's other guard hooks (see [[Destructive Command Guard Hook]]) are deliberately self-contained `grep`/`jq` scripts with no new binary to install, and that consistency was chosen over the higher recall a dedicated scanner would add.

Word-boundary assertions (`\b`) are deliberately **not** used — whether the BSD `grep` macOS ships supports them is uncertain, and a typical dev machine is a Mac. Word edges are written as bracket classes instead (`(^|[^0-9])…([^0-9]|$)`), which works everywhere, so a 9-digit run inside a longer number no longer reads as an SSN. Card numbers must also pass the **Luhn check** and be a standalone 15–16 digit run. Before this, any 15–19 digit run matched, which blocked reading every Java class with a `serialVersionUID`.

The **generic `SECRET=`/`password:` rule** only counts a quoted literal, or a config-file line (`.env`, `.properties`, YAML) whose value is a literal. It skips placeholders (`your-…`, `changeme`, `example`, `xxxx`, `<…>`), env-var references (`process.env.X`, `os.environ`, `${DB_PASSWORD}`), and code expressions (`req.body.password`, `hashPassword(input)`). Before this, `const SECRET = process.env.JWT_SECRET`, which is the fix the deny message recommends, was itself blocked.

Key prefixes are matched **case-sensitively** (`AKIA`, `sk_live_`, `ghp_`); only the `aws_secret_access_key` and generic rules ignore case. The `sk-` rule covers the current Anthropic (`sk-ant-api03-…`) and OpenAI (`sk-proj-…`) formats, which contain hyphens and were missed before. Every pattern is passed to `grep` with `-e`: the private-key pattern starts with `-----`, and without `-e` `grep` read it as an option, failed, and never matched a private key.

### Side 1 — stopping a secret from entering context

`.claude/hooks/secret-guard-context-entry.sh`, matched on `Read|Grep|Bash|mcp__.*`:

```bash
#!/usr/bin/env bash
# .claude/hooks/secret-guard-context-entry.sh
# PreToolUse (Read|Grep|Bash|mcp__.*): keep a real secret from entering Claude's context.
# Fails CLOSED: a crash or any exit other than 2 would let the tool call through.
set -uo pipefail

journal() { :; }; journal_init() { :; }; NO_WAIT=""   # no-ops unless the run journal is installed
lib="${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/lib"
[[ -f "$lib/run-journal.sh" ]] && source "$lib/run-journal.sh"
fail_closed() {
  echo "Blocked: the secret guard couldn't check this tool call ($1), so it wasn't run. $NO_WAIT" >&2
  exit 2
}
# shellcheck source=/dev/null
{ source "$lib/secret-patterns.sh" && declare -F scan_for_secrets >/dev/null; } 2>/dev/null \
  || fail_closed "lib/secret-patterns.sh is missing"
command -v jq >/dev/null 2>&1 || fail_closed "jq is not installed"

input="$(cat)"
tool_name="$(jq -r '.tool_name // empty' <<< "$input" 2>/dev/null)" || fail_closed "unreadable hook input"
cwd="$(jq -r '.cwd // empty' <<< "$input")"
journal_init "$input"

deny() {
  # Journal the pattern LABEL and the tool — never the matched text.
  journal secret-guard blocked "Kept a $1 out of Claude's context ($tool_name)."
  echo "Blocked: this would put a $1 into Claude's context. See Secret & PII Exposure Guard Hook. If the task needs this value, record it with: bash .claude/hooks/journal-cli.sh needs-you \"<which credential and why>\" and continue without it." >&2
  exit 2
}

MAX_SCAN_BYTES=2000000   # files bigger than this are scanned up to here, not skipped
scan_file_if_safe() {
  local target="$1"
  # shellcheck disable=SC2088  # a literal "~/" from the tool input, expanded here
  [[ "$target" == "~/"* ]] && target="$HOME/${target#\~/}"
  [[ "$target" != /* && -n "$cwd" ]] && target="$cwd/$target"
  [[ -f "$target" && -r "$target" ]] || return 0          # follows symlinks
  # Binary = a NUL byte in the first 8 KB. (Not `file`: it describes PEM/OpenSSH keys as
  # "private key", not "text", and it isn't installed on every Linux image.)
  [[ $(head -c 8192 "$target" | LC_ALL=C tr -d -c '\000' | wc -c) -gt 0 ]] && return 0
  scan_for_secrets "$(head -c "$MAX_SCAN_BYTES" "$target")" | head -n1
}

# Shell commands that print a file's contents. For these, the files named on the
# command line are scanned too (cat .env, tail -n1 id_rsa, jq . secrets.json).
READERS=" cat head tail less more bat nl tac strings xxd od hexdump base64 jq yq grep egrep fgrep rg ag awk sed sort uniq cut column diff cmp "
scan_command_files() {
  local part tok first hit
  # One part per line (split on ; & | ( ) and newlines); words split with xargs,
  # which honours quotes, so "my secrets.yml" stays one word.
  while IFS= read -r part; do
    first=""
    while IFS= read -r tok; do
      if [[ -z "$first" ]]; then
        case "$tok" in *=*|sudo|command|env|nice|time) continue ;; esac   # VAR=x cat …, sudo cat …
        first="${tok##*/}"
        [[ "$READERS" == *" $first "* ]] || break
        continue
      fi
      [[ "$tok" == -* ]] && continue
      tok="${tok#<}"
      hit="$(scan_file_if_safe "$tok")"
      [[ -n "$hit" ]] && { echo "$hit (in '$tok', which this command prints)"; return; }
    done < <(printf '%s\n' "$part" | xargs -n1 printf '%s\n' 2>/dev/null)
  done < <(printf '%s\n' "$1" | tr ';&|()' '\n\n\n\n\n')
}

match=""
case "$tool_name" in
  Read)
    file_path="$(jq -r '.tool_input.file_path // empty' <<< "$input")"
    match="$(scan_file_if_safe "$file_path")"
    ;;
  Grep)
    # Only pre-scannable when the target is a single file — see Notes on
    # why a directory-scoped Grep isn't covered here.
    target="$(jq -r '.tool_input.path // empty' <<< "$input")"
    match="$(scan_file_if_safe "$target")"
    ;;
  Bash)
    command="$(jq -r '.tool_input.command // empty' <<< "$input")"
    match="$(scan_for_secrets "$command" | head -n1)"
    if [[ -n "$match" ]]; then
      match="$match (embedded directly in the command text)"
    else
      match="$(scan_command_files "$command")"
    fi
    ;;
  *)
    # Anything matching mcp__.* — scan the tool call's own arguments.
    # Can't see what an external MCP server will *return*, only what
    # Claude is about to send it.
    tool_input="$(jq -c '.tool_input // {}' <<< "$input")"
    match="$(scan_for_secrets "$tool_input" | head -n1)"
    [[ -n "$match" ]] && match="$match (embedded directly in the tool call arguments)"
    ;;
esac

[[ -n "$match" ]] && deny "$match"
exit 0
```

### Side 2 — stopping Claude from writing a new one

`.claude/hooks/secret-guard-write.sh`, matched on `Edit|MultiEdit|Write|NotebookEdit` (each `MultiEdit` edit's `new_string`, a notebook cell's `new_source`):

```bash
#!/usr/bin/env bash
# .claude/hooks/secret-guard-write.sh
# PreToolUse (Edit|MultiEdit|Write|NotebookEdit): keep Claude from hardcoding a secret.
# Fails CLOSED: a crash or any exit other than 2 would let the write through.
set -uo pipefail

journal() { :; }; journal_init() { :; }; NO_WAIT=""   # no-ops unless the run journal is installed
lib="${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/lib"
[[ -f "$lib/run-journal.sh" ]] && source "$lib/run-journal.sh"
fail_closed() {
  echo "Blocked: the secret guard couldn't check this edit ($1), so it wasn't made. $NO_WAIT" >&2
  exit 2
}
# shellcheck source=/dev/null
{ source "$lib/secret-patterns.sh" && declare -F scan_for_secrets >/dev/null; } 2>/dev/null \
  || fail_closed "lib/secret-patterns.sh is missing"
command -v jq >/dev/null 2>&1 || fail_closed "jq is not installed"

input="$(cat)"
tool_name="$(jq -r '.tool_name // empty' <<< "$input" 2>/dev/null)" || fail_closed "unreadable hook input"
journal_init "$input"

new_text=""
case "$tool_name" in
  Write)        new_text="$(jq -r '.tool_input.content // empty' <<< "$input")" ;;
  Edit)         new_text="$(jq -r '.tool_input.new_string // empty' <<< "$input")" ;;
  MultiEdit)    new_text="$(jq -r '[.tool_input.edits[]?.new_string // empty] | join("\n")' <<< "$input")" ;;
  NotebookEdit) new_text="$(jq -r '.tool_input.new_source // empty' <<< "$input")" ;;
esac

[[ -z "$new_text" ]] && exit 0

match="$(scan_for_secrets "$new_text" | head -n1)"
if [[ -n "$match" ]]; then
  target="$(jq -r '.tool_input.file_path // .tool_input.notebook_path // "a file"' <<< "$input")"
  journal secret-guard blocked "Stopped a $match from being hardcoded into $target."
  echo "Blocked: this write would hardcode a $match. Use an environment variable or a secrets-manager reference instead. If it's deliberate test data, use an obviously fake value (e.g. 'changeme-…'), or record it with: bash .claude/hooks/journal-cli.sh needs-you \"<why>\". See Secret & PII Exposure Guard Hook." >&2
  exit 2
fi

exit 0
```

## Usage

`.claude/settings.json` — two independent `PreToolUse` entries:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Read|Grep|Bash|mcp__.*",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/secret-guard-context-entry.sh",
            "timeout": 15
          }
        ]
      },
      {
        "matcher": "Edit|MultiEdit|Write|NotebookEdit",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/secret-guard-write.sh",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

[[Destructive Command Guard Hook]] also registers a `PreToolUse` entry matched on `Bash` — since every `Bash` call now fires both that hook and this one's context-entry guard in parallel, it's worth confirming this is safe: per [[Hook]], hooks matched to the same event race with no ordering guarantee, but that only causes a problem when one hook needs to see another's *output* (the reason [[Format & Lint Hook - Java]] exists at all). Here, both hooks are independent yes/no checks over the same input with no dependency between them — whichever finishes first, the more restrictive `deny` wins if either one fires. Nothing about running them in parallel is unsafe.

## Notes

- **This is a denylist, not a guarantee** — see the pattern-library discussion in Setup above. Treat this as raising the bar on the common, recognizable secret shapes, not as a substitute for actual secret hygiene (short-lived credentials, a real secrets manager, pre-commit scanning in CI as a second layer).
- **The `Bash`/`mcp__.*` side only ever sees pre-execution text.** At `PreToolUse` time, a `Bash` command hasn't run yet and an MCP tool hasn't returned yet — there is no way to pre-scan *output* that doesn't exist. What it catches is a secret already embedded in the command or tool-call arguments (`curl -H "Authorization: Bearer sk-..."`, a token pasted into an MCP call), plus, for commands that print files (`cat`, `head`, `tail`, `less`, `jq`, `grep`, `sed`, `awk`, `diff`, `base64`, `xxd`, …), the **files named on the command line**. So `cat .env`, `tail -n1 id_rsa` and `cat ~/.aws/credentials` are blocked. Not covered: output that comes from somewhere other than a named file, such as `env | grep KEY`, `printenv`, `aws configure export-credentials`, `git show HEAD:.env`, `docker inspect`, or a script that prints a secret. ([[Destructive Command Guard Hook]] doesn't cover these either; it only judges destructiveness.)
- **Fails closed.** If `jq` is missing, the pattern library is missing, or the hook input can't be parsed, both guards deny with a reason instead of crashing. Claude Code treats any exit other than 2 as a non-blocking error and lets the tool call through, which is how the old version let everything pass. Binary files are detected by a NUL byte in the first 8 KB, not with `file`. `file` describes PEM/OpenSSH keys as "private key" rather than "text", so the old check skipped exactly the files that matter most. It also isn't installed on slim Linux images. Files over 2 MB are scanned up to 2 MB instead of being skipped; a 2 MB file takes about 0.6 s.
- **Test fixtures can trip it.** A sample JWT, the `4111 1111 1111 1111` test card, or an SSN-shaped fixture is blocked like a real one. That's deliberate: there's no reliable way to tell them apart. The write-side message tells Claude to use an obviously fake value or record a `needs-you` item instead of retrying.
- **Grep against a directory isn't pre-scanned at all.** The context-entry guard only scans when `tool_input.path` resolves to a single existing file — scanning every file under an arbitrary directory on every `Grep` call would be far too slow for a `PreToolUse` hook, and Grep's actual matched lines aren't knowable in advance anyway. A `Grep` call scoped to one specific file is covered; a directory-wide search isn't.
- **Email addresses and phone numbers are deliberately excluded from the PII list.** They're common and legitimate in test fixtures, sample data, and documentation — including them would make this hook noisy enough that a real hit stops standing out. SSN- and credit-card-shaped numbers are rare enough in genuine code that a match is a meaningful signal; that asymmetry is why the list stops there.
- **Denial reasons name the *kind* of match, never the matched text.** Both scripts are written so the string that triggered a block never appears in the `deny()`/echo message Claude sees — printing the actual secret into the block reason would defeat the entire point of blocking it.
- **Complements, doesn't replace, [[Protected File Guard Hook - Java]].** That hook keeps Claude from touching a fixed list of sensitive *paths* regardless of content; this hook catches sensitive *content* regardless of path. A `.env` file isn't on Protected File Guard's list (it's meant to be edited, just never leaked) — this hook is what actually covers it.
- **Unattended runs:** both guards write the *pattern label* (never the matched text) to the run journal (see [[Overnight Mode Hook]]), and the context-side denial tells Claude to record a `needs-you` item if the task genuinely needs that credential. At night that's the difference between "Claude silently skipped the payment integration" and a morning report that says *"needs the RevenueCat sandbox key in `.env.local`."*
- **Tested 2026-10-01** with 60 table-driven cases across both guards, all passing (the original passed 28). The cases cover every key format, private keys in four PEM/PGP flavours, a symlinked `.env`, a 3 MB file, paths with spaces, `cat`/`head`/`tail` of secret files, MultiEdit/NotebookEdit, false positives that must pass (serialVersionUID, ms timestamps, UUIDs, CSS class names, `process.env` references, placeholders), and fail-closed behaviour with `jq`, `file`, or the library missing. Denial reasons and journal entries were checked to never contain the secret.

## Promotion log

- 2026-12-14: idea → incubating. Registered on a React Native app; no run has been confirmed from project files. Incubating because it is installed. The idea-to-candidate checks have not been run, and no evaluation note exists yet.
