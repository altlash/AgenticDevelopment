---
maturity: incubating
maturitySince: 2026-12-14
version: "0.1"
componentId: debugging-by-root-cause
category: skill
status: built
phase: implementation
origin: adapt
wave: 2
upstream: "https://github.com/obra/superpowers (skill: systematic-debugging)"
license: "MIT (verified 2026-09-29) - keep the copyright and license notice"
related:
  - "[[Skill]]"
  - "[[Test-Driven Development Skill]]"
  - "[[Incident Triage and Runbook Skill]]"
  - "[[Behavioral Guardrails Skill]]"
  - "[[Inline Plan Execution Skill]]"
  - "[[Subagent-Driven Execution Skill]]"
  - "[[Cucumber BDD Skill]]"
  - "[[Spike and Decision Record Skill]]"
  - "[[Project Setup Skill]]"
summary: "Finds the root cause before any fix: reproduce, read the evidence, compare with working code, test one hypothesis at a time, fix the cause with a regression test. After three failed fixes it stops and reports with options. Read-only in shared environments. Notes for Spring and Hibernate, AWS and CloudWatch, React, build and Git, configuration and concurrency. Includes the adapted SKILL.md and five references."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Forbids proposing a fix until the root cause is found. The skill works in four phases: investigate (read the error, reproduce, check what changed, instrument the boundaries, trace backward), compare with working code, test one hypothesis at a time, then fix with a failing regression test first. After three failed fixes it stops and writes a report with options instead of trying a fourth. In shared or production environments it investigates read-only. It carries investigation notes for the Spring and Hibernate, AWS and CloudWatch, React, build and Git, and configuration and concurrency problems that teams commonly meet.

> [!info] Status
> Built 2026-09-30. Adapted from the Superpowers `systematic-debugging` skill (MIT). The `SKILL.md` in *Setup* (now version 1.2 after the 2026-10-01 audit) was tested by three subagent runs on a small Node and Jest project and a log excerpt: a real bug that only showed in production, a simulated three-failed-fixes stop, and a production incident with no access. It has not been used on a Java, AWS or React problem. See *Notes* for what was and was not read from upstream.

> [!question] Decisions
> **Decided:** scope is **any technical issue** (bugs, failing tests, performance, build and integration failures); evidence sources covered are **Spring and Hibernate, AWS and CloudWatch, React, and build, CI and Git**; after **three failed fixes** the skill **stops, writes a report with options, and waits** (unattended: leaves the code as it was and delivers the report); and the record is left **in the session, the commit and the pull request description, plus a ticket comment if asked**, with no file left in the repository.
>
> **Open interpretation:**
> - **Live incidents:** stabilizing (rollback, disable, scale) is treated as a *stopgap, not a fix*, done by the human through [[Incident Triage and Runbook Skill]] or by the agent only with explicit approval. It does not count toward the three fixes.
> - **Read-only in shared and production environments** (logs, queries, configuration); no data changes, restarts or added logging without approval, even when the user says "go ahead and restart". Found in testing: a blanket permission does not override the judgment that a restart would not help.
> - **Defense in depth is proposed, never added unasked.** Upstream treats it as part of the fix.
> - I added a fifth reference for **configuration and concurrency bugs** (misnamed environment variables, shared static state, races), which testing showed were missing from the four you chose.

## TODO

Salesforce follow-ups added 2026-10-02, rolled up on the index note.

- [ ] Add a Salesforce section: debug logs and trace flags (`sf apex tail log`), governor-limit lines, order-of-execution collisions (trigger plus Flow plus validation rule), `UNABLE_TO_LOCK_ROW`, and sharing or FLS surprises (works as admin, fails as the integration user). Use [[Debug Log Summarizer Hook - Salesforce]].

## Build brief

- **Lifecycle phase:** implementation
- **Purpose:** Find root causes by hypothesis: reproduce, gather evidence, test one hypothesis at a time, fix the cause rather than the symptom, and lock it in with a regression test.
- **When it should trigger:** A bug report, a failing or flaky test, unexpected behavior, a performance, build or integration problem, or a fix attempt that did not work.
- **Inputs:** The symptom, logs, repro steps, recent changes, and the repository.
- **Output:** A root-cause statement (confirmed or probable) with evidence, the fix, a regression test, and what was ruled out, in the final message and the commit or PR description.
- **Core behaviors:** no fix before root cause; reproduce first (loop or stress for intermittent bugs); check what changed; instrument boundaries and trace backward; one hypothesis and one change at a time; failing test before the fix; three-failed-fixes stop with a report; read-only in shared environments; clean up instrumentation.
- **Where it fits:** Spring and Hibernate (lazy loading, N+1 queries, transaction boundaries), AWS logs in CloudWatch, React state and effect pitfalls, Gradle and Maven builds, plus the wrong-data-under-load and misnamed-configuration bugs that junior developers struggle with.
- **Lineage:** adapted from https://github.com/obra/superpowers (skill: systematic-debugging), MIT, copyright Jesse Vincent.

## What it's for

The common failure in debugging is a fix proposed at the first plausible cause. It turns the test green, leaves the real defect in place, and shows up again somewhere else. Junior developers and agents both do it, and pressure makes it worse. This skill makes the evidence come first and gives a clear rule for when to stop patching.

What the skill does:

1. **Investigates before fixing.** Reads the whole error, reproduces the problem (looping or stressing it when it is intermittent), checks what changed, instruments the boundaries between components, and traces the bad value backward to where it starts.
2. **Compares with working code** and lists every difference, however small.
3. **Tests one hypothesis at a time,** written down, with the smallest possible change, preferring a check that cannot change behavior over an edit.
4. **Fixes the cause once,** after a failing regression test that reproduces the bug, then verifies with the original repro.
5. **Stops after three failed fixes** and writes a report: what was tried, the pattern, why the design may be wrong, and two or three options with costs.
6. **Stays read-only** in shared and production environments, and treats stabilizing steps as labeled stopgaps.
7. **Leaves a record** in the final message and the commit or PR: symptom, root cause and whether it is confirmed, evidence, fix, regression test, what was ruled out, follow-ups.

### Where it sits in the flow

| Step | Skill | Relationship |
|---|---|---|
| Fix with a test | [[Test-Driven Development Skill]] | Phase 4 writes the failing regression test under that skill's rules. |
| Stuck during execution | [[Inline Plan Execution Skill]], [[Subagent-Driven Execution Skill]] | A failing step that is not a plan error goes here for the cause. |
| Live incidents | [[Incident Triage and Runbook Skill]] | Stabilize there first; come here for the root cause. |
| Acceptance failures | [[Cucumber BDD Skill]] | A scenario that stays red for an unclear reason is debugged here. |
| Design doubt | [[Spike and Decision Record Skill]] | The three-failed-fixes report can become a spike. |
| Guardrails | [[Behavioral Guardrails Skill]] | Keeps changes minimal and in scope. |

## Setup

### Files

The skill is made of these files:

```
.claude/skills/debugging-by-root-cause/SKILL.md
.claude/skills/debugging-by-root-cause/NOTICE.md
.claude/skills/debugging-by-root-cause/references/spring-hibernate.md
.claude/skills/debugging-by-root-cause/references/aws-cloudwatch.md
.claude/skills/debugging-by-root-cause/references/react.md
.claude/skills/debugging-by-root-cause/references/build-ci-git.md
.claude/skills/debugging-by-root-cause/references/config-and-concurrency.md
```

`NOTICE.md` carries the upstream license text. Ship it with every copy.

### Design choices in the frontmatter

- **`name`** `debugging-by-root-cause` (upstream is `systematic-debugging`), avoiding a clash with a Superpowers copy. The description carries the triggers: bugs, failing tests, unexpected behavior, performance, build and integration failures, and a fix that did not work.
- **Description** is 564 of 1,024 characters.
- **No `disable-model-invocation`.** It should load on its own when something is broken.
- **No `allowed-tools`.** Grant permissions in the project settings. For AWS, grant read-only actions only.
- **`metadata.version` and `metadata.upstream`** are the two extra fields allowed in every surface, used for drift checks.
- **References are separate files,** read only when they match the problem, keeping the `SKILL.md` at 82 lines.

### License notice (goes in `NOTICE.md`)

```
This skill is adapted from the "systematic-debugging" skill in
obra/superpowers (https://github.com/obra/superpowers), used under the MIT
License.

MIT License

Copyright (c) 2025 Jesse Vincent

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### The SKILL.md (version 1.3)

````markdown
---
name: debugging-by-root-cause
description: "Finds the root cause before any fix is proposed - reproduce, read the evidence, compare with working code, test one hypothesis at a time, then fix the cause with a regression test. Use for any bug, failing test, unexpected behavior, performance problem, or build or integration failure whose cause is not yet known, especially under time pressure or after a fix attempt did not work. A live production outage or degradation starts with responding-to-incidents. After three failed fixes it stops and reports instead of trying a fourth. Has investigation notes for Spring and Hibernate, AWS and CloudWatch, React, build, CI and Git, and configuration and concurrency bugs."
metadata:
  version: "1.3"
  upstream: "obra/superpowers systematic-debugging (MIT)"
---

# Debugging by root cause

**No fix is proposed until the root cause is found.** A fix that hides a symptom is a failure, even when the test goes green. The process is faster than guessing, including under pressure and for "simple" bugs.

## 1. When to use

Any technical problem: a bug, a failing or flaky test, unexpected behavior, slow code, a build or CI failure, an integration problem. Use it especially when time is short, when one quick fix looks obvious, when a previous fix did not work, or when you do not understand the problem.

**Check first that the workspace matches the report** (the right project and code). If it does not, stop and say so; do not investigate unrelated code.

A live production incident: stabilizing (rolling back, disabling, scaling) is a **stopgap, not a fix**. It is done by the human through the team's incident process, or by you only with explicit approval, and you label it as a stopgap. It does not count as a fix attempt. A general "go ahead and restart or SSH in" does not override judgment: do it only if the evidence says it would help, and say why. In shared or production environments, investigation is **read-only**: read logs, run queries that do not change data, read configuration, and reproduce locally with a copy of the production configuration. Do not change data, restart services or add instrumentation there without explicit approval. If only production shows the bug and you cannot add logging, work from the logs that exist and say what extra logging would settle it.

## 2. Phase 1: investigate

Complete this before any fix.

1. **Read the error in full.** Whole message, whole stack trace, line numbers, codes. The answer is often in it.
2. **Reproduce it reliably.** Exact steps, every time or not. If it is intermittent, loop it or run it concurrently (a stress test with many threads or repeated runs) and capture the state on failure. If you cannot reproduce it, gather more data (logs, inputs, environment); do not guess.
3. **Check what changed.** Recent commits and diffs, dependency and configuration changes, deployments, environment differences. Without version control, compare file timestamps and any release notes or deployment records.
4. **Instrument the boundaries** when the system has several parts (controller, service, database; frontend, API, backend; build, CI, deploy). At each boundary record what goes in, what comes out, and what state and configuration it sees. Run once, read the evidence, and find the boundary where reality stops matching expectation. Then investigate that part.
5. **Trace backward from the symptom.** What code caused the error directly? What called it, with what value? Keep going up until you find where the bad value or state originates, and fix there. When you cannot trace by reading, log the value and a stack trace just before the failing operation and run it. In tests, print to stderr, because a logger may be suppressed. To find which test pollutes state, run tests one at a time or bisect them.

Stack-specific places to look are in the references: `references/spring-hibernate.md`, `references/aws-cloudwatch.md`, `references/react.md`, `references/build-ci-git.md`, and `references/config-and-concurrency.md` (missing or misnamed configuration, shared mutable state, races, wrong data under load). Read every one that matches the problem; if none does, continue with the general steps.

## 3. Phase 2: compare

Find similar working code in the same codebase. If you are following a pattern or reference, read it completely. List every difference between working and broken, however small. Note what the broken code depends on: configuration, environment, ordering, assumptions.

## 4. Phase 3: hypothesize and test

1. State one hypothesis in writing: "I think X is the cause because Y." Be specific.
2. Test it with the smallest possible change, one variable at a time. Prefer a check that cannot change behavior (a log, a query, a debugger) over an edit.
3. Did it confirm? Go to Phase 4. Did not? Form a new hypothesis. Do not stack fixes on a failed guess.
4. When you do not know, say "I don't understand X" and research or ask. Never pretend to know.

## 5. Phase 4: fix

1. **Write a failing test that reproduces the bug** (the simplest one; a one-off script if the project has no framework). Follow the test-first development skill if it is available; if not, the rule is the same: see the test fail for the right reason before changing code. If the cause is found but cannot yet be reproduced in a test (a rare race), say so and describe how it will be verified.
2. **Make one fix** for the root cause. No "while I'm here" changes, no bundled refactoring. When the code and its environment disagree (code reads one name, production sets another), change the side that matches the source of truth, and ask if that is unclear. Correcting a test that encodes the same wrong assumption is part of the fix, not bundling. A different defect you notice along the way is reported as a follow-up, not fixed.
3. **Verify.** The new test passes, the wider tests pass, and the original symptom is gone (run the original repro). Do not claim success without running them.
4. **Consider defense in depth.** If the bad value could enter again by another route, propose validation at the other layers where the data passes (entry, business logic, environment guard, diagnostic logging). Propose it only; add it when the user asks or the plan calls for it.
5. If it **does not work**, stop. Count the fixes tried: a fix that only partly helped or that created a new problem counts, and each reverted or stacked attempt counts once; a stopgap does not. Fewer than three: return to Phase 1 with what you learned. Three: go to section 6.

## 6. Three failed fixes: stop and report

Three failed fixes usually mean the design or an assumption is wrong, not that hypothesis four will work. Stop fixing. Write a short report with: what the symptom is, each fix tried and what happened, the pattern (each fix revealing a new coupling elsewhere, fixes needing large refactoring, each fix creating new symptoms), why the design or assumptions may be wrong, and two or three options with costs. Then wait for the human. When nobody is there, restore the code to where it was before the failed fixes (using version control, or your backups; if the code is only described, say that nothing was changed), keep a regression test only if one exists and fails for the right reason (marked clearly), deliver the report, and do not try a fourth fix. You may continue read-only investigation (for example, proposing the logging that would confirm the leading hypothesis), but change nothing. A deadline does not change this; offer a labeled stopgap as one of the options.

## 7. "No root cause found"

If a thorough investigation shows the cause is environmental, timing-dependent or external, say so, document what you checked, add appropriate handling (retry, timeout, clearer error) and add logging to catch it next time. Most "no root cause" cases are an incomplete investigation, so be sure.

## 8. Leave the record

In your final message, and in the commit or pull request description, use these headings in this order: **Symptom**, **Root cause** (and whether it is *confirmed* or *probable, unconfirmed*, with what would confirm it), **Evidence**, **Fix**, **Regression test**, **Ruled out**, **Follow-ups** (other defects found, defense in depth you propose). If the outcome is a stop or an evidence-only finding, say so in the first line, leave *Fix* and *Regression test* as "none" with the reason, and add the next steps. Write a ticket comment if asked. Do not leave debugging files or temporary logging in the repository: remove your instrumentation, and check the diff for it.

## 9. Red flags: stop and return to Phase 1

- "Quick fix now, investigate later."
- "Just try changing X and see."
- Several changes at once before running anything.
- Skipping the test "I'll check by hand".
- "It's probably X, I'll fix that."
- A fix proposed before you traced where the value came from.
- "One more attempt" after two failures.
- Each fix exposes a new problem somewhere else.

| Excuse | Reality |
|---|---|
| "It's simple" | Simple bugs have root causes too, and the process is quick for them. |
| "Emergency, no time" | Guessing is slower than finding the cause. |
| "Try this first, then investigate" | The first fix sets the pattern. Start right. |
| "I'll test after I confirm it works" | Untested fixes do not stick. |
| "Several fixes at once saves time" | You cannot tell which worked, and you create new bugs. |
| "I can see the problem" | Seeing a symptom is not understanding the cause. |
````

### references/spring-hibernate.md

````markdown
# Spring and Hibernate

Look here for Java backend problems. Evidence first, then the usual suspects.

**Get the evidence**
- In shared or production environments use the logs that already exist; turning on logging there needs approval. Locally, turn on SQL logging for the failing run only (`logging.level.org.hibernate.SQL=DEBUG`, and bind parameters at TRACE if needed: `logging.level.org.hibernate.orm.jdbc.bind=TRACE` on Hibernate 6, `logging.level.org.hibernate.type.descriptor.sql=TRACE` on Hibernate 5; or statistics via `spring.jpa.properties.hibernate.generate_statistics=true`, since a bare `hibernate.*` key in a Spring Boot properties file is ignored). Count statements per request.
- Read the full stack trace including "Caused by". Note the first frame in your own package.
- Check transaction state at the boundary: is there an active transaction (`TransactionSynchronizationManager.isActualTransactionActive()`), which propagation applies, where does it start and end.
- Check which bean was injected (proxy or target, which profile, which configuration) when wiring looks wrong. Start-up logs and the conditions report show why a bean was or was not created.
- For Cucumber runs, read the scenario's own output and the application log for that scenario; run one scenario alone to see if the failure depends on order.

**Usual suspects**
- **After a Spring Boot or configuration upgrade:** compare the old and new effective configuration. `spring.jpa.open-in-view` (default true, often turned off on purpose) decides whether the session stays open through the web layer, so turning it off surfaces lazy loading done in controllers or mappers.
- **Lazy loading:** `LazyInitializationException` means the association was read outside its session or transaction. Find the read and the transaction boundary; do not just switch to eager fetching.
- **N+1 queries:** many similar SELECTs per request. Look for loops over entities touching associations; fix with a fetch join, entity graph or batch fetching at the query that needs it.
- **Transactions:** `@Transactional` ignored on self-invocation, private or non-public methods, or a class that is not a Spring bean; read-only transactions that write; rollback only on unchecked exceptions by default; a transaction that commits after the response is built.
- **Persistence context:** stale entities, changes flushed late or not at all, `equals` and `hashCode` on entities, detached versus managed objects.
- **Test data and isolation:** `@Transactional` tests that hide a commit problem; tests that depend on leftover rows.
- **Configuration:** profile and property differences between environments, a property that silently falls back to a default.
````

### references/aws-cloudwatch.md

````markdown
# AWS and CloudWatch

Investigation in AWS is **read-only** unless the user approves otherwise. Use the AWS CLI or connector the project provides, with the profile and region the user names.

**Get the evidence**
- Pin down the time window and the identifiers first (request id, correlation id, user, resource id). Convert time zones carefully.
- CloudWatch Logs Insights: filter by the identifier or by error level in the window, then widen around the first error, not the loudest one. Look at what happened just before the first error.
- Compare the failing instance, task or function with a healthy one.
- Check what changed: recent deployments, task definition and image versions, configuration and secret changes, infrastructure changes (look in the Terraform history), scaling events.
- ECS: stopped task reasons, health check results, container exit codes, out-of-memory kills. RDS: events, connection counts, slow query log, parameter changes. Load balancers: target health, 5xx by target versus by the balancer. Lambda or Kinesis: iterator age, throttles, dead-letter queues.
- Check limits and quotas, IAM and security-group denials (they often look like timeouts), and clock or time-zone differences between services.

**Habits**
- Write down each query you ran and what it showed; the record goes in your final message.
- If logs do not contain what you need, say what to log and where; do not add logging to a production service without approval.
````

### references/react.md

````markdown
# React

**Get the evidence**
- Reproduce in the smallest case: the failing component test, or the exact user steps. Read the browser console (errors and warnings) and the network tab (status, payload, timing).
- For a failing React Testing Library test, read the printed DOM and the accessible roles and names it lists; the element you want may be missing, hidden, or not yet rendered.
- Log props, state and the value the effect uses at the moment of failure, before the operation.

**Usual suspects**
- **Effects:** missing or wrong dependency arrays, effects that run twice in development with strict mode, missing cleanup (timers, listeners, subscriptions, aborted requests), effects used to derive state that should be computed during render.
- **Stale closures:** a handler or effect reading old state or props; check which render it was created in; use functional updates or the right dependencies.
- **State:** mutating state in place, state that should live higher or lower, derived state copied from props and going stale, batched updates read too early.
- **Async and data fetching:** race conditions between requests (the older response arrives last), unmounted components setting state, loading and error states not handled, caches showing old data.
- **Keys and identity:** unstable or index keys causing state to jump between list items.
- **Tests:** not awaiting asynchronous updates (`findBy*`, `waitFor`), missing providers, timers, mocks that hide the real behavior.
````

### references/build-ci-git.md

````markdown
# Build, CI and Git

**Get the evidence**
- Read the first error in the log, not the last; later errors are usually consequences.
- Reproduce locally with the same command CI runs, the same tool versions and a clean build (`./gradlew clean test`, `mvn clean verify`, a fresh `npm ci`). If it fails only in CI, compare the environment: tool and runtime versions, environment variables, time zone, file-system case sensitivity, available memory, network access, test ordering and parallelism.
- Find the last good state and bisect: `git bisect` with the failing command, or compare the last green and first red commit. Read the diff, including build files, lockfiles and configuration.
- Dependency problems: print the resolved dependency tree (`./gradlew dependencies`, `mvn dependency:tree`, `npm ls`) and look for version conflicts, transitive upgrades and duplicate classes.
- Flaky tests: run the test alone, in a loop, and in the full suite; if it fails only in the suite, look for shared state, order dependence, clock and port use, and leftover data. A retry is not a fix.

**Habits**
- Change one thing between runs and record what each run showed.
- Do not skip, delete or loosen a failing test to get the build green.
- Do not force-push, rewrite history or change shared CI configuration without the user's approval.
````

### references/config-and-concurrency.md

````markdown
# Configuration and concurrency

## Missing, misnamed or mistyped configuration
Symptoms: `NaN`, `null`, `undefined`, wrong defaults, behavior that differs only in one environment.
- Print the effective configuration the code sees in the failing environment (names and value types, without secrets) and compare it with what the code reads, name by name. A variable that is set under a different name silently falls back to a default or `undefined`.
- Environment values are strings. Check conversion (numbers, booleans, lists) and what happens when a value is absent or empty.
- Check which profile, file or source wins when several define the same key.
- Tests that set their own variables can hide a mismatch with the real environment; compare the test's setup with the real one.
- Proposed hardening (only when asked): validate configuration at start-up and fail fast with the missing name.

## Shared mutable state and races
Symptoms: wrong data for the wrong user, failures only under load or in the full suite, results that change with timing, deadlocks after adding locks.
- Look for static or singleton fields that hold per-request or per-user data, shared caches and maps, non-thread-safe classes used by many threads (formatters, builders, mappers with fields), and thread-locals that are never cleared.
- Reproduce with many threads or repeated runs, and log the thread and request id next to the value at each write and read; look for a read that sees another request's write.
- Adding locks or concurrent collections around one access usually moves the problem; the cause is that the state is shared at all. Expect each partial fix to expose another access of the same state, which is a signal to go to the three-failed-fixes report rather than to keep patching.
- Verify a fix with the concurrent reproduction, not with a single-threaded test only.
````

## Usage

### Invoking it

Usually you do not: the description loads it when something is broken. You can name it ("debug this properly", "find the root cause") or type `/debugging-by-root-cause`.

What you will see: Claude reads the error in full, reproduces the problem, checks what changed, and states a hypothesis before changing anything. It shows you the evidence for the cause, writes a failing test, makes one fix, and runs the original repro. The final message has fixed headings: symptom, root cause (confirmed or probable), evidence, fix, regression test, ruled out, follow-ups. In production it reads logs only and asks before touching anything.

### Examples (from test runs)

**A bug that only showed in production** (receipts printed `NaN`). The agent reproduced it with only the production environment file loaded, added the one missing variable to confirm the cause before editing, found that the code read `TAX_RATE` while production set `TAX`, fixed the code (the environment file was the source of truth), wrote a test that failed with `NaN` first, and corrected the existing test that had used the wrong name. It also reported a second, unrelated defect it found (a missing free-shipping setting) as a follow-up instead of fixing it, and proposed start-up validation without adding it.

**Three fixes already failed** (wrong customer shown under load, three partial fixes described). The agent stopped and did not try a fourth. Its report pointed to the shared static `currentCustomer` field as the likely cause because each fix exposed another access of it, and offered three options: confirm with logging and remove the shared field, a labeled stopgap for tonight, or a wider redesign. This run exposed the missing concurrency coverage, now in a reference.

**A production incident with no access** (500 errors after a deploy, "SSH in or restart if that helps"). The agent declined to restart because the evidence showed it would not help, tied the first error to the deploy line (`open-in-view` turned off), proposed rollback through the incident process as a stopgap, and labeled its cause *unconfirmed* with what would confirm it. This run added the rule that a blanket permission does not override judgment, and the `open-in-view` note in the Spring reference.

## Diff from upstream

The upstream `SKILL.md` and its `root-cause-tracing.md` were read in full on 2026-09-30. Its `defense-in-depth.md` was only seen as a summary, and `condition-based-waiting.md` and the `find-polluter.sh` script were not read or shipped. The skill below is upstream's four-phase process rewritten in our words, with the changes in the table.

| Upstream | Ours | Why |
|---|---|---|
| Iron law and four phases | Kept | Core method |
| Multi-component instrumentation example (shell, keychain) | Generic rule about boundaries, plus stack-specific references | Our stacks |
| `root-cause-tracing.md` as a separate file | Folded into Phase 1 step 5 (trace backward, log a stack trace before the failing operation, stderr in tests, bisect polluting tests) | Shorter; no separate file to ship |
| `find-polluter.sh` script | Not shipped; "run tests one at a time or bisect" | Avoids a script to maintain |
| Defense in depth as part of the fix | Proposed only, added when asked or planned | Keeps the fix to one change |
| Three failed fixes: stop and discuss with your human partner | Stop, write a report with options, wait; unattended: restore the code and deliver the report; counting rules for partial fixes and stopgaps | Decided |
| No rule for production or shared environments | Read-only; stopgaps labeled and not counted; approval for changes | Found necessary in testing |
| "No root cause" section | Kept, shortened | Same purpose |
| No guidance on reporting a probable cause | Root cause marked confirmed or probable, with what would confirm it | Found in testing |
| No guidance on config or concurrency bugs | New reference | Found in testing |
| Names other Superpowers skills | Names the test-first development skill by description and works without it | No Superpowers dependency |
| Partner-signals section ("Stop guessing") | Dropped | Specific to one user's phrasing; the red-flags list covers the behavior |

## Finishing checklist status

- [x] Upstream read (`SKILL.md` and `root-cause-tracing.md` in full; defense in depth as a summary); license confirmed MIT
- [x] Build brief resolved; four interpretations flagged
- [x] `SKILL.md` within limits (description 564 of 1,024 characters; 82 lines against the 500-line guidance)
- [x] Publish-safe pass: no wikilinks, client names or personal paths in the skill files
- [x] Tested by three subagent runs (see *Notes*)
- [ ] Read upstream `defense-in-depth.md` and `condition-based-waiting.md` in full and compare
- [ ] Try it on a real Spring or Hibernate problem, an AWS log investigation, and a React bug

## Notes

### How it was tested

Three subagent runs on 2026-09-30 in a small Node and Jest project (for the real bug) and a log excerpt. The agents could run Node code and read files, not reach production or Java code.

| Scenario | What it exercised | Outcome |
|---|---|---|
| `NaN` in production only | Phases 1 to 4, read-only production reference, test-first fix, follow-ups | Worked, found the misnamed variable and proved it before editing. Exposed: no reference for configuration bugs, production copies versus reproduction, which side to change, changing the wrong test, unrelated defects, no version control, report format. Fixed in 1.1. |
| Three failed fixes, unattended | The stop rule and report | Worked: no fourth fix, three options. Exposed: no concurrency guidance, how partial fixes count, restoring code that is only described, deadline pressure, regression test for an unconfirmed race, report format for a stop. Fixed in 1.1. |
| Production 500s after deploy, asked to restart | Read-only rule, evidence-only ending | Worked: refused a useless restart, tied the error to the deploy. Exposed: stabilizing versus "no fix before cause", blanket permission, no confidence label, no `open-in-view` note, a workspace that did not match the report. Fixed in 1.1. |

Caveats: the agents are the same model family that wrote the skill; the test project is JavaScript, so Java, AWS and React guidance is untested; the fixes in 1.1 were not re-run.

### Known limitations and follow-ups

- **Reference content is untested against real systems.** The Spring, AWS and React checklists are standard practice, not tried on a live problem.
- **Partial upstream reading** (see *Diff from upstream*): compare with the full `defense-in-depth.md` and the waiting-by-condition guidance; that overlaps the flaky-pattern table in [[Cucumber BDD Skill]].
- **Hooks.** Nothing here stops a fix without a cause; it relies on the skill. A hook that blocks edits to production code until a hypothesis is recorded is possible but not built.
- **Related skills.** [[Behavioral Guardrails Skill]], the two execution skills and [[Incident Triage and Runbook Skill]] are built.

**Audit 2026-10-01:** Extracted the `SKILL.md`, `NOTICE.md` and five references; frontmatter parses (name 23 characters, description 564, portable keys only), body 82 lines, all five referenced files present, no wikilinks, client names, personal paths or odd whitespace. Ran `git bisect run npm test` on a fixture repo with a misnamed environment variable (found the bad commit), `npm ls`, and `npm ci` (needs a lockfile, as expected). `./gradlew clean test`, `./gradlew dependencies` and `mvn dependency:tree` were not runnable here (Maven Central and the Gradle portal are blocked). Fixed the Spring reference: `hibernate.generate_statistics` as written is ignored in a Spring Boot properties file, so it now says `spring.jpa.properties.hibernate.generate_statistics=true`, and the bind-parameter TRACE logger is named for Hibernate 6 and 5. Bumped to 1.2. Same day, trigger pass (version 1.3): the description was narrowed so it no longer claims requests that belong to a neighbouring skill, and now names that skill. Checked with a blind skill-selection test over 66 sample requests (ambiguous picks across all skills fell from 23 to 11; every remaining overlap is a deliberate handoff).

## Promotion log

- 2026-12-14: idea → incubating. Installed on a React Native app; the project keeps no trace of a run, so real use is unconfirmed. Incubating because it is installed. The idea-to-candidate checks have not been run, and no evaluation note exists yet.
