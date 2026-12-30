---
maturity: incubating
maturitySince: 2026-12-14
version: "0.1"
componentId: destructive-command-guard
category: hook
related:
  - "[[Hook]]"
  - "[[Tool Use Audit Log Hook]]"
  - "[[Secret & PII Exposure Guard Hook]]"
  - "[[Native Rebuild Reminder Hook - React Native]]"
  - "[[Overnight Mode Hook]]"
  - "[[Overnight Autonomous Run Playbook]]"
summary: "A PreToolUse hook on Bash that pattern-matches the shell command against destructive or irreversible operations. It never asks: it denies (exit 2) anything irreversible or aimed at production, allows destructive commands against non-production targets and logs them to the run journal, and passes local dev targets. Covers git, Maven/Gradle, npm publish, app-store submits, EAS Update, Redis, Postgres/ORM resets, AWS, and Terraform/CDK/SAM/Serverless."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **Destructive Command Guard Hook** is a `PreToolUse` hook matched on `Bash`. It inspects the literal command Claude is about to run and, regardless of permission mode:
> - **denies** it (exit 2) if it's irreversible or aimed at production;
> - **allows it and logs it** to the run journal if it's destructive but aimed at a non-production target (staging, dev, or anything not recognizably production);
> - **lets it through silently** if the target is local dev.
>
> It **never asks**, so it's safe for unattended overnight runs ([[Overnight Autonomous Run Playbook]]).

## TODO

Salesforce follow-ups added 2026-10-02, rolled up on the index note.

- [ ] Decide the split with [[Org Target Guard Hook - Salesforce]]: keep org targeting there, and either share its org resolver here or leave `sf` commands out of this hook entirely.
- [ ] Add Salesforce production detection (org alias map, `IsSandbox`) to the 'is this production?' logic next to the AWS and Terraform rules.
- [ ] Cover `sf org delete`, `sf package version promote`, `sf data delete bulk` and anonymous Apex (`sf apex run`) that does DML outside scratch orgs: deny for production, journal elsewhere.

## What it's for

Permission modes (interactive approval, auto-accept, plan mode, bypass) govern *whether Claude asks before acting*. They don't stop a single approved or auto-accepted command from doing something that can't be undone. This hook is a last line of defense underneath all of that: even in a `bypassPermissions` overnight run, a denied command never runs. And because it never asks, it never leaves an unattended run waiting for an answer.

The commands it covers share one property: there's no "undo" once they run.

- Force-pushing over shared history (`git push --force`), which can silently discard other people's commits.
- Deleting a directory tree (`rm -rf` against a broad path), which is gone the moment it runs. There's no recycle bin.
- Committing or pushing straight to a protected branch (`main`/`master`), bypassing review.
- Publishing a real, external artifact (a Maven `deploy`/`release:perform`, a Gradle `publish`, `npm publish`, an App Store submission), where the "undo" means asking someone else to un-publish it.
- **Pushing code to real users' devices.** An `eas update` to the production channel reaches installed apps within minutes, with no store review in between.
- **Wiping shared state:**
  - a Redis flush (in this stack that's the sessions *and* the BullMQ queues, including unprocessed RevenueCat/IAP webhooks);
  - a Postgres `DROP`/`TRUNCATE` or ORM reset;
  - an `aws s3 rm --recursive` on the sticker-asset bucket (purchased pack content);
  - a `terraform destroy`.

See [[Hook]] for the general hook mechanics (config schema, event types, exit-code semantics). This note only covers what's specific to this guard.

## Setup

### Three tiers: deny prod, allow and log everything else, pass local

Decided 2026-09-28 (as deny / ask / pass), then changed on 2026-09-29 so it never asks: **everything that isn't production is allowed, and every destructive command is logged.** The maintainer reviews the log in the morning report instead of approving commands in the moment.

| Tier | Mechanism | Used for |
|---|---|---|
| **Deny** | exit `2`, reason on stderr | Always irreversible: force-push, `rm -rf /`, `git reset --hard`, protected-branch commits, `mvn deploy`, Gradle `publish`, `npm publish`, `eas submit`, `eas build --auto-submit`, `fastlane deliver`/`supply`. Plus **any destructive command whose target looks like production.** |
| **Allow + log** | exit `0`, one `allowed-risky` journal entry (see [[Overnight Mode Hook]]) | Destructive commands against a **non-production, non-local** target, *including targets that can't be identified*: a staging `eas update`, `eas update --auto` from a feature branch, `redis-cli -h staging-…`, a staging bucket, `terraform destroy` in a staging workspace, TestFlight uploads, destructive SQL via an unresolvable `$DATABASE_URL`. Listed under ☢️ in the morning report. |
| **Pass** | exit `0`, no output | **Local dev targets**: `redis-cli FLUSHALL` with no host (localhost), `psql` against the local socket or `127.0.0.1`, `prisma migrate reset` when `DATABASE_URL` points at `localhost`, AWS commands against LocalStack (`--endpoint-url http://localhost…`) |

When several `PreToolUse` hooks return different decisions, the most restrictive wins (`deny`, then `defer`, `ask`, `allow`), so allowing here never loosens a deny from [[Secret & PII Exposure Guard Hook]] or the [[Overnight Mode Hook]] guard on the same command.

### Recognizing production: one rule everywhere

A target counts as production when it contains the **whole word** `prod`, `production`, `prd`, or `live`. For example: `--branch production`, `--channel=prod`, `--profile production`, `AWS_PROFILE=prod`, `planner-stickers-prod`, `redis.prod.internal`, `-var-file=prod.tfvars`, `envs/prod/`, or a Terraform workspace named `prod`. "Whole word" means `product-images` doesn't match. The same rule applies to EAS, Redis, Postgres, AWS, and IaC. Override it per project with `DESTRUCTIVE_GUARD_PROD_PATTERN` (an extended regex), for example if production is called `main-us` somewhere.

Where each rule looks for the target:

| Command family | Target read from |
|---|---|
| `eas update` | `--branch` / `--channel` value. With `--auto` (branch named after the current git branch): on `main`/`master` → treated as production → deny; otherwise → allow + log. |
| `redis-cli … FLUSHALL/FLUSHDB` | `-h`/`--host`, else the host in `-u`/`--uri redis://…`. None → localhost → pass. |
| `psql … DROP/TRUNCATE`, `dropdb` | `-h`/`--host`, an inline `PGHOST=` or `host=` conninfo, an exported `PGHOST`, else the host in a `postgres://` URL. `"$DATABASE_URL"` → resolved from the environment or the project's `.env*` files (not `*.example`/`*.sample`/`*.template`), then judged by host. A connection string in some other variable (`psql "$PROD_URL"`) can't be resolved: denied if the name looks like production, otherwise allowed + logged. None of these → local socket → pass. |
| `prisma migrate reset`, `prisma db push --force-reset`, `drizzle-kit push/drop` | an inline `DATABASE_URL=…`, else the environment, else `DATABASE_URL=` lines in the project's `.env*` files (depth ≤ 3). All local → pass. |
| AWS deletes (`s3 rm --recursive`, `s3 sync --delete`, `s3 rb`, and any `delete-*`, `batch-delete-*`, `terminate-*`, `remove-*`, `purge-*`, `deregister-*` or `schedule-key-deletion` operation: `rds delete-db-*`, `cloudformation delete-stack`, `dynamodb delete-table`, `ec2 terminate-instances`, …), with or without global options first (`aws --profile prod s3 rb …`) | the command (bucket, identifiers, `--profile`), plus `AWS_PROFILE`. A LocalStack endpoint *in the same part of the command* → pass. |
| `terraform destroy` / `apply -auto-approve` / `apply -destroy`, `cdk destroy`, `sam delete`, `serverless`/`sls remove` | the command (`-var-file`, `-chdir`, `--stage`), the command's `cwd`, the current Terraform workspace (`.terraform/environment`), and `AWS_PROFILE` |

### Hook script

The hook script reads `tool_input.command` (and `cwd`) from the `PreToolUse` stdin JSON and runs it through the rules below. Before matching, it drops quotes and backslashes (so `"rm" -rf "/"`, `\rm`, `bash -c "rm -rf /"` and `sh -c "$(…)"` read like the plain command) and splits the command into parts on `;`, `&&`, `||`, `&`, newlines, `( )` and backticks. Each part is judged on its own, by reading its words rather than grepping the whole string: `rm` flags in any order or spelling (`-rf`, `-fr`, `-r -f`, `--recursive`), `git` subcommands after global options (`git -C dir push`), and Maven/Gradle/npm goals as words (so a module called `deploy-tools` isn't a deploy). Revised 2026-10-01 after a bypass review (see Notes).

```bash
#!/usr/bin/env bash
# .claude/hooks/destructive-command-guard.sh
# PreToolUse (Bash): block destructive / irreversible commands before they run.
# Built to never wait on a human (unattended overnight runs):
#   deny          (exit 2) — irreversible, or aimed at production. Journaled.
#   allow + log   (exit 0) — destructive but NOT production (staging, dev, unknown
#                            targets). Runs, and is journaled for the morning report.
#   pass          (exit 0) — local dev targets and everything non-destructive.
# Fails CLOSED: if it can't read its input or its tools are missing, it denies.
# (A crash or a non-2 exit would let the command run.) bash 3.2 / BSD-safe.
set -uo pipefail

journal() { :; }; NO_WAIT=""
[[ -f "${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/lib/run-journal.sh" ]] && source "${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/lib/run-journal.sh"

fail_closed() {
  echo "Blocked: destructive-command-guard couldn't check this command ($1), so it wasn't run. $NO_WAIT" >&2
  exit 2
}
command -v jq >/dev/null 2>&1 || fail_closed "jq is not installed"
# Every rule below relies on \b in grep -E; refuse to run blind if this grep lacks it.
{ grep -qE '\bab\b' <<< 'x ab y' && ! grep -qE '\bab\b' <<< 'xaby'; } 2>/dev/null \
  || fail_closed "this grep doesn't support \\b"

input="$(cat)"
command="$(jq -r '.tool_input.command // empty' <<< "$input" 2>/dev/null)" || fail_closed "unreadable hook input"
cwd="$(jq -r '.cwd // empty' <<< "$input" 2>/dev/null)"
declare -F journal_init >/dev/null && journal_init "$input"
proj_dir="${CLAUDE_PROJECT_DIR:-${cwd:-.}}"

[[ -z "$command" ]] && exit 0

# Journal entries go to the morning report and Slack: never copy credentials into them.
redact() {
  sed -E 's#(://)[^/@[:space:]]*@#\1***@#g
          s#([A-Z_]*(PASSWORD|PASSWD|TOKEN|SECRET|_KEY)[A-Z_]*=)[^[:space:]]+#\1***#g
          s#(redis-cli[^|;&]*[[:space:]](-a|--pass))[= ]+[^[:space:]]+#\1 ***#g' <<< "${1:0:300}"
}
deny() {
  journal destructive-guard blocked "$1 — command: $(redact "$command")"
  echo "$1 $NO_WAIT" >&2
  exit 2
}
# Destructive but not production: allowed. Checking continues, because a later part
# of a compound command (a && b) may still be denied; the log entries are only
# written once the whole command has been judged.
risky=""
allow_risky() { risky="${risky}${risky:+ | }$1"; }

# What counts as production: a whole word like prod / production / prd / live in a
# branch, channel, profile, bucket, host, var-file or directory. Override per project.
PROD_RE="${DESTRUCTIVE_GUARD_PROD_PATTERN:-(^|[^[:alnum:]])(prod|production|prd|live)([^[:alnum:]]|$)}"
LOCAL_RE='^(localhost|127\.0\.0\.1|::1|\[::1\]|0\.0\.0\.0|host\.docker\.internal)$'
is_prod()  { grep -qiE "$PROD_RE" <<< "$1"; }
is_local() { grep -qiE "$LOCAL_RE" <<< "$1"; }
has()      { grep -qiE -e "$1" <<< "$seg"; }      # matches within the current command part

# Host from a URL like postgres://user:pw@host:5432/db or redis://:pw@host:6379
# (no sed 'I' flag: BSD sed on macOS rejects it, which used to make every URL look local)
url_host() { sed -nE 's#^[^:]*["'\'']?([A-Za-z][A-Za-z0-9+.-]*)://([^@/]*@)?(\[[^]]+\]|[^:/?"'\'']+).*#\3#p' <<< "$1" | head -n1; }

# Decide for a network target: local -> pass, prod -> deny, anything else -> allow + log.
by_target() {  # $1 = host (may be empty = local default), $2 = label
  local host="$1" label="$2"
  if [[ -z "$host" ]] || is_local "$host"; then return 0; fi
  is_prod "$host" && deny "Blocked: $label against '$host', which looks like production."
  allow_risky "$label against '$host' (non-production)"
}

# DATABASE_URL values in play: inline in the command, the environment, or the project's .env files.
database_urls() {
  local urls
  urls=$(grep -oE 'DATABASE_URL=[^[:space:]]+' <<< "$seg" | cut -d= -f2-)
  [[ -z "$urls" && -n "${DATABASE_URL:-}" ]] && urls="$DATABASE_URL"
  if [[ -z "$urls" ]]; then
    urls=$(find "$proj_dir" -maxdepth 3 -name '.env*' -not -name '*.example' -not -name '*.sample' \
             -not -name '*.template' -not -path '*/node_modules/*' -type f -exec \
             grep -hE '^[[:space:]]*(export[[:space:]]+)?DATABASE_URL[[:space:]]*=' {} + 2>/dev/null \
           | sed -E 's/^[^=]*=[[:space:]]*//')
  fi
  tr -d "\"'" <<< "$urls"
}

# A URL whose host can't be read is judged on the whole string, never assumed local.
judge_url() {  # $1 = url, $2 = label
  local h; h=$(url_host "$1")
  if [[ -n "$h" ]]; then by_target "$h" "$2"
  elif is_prod "$1"; then deny "Blocked: $2 against a DATABASE_URL that looks like production."
  else allow_risky "$2 against a DATABASE_URL whose host couldn't be read"; fi
}

# Path arguments that make 'rm -r' catastrophic: /, /*, a top-level dir, ~, $HOME, the
# project itself, ., .., ../.., *, and "$VAR/" or "$VAR/*" (an unset VAR makes that "/").
BROAD_RE='^(/+\*?|/[^/]+/?|/(Users|home)/[^/]+/?\*?|~/?\*?|\$\{?(HOME|PWD|CLAUDE_PROJECT_DIR)\}?/?\*?|\.{1,2}/?\*?|\.\*|\*|(\.\./)+(\.\.)?/?\*?|\$\{?[A-Za-z_][A-Za-z0-9_]*\}?/\*?)$'

# ---------------------------------------------------------------------------------
# Judge each part of the command separately. Quotes and backslashes are dropped first,
# so  "rm" -rf "/",  \rm,  bash -c "rm -rf /"  and  sh -c "$(…)"  read like the plain
# command; then the string is split on ; && || & newlines ( ) and backticks. Pipes stay
# inside a part (echo FLUSHALL | redis-cli … is one part), spaced out as a '|' word.
# ---------------------------------------------------------------------------------
norm=$(tr -d "\"'\\\\" <<< "$command" | sed 's/||/;/g; s/|/ | /g' | tr ';&()`' '\n\n\n\n\n')
current_branch="$(git -C "${cwd:-.}" branch --show-current 2>/dev/null || true)"

# index of the first word whose basename is one of $@ (handles sudo, env X=1, command, /bin/rm)
find_word() {
  local k=0 b name
  while (( k < n )); do b="${w[k]##*/}"; for name in "$@"; do [[ "$b" == "$name" ]] && { echo "$k"; return 0; }; done; k=$((k + 1)); done
  return 1
}

check_part() {
  local i j t

  # ============ General (any stack) ============

  # --- rm -r / -rf / -fr / -r -f / --recursive against broad/root-like paths ---
  if i=$(find_word rm); then
    local recursive=0 broad="" opts=1
    for (( j = i + 1; j < n; j++ )); do
      t="${w[j]}"; [[ "$t" == "|" ]] && break
      if (( opts )); then
        case "$t" in
          --) opts=0; continue ;;
          --no-preserve-root) deny "Blocked: rm --no-preserve-root is irreversible." ;;
          --recursive) recursive=1; continue ;;
          --*) continue ;;
          -?*) [[ "$t" == *[rR]* ]] && recursive=1; continue ;;
        esac
      fi
      grep -qE "$BROAD_RE" <<< "$t" && broad="$t"
    done
    (( recursive )) && [[ -n "$broad" ]] \
      && deny "Blocked: rm -r against '$broad' (a root-like or broad path) is irreversible."
  fi

  # --- git: find the subcommand after global options (git -C dir, -c k=v, --no-pager …) ---
  local gsub="" gi=""
  if i=$(find_word git); then
    for (( j = i + 1; j < n; j++ )); do
      case "${w[j]}" in
        -C|-c|--git-dir|--work-tree|--namespace|--exec-path|--config-env) j=$((j + 1)) ;;
        -*) ;;
        *) gsub="${w[j]}"; gi=$j; break ;;
      esac
    done
  fi

  if [[ "$gsub" == push ]]; then
    # --force / -f / -uf / --mirror / a +refspec overwrite history. --force-with-lease alone
    # is meaningfully safer and allowed; with a plain --force next to it, --force wins.
    local force=0 positional=0 to_protected=0
    for (( j = gi + 1; j < n; j++ )); do
      t="${w[j]}"; [[ "$t" == "|" ]] && break
      case "$t" in
        --force|--mirror) force=1 ;;
        --*) ;;
        -o) j=$((j + 1)) ;;
        -*) [[ "$t" == *f* ]] && force=1 ;;
        *) positional=$((positional + 1))
           [[ "$t" == +* ]] && force=1
           # refspecs after the remote: main, +main, HEAD:main, :main, refs/heads/main
           (( positional > 1 )) && grep -qE '^\+?([^:]*:)?(refs/heads/)?(main|master)$' <<< "$t" && to_protected=1 ;;
      esac
    done
    (( force )) && deny "Blocked: a force push (--force, -f, --mirror or a +refspec) can overwrite shared history. Use --force-with-lease if the intent is safe."
    (( to_protected )) && deny "Blocked: direct push to a protected branch (main/master). Use a feature branch and a PR."
  fi

  # --- git reset --hard ---
  if [[ "$gsub" == reset ]]; then
    for (( j = gi + 1; j < n; j++ )); do [[ "${w[j]}" == --hard ]] && deny "Blocked: 'git reset --hard' discards uncommitted work irreversibly."; done
  fi

  # --- direct commit/push while on a protected branch ---
  if [[ "$gsub" == commit || "$gsub" == push ]] && [[ "$current_branch" == "main" || "$current_branch" == "master" ]]; then
    deny "Blocked: direct commit/push to a protected branch ($current_branch). Use a feature branch and a PR."
  fi

  # ============ Java: Maven / Gradle ============

  has '\bgradle(w)?\b.*\bwrapper\b.*--gradle-version\b' \
    && deny "Blocked: 'gradle wrapper --gradle-version' rewrites the wrapper version for the whole team."
  if has '\bgradlew\b.*\bclean\b' && has '(build-cache|--no-build-cache|cleanBuildCache)'; then
    deny "Blocked: './gradlew clean' combined with build-cache flags can wipe a shared build cache, not just local output."
  fi
  # mvn, ./mvnw, mvnw.cmd: a deploy / release:perform goal (not a module or profile named like one)
  if i=$(find_word mvn mvnw mvn.cmd mvnw.cmd); then
    for (( j = i + 1; j < n; j++ )); do
      t="${w[j]}"; [[ "$t" == "|" ]] && break
      case "$t" in
        -pl|--projects|-P|--activate-profiles|-f|--file|-s|--settings|-gs|-T|--threads|-rf|--resume-from|-l|--log-file|-b|--builder|-t|--toolchains) j=$((j + 1)) ;;
        -*) ;;
        deploy|*:deploy|*:deploy-file|deploy:*|release:perform)
          deny "Blocked: 'mvn deploy'/'mvn release:perform' can publish artifacts to a real remote repo or cut an actual release." ;;
      esac
    done
  fi
  # gradle / ./gradlew: publish, :lib:publish, publishAllPublicationsTo…, publishToSonatype —
  # but not publishToMavenLocal, which only writes ~/.m2.
  if i=$(find_word gradle gradlew gradlew.bat); then
    for (( j = i + 1; j < n; j++ )); do
      t="${w[j]}"; [[ "$t" == "|" ]] && break
      case "$t" in
        -x|--exclude-task|-p|--project-dir|-b|--build-file|-c|--settings-file|-I|--init-script) j=$((j + 1)) ;;
        -*|*ToMavenLocal) ;;
        publish*|*:publish*)
          deny "Blocked: a Gradle publish task can push artifacts to a real remote repository (publishToMavenLocal is fine)." ;;
      esac
    done
  fi

  # ============ JS / React Native / Node / AWS ============

  # --- Package registry: publishing is always "production" ---
  # npm/pnpm/yarn/bun … publish (also pnpm -r publish, pnpm --filter x publish, yarn npm
  # publish), changeset publish, lerna publish — unless this part is a --dry-run.
  if i=$(find_word npm pnpm yarn bun changeset lerna) && ! has '--dry-run\b'; then
    for (( j = i + 1; j < n; j++ )); do
      t="${w[j]}"; [[ "$t" == "|" ]] && break
      case "$t" in
        --filter|-F|--workspace|-w|-C|--dir|--prefix|--tag|--access|--otp|--registry) j=$((j + 1)) ;;
        publish) deny "Blocked: publishing to the npm registry is public and effectively irreversible (use --dry-run to check a package)." ;;
      esac
    done
  fi

  # --- App stores: submissions reach real users' devices ---
  if has '\beas(-cli)?[[:space:]]+submit\b|\beas(-cli)?[[:space:]]+build\b.*--auto-submit|\bfastlane\b.*\b(deliver|supply|upload_to_app_store|upload_to_play_store)\b'; then
    deny "Blocked: this submits a build to the App Store / Play Store."
  fi
  if has '\bfastlane\b.*\b(pilot|upload_to_testflight)\b'; then
    allow_risky "TestFlight upload (reaches testers, not the public store)"
  fi

  # --- EAS Update: an OTA update reaches installed apps within minutes, no review ---
  if has '\beas(-cli)?[[:space:]]+update\b'; then
    local target
    target=$(grep -oiE -- '--(branch|channel)[= ]+[^[:space:]]+' <<< "$seg" | sed -E 's/^--(branch|channel)[= ]+//' | tr '\n' ' ')
    # --auto publishes to a branch named after the current git branch.
    if [[ -z "$target" ]] && has '--auto\b'; then
      target="$current_branch"
      [[ "$current_branch" == "main" || "$current_branch" == "master" ]] && target="$current_branch (production)"
    fi
    is_prod "$target" && deny "Blocked: 'eas update' to '${target% }' pushes JavaScript to production users' devices within minutes, with no store review."
    allow_risky "eas update to '${target:-default branch}' (non-production OTA update)"
  fi

  # --- Redis: FLUSHALL / FLUSHDB (sessions + BullMQ queues, incl. unprocessed IAP webhooks) ---
  if has '\bredis-cli\b' && has '\bflush(all|db)\b'; then
    local host="" uri=""
    for (( j = 0; j < n; j++ )); do
      case "${w[j]}" in
        -h|--host) host="${w[j+1]:-}" ;;  --host=*) host="${w[j]#*=}" ;;  -h?*) host="${w[j]#-h}" ;;
        -u|--uri)  uri="${w[j+1]:-}" ;;   --uri=*)  uri="${w[j]#*=}" ;;
      esac
    done
    [[ -z "$host" && -n "$uri" ]] && host=$(url_host "$uri")
    [[ -z "$host" && -n "$uri" ]] && host="$uri"          # unreadable URI: judge the raw string
    by_target "$host" "redis FLUSHALL/FLUSHDB (wipes sessions and the BullMQ job queues)"
  fi

  # --- Postgres: DROP / TRUNCATE via psql, dropdb ---
  if { has '\bpsql\b' && has '\b(drop[[:space:]]+(table|database|schema)|truncate)\b'; } || has '\bdropdb\b'; then
    local host="" url=""
    for (( j = 0; j < n; j++ )); do
      case "${w[j]}" in
        -h|--host) host="${w[j+1]:-}" ;;  --host=*) host="${w[j]#*=}" ;;  -h?*) host="${w[j]#-h}" ;;
        PGHOST=*|host=*) host="${w[j]#*=}" ;;
      esac
    done
    [[ -z "$host" && -n "${PGHOST:-}" ]] && host="$PGHOST"
    url=$(grep -oE 'postgres(ql)?://[^[:space:]]+' <<< "$seg" | head -n1)
    if [[ -n "$host" ]]; then
      by_target "$host" "destructive SQL (DROP/TRUNCATE)"
    elif [[ -n "$url" ]]; then
      judge_url "$url" "destructive SQL (DROP/TRUNCATE)"
    elif has '\$\{?DATABASE_URL'; then
      local u urls; urls=$(database_urls)
      while IFS= read -r u; do [[ -n "$u" ]] && judge_url "$u" "destructive SQL (DROP/TRUNCATE) via \$DATABASE_URL"; done <<< "$urls"
      [[ -z "$urls" ]] && allow_risky "destructive SQL via \$DATABASE_URL (couldn't resolve it)"
    elif has '(\bpsql|\bdropdb)\b.*\$\{?[A-Za-z_]'; then
      # connection string in some other variable ($PROD_URL, "$DB"): can't resolve it, so judge the name
      is_prod "$seg" && deny "Blocked: destructive SQL through a connection variable that looks like production."
      allow_risky "destructive SQL through a connection variable the guard couldn't resolve"
    fi
  fi

  # --- ORM resets: the target is whatever DATABASE_URL points at ---
  if has '\bprisma[[:space:]]+migrate[[:space:]]+reset\b|\bprisma[[:space:]]+db[[:space:]]+push\b.*--force-reset\b|\bdrizzle-kit[[:space:]]+(push|drop)\b'; then
    local u urls; urls=$(database_urls)
    [[ -z "$urls" ]] && allow_risky "ORM reset/push with no DATABASE_URL found"
    while IFS= read -r u; do
      [[ -n "$u" ]] && judge_url "$u" "ORM reset/push (drops and recreates the schema)"
    done <<< "$urls"
  fi

  # --- AWS: deletes that remove data, the sticker CDN, or running infrastructure ---
  # Global options may come first (aws --profile prod s3 rb …). Any delete-*/terminate-*/
  # remove-*/purge-*/deregister-* operation counts, plus the s3 high-level deletes.
  if find_word aws >/dev/null && { has '\bs3[[:space:]]+rm\b.*--recursive\b|\bs3[[:space:]]+sync\b.*--delete\b|\bs3[[:space:]]+rb\b' \
       || has '[[:space:]]((batch-)?delete|terminate|remove|purge|deregister)-[a-z0-9-]+\b|[[:space:]]schedule-key-deletion\b'; }; then
    local endpoint
    endpoint=$(grep -oE -- '--endpoint-url[= ]+[^[:space:]]+' <<< "$seg" | head -n1 | sed -E 's/^--endpoint-url[= ]+//')
    if [[ -n "$endpoint" ]] && is_local "$(url_host "$endpoint")"; then
      :   # LocalStack — local dev
    elif is_prod "$seg" || is_prod "$norm" || is_prod "${AWS_PROFILE:-}"; then
      deny "Blocked: destructive AWS command aimed at production (bucket/profile/identifier matches the prod pattern)."
    else
      allow_risky "destructive AWS command against a non-production target"
    fi
  fi

  # --- Infrastructure as code: destroy / unattended apply ---
  if has '\bterraform\b.*\b(destroy|apply\b.*(-auto-approve|-destroy))' || has '\bcdk[[:space:]]+destroy\b|\bsam[[:space:]]+delete\b|\b(serverless|sls)[[:space:]]+remove\b'; then
    local chdir ws_file tf_ws
    chdir=$(grep -oE -- '-chdir=[^[:space:]]+' <<< "$seg" | head -n1 | cut -d= -f2-)
    ws_file="${cwd:-.}/${chdir:+$chdir/}.terraform/environment"
    tf_ws=$([[ -f "$ws_file" ]] && cat "$ws_file" || true)
    # the whole command counts here, so 'cd envs/prod && terraform destroy' is caught
    if is_prod "$norm" || is_prod "$cwd" || is_prod "$tf_ws" || is_prod "${AWS_PROFILE:-}"; then
      deny "Blocked: infrastructure destroy/unattended apply aimed at production (${tf_ws:+workspace '$tf_ws', }command or directory matches the prod pattern)."
    fi
    allow_risky "infrastructure destroy / unattended apply against a non-production workspace/stack"
  fi
}

while IFS= read -r seg; do
  [[ -z "${seg//[[:space:]]/}" ]] && continue
  read -ra w <<< "$seg"; n=${#w[@]}
  check_part
done <<< "$norm"

# Nothing denied: let it run. Destructive-but-non-production commands are logged.
[[ -n "$risky" ]] && journal destructive-guard allowed-risky "$risky — command: $(redact "$command")"
exit 0
```

Make it executable (`chmod +x`) and keep it fast (about 90 ms a call). It's on the `PreToolUse` critical path for every `Bash` call. It only needs `jq`, `grep`, and `sed`, plus `git` for the protected-branch check. It **fails closed**: if `jq` is missing, the input can't be parsed, or `grep` lacks `\b`, it denies with a reason. Claude Code treats any exit other than 2 as a non-blocking error and runs the command anyway, so a guard that crashes is a guard that allows everything.

## Usage

Register it in `.claude/settings.json` (project-level, so the whole team gets it) under `PreToolUse`, matched on `Bash`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/destructive-command-guard.sh",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

Since it lives in the shared `.claude/settings.json`, it applies whether the session is running interactively, in auto-accept mode, or unattended. That's the point.

## Notes

- **This is a denylist, not a guarantee.** Pattern-matching a shell string can't list every way to express "delete everything": `find . -delete`, a Python one-liner calling `shutil.rmtree`, an alias, a custom `fastlane` lane, an npm script that wraps `eas update`, or anything piped through `eval`/`base64 -d` all get past a `grep`-based check. Treat this as raising the bar for the obvious and common cases, not as a sandbox. **Script wrappers are the main gap in the JS stack:** `pnpm run release` → `eas update --branch production` isn't seen. Keep production publish steps out of package scripts, or give those scripts names that a separate rule can match.
- **No "ask" tier, on purpose.** An ask needs someone to answer it, and during an overnight run nobody does. Everything the old ask tier covered is now either denied (if it's production) or allowed and logged, and a denial tells Claude it's already recorded for the morning and to carry on with the rest of the task.
- **Compound commands get the strictest verdict, part by part.** A deny exits immediately. A non-production destructive part is only *noted*, and checking continues, so `eas update --branch staging && redis-cli -h redis.prod.internal FLUSHALL` is denied because of the second half. If nothing denies, all the noted parts go into one `allowed-risky` journal entry. Each part is judged on its own, so `git push origin feat && rm -f tmp.txt` isn't mistaken for a force-push and a LocalStack `--endpoint-url` in one part doesn't excuse an `aws s3 rb …-prod` in the next. Production *names* are the exception: for AWS and IaC the whole command counts, so `cd envs/prod && terraform destroy` is still denied. Pipes stay inside a part, so `echo FLUSHALL | redis-cli -h …` is judged as one.
- **Local means literally local.** `localhost`, `127.0.0.1`, `::1`, `0.0.0.0`, and `host.docker.internal` pass silently. A Docker Compose service name like `db` or `redis` isn't treated as local, so it's allowed *and logged*. Add the project's service names to `LOCAL_RE` to make them silent.
- **`PGHOST` is read; other libpq settings aren't.** An inline `PGHOST=…` or an exported `PGHOST` is judged like `-h`. `PGSERVICE`/`pg_service.conf` entries aren't, so `psql service=prod-db -c "DROP …"` is only caught by its name. Don't point a dev shell's libpq defaults at shared databases.
- **`.env.production` counts.** For ORM resets, every `.env*` file within three levels is checked (except `*.example`, `*.sample`, `*.template`), even ones Prisma wouldn't load. A repo with a production `.env.production` gets `prisma migrate reset` denied. That's the safe direction; pass an inline `DATABASE_URL=postgres://…@localhost/…` to make the target explicit.
- **The journal never gets credentials.** Command text is redacted before it's journaled (`://user:pw@` → `://***@`, `*PASSWORD=`/`*TOKEN=`/`*SECRET=`/`*_KEY=` values, `redis-cli -a`), because journal entries go to the morning report and Slack.
- **`--force-with-lease` is a deliberate exception, not an oversight.** It refuses to push if the remote branch moved since the last fetch, which is exactly the failure `--force` causes. Allowing it while still blocking bare `--force`/`-f` is a safer default than blocking all force-pushes equally.
- **Matching is case-insensitive** for SQL/Redis keywords and production names (`FLUSHALL`/`flushall`, `DROP`/`drop`). Flags are read as words: any `rm` short-flag cluster containing `r` or `R` is recursive, and any `git push` short-flag cluster containing `f` (`-f`, `-uf`) is a force-push.
- **What's still not seen**, beyond the wrappers above: `find … -delete`, `xargs rm -rf` (the paths aren't on the command line), `git clean -fdx`, `git checkout -- .`, and a remote branch deleted with `git push origin --delete feature`.
- **Maven and Gradle both get build-tool-specific rules, deliberately.** Don't assume one over the other from project to project. A guard tuned only for Gradle's `./gradlew` invocations is useless in a Maven repo, and vice versa. The same goes for the JS stack: npm, pnpm, Yarn, and Bun publish commands are all covered.
- **It complements permission-mode settings; it doesn't replace them.** This hook stops specific known-bad commands. It doesn't substitute for reviewing what an unattended or auto-accept session is doing. Pair it with [[Tool Use Audit Log Hook]]-style logging if a session runs unsupervised for any length of time.
- **Every deny is journaled too**, with the first 300 characters of the command, under 🛑 Blocked in the morning report. Deny messages no longer say "run it yourself" or "ask a human". They end with the shared "recorded for the maintainer's morning report; don't retry or work around it" line from [[Overnight Mode Hook]].
- **Tested 2026-10-01** with 147 table-driven cases (harness: allow/log/deny per command, counting `allowed-risky` journal lines), all passing, and again with a stub `sed` that rejects GNU-only flags the way macOS does. The original script passed 98 of them on Linux and 92 with the macOS-style `sed`. What the review fixed:
  - **Fail-open:** with `jq` missing or malformed input, the old script read an empty command and allowed everything, `rm -rf /` included.
  - **macOS:** `url_host` used `sed`'s `I` flag, which BSD `sed` rejects. On a Mac, every URL host read as empty, so `redis-cli -u redis://…prod…`, `psql postgres://…prod…` and a production `DATABASE_URL` all *passed* as local.
  - **Bypasses now denied:** `rm -r -f`, `--recursive --force`, `rm -r` without `-f`, `~/`, `"$HOME"`, `/*`, `*`, `../..`, quoted `"/"`, `bash -c "rm -rf /"`; `git -C . push --force`, `-uf`, `+refspec`, `--mirror`, `--force` next to `--force-with-lease`; `./mvnw deploy`, `./gradlew publish`, `pnpm -r publish`, `pnpm --filter x publish`, `npx eas-cli submit`; `PGHOST=… psql`, a quoted inline `DATABASE_URL="…prod…"` (it was only logged); `aws --profile prod s3 …` (global options first), `cloudformation delete-stack`, `dynamodb delete-table`, `ec2 terminate-instances`; a LocalStack endpoint in another part of the command.
  - **False positives now passing:** `git push origin feature/main-menu`, `git push … && rm -f x` and `&& docker compose -f …` (read as force-pushes), `mvn -pl deploy-tools test`, `mvn test && ./scripts/deploy.sh`, and a multi-line command where `rm -rf build` and `cd /` were on different lines.

## Promotion log

- 2026-12-14: idea → incubating. Registered on a React Native app; no run has been confirmed from project files. Incubating because it is installed. The idea-to-candidate checks have not been run, and no evaluation note exists yet.
