---
maturity: incubating
maturitySince: 2026-12-14
version: "0.1"
componentId: writing-implementation-plans
category: skill
status: built
phase: planning
origin: adapt
wave: 1
upstream: "https://github.com/obra/superpowers (skill: writing-plans; execution skills split out, see Decisions)"
license: "MIT (verified 2026-09-29) - keep the copyright and license notice"
related:
  - "[[Skill]]"
  - "[[Design Brainstorm Skill]]"
  - "[[Vertical Slice Task Breakdown Skill]]"
  - "[[Inline Plan Execution Skill]]"
  - "[[Subagent-Driven Execution Skill]]"
  - "[[Test-Driven Development Skill]]"
  - "[[Planning with Files Skill]]"
  - "[[Definition of Done Verifier Skill]]"
summary: "Converts an approved design or ticket into an ordered plan of small test-first tasks with exact files, complete code, commands and expected results, precise enough for a fresh agent or junior developer to execute. One plan per ticket or slice per repo, saved to docs/plans/. Includes the adapted SKILL.md."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Converts an approved design or a ticket with acceptance criteria into an ordered plan of small, test-first tasks. Every task names exact files, shows complete code, gives the command to run and the output to expect, so a fresh agent or a junior developer can execute it without improvising. One plan covers one ticket or slice in one repository, and is saved to `docs/plans/`.

> [!info] Status
> Built 2026-09-29. Adapted from the Superpowers `writing-plans` skill (MIT). The `SKILL.md` in *Setup* (version 1.1, now 1.2 with audit fixes) was tested with subagents against a small fake Spring Boot repository and a no-repository case, not yet on a real project. The two execution skills are separate notes, now built. See *Notes*.

> [!question] Decisions
> **Decided:** one plan covers **one ticket or slice in its own repo**; the plan is saved to **`docs/plans/YYYY-MM-DD-topic.md`** in one shared format whose run record [[Planning with Files Skill]] reuses; the plan contains **complete code for every step** (upstream's standard); and upstream's two execution skills are adapted as **separate skills**, now stubbed as [[Inline Plan Execution Skill]] and [[Subagent-Driven Execution Skill]].
>
> **Open interpretation:** unlike [[Design Brainstorm Skill]], this skill does not stop in silence. After saving the plan it asks "inline or subagent-driven?" and waits, as upstream does, because the two execution skills are now part of our own set. It never starts implementing on its own.
>
> **Added beyond upstream (found in testing):** stop if the repository cannot be read; do not guess paths. Record cross-repo dependencies and the assumed contract in the header. Non-test-driven variant of a task. One-task form for tiny changes.

## Build brief

- **Lifecycle phase:** planning
- **Purpose:** Convert an approved design into a step-by-step implementation plan of small, test-first tasks, each naming exact files, commands and expected results, precise enough for a fresh agent or a junior developer to execute.
- **When it should trigger:** A design is approved (from [[Design Brainstorm Skill]] or a ticket) and implementation is about to begin.
- **Inputs:** The approved spec or ticket, the repo, and its conventions.
- **Output:** A plan file of ordered bite-sized tasks (minutes per step): files to touch, the failing test first, code, a verification command with expected output, and a commit point.
- **Core behaviors:** no placeholders or "add error handling" hand-waving; DRY and YAGNI; the plan is checked against the spec for coverage before execution; an offer of execution modes.
- **Where it fits:** Explicit plans let unattended runs (see [[Overnight Autonomous Run Playbook]]) and junior developers execute without improvising. With per-repo tickets from [[Vertical Slice Task Breakdown Skill]], each plan lives in the repo that will build it.
- **Lineage:** adapted from https://github.com/obra/superpowers (skill: writing-plans), MIT, copyright Jesse Vincent. The execution skills (executing-plans, subagent-driven-development) are not in this skill; see the two linked stubs.
- **Resolved question:** keep the execution skills separate? Yes, as their own notes.

## What it's for

The gap between "we approved the design" and "tests pass" is where a junior developer, or an agent with a fresh context, improvises: a guessed class name, a missed edge case, a test that never failed. A written plan removes the improvising. It turns the design into tasks small enough to review on their own, each with the exact test to write first, the exact code, the exact command and what output proves it worked.

What this skill does:

1. **Checks that planning is possible.** It needs an approved design or a ticket with acceptance criteria, and a repository it can read. Otherwise it stops and says what is missing.
2. **Keeps the scope to one ticket in one repo.** For cross-repo work it plans this repo's part only and records the dependency and the contract it assumes in the plan header.
3. **Grounds everything in the code.** It opens the files, finds the real test command, and lists anything it cannot confirm under *Unverified*. It never invents names.
4. **Writes tasks the way TDD works:** failing test, see it fail, minimal code, see it pass, commit, with complete code in every step.
5. **Checks its own plan** against the acceptance criteria, for placeholders, and for type consistency, then saves it and asks how to execute.

### Where it sits in the flow

| Step | Skill | Relationship |
|---|---|---|
| 1. Design | [[Design Brainstorm Skill]] | Produces the approved design. |
| 2. Tickets | [[Vertical Slice Task Breakdown Skill]] | Splits the design into ticket-sized slices, one per repo where needed. |
| 3. **Plan** | **This skill** | One plan per ticket, saved in the repo that builds it. |
| 4. Build | [[Inline Plan Execution Skill]] or [[Subagent-Driven Execution Skill]] | Runs the plan task by task. |
| 5. Discipline | [[Test-Driven Development Skill]] | Governs each test-first step during execution. |
| 6. Durable state | [[Planning with Files Skill]] | For long work with no plan; uses the same run-record files as the executors. |

## Setup

### Files

The skill is made of these files:

```
.claude/skills/writing-implementation-plans/SKILL.md
.claude/skills/writing-implementation-plans/NOTICE.md
```

`NOTICE.md` carries the upstream license text. The MIT license requires the copyright and permission notice to travel with copies, so ship it with every copy. The text is the same as in [[Design Brainstorm Skill]].

### Design choices in the frontmatter

- **`name`** `writing-implementation-plans` (upstream is `writing-plans`), avoiding a name clash with a Superpowers copy.
- **`description`** (591 of 1,024 characters) states the inputs, the one-plan-per-ticket scope, where the file goes, and the trigger phrases ("write a plan", "implementation plan", "plan this ticket").
- **No `disable-model-invocation`.** It should load when a design or ticket is approved and work is about to start. Add it if it fires too eagerly.
- **No `allowed-tools`.** It reads the repo and writes one Markdown file.
- **`metadata.version` and `metadata.upstream`** are the two extra fields allowed in every surface, used for drift checks.

### License notice (goes in `NOTICE.md`)

```
This skill is adapted from the "writing-plans" skill in obra/superpowers
(https://github.com/obra/superpowers), used under the MIT License.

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
name: writing-implementation-plans
description: "Converts an approved design, spec or ticket into a step-by-step implementation plan of small test-first tasks, each naming exact files, complete code, exact commands and expected output, precise enough for a fresh agent or a junior developer to execute without improvising. One plan covers one ticket or slice in one repository. Saves it to docs/plans/ with checkbox steps, checks it against the spec, and stops. Use when a design or ticket is approved and implementation is about to start, or when the user says write a plan, implementation plan, plan this ticket, or break this ticket into steps. Not for splitting an epic or story into several tickets (use slicing-work-vertically) or for long work with no approved design (use planning-long-work)."
metadata:
  version: "1.3"
  upstream: "obra/superpowers writing-plans (MIT)"
---

# Writing implementation plans

Write the plan for an engineer who is skilled but knows nothing about this codebase. Every task says what to create or change, shows the code, gives the command that proves it, and says what output to expect. The plan does the thinking so that executing it is mostly typing and running tests.

## 1. Check the inputs

You need two things. First, an **approved design** (a design document marked approved) or a **ticket with acceptance criteria**. If you have neither, stop and say design comes first (a design skill, if the team has one); do not plan a guess. A request that is both undesigned and spans repositories gets designed first, then one ticket per repository. If a ticket has no acceptance criteria, ask for them.

Second, **read access to the repository**. If you cannot read it, stop and ask the user to attach it or paste the relevant files (the build file, the code being changed, a neighboring test, the README). Do not write placeholders or guessed paths. Only if the user explicitly asks for a provisional outline anyway, write one, label every unconfirmed name, and say plainly that it is not executable.

Read before writing: layout, build files, test setup, neighboring code, and how commits and formatting work here.

## 2. Scope: one ticket, one repository

One plan covers one ticket or slice in the repository where it will be built. If the work touches several repositories, plan only the part for this repository, and record the dependency in the plan header: what the other repository or ticket must provide, the exact contract you are assuming (parameter names, defaults, response shape), and how this plan copes until it lands (mock the contract in tests, or keep the change behind a flag). The backward-compatible contract change ships first. If it is several independent subsystems, or would need far more tasks than a reviewer can hold in mind (roughly a dozen), stop and suggest splitting it first.

## 3. Map the files before the tasks

List each file to create or change and its one responsibility. Follow the existing patterns and package layout; restructure only where the work needs it. Small focused files are easier to edit correctly. This map decides how the work divides into tasks.

## 4. Size the tasks and steps

A task is the smallest unit that has its own test cycle and could be reviewed on its own. Keep a behavior's tests and its implementation in the same task, so every failing-test step fails for a real reason. Fold setup, configuration, scaffolding and docs into the task that needs them, and update existing tests broken by a signature change in the task that changes it. Each task ends with an independently testable result. For work that is not test-driven (configuration, a migration, infrastructure), replace steps 1 and 2 with a step that states the verification: the build, a lint, a dry run or a manual check, with its expected result. For a change of a few lines, write one task and drop Architecture and Tech stack from the header; Unverified and Dependencies stay, and may say "none". Each step is one action of 2 to 5 minutes: write the failing test, run it and see it fail, write the minimal code, run it and see it pass, commit.

## 5. Ground everything in the repository

Before you write a path, class, method signature or command into the plan, confirm it: open the file, find the build task or script that runs the tests, find the neighbor to imitate. Never invent names or commands. If something cannot be confirmed, put it in an **Unverified** list at the top of the plan and add an early step that resolves it. Write code in the style of the surrounding code, using the formatter and lint rules the repository already uses; if existing files are not formatter-clean, keep the diff minimal and note it. Refer to code by class, method or symbol, not line numbers, which go stale as earlier tasks edit the file. Match the test level of the neighbors, and add a web-layer or integration test where the behavior depends on request binding or wiring that a unit test skips. If code the change depends on is missing from what you can read, list it under Unverified and add an early step to confirm it. A test that cannot compile without the new code fails at compile time; that counts as the expected failure. If you cannot run commands in this session, write expected output as the kind of failure or success you predict and mark it unconfirmed.

## 6. Plan format

Header:

```markdown
# <Feature> implementation plan

> For agentic workers: run this plan task by task. If the team has an execution
> skill (executing-plans-inline or executing-plans-with-subagents), use it; it keeps
> progress in its own run record and leaves this file unchanged. Otherwise follow
> the tasks in order and tick each checkbox.

**Goal:** one sentence
**Architecture:** two or three sentences
**Tech stack:** languages, frameworks, test tools, as found in the repo
**Spec:** path or ticket key (executors read both)
**Written against:** repository commit or branch, or "no version control"
**Dependencies:** other repositories or tickets and the contract assumed, or "none"
**Unverified:** anything not confirmed in the repo, or "none"

## Global constraints
Project-wide rules with exact values (versions, formatter, naming, build and test commands), one per line.
```

Task:

```markdown
### Task N: <component>

**Files:** Create `path`; Modify `path` (class or method); Test `path`
**Interfaces:** Consumes: exact signatures from earlier tasks. Produces: what later tasks use.

- [ ] **Step 1: Write the failing test** (complete test code)
- [ ] **Step 2: Run it and see it fail.** Run: `<exact command>`. Expected: <failure message>
- [ ] **Step 3: Write the minimal implementation** (complete code)
- [ ] **Step 4: Run it and see it pass.** Run: `<exact command>`. Expected: <success output>
- [ ] **Step 5: Commit** (files and message, following the repo's commit style)
```

## 7. No placeholders

These mean the plan has failed: "TBD", "TODO", "implement later", "add error handling", "handle edge cases", a test step with no test code, "similar to Task N" instead of the code, a step that describes code without showing it, or a type, function or method that no task defines. Every step that runs something has an exact command and an expected result.

## 8. Check the plan before handing it over

1. **Coverage:** for each requirement or acceptance criterion, name the task that implements it and the test that proves it; add tasks for gaps. Keep a short coverage list at the end of the plan.
2. **Placeholders:** scan for the phrases above.
3. **Consistency:** names, signatures and fields match across tasks and against the code you read; every consumed interface is produced by an earlier task.
4. **Commands:** every command is one the repository can run.

Fix problems inline. No second review is needed.

## 9. Save and stop

Save to `docs/plans/YYYY-MM-DD-<topic>.md` (create the folder if needed), or the team's own location and naming. Do not commit it unless asked. Report the path and ask which way to execute: inline in this session, or one fresh subagent per task with reviews, naming the matching skills if the team has them (if it has none, offer to work through the tasks inline). If the user asked you not to save files, print the plan and say where it would go. Then wait. Do not start implementing.

## 10. Red flags

| Thought | Reality |
|---|---|
| "The engineer will figure out the details" | The plan exists so they do not have to. |
| "I'm sure that class is in that package" | Open the file. Unconfirmed names go in Unverified. |
| "Skip the failing-run step, it obviously fails" | A test never seen failing proves nothing. Keep the step. |
| "One big task is simpler" | Split at the boundary where a reviewer could accept one part and reject the next. |
| "I'll cover the other repo in the same plan" | Each repository gets its own plan and ticket; here, record only the dependency. |
| "I can't see the repo, but I'll guess the paths" | Stop and ask for access. Guessed names make an unexecutable plan. |
| "The plan looks fine, no need to check coverage" | Map every requirement to a task and a test. |
````

## Usage

### Invoking it

Point it at the approved design or the ticket: "write the implementation plan for the backend ticket; the design is in `docs/design/2026-09-20-archived-orders.md`", or type `/writing-implementation-plans` followed by the path or ticket key. Make sure the repository is attached. Without it the skill stops and asks you to attach the repo or paste the build file, the code being changed and a neighboring test.

A typical session:

1. Claude confirms it has an approved design or ticket and can read the repo, and names the scope (one ticket, one repo).
2. It reads the code, maps the files, and drafts the tasks.
3. It checks the plan for coverage, placeholders and consistency, and fixes what it finds.
4. It saves `docs/plans/YYYY-MM-DD-topic.md` (not committed), reports the path, and asks whether to execute inline or with subagents.

### What the plan looks like

A header (goal, architecture, tech stack, spec, the commit it was written against, dependencies on other repos, unverified items, global constraints), then numbered tasks, each with a file list, interfaces consumed and produced, and five checkbox steps. A short coverage list at the end maps every acceptance criterion to a task and a test.

### Example (from a test run, abbreviated)

Request: plan the backend ticket for an `includeArchived` query parameter on `GET /orders` in a small Spring Boot and Gradle repository. The plan had one task: change the existing test calls, add tests for each of the four acceptance criteria, run them with `./gradlew test --tests com.acme.orders.OrderControllerTest`, change the controller method, run again, run `./gradlew spotlessApply`, and commit with a conventional-commit message. The plan noticed that the `Order` entity was missing from the checkout and listed that under *Unverified* rather than assuming, and it added a standalone web-layer test because the behavior depends on request parameter binding, which a direct controller call would skip. With no repository access, the same skill refused to plan and asked for the repo or specific files.

## Diff from upstream

Upstream fetched from the `main` branch on 2026-09-29. MIT licensed; keep the notice above.

| Upstream | Ours | Why |
|---|---|---|
| Saved to `docs/superpowers/plans/` | `docs/plans/YYYY-MM-DD-<topic>.md`, not committed unless asked | Decided; one shared plan format |
| Header tells workers to use `superpowers:subagent-driven-development` or `superpowers:executing-plans` | Names our own `executing-plans-inline` and `executing-plans-with-subagents` skills, with a fallback for when they are absent; executors keep state in a run record, so the plan is ticked only when worked by hand | We do not install third-party skills |
| Mentions git worktrees as context | Removed | We have not adopted a worktree flow |
| Scope check: several independent systems means several plans | One plan per ticket or slice in one repo; cross-repo work records the dependency and assumed contract in the header | Matches per-repo tickets |
| Assumes a repo and a spec exist | Hard gates: approved design or ticket with criteria; readable repo; otherwise stop | Found in testing; guessed paths make a plan unexecutable |
| "Never use placeholders" | Kept, plus an **Unverified** list with an early confirming step for facts that cannot be confirmed | The two rules collided in testing |
| Every task uses the five TDD steps | Kept; adds a non-test-driven variant, a rule to keep tests with their implementation, and a one-task form for tiny changes | Fake failing steps and heavy templates on small tickets |
| Line numbers in the files list | Symbols (class, method) instead | Line numbers go stale as tasks edit the file |
| Final validation (coverage, placeholders, type consistency) | Kept, plus a commands check and a short coverage list in the plan | Commands were the main unverifiable item |
| Execution handoff question | Kept, with a fallback to inline work when no execution skills exist | Keeps the plan from starting implementation on its own |
| Complete code in steps | Kept as a deliberate choice | See limitations on staleness |

## Finishing checklist status

- [x] Upstream fetched (writing-plans, and the two execution skills for their stubs); license confirmed MIT
- [x] Build brief resolved; one interpretation flagged
- [x] `SKILL.md` within limits (description 591 of 1,024 characters; 103 lines against the 500-line guidance)
- [x] Publish-safe pass: no wikilinks, client names or personal paths in the `SKILL.md`
- [x] Tested on a fake repository and a no-repository case (see *Notes*)
- [x] Two execution skills created (now built)
- [ ] Run on a real ticket in a real repo and adjust

## Notes

### How it was tested

Four subagent runs on 2026-09-29. A small fake Spring Boot repository (Gradle build, controller, repository, one test, an approved design document, and a deliberately missing `Order` entity) was used for the repository cases. The agents could read files but not run Gradle.

| Scenario | What it exercised | Outcome |
|---|---|---|
| Backend ticket for `includeArchived` | Grounding in real files, test command, formatter, expected output | Good plan. Exposed: tasks whose implementation already exists, line numbers going stale, expected output that cannot be confirmed without running commands, a signature change breaking existing tests, a missing referenced class. Fixed in 1.1. |
| Vague request, no design or ticket, no repo | The input gate | Correctly refused and listed the open design questions. |
| Frontend ticket, no repo access | Missing repo, cross-repo dependency | Produced a plan full of placeholders, which contradicted the no-placeholders rule. Fixed: hard stop, ask for access or files; provisional outline only on request; new Dependencies header field. |
| Re-run after the fixes | Regressions | The repository case produced a leaner plan with a web-layer test; the no-repo case stopped and asked. Two smaller wording issues were then fixed, not re-run. |

Caveat: the agents are the same model family that wrote the skill, and nothing ran against a real repository or was executed.

**Audit 2026-10-01:** frontmatter, limits, fences and publish-safe pass checked. A plan in this format was written for a small Node repo and executed by the steps of [[Inline Plan Execution Skill]] (worktree, red then green, ledger); the header fields and `Expected:` lines lined up. No scripts to run; nothing ran against Java. Fixed in 1.2: the header named `subagent-driven-execution`, but the skill is `executing-plans-with-subagents`; the header told workers to tick checkboxes, which the executors never do; the task template still showed `path:lines` despite the no-line-numbers rule. Stale "stub" wording about the execution skills updated. Same day, trigger pass (version 1.3): the description was narrowed so it no longer claims requests that belong to a neighbouring skill, and now names that skill. Checked with a blind skill-selection test over 66 sample requests (ambiguous picks across all skills fell from 23 to 11; every remaining overlap is a deliberate handoff).

### Known limitations and follow-ups

- **Complete code goes stale.** Code written into the plan can drift from the repository before it is executed. The header records the commit it was written against; an executor should re-check if the repo has moved.
- **Expected output is a prediction** when the planner cannot run commands. The skill marks it unconfirmed; an executing agent compares real output and records deviations.
- **Plan length.** Complete code makes plans long for Java work. If that hurts readability, the options are a lighter code rule for routine code or shorter tasks. This reverses a confirmed choice, so ask first.
- **Shared format with the executors.** [[Inline Plan Execution Skill]] and [[Subagent-Driven Execution Skill]] read this header (Spec, Written against, Global constraints, Unverified) and the `Expected:` lines, and never tick the checkboxes. [[Planning with Files Skill]] covers long work with no plan, using the executors' run record.
- **Without the execution skills installed,** the handoff question falls back to working through the tasks inline.
- **Upstream drift.** Compare against Superpowers `writing-plans` occasionally.

## Promotion log

- 2026-12-14: idea → incubating. In the 2026-12-11 work on a React Native app, a saved implementation plan in the skill's format shows it was used, though the usage log has no entry for it. Incubating because it is installed. The idea-to-candidate checks have not been run, and no evaluation note exists yet.
