---
maturity: incubating
maturitySince: 2026-12-14
version: "0.1"
componentId: slicing-work-vertically
category: skill
status: built
phase: planning
origin: new
wave: 1
upstream: "none - original skill"
license: "n/a (original)"
related:
  - "[[Skill]]"
  - "[[Requirements to Scenarios Skill]]"
  - "[[Implementation Plan Skill]]"
  - "[[Cross-Repo Contract Change Skill]]"
  - "[[Design Brainstorm Skill]]"
  - "[[Definition of Done Verifier Skill]]"
summary: "Splits an approved spec into thin vertical slices, each independently deliverable and testable, sized for a junior developer, with acceptance criteria, dependencies and risks, walking skeleton first. Drafts as Markdown, then publishes to the team's tracker (Jira, GitHub Issues or other) only after approval. Includes the tested SKILL.md."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Splits an approved spec into thin vertical slices: each an end-to-end increment that is independently deliverable and testable, sized for a junior developer, with acceptance criteria, dependencies, risks and a walking skeleton first. It drafts the breakdown as Markdown, then publishes it to whichever tracker the team uses (Jira, GitHub Issues or another) only after explicit approval.

> [!info] Status
> Built 2026-09-29. The `SKILL.md` in *Setup* (version 1.4) was tested on sample specs with subagents, not yet on a real project, and the tracker-publishing step has not been exercised. See *Notes* for exactly what was and was not tested.

> [!question] Decisions
> **Decided:** output is a draft first, then published to whichever tracker the team uses (Jira, GitHub Issues or another), not tied to Jira.
> **Also confirmed by the maintainer (v1.4):** a slice that spans two repos becomes separate linked tickets, one per repo (backward-compatible contract or backend ticket first). The skill never gives point, T-shirt, hour or day estimates; the team sizes with its own metric. It keeps only a size guideline (about two working days for a junior developer) as a slicing check.
> 
> **Acceptance criteria format (settled 2026-09-30):** Given/When/Then scenarios, produced by [[Requirements to Scenarios Skill]] and implemented by [[Cucumber BDD Skill]], with a plain checklist only as the fallback for teams that do not use BDD. Each slice refers to scenario ids (S1, S2, ...) from that skill where they exist. The skill text already works this way; no `SKILL.md` change was needed.

## Build brief

- **Lifecycle phase:** planning
- **Purpose:** Split an approved spec into thin, end-to-end vertical slices. Each slice is independently deliverable and testable, sized for a junior developer, and carries its own acceptance criteria.
- **When it should trigger:** A spec or design is approved and must become tickets; sprint planning; breaking down an epic; work is about to be handed to junior developers.
- **Inputs:** The spec or design, acceptance scenarios (or permission to draft them as *proposed*), the team's experience level, repository layout, the tracker in use, and a size guideline if the team has one.
- **Output:** A summary table plus one block per slice (outcome, acceptance criteria, how to verify, tasks, start-here pointer, risks, sizing check, done-when), starting with a spike and/or walking skeleton. After approval, the same slices in the team's tracker.
- **Core behaviors:**
  - Slices by behavior, never by layer; refuses "build all the endpoints" style horizontal slicing unless justified as a rare enabler.
  - Walking skeleton first among feature slices; a spike may precede it.
  - Turns unknowns into time-boxed spikes rather than hiding them inside feature slices.
  - Treats numeric and security requirements as hard: measurable criteria, not deferred.
  - Keeps every slice shippable, usually behind one shared flag, with a final rollout item.
  - Stops with one blocking question when the request is too vague to slice, instead of guessing.
  - Never invents file paths; never publishes without explicit approval.
- **Lineage:** original skill. The method draws on widely used practice (INVEST, walking skeleton, story-splitting patterns), cited below; no third-party skill was copied.

## What it's for

Most tickets written from a spec fall into one of two traps: they are cut by layer ("build the endpoints", "build the UI"), so nothing works until everything is done, or they are one large "implement feature X" item that a junior developer cannot finish or estimate. This skill produces slices that each deliver something observable, so progress is real, review is small, and work can be reordered or dropped without breaking the rest.

It rests on established practice, and the `SKILL.md` encodes it as rules:

- **INVEST.** Bill Wake's checklist: a good story is independent, negotiable, valuable, estimable, small and testable. Wake also says that when splitting, slice vertically through all layers to preserve customer value, and that an unclear-to-estimate story may need a time-boxed spike ([Wake, INVEST](https://xp123.com/invest-in-good-stories-and-smart-tasks/)).
- **Walking skeleton.** Alistair Cockburn's term for a minimal end-to-end implementation that links the main architectural components, used to validate architecture early with short feedback cycles ([97 Things Every Software Architect Should Know, "Start with a Walking Skeleton"](https://www.oreilly.com/library/view/97-things-every/9780596800611/ch60.html)).
- **Splitting patterns.** Richard Lawrence's nine: workflow steps, operations (CRUD), business-rule variations, variations in data, data-entry methods, major effort, simple/complex, defer performance, and break out a spike. His evaluation advice is to prefer splits that let you deprioritize low-value pieces and that yield roughly equal-sized stories ([Humanizing Work guide](https://www.humanizingwork.com/the-humanizing-work-guide-to-splitting-user-stories/)).

### Where it sits in the flow

| Step | Skill | Hands over |
|---|---|---|
| 1. Shape the idea | [[Design Brainstorm Skill]] | An approved design |
| 2. Pin down behavior | [[Requirements to Scenarios Skill]] | Given/When/Then scenarios |
| **3. Slice the work** | **this skill** | Ordered slices, then tracker items |
| 4. Plan each slice | [[Implementation Plan Skill]] | Test-first tasks for one slice |
| 5. Cross-repo slices | [[Cross-Repo Contract Change Skill]] | Contract sequencing for slices split into per-repo tickets |
| 6. Finish | [[Definition of Done Verifier Skill]] | Evidence behind each slice's "done when" |

This skill can run without the earlier steps: if a spec has no scenarios it drafts them and labels them *proposed*.

## Setup

### Files

The skill is made of these files:

```text
<project repo>/.claude/skills/slicing-work-vertically/SKILL.md
```

Only the `SKILL.md` block below is copied. It is self-contained and org-neutral (no vault links, no client names), which is what the publish-safe pass in [[Skill]] requires. No scripts or reference files are needed.

### Design choices in the frontmatter

- **`name: slicing-work-vertically`.** Gerund style, as the authoring guide recommends, and 23 characters (limit 64). The folder name matches.
- **`description`.** 742 characters (limit 1,024), third person, says what it does and when to use it, and includes the phrases a user would actually say ("break this down", "create tickets", "walking skeleton").
- **No `disable-model-invocation`.** Drafting slices is harmless, so Claude may invoke it automatically. The risky step, creating tracker items, is gated inside the instructions by an explicit-approval rule and is not pre-approved with `allowed-tools`, so tool prompts still apply. A team that wants manual-only invocation can add `disable-model-invocation: true`.
- **Portable frontmatter.** Only `name`, `description` and `metadata` (a version stamp for drift tracking), all within the six fields accepted on claude.ai uploads. No `$ARGUMENTS`: Claude Code appends any text typed after the skill name automatically.
- **No `license`.** The skill is original; add one once the repository's license is decided.

### Optional dependencies

- **Jira:** an Atlassian/Jira tool set (for example an MCP server) for the publish step. Without it the skill leaves a Markdown draft.
- **GitHub Issues:** the `gh` CLI. Sub-issue and blocked-by relationships need a recent version (`--parent`, `--blocked-by` arrived in v2.94.0 per the [GitHub changelog](https://github.blog/changelog/2026-06-10-manage-sub-issues-types-and-dependencies-from-github-cli/)); the skill falls back to a task list in the description on older versions. GitHub allows up to 100 sub-issues per parent and eight levels of nesting ([GitHub docs](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/adding-sub-issues)).

### The SKILL.md (version 1.5)

````markdown
---
name: slicing-work-vertically
description: "Splits an approved spec, design or feature request into thin vertical slices, each an independently deliverable and testable end-to-end increment sized for a junior developer, with acceptance criteria, dependencies and risks, starting with a walking skeleton. Drafts the breakdown as Markdown first, then publishes it to the team's tracker (Jira, GitHub Issues or another) only after explicit approval. Use when a spec, design, epic or large story must become several tickets, when planning a sprint, when handing work to junior developers, or when the user says slice, split this story, break this into tickets, create tickets or walking skeleton. Not for turning one ticket into step-by-step coding tasks (use writing-implementation-plans)."
metadata:
  version: "1.5"
---

# Slicing work vertically

Turn an approved spec into an ordered set of thin vertical slices that a junior developer can pick up, finish and get reviewed without guessing. Draft first; publish only on explicit approval.

## 1. Gather inputs

- **The spec or design**: a file path, pasted text, or a ticket key.
- **Acceptance scenarios.** Reuse any that exist. Where none exist, draft them and label them **proposed**. Label each scenario individually: one that only partitions an existing scenario keeps the "existing" label; anything new is proposed. Proposed scenarios must be confirmed before publishing.
- **Who will implement**: assume a junior developer unless told otherwise.
- **Repository layout**: one repo or several, and which layers live where. Read the repos to confirm. If you cannot access them, say so and mark every code-location detail `TBD (verify)`.
- **Size guideline**: a slice should be small enough that a junior developer could build, test and get it reviewed in about two working days. This is a slicing check, not an estimate; use the team's own guideline if it has one. **Never give estimates** (story points, T-shirt sizes, hours or days) for any slice or ticket: the team estimates with its own sizing method.
- **The tracker** (Jira, GitHub Issues, another tool, or none): needed only at publishing time, unless it changes the draft format. Look for hints first (project instructions, existing issues, the git remote host); ask then.

**Is it ready to slice?** It is if you can name, without inventing, who does what and what they will see, for at least the walking skeleton. A stated user and goal with no concrete behavior, decision or measure (for example "improve reporting") is not ready. **This gate wins over the assumptions rule below: assumption-based drafts are only for requests that are ready.** For a request that is not ready, in any kind of session, reply briefly (about ten lines) and stop, with no slices:

1. One line on why it cannot be sliced yet.
2. The one question that would unblock it (fold closely related parts into it; do not ask a list).
3. The scope assumptions you would use for everything else.
4. An offer to clarify requirements or run a discovery spike first (an offer, not a slice block).

Use a requirements-clarification skill if one is available; otherwise ask: who is the user, what can they not do or see today, what would done look like (a behavior or a measure), and what is the smallest useful version.

**Missing details when it is ready.** Ask the single most blocking question first, and list non-blocking gaps together with the default you will assume. If the user cannot answer, says to proceed, or the session is unattended, start the draft with a line saying it is an **assumption-based draft**, list the assumptions, and continue.

## 2. Slicing rules

1. **Vertical, by behavior.** Each slice delivers something a user or downstream system can observe, cutting through every layer it needs. Never slice by layer ("the database part", "all the endpoints"). A slice with no UI is fine when its result is observable another way (an API response, stored data, a log entry, a metric); say how to verify it. A pure enabler slice is allowed only when justified, labelled `enabler`, and kept rare.
2. **The walking skeleton comes first among feature slices**: the thinnest working end-to-end path linking the main components, deployable but usually behind a flag. If it depends on unanswered technical questions, run a `spike` before it or in parallel. A spike is the one slice that may precede the skeleton.
3. **Choose a splitting pattern that fits**, then the split with the most equal-sized slices that lets low-value slices be deprioritized. Patterns: workflow steps, operations (create, read, update, delete), business-rule variations, variations in data, data-entry methods, major effort first, simple before complex, defer performance, break out a spike.
4. **Check every slice against INVEST**: independent (ordering dependencies stated), negotiable, valuable, estimable (by the team; you do not estimate), small (fits the size guideline), testable. Merge or split until each passes. If a non-spike title needs "and", test whether it is really two behaviors.
5. **Unknowns become spikes**: time-boxed (default half a day to a day), with the questions to answer and the decision each feeds. Combine related questions into one spike (at most about five questions) and keep the number of spikes small. If the answers could re-shape later slices, say which. When repository access is missing, make one early spike ("locate the code to start from and imitate") whose findings fill in `Start here` for later slices.
6. **Hard requirements are not deferred.** A numeric target (for example "100,000 records must not time out") needs a measurable criterion on a slice, with how it is measured: data size, environment, pass threshold. Security and privacy criteria (hashing secrets, rate limiting, not leaking whether an account exists, authorization) belong in the slice that introduces the exposure, or earlier. If they would push the skeleton past the size guideline, keep the skeleton thin and put them in the next slice, but only when the flag cannot be enabled before that slice ships. Softer needs (accessibility, observability) go into the criteria of the slice that needs them.
7. **Several repositories: one ticket per repo.** A slice that needs changes in more than one repo is split into a separate ticket for each repo, with ids like S3a (backend) and S3b (frontend), linked to each other. Each ticket is independently mergeable and shippable: the contract or backend part comes first and must be backward compatible, and the consumer part follows. State the slice's end-to-end behavior once, as the criteria of the ticket that completes it, and reference it from the other. Each repo's ticket also carries its own criteria (for example contract tests). If the repos share a feature flag, say which ticket introduces it. In a single-repo project this rule does not apply; group tasks by layer instead.
8. **Every slice is shippable.** It can be released on its own, behind a feature flag if it would otherwise be visible but incomplete. Slices of one feature normally share one flag. The skeleton introduces it (or a small `enabler` does, if the codebase has no flag mechanism), and it covers backend endpoints as well as the UI. Keep it off in production until every slice needed for a safe, complete experience is done (an early slice can expose a dead-end link or leak information), and add a final `rollout` item to turn it on and later remove it. Rollout items are exempt from the rule that enablers are rare.
9. **Ready for a junior developer.** Give a `Start here` pointer and an example to imitate, but only after finding them in the repo; otherwise `TBD (verify)`. Never invent file paths, class names or endpoints. Locations the user stated (such as "backend in /api") are inputs: use them, labelled "per request, unverified". For `at risk` slices, suggest pairing or a named reviewer.

## 3. Process

1. Restate the goal in three to five lines, with assumptions and open questions. Combine this with any blocking question in one reply. If the user cannot respond, continue on your stated assumptions.
2. Identify the walking skeleton and any spike needed before it.
3. List the behaviors and variations the spec requires, apply splitting patterns, and draft slices.
4. Check each slice against the rules. Merge or split.
5. Order the slices: spike and skeleton first, then the riskiest and most valuable. Mark which can run in parallel.
6. Present the draft and revise on feedback. Do not touch the tracker.
7. When the user approves, publish (section 5).

## 4. Draft format

The summary table is the single source for these attributes: id, title, type (`skeleton`, `feature`, `enabler`, `spike`, `rollout`), depends on, parallel with, repo (multi-repo only), flag, and size status. Size status is `fits`, `at risk`, `needs split`, or `unverified`, judged against the size guideline; it is a slicing check, not an estimate. `unverified` means the size is unknown (you cannot inspect the code), not that the slice passes; say who re-checks it and when (usually right after the spike). A time-boxed spike is `fits` by definition.

Then one block per slice, without repeating table columns:

```
### S<n> (<type>): <verb phrase describing the observable outcome>
- **Outcome:** one sentence a stakeholder could verify
- **Acceptance criteria:** Given/When/Then scenarios, marked "proposed" where you wrote them (a plain checklist if the team does not use BDD). Spikes list the questions to answer and the decision they feed.
- **How to verify:** how anyone can see it works
- **Tasks:** grouped by repository or layer, in order
- **Start here:** verified location and example to imitate, or TBD (verify)
- **Risks and unknowns:** what could make this bigger or block it
- **Sizing check:** one line on why it fits the size guideline or does not. No estimates.
- **Done when:** the team's definition of done, plus any exceptions
```

Spike blocks give the time-box, the questions with the decision each feeds, and how to verify the answers, instead of Tasks and Done when. For a multi-repo slice, give each repo's ticket its own block (S3a, S3b). End with open questions and assumptions. Keep secrets and personal data out of every output. If the work handles data about individuals (for example performance or HR data), list privacy and fairness as a risk, such as individual versus aggregate views.

## 5. Publish to the tracker (only after explicit approval)

- Proposed acceptance scenarios must be confirmed first.
- Show the exact list of items to create (titles, types, parents, links, labels), confirm the target project or repository, and get a clear yes.
- Search for existing issues that already cover a slice, to avoid duplicates.
- Create in dependency order so links can use the keys just created. Report every key or URL and any failure. Do not retry blindly; check what already exists first.
- Do not set assignees, sprints or milestones unless asked. Use only labels and issue types that already exist.
- Mind where the text will be visible. Do not put client-confidential details in a public repository or a tracker the client does not own.
- **Jira:** use the available Jira tools. Look up the project's issue types and required fields first. Create each ticket (a slice, or one repo's part of a slice) as a story or the project's equivalent, with acceptance criteria in the description or in the project's criteria field if it has one. Create per-layer tasks as subtasks, spikes as the project's spike type or a task labelled `spike`, dependencies and the links between a slice's per-repo tickets as issue links, and the flag rollout item as a task linked to the last slice.
- **GitHub Issues:** use `gh issue create`. Create each ticket as an issue, in its own repository for per-repo parts, and per-layer tasks as sub-issues. Link a slice's per-repo issues and other dependencies with parent and blocked-by relationships; recent versions of the `gh` CLI support these, and on older versions fall back to a task list or references in the description.
- **Another tool, or none:** save the draft as a Markdown file, say where it is, and keep it pasteable.

## 6. Red flags

Stop and fix if any appear: a slice named after a layer; a slice over the size guideline; any estimate (points, T-shirt sizes, hours, days); a ticket that spans two repositories; a slice without acceptance criteria or a way to verify it; a spike hidden inside a feature; a non-spike title that needs "and"; a strictly linear chain of dependencies with no parallel work (say so); invented file paths; a numeric requirement with no measurable criterion; a flag enabled before the experience is safe; publishing before approval.
````

## Usage

### Invoking it

Ask in plain language ("slice this approved spec into tickets for the team") and Claude loads it from the description, or type `/slicing-work-vertically` followed by a file path or ticket key. Give it what you know: the spec, who will build it, how many repos, the tracker, and any size guideline. It asks only for what is missing.

A typical session:

1. Claude restates the goal, lists assumptions, and asks the single most blocking question, if any.
2. It presents the summary table and the slice blocks. You reshape them: merge, split, reorder.
3. Once you approve, it shows the exact tracker items to create, waits for a clear yes, then creates them in dependency order and reports every key or URL.

### How slice concepts map to trackers

| Skill concept | Jira | GitHub Issues | No tracker |
|---|---|---|---|
| Slice | Story (or the project's equivalent) | Issue | Section in the Markdown file |
| Per-layer task (same repo) | Subtask | Sub-issue | Task list under the slice |
| Per-repo part of a multi-repo slice | Separate story in that repo's project, issue-linked to its sibling | Separate issue in that repo, linked with blocked-by or a reference | Separate ticket, cross-referenced |
| Dependency | Issue link | Blocked-by relationship | "Depends on" column |
| Spike | The project's spike type, else a task labelled `spike` | Issue labelled `spike` | Spike block |
| Acceptance criteria | Description, or the criteria field if the project has one | Issue body | Slice block |
| Flag rollout item | Task linked to the last slice | Issue linked to the last slice | `rollout` row |

### Example output (from a test run, abbreviated)

The request: an approved spec for password reset by email in one Spring Boot plus React repository, junior developers, Jira, with four existing acceptance scenarios. The test session could not see the repository, so code locations are `TBD (verify)` and sizes are `unverified`; with repo access those fill in.

| id | title | type | depends on | parallel with | flag | size |
|---|---|---|---|---|---|---|
| S1 | Locate the code to start from and answer the reset-design unknowns | spike | none | none | n/a | fits (time-boxed) |
| S2 | Request a reset link and receive it by email | skeleton | S1 | none | introduces `password-reset` | unverified |
| S3 | Show the same confirmation for an unregistered email and send nothing | feature | S2 | S4, S5, S6 | `password-reset` | unverified |
| S4 | Set a new password from a valid single-use, 30-minute link | feature | S2 | S3 | `password-reset` | unverified |
| S5 | See an error for an expired or used link and request a new one | feature | S4 | S3, S6 | `password-reset` | unverified |
| S6 | Sign out the user's other sessions after a reset | feature | S4 | S3, S5 | `password-reset` | unverified, likely at risk |
| S7 | Turn on `password-reset` in production, later remove the flag | rollout | S2 to S6 | none | `password-reset` | unverified |

Behaviors worth noticing: the first slice is a spike that answers the unknowns (email sending, session storage, flag mechanism) and locates code to imitate; the security criteria (store only a hash of the token, identical response for registered and unregistered emails) sit in the skeleton, and the flag stays off in production until the slices that make the experience safe have shipped; new criteria are labelled *proposed* while the four given scenarios keep their *existing* label.

## Finishing checklist status

- [x] Build brief resolved; three defaults flagged for confirmation
- [x] `SKILL.md` within limits (description 672 of 1,024 characters; 88 lines against the 500-line guidance)
- [x] Publish-safe pass: no wikilinks, client names or personal paths in the `SKILL.md`
- [x] Tested on sample specs (see *Notes*)
- [ ] Run on a real project spec and adjust
- [ ] Exercise the Jira and GitHub publish steps against a real project

## Notes

### How it was tested

Four subagent runs on 2026-09-29, each loading the `SKILL.md` and following it on a scenario with no interaction and no tracker access, then critiquing the skill itself.

| Scenario | What it exercised | Outcome |
|---|---|---|
| Order-history CSV export, two repos, no acceptance scenarios, GitHub Issues | Dual-repo handling, proposed scenarios, a 100,000-row performance requirement | Exposed contradictions: no rule for missing scenarios, skeleton versus risk ordering, cross-repo slices versus the size cap, hollow size reporting. All fixed. |
| Password reset, one repo, four existing scenarios, Jira | Existing scenarios, shared flag, security ordering, single-repo output | Exposed flag ownership and scope, rollout item type, security criteria versus a thin skeleton, an over-long block format. Fixed. |
| Vague request ("improve reporting") | The readiness gate | Initially proceeded ambiguously; now stops with one question, assumptions and an offer. |
| Re-runs after each fix | Regressions | Last round found only small edge cases, mostly caused by having no repo access. |

Caveats: the subagents are the same model family that wrote the skill, so this is a consistency check, not independent evidence. Nothing was run against a real repository, so `Start here` pointers, size judgments and the publish step are unproven. Treat version 1.4 as a solid first draft to correct after one or two real uses.

### Known limitations and follow-ups

- **Without repo access every size is `unverified`.** The skill says who re-checks it (after the spike), but a real run against the code is the actual fix.
- **The discovery spike can get heavy.** It is capped at about five questions; if it needs more, that itself signals the spec is not ready.
- **Ticket text follows the team's conventions only if the skill can see them.** Teams with a fixed template (required fields, labels, epics) should add a short conventions file next to `SKILL.md` and reference it from the publish step.
- **The publish step is instructions, not a script.** Duplicate detection and dependency ordering depend on Claude following them; verify on the first real run that no duplicate issues are created.
- **Acceptance criteria format is settled** (Given/When/Then from [[Requirements to Scenarios Skill]]); a team that prefers checklists would edit the acceptance-criteria line of the block format in section 4 and record it under a version bump. Version 1.4 applied the two confirmed decisions (per-repo tickets, no estimates); the multi-repo split was not re-run through a subagent test.
- **Evaluate properly.** Use the baseline comparison described in [[Skill]] (same prompts with and without the skill, fresh sessions) on two or three real specs once available.

**Audit 2026-10-01:** frontmatter (portable keys, name, 672-character description), the 88-line limit, fences and the publish-safe pass checked; no scripts to run. The `gh` claim was checked: v2.94.0 has `gh issue create --parent`, `--blocked-by` and `--type`, and `gh issue edit --add-sub-issue` and `--add-blocked-by`; v2.89.0 has none of them, so the fallback is needed. The publish step itself was not runnable here (no tracker access). Note fixes only: the stale "version 1.3" caveat, and the pointer to where the acceptance-criteria format lives. `SKILL.md` unchanged at 1.4. Same day, trigger pass (version 1.5): the description was narrowed so it no longer claims requests that belong to a neighbouring skill, and now names that skill. Checked with a blind skill-selection test over 66 sample requests (ambiguous picks across all skills fell from 23 to 11; every remaining overlap is a deliberate handoff).

## Promotion log

- 2026-12-14: idea → incubating. Installed on a React Native app; the project keeps no trace of a run, so real use is unconfirmed. Incubating because it is installed. The idea-to-candidate checks have not been run, and no evaluation note exists yet.
