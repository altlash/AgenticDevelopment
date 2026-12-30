---
maturity: incubating
maturitySince: 2026-12-14
version: "0.1"
componentId: test-first-development
category: skill
status: built
phase: testing
origin: adapt
wave: 1
upstream: "https://github.com/obra/superpowers (skill: test-driven-development)"
license: "MIT (verified 2026-09-29) - keep the copyright and license notice"
related:
  - "[[Skill]]"
  - "[[Test on Edit Hook - Java]]"
  - "[[Test on Edit Hook - TypeScript]]"
  - "[[Test Gate Hook - Java]]"
  - "[[Implementation Plan Skill]]"
  - "[[Inline Plan Execution Skill]]"
  - "[[Subagent-Driven Execution Skill]]"
  - "[[Systematic Debugging Skill]]"
  - "[[Characterization Tests Skill]]"
  - "[[Definition of Done Verifier Skill]]"
summary: "Enforces red-green-refactor at the unit level: a failing test first, watched to fail for the right reason, then the minimum code to pass, then refactor. Strict rule with stash-and-reapply recovery, legacy code characterized first, evidence shown in the session. Includes the adapted SKILL.md."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Enforces red-green-refactor at the unit level: write one failing test, run it and see it fail for the right reason, write the minimum code to pass, then refactor while green. The rule is strict, with a short list of exceptions and a recovery path (stash and reapply) for code that was written first. Untested legacy code is characterized before it is changed. Acceptance and integration tests are left to a separate BDD skill.

> [!info] Status
> Built 2026-09-30. Adapted from the Superpowers `test-driven-development` skill (MIT). The `SKILL.md` in *Setup* (version 1.3) was tested by subagents doing real red-green work in a small Node and Jest project, not yet on a Java or React repository. See *Notes*, including a caveat about how the upstream text was obtained.

> [!question] Decisions
> **Decided:** a **strict rule with stash-and-reapply recovery** and a short exceptions list (spikes, generated code, configuration, pure refactors under green tests, styling); **legacy code is characterized first**; red and green evidence is **shown in the session**, and test and code are **committed together after green**; and this skill is for **unit-level tests only**, with Cucumber and integration tests left to a separate BDD skill.
>
> **On the unit-only split:** none that block it, and it is a clean division. Three things to keep in mind. The red-green discipline is the same at every level, so the BDD skill should point back to this one for its inner unit cycles, and this skill says so. React component tests with React Testing Library count as unit level here. The BDD skill now exists as [[Cucumber BDD Skill]] (Cucumber on Maven or Gradle, scenarios from [[Requirements to Scenarios Skill]]); it calls back here for inner unit cycles.
>
> **Open scoping of "always characterize first":** limited to the branches the change will touch and what flows through them, stopping once those paths are pinned, rather than the whole module. Without that limit a one-line fix in a large legacy class would start with a large test-writing job.

## TODO

Salesforce follow-ups added 2026-10-02, rolled up on the index note.

- [ ] Decide whether Apex TDD lives here or in [[Apex Testing Skill - Salesforce]]. Every Apex test run is an org round trip, so red-green is slow; local-first TDD may only fit LWC Jest and Java.

## Build brief

- **Lifecycle phase:** testing
- **Purpose:** Enforce red-green-refactor: write a failing test first, watch it fail for the right reason, write the minimum code to pass, then refactor while green.
- **When it should trigger:** Any feature implementation or bug fix, before production code is written.
- **Inputs:** The task or spec and the project's test framework.
- **Output:** Tests and code committed after green, with evidence of the failing run shown in the session.
- **Core behaviors:** no production code without a failing test first, with the failure message confirmed as the expected one; minimal implementation, refactor only on green; every bug fix gets a regression test; a table of common rationalizations and their rebuttals.
- **Where it fits:** JUnit 5, Mockito and Spring Boot Test plus Cucumber on Gradle for Java, Jest and React Testing Library for React. The Test on Edit hooks already handle the intentional red phase through a green-to-red cache.
- **Lineage:** adapted from https://github.com/obra/superpowers (skill: test-driven-development), MIT, copyright Jesse Vincent.

## What it's for

Agents and junior developers alike write the code first and the tests second. Tests written second pass immediately, so they prove nothing, and they tend to describe what the code happens to do rather than what it should do. This skill puts the test first and insists on the step most often skipped: running it and reading the failure, to make sure it fails for the right reason.

What the skill does:

1. **Holds one rule:** no production code without a failing test you have seen fail, for new behavior, behavior changes and bug fixes, with a short list of named exceptions.
2. **Runs the cycle:** one failing test, verify red, the simplest code to pass, verify green with the wider tests, refactor only while green, repeat one behavior at a time.
3. **Insists on a valid red.** A typo, missing import or compile error is not a failing test. If the method does not exist yet, add the smallest stub so the assertion, not the build, fails.
4. **Deals with real situations.** Code already written (stash the production change, write the tests, see them fail, restore it). Bug fixes (reproduce first, then fix). Untested legacy code (pin what it does today first).
5. **Leaves evidence.** The failing test name and message are shown in the session before any production code, and the commit holds test and code together after green.

### Where it sits in the flow

| Step | Skill | Relationship |
|---|---|---|
| Plan | [[Implementation Plan Skill]] | Every task step is red, green, commit; this skill governs how each step is done. |
| Execute | [[Inline Plan Execution Skill]], [[Subagent-Driven Execution Skill]] | Load this skill before task one; it governs every step. |
| Legacy first | [[Characterization Tests Skill]] | Used when the code being changed has no tests (built; scoped mode is what this skill's section 3 describes). |
| Hooks | [[Test on Edit Hook - Java]], [[Test on Edit Hook - TypeScript]] | Run the mapped test after each edit and accept the intentional red phase. The skill tells Claude to run and read tests itself anyway. |
| Backstop | [[Test Gate Hook - Java]] | Blocks finishing a turn with a red suite. |
| Stuck on a cause | [[Systematic Debugging Skill]] | For bugs whose cause is unclear; it hands back here for the regression test. |
| Acceptance level | [[Cucumber BDD Skill]] | Cucumber and integration tests; calls back here for inner unit cycles. |

## Setup

### Files

The skill is made of these files:

```
.claude/skills/test-first-development/SKILL.md
.claude/skills/test-first-development/NOTICE.md
```

`NOTICE.md` carries the upstream license text. Ship it with every copy. The text is the same as in [[Design Brainstorm Skill]].

### Design choices in the frontmatter

- **`name`** `test-first-development` (upstream is `test-driven-development`), avoiding a clash with a Superpowers copy. The description carries the trigger: implementing a feature or behavior change, fixing a bug, or a plan step that says "write the failing test".
- **Description** is 575 of 1,024 characters.
- **No `disable-model-invocation`.** The skill should load on its own whenever code is about to be written. Executing skills and plans can also name it.
- **No `allowed-tools`.** It runs the project's test command and edits files; grant tool permissions in the project settings instead.
- **`metadata.version` and `metadata.upstream`** are the two extra fields allowed in every surface, used for drift checks.

### License notice (goes in `NOTICE.md`)

```
This skill is adapted from the "test-driven-development" skill in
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

### The SKILL.md (version 1.4)

````markdown
---
name: test-first-development
description: "Enforces red-green-refactor at the unit level - write one failing test, run it and see it fail for the right reason, write the minimum code to pass, then refactor while green. Use when implementing a feature or behavior change, or fixing a bug whose cause is known, before production code is written, and whenever a plan step says write the failing test. If a bug's cause is not yet known, find it first with debugging-by-root-cause. Has examples for Java (JUnit 5, Mockito) and React (Jest, React Testing Library); the loop is the same for any stack. Characterizes untested legacy code first, but pinning down legacy behavior with no change in hand belongs to characterizing-legacy-code. Acceptance and integration tests are handled by a separate skill (authoring-cucumber-tests)."
metadata:
  version: "1.4"
  upstream: "obra/superpowers test-driven-development (MIT)"
---

# Test-first development

Write the test first. Watch it fail. Write the minimum code to pass. A test you never saw fail does not prove it tests the right thing.

## 1. The rule

**No production code without a failing test that you have seen fail.** It applies to new behavior, behavior changes and bug fixes.

Exceptions, and only these: a throwaway spike you will delete, generated code, pure configuration, a pure refactor under existing green tests, and styling or markup with no logic. If unsure, ask the user before skipping; if nobody is there to ask, choose the simplest reasonable reading, record that assumption in your notes or commit message, and go on. "It is too simple to test" is not an exception. The rule is about production code: briefly altering it to check a test (section 3) is a check, not a change.

## 2. Scope: unit level

This skill governs unit-level tests: a class or function, or a React component, with its collaborators replaced at the edges. Cucumber scenarios, integration tests and other acceptance tests belong to a separate BDD skill, if the team has one. The discipline is the same at every level: an outer scenario can stay red while inner unit cycles go red and green.

## 3. Untested legacy code: characterize first

Before changing code whose behavior has no test, pin what it does today. A file with a test for something else counts as untested for this change. Scope it to the branches you will touch and the behavior that flows through them, and stop when those paths are pinned; a handful of tests is usual, not the whole module. Callers outside the repository cannot be pinned; note that limit. Use the team's Characterization Tests skill if it has one; otherwise write tests that assert what the code does today, run them, and confirm they pass now. Do not pin the bug you were asked to fix: its failing test comes next. For each branch you will touch, briefly alter the code and confirm a test fails, then restore it at once from a backup copy or with `git checkout <file>`, and check with `git diff` that the file is back to its original. One alteration per touched branch is enough. Characterization tests are meant to pass immediately; that is their phase, not a mistake. Then make your change test-first as below.

## 4. The cycle

**Red: write one failing test.**
- One behavior per test; the name says what should happen (if the name needs "and", split it).
- Arrange, act, assert. Use real objects; replace only the edges (database, network, clock, third-party services) with mocks or fakes.
- Copy the level and style of the nearest existing test in the repository. Find the real test command in the build file or README.
- Java: JUnit 5, with the assertion and mocking libraries the repository already uses (for example AssertJ and Mockito). Run one class or method through the build tool, for example `./gradlew test --tests 'com.acme.FooTest'`.
- React: Jest and React Testing Library. Query by role or label, act with user events, assert what the user sees, not component internals. Run one file, for example `npx jest path/to/file.test.js`.

**Verify red (mandatory).** Run that test and read the output. Put a table of inputs through one test (`test.each`, a parameterized JUnit test) rather than one cycle per input. It must fail, for the expected reason: the behavior is missing. A typo, a missing import or a compile error is not a valid red. If the code does not compile because the method or class does not exist, add the smallest stub (a signature that returns a default or throws), then see the assertion fail. Before writing any production code, show the user the test name and the failure message, in the session output if nobody is watching. If a new-behavior test passes at once, find out why: the test may be wrong (fix it), or an earlier cycle may already have produced the behavior. In that case keep it as a regression guard and say so; do not invent production code just to make it fail.

**Green: write the simplest code that passes.** Nothing extra, no options nobody asked for, no changes to other tests.

**Verify green.** Run the test, then the wider set around it (the class, the package or the file) and read the output. Everything passes, with no errors or warnings beyond those that were there before you started.

**Refactor, only while green.** Remove duplication, improve names, simplify. Run the tests after each step. No new behavior.

**Repeat, one behavior at a time.** List the cases first (the main path, edges, errors), note any you are deliberately leaving out, and take them in order. Do what was asked; mention neighboring cases you did not cover rather than widening the change.

## 5. Bug fixes

Reproduce the bug with a failing test that captures the reported symptom, see it fail for that reason, then fix it. The test stays as the regression test. If the symptom bundles several behaviors, run one cycle per behavior and add the symptom test last, proving it red against the old code: run it with the fix put aside (stash only the production file with `git stash push -u -- <file>`; `-u` also covers a new file, and new test files outside the pathspec stay put), or note that a red run against the unmodified code counts. If you cannot reproduce it in a test, say so and find the seam (what input or state triggers it) before changing code; if the cause is unclear, investigate systematically before guessing at fixes.

## 6. If you already wrote the code

Do not keep it "as a reference" or adapt it while writing tests. Put only the production change aside (for example `git stash push -u -- <file>`, where `-u` is needed if the file is new, or move it to a temporary file) and keep the tests. If the file also has untested legacy behavior, characterize the original first, then write the red tests for the new behavior, then restore the code. Write the tests one behavior at a time, seeing each fail against the code without the feature, then restore the code and run everything. Tell the user you are doing this, and report what the tests found, whether or not they found a bug. Do not delete work that is not backed up.

## 7. Hooks, evidence and commits

If the project runs a test-on-edit hook, it may print that a test is "still failing, as before". That is normal in the red phase, but hook output is not your evidence: run and read the test yourself. A compile or setup error is never an intentional red. Show the failing output in the session before writing code; a pasted excerpt with the test name and message is enough. Commit only when the plan's commit step, the user or the repository workflow calls for it (if the user says not to commit, do not), following the repository's commit style: one commit after green holding the test, the code and any characterization tests. Never commit a red state.

## 8. Good tests

| Quality | Good | Bad |
|---|---|---|
| Minimal | One behavior | "validates email and domain and whitespace" |
| Clear | The name says what should happen | "test1" |
| Shows intent | Demonstrates the API you wish you had | Obscures what the code should do |
| Honest | Fails when the behavior breaks | Mocks so much it only tests the mocks |

## 9. When stuck

| Problem | What to do |
|---|---|
| You do not know how to test it | Write the call you wish you had, then the assertion first; ask the user, or note your assumption if nobody is there |
| The test is very complicated | The design is too complicated; simplify the interface |
| You must mock everything | The code is too coupled; inject the dependencies |
| The setup is huge | Extract helpers; if still huge, simplify the design |

## 10. Rationalizations

| Excuse | Reality |
|---|---|
| "Too simple to test" | Simple code breaks; the test takes seconds. |
| "I'll add tests after" | Tests written after pass at once, which proves nothing, and tend to describe what the code does, not what it should do. |
| "I already tested it by hand" | Hand testing leaves no record and is not repeatable. |
| "Setting this work aside is wasteful" | Stash it and restore it after the test fails. Keeping untested code is the real cost. |
| "I need to explore first" | Fine: explore, throw the exploration away, then start test-first. |
| "The test is hard to write" | The design is hard to use. Listen to the test. |
| "This case is different" | That thought is the warning. Follow the rule. |

## 11. Before you call it done

- [ ] Every new behavior has a test
- [ ] You saw each new-behavior test fail, for the expected reason, before writing the code (characterization tests and regression guards are the stated exceptions)
- [ ] You wrote the minimum code to pass each one
- [ ] The wider tests pass, with clean output
- [ ] Mocks are used only at the edges
- [ ] Edge cases and error paths are covered
- [ ] Legacy code you changed was characterized first
````

## Usage

### Invoking it

Usually you do not: the description loads it when Claude is about to implement a behavior or fix a bug. You can also name it ("do this test-first") or type `/test-first-development`. A plan from [[Implementation Plan Skill]] already phrases its steps as red, green, commit, and an execution skill should load this one before task one.

What you will see in a session: Claude states the case list, writes one test, runs it and shows you the failing test name and message, writes the minimum code, runs the test and the wider tests, then moves to the next case. After a bug report it starts with a test that reproduces the symptom. If you hand it code that you already wrote, it says it will set that code aside, tests it piece by piece, then restores it and reports what the tests found.

### Examples (from test runs on a small Node and Jest project)

**A bug with several parts** (a slug function that kept accents and punctuation). The agent ran four red-green cycles, one per behavior (accents, punctuation, repeated hyphens, edge hyphens), then added the reported-symptom test last. That test passed at once, so the agent proved it red by stashing the fix and running it against the old code. This exposed the rule now in section 5: for a bundled symptom, cycle per behavior and prove the symptom test red at the end.

**Code already written** (a two-for-one discount feature the user "was pretty sure worked"). The agent stashed only the production file, characterized the original pricing behavior (passing at once, with one deliberate break per branch to prove the tests bite), wrote red tests for the new feature against the stashed original, restored the code and saw them pass, and then made the requested negative-quantity check test-first. It reported that the tests found no bug in the user's code.

**Legacy bug fix** (a CSV export with no tests that broke on quotes). The agent pinned the branches it would touch, left the quote bug unpinned, wrote a failing test for it, fixed it in one line and refactored. It did not commit, because the user had not asked.

## Diff from upstream

Important caveat: the fetch tool returned only structured extracts of the upstream `SKILL.md` (its section list, the good and bad test example, the good-tests, rationalizations and when-stuck tables, the red-flags list, and the verification checklist), not the full text, and the upstream `testing-anti-patterns.md` file was not reachable. The `SKILL.md` above was therefore **rewritten from upstream's structure and tables in our own words**, not copied. When convenient, read the upstream file on GitHub and compare, in particular the section on debugging integration and the anti-patterns file.

| Upstream | Ours | Why |
|---|---|---|
| "Iron law": code written before its test must be deleted, no keeping it as reference | Strict rule, but stash and restore instead of deleting, plus a short exceptions list and a test-first re-run | Decided; avoids wasting work while keeping the proof that the test fails |
| Examples in TypeScript; prefers real code over mocks | Java (JUnit 5, Mockito, Gradle) and React (Jest, React Testing Library) guidance; mocks only at the edges | Our stack |
| All test levels | Unit level only; BDD and integration left to a separate skill | Decided |
| Existing code with no tests: "add tests for existing code" | Characterize first, scoped to touched branches, with a mutation check and a rule not to pin the bug | Decided; scoping found necessary in testing |
| Verification checklist | Kept, with stated exceptions for characterization tests and regression guards | Two rules conflicted in testing |
| Rationalizations and red-flags tables | Kept in our own wording, shorter | Same purpose |
| No guidance on hooks or commits | Hooks are not evidence; show failing output; commit after green only when the plan, user or repo calls for it, following the repo's style | Decided; found in testing |
| No rule for tests that pass immediately after the first | Keep as a regression guard and say so, do not invent code to make it fail | Found in testing |
| Assumes a live partner to ask | Fallback: choose the simplest reading, record the assumption, continue | Overnight and plan-driven runs have nobody to ask |

## Finishing checklist status

- [x] Upstream fetched (structure and tables only, see the caveat); license confirmed MIT
- [x] Build brief resolved; one scoping choice flagged
- [x] `SKILL.md` within limits (description 575 of 1,024 characters; 96 lines against the 500-line guidance)
- [x] Publish-safe pass: no wikilinks, client names or personal paths in the `SKILL.md`
- [x] Tested by real red-green runs in a Node and Jest project (see *Notes*)
- [ ] Compare against the full upstream text and anti-patterns file
- [ ] Try it on a Java (Gradle, JUnit 5, Mockito) repository and a React repository
- [x] BDD skill stubbed and built: [[Cucumber BDD Skill]]

## Notes

### How it was tested

Five subagent runs on 2026-09-30 in a copy of a small Node and Jest project (the agents could actually run the tests), then the skill was revised and two of the scenarios re-run.

| Scenario | What it exercised | Outcome |
|---|---|---|
| Multi-part slug bug fix | Red-green cycles, bug-fix ordering, symptom test | Cycles worked. Exposed: a symptom test that passes at once after the cycles, and "one behavior per test" versus a bundled symptom. Fixed. |
| Code already written (discount feature) | Stash and reapply, characterization, two requests in order | Worked. Exposed: stash ordering with legacy code, the batch of tests versus "one at a time", tests that pass at once, and commit versus "leave it uncommitted". Fixed. |
| Legacy CSV bug fix | Characterize-first scope, mutation check, not pinning the bug | Worked. Exposed: unclear scope and mutation count, conflict between "no production edits" and the mutation check, and "pass immediately" versus "verify red". Fixed. |
| Re-runs of the legacy and already-written cases | Regressions | Both followed the revised rules; remaining wording gaps (untracked test files and stash, restoring after mutations, pasting an excerpt, user's no-commit instruction winning) were fixed in 1.2 without a further run. |

Caveat: the agents are the same model family that wrote the skill, and the test project was plain JavaScript, so the Java and React instructions are untested.

### Known limitations and follow-ups

- **Java and React untested.** The Gradle and Jest commands are the standard forms; confirm them on a real Gradle project and a React project.
- **Upstream text not compared** in full (see the caveat under *Diff from upstream*).
- **Characterization cost.** Always characterizing first adds work to small fixes in legacy areas. If it proves too heavy, the next step is a size threshold (skip it for a one-line change with an obvious test), which would reverse part of a confirmed choice, so ask first.
- **Hooks.** The skill assumes a test-on-edit hook may or may not exist. The hook's "still failing" message is treated as normal in the red phase but never as evidence.
- **BDD handled elsewhere.** [[Cucumber BDD Skill]] covers Cucumber and integration tests and calls this skill for inner unit cycles. This skill's wording ("a separate BDD skill, if the team has one") is deliberately generic so it stays valid without it.
- **Neighbor skills.** [[Characterization Tests Skill]] and [[Systematic Debugging Skill]] are now built. The `SKILL.md` still refers to them generically ("if the team has one") so it stays valid in repos that lack them.

**Audit 2026-10-01:** Static checks passed (frontmatter parses, name and description within limits, 96 lines, no publish-safe hits, fences intact, no odd whitespace). Ran the git commands from sections 3, 5 and 6 on a fixture repo and a Jest red-green run of the stash-and-reapply flow. Found that `git stash push <file>` fails when the production file is new (untracked), so sections 5 and 6 now say `git stash push -u -- <file>`, verified on tracked and new files; version bumped to 1.3. Updated the stale note about neighbor skills being stubs. Not runnable here: the Gradle and JUnit example (Maven Central and the Gradle plugin portal are blocked), so the Java path is still untested. Same day, trigger pass (version 1.4): the description was narrowed so it no longer claims requests that belong to a neighbouring skill, and now names that skill. Checked with a blind skill-selection test over 66 sample requests (ambiguous picks across all skills fell from 23 to 11; every remaining overlap is a deliberate handoff).

## Promotion log

- 2026-12-14: idea → incubating. Installed on a React Native app; test-first work appears in a saved plan there, but no record shows the skill itself ran. Incubating because it is installed. The idea-to-candidate checks have not been run, and no evaluation note exists yet.
