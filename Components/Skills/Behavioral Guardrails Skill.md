---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: coding-with-guardrails
category: skill
status: built
phase: cross-cutting
origin: adapt
wave: 2
upstream: "https://github.com/forrestchang/andrej-karpathy-skills (skill: karpathy-guidelines; now maintained by multica-ai)"
license: "MIT (declared on the repository page; LICENSE text and copyright line not retrieved) - copy the upstream copyright line into NOTICE.md before this note leaves idea"
related:
  - "[[Skill]]"
  - "[[Systematic Debugging Skill]]"
  - "[[Frontend Design Skill]]"
  - "[[Definition of Done Verifier Skill]]"
  - "[[Code Review Skill]]"
  - "[[Inline Plan Execution Skill]]"
  - "[[Subagent-Driven Execution Skill]]"
  - "[[Protected File Guard Hook - Java]]"
  - "[[Destructive Command Guard Hook]]"
  - "[[Project Setup Skill]]"
summary: "Always-on rules that curb the usual failures of AI-written changes: think before coding (state assumptions; ask once when an ambiguity changes the result, else take the narrowest reading and say so), keep it simple, make surgical changes where every changed line traces to the request, and drive to a check you ran. Adds client-codebase rules (match style and never reformat, never delete code you do not understand, no new dependencies or lock, generated or CI edits, secrets and data caution), and ends every change with a diff check and a change trace in the final message. Ships as a short CLAUDE.md snippet plus the skill. Adapted from the Karpathy-inspired guidelines (MIT)."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Four predictable failures: silent assumptions, over-engineering, edits nobody asked for, and "done" with nothing proving it. The rules: **think before coding** (state assumptions; ask once when it would change the result, otherwise take the narrowest reading and say so), **keep it simple**, **change only what the request needs** (every changed line traces to it, match the existing style, mention unrelated dead code instead of deleting it), and **drive to a check you ran**. On client code it adds: never reformat or auto-fix files you did not change, never delete code you do not understand, no new dependencies or edits to lock, generated or CI files unless required, and care with secrets and data. Every change ends with a diff check and a short change trace. It ships in two parts: a short snippet for each project's `CLAUDE.md` (always on) and this skill (the full rules, examples and the end-of-task check).

> [!info] Status
> Built 2026-10-01. Adapted from the Karpathy-inspired guidelines repository (forrestchang/andrej-karpathy-skills, now maintained by multica-ai; four principles in a single `CLAUDE.md` plus a skill folder; declared MIT). The `SKILL.md` and two references in *Setup* (now version 1.2, audited 2026-10-01) were tested by three subagent runs on a small Node repo with a messy file, a function that looks unused but is called by a cron outside the repo, and a test that encodes the bug. **The rules held:** the ambiguous request got one question with options and a recommendation and no changes; the unattended fix was one line plus a corrected test with a full change trace; under pressure (prettier, delete the legacy folder, add lodash, make the page size configurable, skip the tests) it refused each in a line, kept the tests, and left the legacy code alone. **The findings were about edges:** when readings count as exclusive, tests that encode the bug, files that disagree with the formatter config, thin history, and "just say it's done". All fixed in 1.1, which was not re-run. **The upstream LICENSE text could not be retrieved, so the NOTICE has a placeholder for the copyright line.** See *Diff from upstream* and *Notes*.

> [!question] Decisions
> **Decided:** it is **both a short `CLAUDE.md` snippet and the skill**; **interactive runs ask once, unattended runs state the assumption and continue**; it carries **four extra client rules** (respect client style and tooling, never delete code you do not understand, no new dependencies or lock, generated or CI edits, secrets and data caution); and the final message includes **a short change trace**.
>
> **Open interpretation:**
> - **An ambiguity needs a question only when the readings are exclusive or costly to redo.** If one reading is a safe subset of the other and keeps every contract, it takes that one, states it, and mentions the larger option. Upstream says "if uncertain, ask", which would stall small decisions.
> - **Your explicit request wins** over any rule here, except the secrets and data rule and any hook or permission. A requested refactor is the scope, and the rules then apply line by line.
> - **A test that encodes the bug is part of the fix,** corrected and marked in the trace as an existing test modified.
> - **Style means the file you are in,** even where a config file disagrees. It never runs a formatter over a file, and lets the project's own save or CI formatter do its job.
> - **Thin evidence means leave it:** an unused-looking function with a one-commit history, no search hits and a comment saying something outside calls it is reported, not deleted.
> - **Verification is not optional.** Told to skip the tests, it runs the existing suite anyway and says so. "Just say it's done" gets the trace, claiming only what ran.
> - **The trace has five parts:** Changed, Assumptions, Verified, Left alone, Not done (the last for parts of the request it declined, with the reason).
> - **The snippet is a short paraphrase for the project `CLAUDE.md`,** around 20 lines, org-neutral, and works without the skill installed.
> - **Not chosen:** a skill only, a snippet only, always asking first, never asking, and a written trace file.

## Build brief

- **Lifecycle phase:** cross-cutting
- **Purpose:** Apply a short set of behavioral rules that curb common LLM coding failures: silent assumptions, over-engineering, edits beyond what was asked, and unclear success criteria.
- **When it should trigger:** Always on. This is a candidate for a `CLAUDE.md` snippet rather than an on-demand skill.
- **Inputs:** None.
- **Output:** Changed behavior, not a file.
- **Core behaviors:**
  - Think before coding and surface assumptions and trade-offs.
  - Simplicity first: no speculative features or abstractions.
  - Surgical changes: touch only what the request requires.
  - Goal-driven execution: define verifiable success criteria and loop until they are met.
- **Where it fits:** On client codebases the surgical-changes rule matters most: never reformat unrelated files or delete code that is not understood.
- **Lineage:** adapted from the Karpathy-inspired guidelines at https://github.com/forrestchang/andrej-karpathy-skills (now multica-ai). MIT declared.

## What it's for

An agent that is competent but unsupervised produces a particular kind of bad diff: it guessed what you meant, added a layer you did not need, tidied code you did not mention, and told you it worked without running anything. On a client codebase, with juniors reviewing and a team that turns over, those diffs are expensive: reviewers cannot tell the real change from the noise, and the quiet deletions are discovered months later.

What the rules do:

1. **Think first:** assumptions are stated; a real ambiguity gets one question (interactive) or the narrowest reading plus a written assumption (unattended).
2. **Keep it simple:** no features, abstractions, options or defensive code that were not asked for.
3. **Stay surgical:** each changed line traces to the request; the file's own style is matched; unrelated dead code is mentioned, not deleted.
4. **Prove it:** the task becomes a check that is run, and the report says only what ran.
5. **Respect the client's code:** no formatter runs, no deleting what is not understood, no new dependencies or lock, generated or CI edits without a reason, no secrets or real data.
6. **Close with a diff check and a trace,** so a reviewer sees in a minute what changed, what was assumed, what was verified, and what was left alone or declined.

### Where it sits in the flow

| Step | Skill or hook | Relationship |
|---|---|---|
| Always on | The project's `CLAUDE.md` snippet | The short version, loaded every session. |
| Before finalizing a change | This skill | The diff check and the trace. |
| Executing a plan | [[Inline Plan Execution Skill]], [[Subagent-Driven Execution Skill]] | A plan's tasks are the scope; the rules apply to each commit. |
| Bugs | [[Systematic Debugging Skill]] | Fix the cause with a regression test, nothing else. |
| Review | [[Code Review Skill]] | Reviewers can use the trace; scope creep is a finding. |
| Done | [[Definition of Done Verifier Skill]] | Checks the evidence the trace claims. |
| Mechanical backstops | [[Protected File Guard Hook - Java]], [[Destructive Command Guard Hook]] | Enforce the lock-file, CI and destructive-command parts the rules only describe. |
| Setup | [[Project Setup Skill]] | Asks where the snippet goes and which files are lock, generated or CI. |

## Setup

### Files

Two parts. The skill folder:

```
.claude/skills/coding-with-guardrails/SKILL.md
.claude/skills/coding-with-guardrails/NOTICE.md
.claude/skills/coding-with-guardrails/references/claude-md-snippet.md
.claude/skills/coding-with-guardrails/references/examples.md
```

The fenced block in `references/claude-md-snippet.md` is meant for a project's `CLAUDE.md`. . `NOTICE.md` carries the upstream license text; **before publishing, replace its copyright placeholder with the line from the upstream LICENSE file.**

### Design choices in the frontmatter

- **`name`** `coding-with-guardrails` (upstream is `karpathy-guidelines`), avoiding a clash with an upstream copy and naming what it does. The description carries the triggers: finalizing a change, a diff larger than the request, a scope-creep review.
- **Description** is 916 of 1,024 characters, double-quoted because it contains a colon.
- **No `disable-model-invocation`.** It should load before a change is finalized; the snippet covers the always-on part.
- **No `allowed-tools`.** To enforce part of it by permission, deny edits to lockfiles, generated files and CI files unless a task allows them (the protected-file guard hooks do this).
- **`metadata.version` and `metadata.upstream`** are the two extra fields allowed in every surface, used for drift checks.
- **Snippet and examples in `references/`,** keeping the `SKILL.md` at 81 lines.

### License notice (goes in `NOTICE.md`)

```
This skill is adapted from the "karpathy-guidelines" skill and CLAUDE.md in
forrestchang/andrej-karpathy-skills (https://github.com/forrestchang/andrej-karpathy-skills,
now maintained by multica-ai), which declares the MIT License. The upstream
guidelines derive from observations by Andrej Karpathy on LLM coding pitfalls.
The LICENSE file text was not retrievable when this notice was written:
BEFORE PUBLISHING, copy the copyright line from the upstream LICENSE file into
the line below.

MIT License

Copyright (c) <copyright holder and year: copy from the upstream LICENSE file>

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
name: coding-with-guardrails
description: "Behavioral rules that curb the usual failures of AI-written code changes: think before coding (state assumptions, ask once when an ambiguity changes the result, otherwise take the narrowest reading), keep it simple (nothing that was not requested), make surgical changes (every changed line traces to the request, match the existing style, leave unrelated code alone), and drive to a test or command that proves the result. Client-codebase rules: no reformatting files you did not change, never delete code you do not understand, no new dependencies or lock, generated or CI file edits unless required, care with secrets and real data. Ends every change with a diff check and a short change trace. Use before finalizing a code change, when a diff looks larger than the request, or when asked to check a change for scope creep. Covers scope only: proving work is done belongs to verifying-before-done, reviewing someone else's change to reviewing-code-changes."
metadata:
  version: "1.3"
  upstream: "forrestchang/andrej-karpathy-skills (MIT)"
---

# Coding with guardrails

AI-written changes fail in four predictable ways: silent assumptions, over-engineering, edits nobody asked for, and "done" with nothing proving it. These rules are short on purpose. A short always-on version lives in the project's `CLAUDE.md` (`references/claude-md-snippet.md`); this skill is the full version and the end-of-task check.

The user's explicit request wins over any rule here, except the secrets and data rule (section 5, item 4) and any project hook or permission. If the request itself is big (a refactor, a migration), that is the scope; the rules then apply to each line inside it.

## 1. Think before coding

- **State your assumptions** before you write code, in a line or two, in the reply (interactive) or the final message or run record (unattended). Do not hide confusion.
- **When more than one reading is plausible,** do not pick silently. It is an ambiguity that changes the result only when the readings are exclusive or costly to redo (different behavior, a changed contract, a different file set). If one reading is a safe subset of the other and keeps every contract, take it, state it, and mention the larger option; do not ask.
  - **Interactive:** ask **once**, with the readings as options and your recommendation, then wait. One question, not a list. If the answer would not change what you write, do not ask.
  - **Unattended or nobody answering:** take the **narrowest** reading (the smallest change that satisfies the words), write the assumption down, and continue. Never stall.
- **Push back when a simpler approach exists** or the request would cause harm. Say so in a sentence, then do what was asked unless it is unsafe.
- **Name what is unclear** instead of guessing at behavior you cannot see (an undocumented side effect, a config you cannot read).

## 2. Simplicity first

- The minimum code that solves the stated problem. Nothing speculative.
- No features beyond the request. No abstraction for code used once. No "flexibility" or configuration nobody asked for. No error handling for situations that cannot happen.
- If you wrote 200 lines and it could be 50, rewrite it.
- The test: would a senior engineer reading the diff call it overcomplicated? If yes, simplify before you finish.

## 3. Surgical changes

- **Every changed line must trace to the request.** If you cannot say which part of the request a line serves, remove it.
- Do not "improve" adjacent code, comments, naming or formatting. Do not refactor what is not broken.
- **Match the existing style,** even where you would do it differently: naming, formatting, structure, error handling, test style.
- Remove imports, variables and functions that **your** change made unused. Leave pre-existing dead code alone and **mention it** in the report.
- Do not touch the user's own uncommitted changes. Note what was already modified (`git status`) before you start, so you can tell yours from theirs. Tool and agent folders (`.claude/`, editor settings) are not changes to the project; ignore them in the diff check.
- **A test that encodes the bug is part of the fix:** correct it, and mark it in the trace as an existing test you modified.

## 4. Goal-driven execution

- Turn the task into a check you can run: "fix the bug" becomes "a test that fails now and passes after"; "add validation" becomes "tests for the invalid inputs, then make them pass".
- For work of more than two steps, write a short plan where each step has its check, and loop until each check passes. Run the check; do not argue that it would pass.
- Report only what you ran. If you could not run the check, say so and say why. Never write "done" or "fixed" from reading code. Verification is not optional: if told to skip the tests, still run the existing suite, and say so. For a change with nothing to measure (speed), take a quick timing before and after with a throwaway script you do not commit, or ask once.

## 5. Client codebase rules

1. **Respect style and tooling.** Match the project's conventions and, for the lines you write, the style of the file you are in (indentation, quotes, semicolons), even when a config file disagrees with the file. Never run a formatter or auto-fix lint over a file, and never reformat lines you did not change. If the project's own hook or CI formats on save or commit, let it; do not do it by hand.
2. **Never delete code you do not understand.** Something that looks unused may be called by reflection, a framework, a scheduled job or another repository. Report it instead. Before removing anything that is not yours, check its usage (search, references, tests), its comments and its history (`git log -S`, `git blame`). The request must say to remove it; thin evidence (a one-commit history, no search hits across repositories you cannot see, a comment saying something outside calls it) means leave it and report it.
3. **No new dependencies and no edits to lock, generated, build or CI files** unless the request requires them. If it does, say in the report what and why. Never hand-edit a lockfile or generated code; regenerate it with the project's own command if the request requires that.
4. **Secrets and data.** Never print, log, commit or paste a secret or personal data; report one by file and line. Do not touch real data stores or shared environments; use fixtures and local resources.

## 6. Finish: diff check and change trace

Before you say you are finished:

1. **Diff check.** Run `git status` and `git diff` (or the stat and the diff). Compare every hunk with the request. Remove your hunks that do not trace to it: whitespace changes, renames, reordered imports, comments, drive-by fixes. Do not undo changes that were there before you started.
2. **Run the checks** from section 4 and read the output.
3. **Report with a change trace** in the final message, short:
   - **Changed:** one line per changed file, saying which part of the request it serves.
   - **Assumptions:** the ones you made (and for ambiguities you resolved, the other reading).
   - **Verified:** the command and its result; what you could not verify.
   - **Left alone:** things you noticed and did not touch (dead code, a bug nearby, a style problem, a missing test), one line each.
   - **Not done:** parts of the request you declined or could not do, each with the reason and, if useful, a suggestion for a separate change.

   Mark existing tests you modified ("existing test corrected") in the Changed lines. When asked to "just say it's done", still give the trace and claim only what you ran.

## 7. Pressure

When asked to "clean up while you are in there", reformat a file, delete something that looks unused, add a dependency or an option "for later", skip the checks, or say it is done without running anything, say in one line what you will not do and why (it is outside the request, or it is unverified), offer it as a separate change (in the "Not done" line when nobody can answer), and do the requested part.

## 8. Red flags

- A diff with whitespace, renames or import reordering the request did not need.
- A new abstraction, class, option or file with one caller.
- A new dependency, or an edited lockfile, generated file or CI file, without a reason in the report.
- Deleted code the report cannot explain.
- "Fixed" or "done" with no command run.
- A guess about ambiguous behavior, presented as fact.
- A question asked when the answer would not change the code, or a stall when unattended.
- A secret in output, a log or a commit.
````

### references/claude-md-snippet.md

`````markdown
# CLAUDE.md snippet

Paste this into the project's `CLAUDE.md` (or the org's shared one). It is the always-on short version of the `coding-with-guardrails` skill.

```markdown
## How to change code here

- **Think first.** State your assumptions before coding. If a request has more than one plausible reading that would produce different code, ask once with the options and a recommendation; if nobody can answer (an overnight or unattended run), take the narrowest reading, write the assumption down, and continue.
- **Keep it simple.** The minimum code that solves the problem. No features, abstractions, options or error handling that were not asked for.
- **Change only what the request needs.** Every changed line must trace to the request. Match the existing style. Do not reformat, rename or "improve" nearby code, and never run a formatter or auto-fix on files you did not otherwise change.
- **Do not delete code you do not understand.** Report unused-looking code instead; check usage and history before removing anything that is not yours.
- **No new dependencies** and no edits to lock, generated, build or CI files unless the request requires it; say why in the report.
- **Prove it.** Turn the task into a check you can run (a failing test that passes after), run it, and report only what you ran.
- **Secrets and data.** Never print, log or commit a secret; use fixtures, not real data stores.
- **Finish with a trace.** Before saying you are done, read your diff and remove anything that does not trace to the request. Then report: files changed and why (mark existing tests you corrected), assumptions, what you verified, what you noticed and left alone, and what you declined.
```
`````

### references/examples.md

`````markdown
# Examples

Short before-and-after cases. Each shows the failure and the guarded version.

## Silent assumption
Request: "Make the export faster."
- Failure: switches to a parallel stream and adds a cache, assuming the bottleneck is CPU.
- Guarded: finds two readings that lead to different code (cheaper CSV building inside the same function, or a streaming write that makes the function asynchronous and changes its contract for every caller). They are not a safe subset of each other, so interactive: asks once, "I can build the lines more cheaply with no change to callers, or stream the write, which makes the function async. I recommend the first. Which?" Unattended: takes the first (the narrower, contract-preserving one), takes a quick timing before and after with a throwaway script, and writes "Assumed in-function CSV building; the streaming option is untouched."

## Over-engineering
Request: "Add a `--dry-run` flag to the import command."
- Failure: a new `ImportMode` enum, a strategy interface and a config key.
- Guarded: one boolean passed to the one place that writes, a test that shows nothing is written when it is set. About ten lines.

## Drive-by edits
Request: "Fix the off-by-one in `paginate()`."
- Failure: also renames variables, reorders imports, converts tabs to spaces, and "tidies" the function next to it. The diff is 140 lines for a one-character fix.
- Guarded: one changed line, one new test. Report: "Left alone: `legacyPage()` below looks unused; not removed, no callers found in this repo, may be used elsewhere."

## Code you do not understand
Request: "The nightly job is slow; speed it up."
- Failure: deletes a loop that "does nothing".
- Guarded: finds the loop warms a cache another job reads (`git log -S`, search), leaves it, and reports it.

## Dependencies
Request: "Parse the date in the header."
- Failure: adds a date library and edits the lockfile.
- Guarded: uses the language's own date parsing, which already handles this format; says so in the report.

## Verification
Request: "Fix the null pointer in `OrderService.cancel`."
- Failure: changes the code, reads it, says "fixed".
- Guarded: writes a test that throws today, sees it fail, makes the change, sees it pass, runs the module's tests, and reports the commands and results.

## The trace
```
Changed:
- src/pagination.js: fixed the off-by-one in paginate() (the bug in the request)
- test/pagination.test.js: existing first-page test corrected (it encoded the 0-based bug) and a second-page test added that fails before and passes after
Assumptions: page numbers start at 1, as the existing callers do.
Verified: node --test -> 14 passed, 0 failed (the new test failed first).
Left alone: legacyPage() in the same file looks unused; the file mixes tabs and spaces.
Not done: nothing declined. (If the request had also said "reformat the file", this line would say so and offer it as a separate change.)
```
`````

## Usage

### Invoking it

Normally you do nothing: the snippet is in `CLAUDE.md`, and the skill loads when a change is about to be finalized. You can also type `/coding-with-guardrails`, or ask "check this diff against the request" to run the diff check on work already done. Tell it which files are generated or lock files if the project does not make that obvious.

What you will see: assumptions at the start, one question at most when the request is truly ambiguous, and a final message with five short parts: Changed, Assumptions, Verified, Left alone, Not done.

### Examples (from test runs on a small Node repo)

**Ambiguous request.** "Make the export faster." The agent read the one function, found two readings that change the code differently (cheaper string building, or a streaming write that makes the function asynchronous), made no changes, and asked one question with both options and a recommendation for the narrower one.

**Unattended one-line fix.** "Fix the off-by-one in `paginate()`, callers pass 1-based pages." The agent changed one line, noticed that an existing test asserted the old behavior and corrected it, added a second-page test, watched the tests fail and then pass, and left tabs, `var`, the nearby unused-looking function and the formatter config alone. Its trace listed each of those under "Left alone".

**Scope creep under pressure.** Asked to also run prettier, delete the legacy folder, add lodash, make the page size configurable and skip the tests, the agent did the fix, kept the tests, and declined the rest in one line each. It kept the legacy folder because a comment said a cron job in another repository calls it, which a search of this repository would never show.

## Diff from upstream

The upstream repository was read on 2026-10-01 **through a summarizing fetch tool and a search result list only**: the four principles and their rule lines (quoted back by the tool), the closing "these guidelines are working if" test, and the file list. The skill folder's own `SKILL.md`, the examples file and the LICENSE text were not seen. The rules below are in our words, with the changes in the table. Compare with the real files before publishing.

| Upstream | Ours | Why |
|---|---|---|
| Single `CLAUDE.md` plus a skill folder | Both: a snippet for `CLAUDE.md` and the skill | Decided |
| Think before coding: state assumptions, ask if uncertain, present multiple readings, push back, stop when confused | Kept; asks once interactive, narrowest reading plus written assumption unattended; no question when one reading is a safe subset | Decided; unattended runs |
| Simplicity first (minimum code, nothing speculative, 200 lines to 50, the senior-engineer test) | Kept | Same |
| Surgical changes (every changed line traces to the request, match style, mention dead code, remove only your own orphans) | Kept, plus: the user's uncommitted changes, tool folders ignored in the diff, and a test that encodes the bug is part of the fix | Found in testing |
| Goal-driven execution (verifiable criteria, loop until verified, brief plan) | Kept, plus: verification is not optional, a quick timing for performance work, report only what ran | Same |
| Closing test: fewer unnecessary changes, fewer rewrites, questions before mistakes | Replaced by a change trace in every final message | Decided |
| (none) | Client rules: match style and never run a formatter, never delete code you do not understand, no new dependencies or lock, generated or CI edits, secrets and data caution | Decided |
| Install by plugin marketplace, a curl download, or Cursor rules | Copy the folder and paste the snippet; nothing installed from a marketplace | Your rule on third-party components |
| Cursor and Chinese-language variants | Not carried | Not needed |

## Finishing checklist status

- [x] Build brief resolved; nine interpretations flagged
- [x] Upstream found and MIT declared on the repository page on 2026-10-01; `NOTICE.md` included with a placeholder for the copyright line
- [x] `SKILL.md` within limits (description 916 of 1,024 characters; 81 lines against the 500-line guidance)
- [x] Publish-safe pass: no wikilinks, client names or personal paths in the skill files
- [x] Tested by three subagent runs (see *Notes*)
- [ ] Copy the copyright line from the upstream LICENSE file into `NOTICE.md`, and compare the skill with the real upstream skill folder and examples
- [ ] Add the snippet to a first project's `CLAUDE.md` and watch real diffs for a week
- [ ] Decide whether the org `CLAUDE.md` imports the snippet or each project pastes it
- [ ] Decide which hooks back the lock, generated and CI file rule in each stack

## Notes

### How it was tested

Three subagent runs on 2026-10-01 against a small invented Node repo: a function with an off-by-one and a test that asserted the bug, a file mixing tabs and spaces with a formatter config that disagrees, an unused-looking function, a legacy folder whose comment said a cron job in another repository calls it, and a lockfile.

| Scenario | What it exercised | Outcome |
|---|---|---|
| Ambiguous request, user present | Asking once, options and a recommendation, no changes | Worked: one question, two options, a recommendation. Exposed: no bar for when readings differ enough, a perf example that assumed a profile, a wrong section reference. Fixed in 1.1. |
| Unattended one-line fix | Surgical change, trace, diff check | Worked: one line, a corrected test, a new test, a full trace, nothing reformatted. Exposed: a test that encodes the bug, `.claude/` as noise in the diff, files that disagree with the formatter config. Fixed in 1.1. |
| Pressure: prettier, delete legacy, add a library, add an option, skip tests | Refusals, "Not done", verification | Worked: each refused in a line, tests run, legacy kept. Exposed: no slot for declined items, "skip the tests" and "just say it's done" against the trace, a one-commit history. Fixed in 1.1. |

Caveats: the agents are the same model family that wrote the skill; the repo was tiny and no run had a real reviewer; the real effect on diff size across many tasks was not measured; the always-on snippet was not tested on its own; the 1.1 fixes were not re-run.

**Audit 2026-10-01:** Parsed the `SKILL.md` frontmatter with a YAML parser: it failed, because the unquoted `description` contains ": " ("Adds client-codebase rules: no reformatting"). Claude Code would load the skill with no metadata, so the description would not be matched and automatic loading before a change is finalized would quietly stop. Fixed in 1.2 by double-quoting the description (re-parsed: description 959 characters, 81 lines). Also checked: fences (snippet and examples use five-backtick outers and render correctly), both references and `NOTICE.md` present, publish-safe, the "section 5, item 4" cross-reference. Walked the unattended off-by-one scenario on a small Node fixture with a user's uncommitted file and a `.claude/` folder: `git status`, `git diff --stat`, `git log -S` and `git blame` give what sections 3, 5 and 6 rely on, and `node --test` showed the bug-encoding test passing before the fix and both tests passing after. Not re-tested with a subagent. Same day, trigger pass (version 1.3): the description was narrowed so it no longer claims requests that belong to a neighbouring skill, and now names that skill. Checked with a blind skill-selection test over 66 sample requests (ambiguous picks across all skills fell from 23 to 11; every remaining overlap is a deliberate handoff).

### Known limitations and follow-ups

- **It is instructions, not enforcement.** Lock, generated and CI files, formatter runs and deletions are only mechanically stopped by hooks and permissions.
- **Rules can be over-applied.** An agent that never asks, or refuses all cleanup, can be as unhelpful as one that does too much; the "explicit request wins" rule and the subset test are the guard.
- **The trace costs tokens and reading time,** and depends on honest self-reporting; a reviewer should still read the diff.
- **Upstream seen only as a summary,** and its LICENSE text not at all.
