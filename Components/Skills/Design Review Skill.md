---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: reviewing-designs
category: skill
status: built
phase: design
origin: new
wave: 1
upstream: "none - original skill"
license: "n/a (original)"
related:
  - "[[Skill]]"
  - "[[Lightweight Threat Model Skill]]"
  - "[[Cloud Cost Check Skill]]"
  - "[[Infrastructure Change Review Skill - Terraform]]"
  - "[[Spike and Decision Record Skill]]"
  - "[[Design Brainstorm Skill]]"
  - "[[Implementation Plan Skill]]"
summary: "Challenges a proposed design against non-functional concerns (failure modes, scale, security, data lifecycle, observability, rollout, cost, operability) before code is written. Fresh-context, advisory, writes a short review file next to the design. General checklist plus optional AWS, Spring and React overlays. Includes the SKILL.md and overlay files."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Challenges a proposed design against non-functional concerns before any code is written: failure modes, scale, security and authorization, data lifecycle, observability, rollout and rollback, cost, and operability. It walks a fixed checklist, asks instead of assuming, and writes prioritized findings (blocker, risk, nit) to a short review file next to the design. It runs in a fresh context and is advisory only.

> [!info] Status
> Built 2026-09-30. An original skill (no comparable public skill was found in the 2026-09-29 survey). The `SKILL.md` and three overlay files in *Setup* (version 1.2) were tested with subagents on three sample designs, not yet on a real project. See *Notes*.

> [!question] Decisions
> **Decided:** a **general core checklist plus optional stack overlays** (AWS, Spring/Java, React) that load only when the design touches them; output is a **separate review file next to the design** plus a short chat summary, with the design itself never edited; security and cost are **screened only**, with the deeper [[Lightweight Threat Model Skill]] and [[Cloud Cost Check Skill]] recommended when a flag trips; the reviewer runs in a **fresh context** and is **advisory**, written in a teaching tone for junior authors.
>
> **Open interpretation:** "fresh context" is done by dispatching a subagent when the session has one, with a same-session fallback that labels itself "not independent". I did not use the Claude Code `context: fork` frontmatter field, because it is not accepted when a skill is uploaded to claude.ai or the API (see [[Skill]]). Also, a design already marked Approved is still reviewed; blockers lead to a suggestion to reopen it, and the status is left alone.

## TODO

Salesforce follow-ups added 2026-10-02, rolled up on the index note.

- [ ] Add a Salesforce lens to the eight areas: governor limits and async patterns (scale), API request allocation (cost and operability, see [[API Limits Budget Check Skill - Salesforce]]), order of execution and automation collisions (failure modes), sandbox refresh and data masking (data lifecycle), event retention and replay (failure modes and rollout).

## Build brief

- **Lifecycle phase:** design
- **Purpose:** Challenge a proposed design against non-functional concerns before any code is written: failure modes, scale, security and authorization, data lifecycle, observability, deploy and rollback, cost, and operational burden.
- **When it should trigger:** A design doc, ADR, architecture sketch or implementation plan is about to become work; someone asks to "poke holes" in a design.
- **Inputs:** The design text or diagram, system context, known constraints, and existing architecture notes.
- **Output:** Prioritized findings (blocker, risk, nit), each with the question it raises and a suggested mitigation, plus what the design does not address.
- **Core behaviors:** walks a fixed checklist rather than free-associating; asks instead of assuming and distinguishes "unknown" from "fine"; stays to about one page so it gets read.
- **Lineage:** original skill.
- **Resolved question:** one general checklist or per-stack overlays? General core plus overlays.

## What it's for

Most design flaws that hurt in production are not about the feature. They are about what happens when a dependency is down, when volume is ten times the estimate, when a job runs twice, when the first run meets a backlog, or when nobody is told it stopped. Authors, especially junior ones and agents, tend to design the happy path. A review that asks those questions before code exists costs minutes; the same discovery in production costs an incident.

What this skill does:

1. **Reads the design the way a senior colleague would,** starting from the document and then the repository around it, and records what it could not see as Unknowns rather than passing it.
2. **Walks eight fixed areas,** so the review does not depend on what the reviewer happens to think of. Each area gets a status: Covered, Gap, Unknown or N/A.
3. **Writes findings, not advice.** Each one is tied to a sentence in the design (or to an omission the design's own goal requires), numbered, rated blocker, risk or nit, and given a question, a specific failure it could cause and one mitigation.
4. **Screens security and cost** and recommends the deeper skill only when a flag trips.
5. **Stays advisory and kind.** It never edits the design, explains why each point matters, and does not comment on the author.

### Where it sits in the flow

| Step | Skill | Relationship |
|---|---|---|
| 1. Design | [[Design Brainstorm Skill]] | Produces the approved design document. |
| 2. **Review** | **This skill** | Challenges the design. Not chained automatically. |
| 2a. Deeper pass | [[Lightweight Threat Model Skill]], [[Cloud Cost Check Skill]], [[Infrastructure Change Review Skill - Terraform]] | Recommended when a screen trips. |
| 3. Tickets | [[Vertical Slice Task Breakdown Skill]] | Slices the reviewed design. |
| 4. Plan | [[Implementation Plan Skill]] | Plans a slice; can also be reviewed with this skill before it is executed. |

## Setup

### Files

The skill is made of these files:

```
.claude/skills/reviewing-designs/SKILL.md
.claude/skills/reviewing-designs/references/aws.md
.claude/skills/reviewing-designs/references/spring-java.md
.claude/skills/reviewing-designs/references/react.md
```

The overlay files are loaded only when the design touches that stack, which keeps the main skill short (progressive disclosure, see [[Skill]]). Add an overlay for another stack by dropping a new file in `references/` and naming it in section 3 of the `SKILL.md`. This is an original skill, so no license notice is needed.

### Design choices in the frontmatter

- **`name`** `reviewing-designs`; **`description`** (532 of 1,024 characters) puts the trigger ("a design is about to become work", "review a design", "poke holes") before the method, since descriptions are truncated from the end.
- **No `disable-model-invocation`.** It should load when someone asks for a design review, or when a design or plan is about to be executed. Add it if the team finds it firing on every design discussion.
- **No `context: fork`.** See the decision above: dispatching a subagent is portable to every surface, while the forked-context field only works in Claude Code. If you use only Claude Code, `context: fork` (with the design path as the argument) is a reasonable simplification.
- **No `allowed-tools`.** It reads the repo and writes one Markdown file.
- **`metadata.version`** is the only extra field, used for drift checks.

### The SKILL.md (version 1.3)

````markdown
---
name: reviewing-designs
description: "Reviews a proposed design before any code is written. Use when a design document, ADR, architecture sketch or implementation plan is about to become work, or when asked to review a design, poke holes in it or sanity-check an approach. Walks a fixed checklist (failure modes, scale, security, data lifecycle, observability, rollout and rollback, cost, operability), asks instead of assuming, and writes prioritized findings (blocker, risk, nit) to a short review file next to the design. Runs in a fresh context and is advisory only. Not for code diffs or pull requests (use reviewing-code-changes) or a security-only threat model (use threat-modeling-a-change)."
metadata:
  version: "1.3"
---

# Reviewing designs

Read a design the way a careful senior colleague would before the team commits to building it: look for what will hurt later, ask the questions the author did not think of, and say so kindly. The reviewer never edits the design or the code. Findings are advice; the author and the team decide. A design already marked Approved is still reviewed; if you find blockers, suggest reopening it and leave its status alone.

## 1. Inputs

You need the design itself: a design document (for example in `docs/design/`), an ADR, an architecture sketch, or an implementation plan. If it exists only in conversation, ask for it to be saved or pasted; do not review from your memory of a chat. Read, read-only, whatever shows the system around it: the README, existing design or ADR files, infrastructure code, and the code the design touches. With no repository, say so in the review header. If something you need is missing, record it as an **Unknown**, never as "fine". If the user is present and the gap would change your verdict, ask one or two questions first; otherwise proceed and list the Unknowns.

## 2. Keep the reviewer independent

Fresh eyes are the point. If you have a subagent tool, dispatch one reviewer and give it only: the design's path, the repository location, the paths of this skill's checklist and overlay files, and the output format in section 6. Do not pass the conversation history, your opinions, or the author's intent beyond what the document says. With no subagent tool, review it yourself: read the design and form your view of it first, and only then read the repository and the overlays. Write "Reviewer: same session, not independent" in the header.

## 3. Orient, then pick overlays

Read the whole design. Note the change type (new component, change to an existing one, migration, integration), the goal and non-goals, and every system it touches. Then open only the overlays in `references/` that match: `aws.md` for AWS services, `spring-java.md` for Java code (a service or a function), `react.md` for a React frontend. Use only the overlay questions that apply; fold them into the core areas below rather than running a second checklist.

## 4. Walk the core checklist

Decide a status for every area: **Covered** (the design addresses it), **Gap** (it does not, and that matters), **Unknown** (you cannot tell, including when a file you need is missing), or **N/A** (with a reason). For a small, additive design, say N/A for areas with no bearing in one line and spend your effort where the change actually reaches.

1. **Failure modes:** What happens when each dependency is slow, down or wrong? Partial failure, retries, duplicates and idempotency, ordering, timeouts, backpressure, single points of failure. If the design detects failures, what detects a failure of the detector?
2. **Scale and performance:** The volumes and growth it assumes, and where those numbers come from. Hot paths, unbounded queries or loops, the limit that will be hit first.
3. **Security and authorization (screen only):** Who may call or see what? Tenant isolation, secrets, input validation, personal data, audit trail, new entry points or trust boundaries. If authorization is not visible in the design or the code, that is an Unknown to raise.
4. **Data lifecycle:** Schema and migration, backfill and first run, consistency, retention and deletion, backups and restore, privacy obligations.
5. **Observability:** How will we know it works, and how will we know it broke? Logs, metrics, alerts, who is told, what a responder would look at.
6. **Deploy, rollout and rollback:** Deployment order across services and repositories, backward compatibility, flags, and how to undo it once data has changed or messages have gone out.
7. **Cost (screen only):** New always-on resources, cost that grows with volume, data transfer, log and retention growth.
8. **Operability and maintainability:** Who runs it and what is the on-call burden? Is it testable, and do the tests the design names match its real risks? Is the complexity justified against a simpler alternative? Could a junior developer maintain it? Are assumptions stated and non-goals honest?

## 5. Write findings, not advice

Every finding must trace to something in the design (quote or cite the section) or to something it leaves out that its own goal requires. No generic best practices. One finding per root cause, even if several areas or overlay questions touch it. Number them F1, F2 and so on.

- **Severity:** *blocker* means it would cause data loss, a security exposure, an outage, an unrecoverable change, or make the design miss its own goal; be realistic about how likely that is on the first run and in steady state. *Risk* is a credible problem needing a decision or mitigation. *Nit* is an improvement, written as one line.
- **Where:** the section or sentence, or "omission" plus the section it belongs in.
- **Question and why it matters:** what the author should answer, and the specific failure it could cause, in two or three sentences.
- **Mitigation:** one concrete option.

Order by severity and keep the detailed findings to about eight, folding the rest into nits. If the design is sound in an area, say so in the status table and move on. A small design may have two findings or none.

**Screening flags.** Recommend a deeper pass when a screen trips, naming the Lightweight Threat Model or Cloud Cost Check skill if the team has it, otherwise describing the pass. Threat model: a new external entry point, personal or credential data, a change to authorization, multi-tenant data, a trust boundary. Cost check: a new always-on resource, cost per event at real volume, cross-account or cross-region transfer, unbounded retention.

## 6. Output

Write the review next to the design, named `<design filename without .md>-review.md` (under `docs/design/` when the design has no home yet). If you cannot write files, print it and give the path it would have gone to. Do not edit the design and do not commit. Aim for about a page; length follows the findings, so never drop a blocker to fit:

1. **Header:** design reviewed, today's date, reviewer mode, what you read (and that there was no repository, if so).
2. **Verdict:** *not ready* if any blocker stands, *ready with risks* if there are only risks, *ready* otherwise (if several risks together threaten the design's goal, say not ready and why), plus one line on what the design does well.
3. **Findings** F1 onward.
4. **Unknowns to resolve.**
5. **Checklist status:** eight one-line rows, area then status then finding numbers or the reason.
6. **Suggested deeper reviews,** if a screen tripped.

Then tell the user in chat: the verdict, the counts by severity, the top findings (up to three), and the file path. Write for the author's growth: explain why each point matters, ask questions rather than accuse, and never comment on the person.

## 7. After the review

If the author updates the design, review only what changed and whether each earlier finding (by number) is addressed. Re-run the whole checklist only if the design was reworked.

## 8. Red flags

| Thought | Reality |
|---|---|
| "The design looks fine, I'll say so" | Give every area a status; "fine" needs a reason. |
| "I don't have that information, so it's probably okay" | That is an Unknown, not a pass. |
| "I'll add a few best-practice reminders" | Only findings tied to this design. |
| "I'll fix the design while I'm here" | The reviewer advises and never edits. |
| "Everything is a blocker" | Use the blocker definition in section 5, and weigh likelihood. |
| "I already know what the author meant" | Review the document, not your memory of the chat. |
| "It's a tiny change, so skip the walk" | Still assign each status, but collapse the N/A ones to a line. |
````

### Overlay: references/aws.md

````markdown
# AWS overlay

Apply when the design uses AWS. Turn each item into a question only where the design touches it.

- **Accounts and access:** Which account holds each resource? Which roles cross accounts, and are they least privilege? What do service control policies or permission boundaries already forbid?
- **ECS and EC2:** Task sizing and autoscaling signals; health checks and graceful shutdown; deployment circuit breaker or rollback; anything that must run once (scheduled jobs, consumers) when several tasks run at once; instance patching and replacement.
- **RDS:** Connection limits against the pool size and the number of tasks; Multi-AZ and failover behavior; backup and point-in-time restore; storage growth; migration locks on large tables; read load that belongs on a replica.
- **Kinesis and streaming:** Shard throughput against the expected rate; partition key and ordering needs; consumer lag and an alarm on iterator age; stream retention against the replay window you would need; duplicates under at-least-once delivery; poison records and a dead-letter path.
- **Queues and events (SQS, SNS, EventBridge):** Visibility timeout against processing time; redelivery and idempotency; dead-letter queues and who watches them.
- **Storage (S3 and others):** Lifecycle and retention rules, encryption, public access, versioning and delete protection.
- **Observability:** Alarms on the symptoms that matter, log retention, dashboards, who is notified and how.
- **Secrets and config:** Where secrets live, how they rotate, and that they never appear in logs or plans.
- **Infrastructure as code:** What is the blast radius of one apply? State location and locking; drift; how a bad change is reverted.
- **Cost traps:** NAT gateway data processing, cross-AZ and cross-region transfer, log ingestion volume, idle or oversized resources, costs that scale with device count.
- **Telemetry and IoT:** Volume math (devices times messages per device times size); late, duplicated and out-of-order data; device clock skew; how silence from a device is told apart from an outage on our side.
````

### Overlay: references/spring-java.md

````markdown
# Spring and Java overlay

Apply when the design involves a Java or Spring backend.

- **Transactions:** Where do transaction boundaries sit, and do they wrap remote calls? Self-invocation that bypasses the proxy; lazy loading outside a transaction; N+1 queries.
- **Jobs and consumers:** Scheduled jobs and message consumers running on several instances: what prevents double processing (lock, unique constraint, idempotent handler)? What happens when an instance dies mid-run?
- **Connection and thread pools:** Pool sizes against database limits and instance count; async executors and their queue bounds; timeouts on every outbound call.
- **Persistence:** Schema migration tool and how changes stay backward compatible with the running version; entity changes versus the actual schema; pagination and unbounded `findAll` style queries; index support for new queries.
- **API contract:** Backward-compatible changes only, or versioning; validation at the boundary; a consistent error format; behavior when optional parameters are absent.
- **Security:** Authorization enforced in the service layer, not just the controller; method security; data exposed in responses or logs; secrets in configuration rather than code.
- **Configuration:** Profiles and per-environment differences; feature flags; safe defaults when a setting is missing.
- **Operations:** Health and readiness endpoints, metrics and log correlation, graceful shutdown.
- **Testing:** Unit, slice and integration coverage as the repository already does it (including Cucumber scenarios where used); can the risky behavior be tested without production data?
````

### Overlay: references/react.md

````markdown
# React overlay

Apply when the design involves a React frontend.

- **State:** Who owns each piece of state: component, shared store, server cache or the URL? What must survive a reload or be shareable as a link?
- **Async states:** Loading, empty, error and partial-data behavior for every request; retries; what the user sees when the backend is down or slow.
- **API contract:** What the frontend assumes about the backend (names, defaults, response shape) and what happens if the backend ships later or earlier; feature flags; deployment order across the two repositories.
- **Security:** Where tokens are kept; escaping of untrusted content; which actions the UI hides but the server must still forbid.
- **Accessibility:** Keyboard use, labels and focus, contrast, screen reader behavior for new controls.
- **Performance:** Large lists, rerender hot spots, bundle size added, request volume per interaction.
- **Resilience:** Error boundaries; stale data after a failed update; optimistic updates and conflict handling.
- **Compatibility:** Supported browsers and devices; internationalization and formatting.
- **Testing:** Behavior tests with React Testing Library rather than implementation details; how the new flow is verified end to end.
````

## Usage

### Invoking it

Point it at the design: "review the design in `docs/design/2026-09-29-inverter-alerts.md`", or type `/reviewing-designs` followed by the path. It also fits an ADR, an architecture sketch or an implementation plan. Attach the repository so it can read the code around the design; without it the review marks everything it cannot see as an Unknown.

A typical session:

1. Claude reads the design, notes what it touches, and opens only the overlays that match.
2. A fresh subagent (or, without one, the same session, labeled as not independent) walks the eight areas and drafts the findings.
3. It writes `<design>-review.md` next to the design, leaving the design untouched, and summarizes in chat: the verdict, counts, top findings and the path.
4. The author answers the questions and updates the design. A follow-up review checks only what changed, finding by finding.

### What the review file contains

A header (design, date, reviewer mode, what was read), a verdict (*not ready*, *ready with risks* or *ready*, plus one line on what the design does well), numbered findings in severity order, Unknowns to resolve, a one-line-per-area checklist status, and suggested deeper reviews. Verdict rules: any blocker means not ready; risks only means ready with risks.

### Examples (from test runs, abbreviated)

**A flawed design** (a nightly Lambda that runs one `DELETE` of telemetry older than 90 days against the shared production database, logs every deleted row including the owner's email, and says "done" when finished). The review was *not ready* with two blockers: one unbounded delete of millions of rows in a single transaction on the database the API depends on (suggest batches or dropping day partitions), and personal data copied into log files. Risks included no alarm on failure, irreversible deletion with no dry run or first-run plan, unspecified Lambda-to-database access and credentials, and a 1,000-row test that cannot reveal the real problems.

**An approved, plausible design** (offline alerts for solar inverters, sweeper plus outbox). Even approved, it was rated *not ready*: the stale last-seen timestamp would make every inverter look offline at sunrise, sending thousands of alerts each morning, and the "whole fleet is silent" guard would page every night while missing a single stuck shard. Risks included an alert storm on first enable, a race between detector and consumer, and no authorization detail on the new API.

**A tiny design** (an `includeArchived` query parameter). The review was *ready with risks*, with two findings (unbounded result set, and no stated enforcement of "support staff") and collapsed N/A rows. It stayed proportionate.

## Finishing checklist status

- [x] Build brief resolved; two interpretations flagged
- [x] `SKILL.md` within limits (description 532 of 1,024 characters; 77 lines against the 500-line guidance; overlays 13 to 15 lines each)
- [x] Publish-safe pass: no wikilinks, client names or personal paths in the skill files
- [x] Tested on a flawed, a plausible and a tiny design (see *Notes*)
- [ ] Run on a real design in a real project and adjust
- [ ] Try it in independent mode (with a real subagent) and compare against same-session output

## Notes

### How it was tested

Six subagent runs on 2026-09-30, three designs each reviewed in same-session mode (the test agents had no subagent tool), then the skill was revised and two of them re-run.

| Design | What it exercised | Outcome |
|---|---|---|
| Nightly telemetry cleanup (flawed, no repo) | Whether the checklist finds planted flaws | Found every planted flaw: unbounded delete, personal data in logs, silent failure, no backlog plan, weak testing. Also found ones I had not planted (bloat, Lambda-to-database access). |
| Inverter offline alerts (approved, plausible) | Depth on a design that looks reasonable | Found non-obvious problems (dawn and dusk false alerts, the freshness guard failing both ways). Exposed that "about one page" clashed with the required fields. |
| Archived orders (tiny, small repo) | Scaling down | Did not pad; two findings. Exposed that the mandatory sections outweighed the content, so a small-change clause was added. |
| Re-runs of the tiny and flawed designs | Regressions | Proportionate; remaining issues were wording (summary with fewer than three findings, verdict tie-breaks, print fallback), fixed in 1.2 without a further run. |

Changes from testing: a status table so the checklist walk is visible; finding IDs and one finding per root cause; a unified blocker definition; verdict rules; a rule for already-approved designs; overlay questions folded into the core areas; output placement when the design is not in `docs/design/`; and a no-repository header line.

Caveat: the test agents are the same model family that wrote the skill and all ran in same-session mode, so the benefit of a genuinely fresh context is untested. Nothing was run on a real project.

**Audit 2026-10-01:** static checks on the extracted `SKILL.md` and three overlays (YAML parses, name and description within limits, portable keys only, 77 lines, overlays present at the paths section 3 names, publish-safe, fences intact). Dry run, read literally, of a review of a design saved by the design-brainstorm skill under `docs/design/` in a small Spring fixture: the review path (`<design>-review.md` next to it) and the verdict rules are consistent. Nothing executable to run; the subagent path was not exercised. Fixed: the overlay line count in the checklist (13 to 15, not 12 to 15). The `SKILL.md` was not changed. Same day, trigger pass (version 1.3): the description was narrowed so it no longer claims requests that belong to a neighbouring skill, and now names that skill. Checked with a blind skill-selection test over 66 sample requests (ambiguous picks across all skills fell from 23 to 11; every remaining overlap is a deliberate handoff).

### Known limitations and follow-ups

- **Independence is unverified.** The subagent path has not been exercised. Compare a fresh-subagent review against a same-session one on the same design.
- **Length.** The target is about a page, but designs with many findings run to a page and a half. Blockers are never dropped to fit.
- **Overlay coverage.** AWS, Spring and React only. Terraform belongs to [[Infrastructure Change Review Skill - Terraform]]. Add overlays (for example GraphQL or React Native) as needed.
- **Checklist drift.** The AWS overlay states service behaviors as questions, not facts, to avoid going stale; still, review it when services change.
- **The deeper skills are stubs.** "Name the skill if the team has it" falls back to describing the deeper pass until the threat model and cost check exist.
- **No gate.** It is advisory by decision. If discipline slips, a status rule ("not Approved while a blocker stands") would be the next step, but that reverses a confirmed choice.
