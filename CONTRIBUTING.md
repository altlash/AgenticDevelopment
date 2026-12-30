# Contributing

Thanks for taking a look. Issues and pull requests are welcome: corrections, a trial of something here on your own project, a new component, a new stack variant.

## The most useful contribution: an evaluation report

A note only moves up a stage when there is evidence. If you try a component and tell us what happened, that is worth more than a new note. Open an issue, or add a note to `Evaluations/` using the format below. "It did not trigger" and "it got in the way" are as useful as "it helped".

```markdown
---
component: "[[Code Review Skill]]"
componentVersion: "0.1"
date: 2026-01-31
kind: real-use
tasks: 3
baseline: none
result: helped
task: What it was tried on, in a few words.
summary: One line on what happened.
tags:
  - type/agentic-eval
  - agentic-dev
---

## What was tried
Component and version, kind of project (no private names), model and surface.

## Method and result
What you did, what you saw, and whether you would keep using it.
```

- `kind` is one of `real-use`, `trigger-test`, `baseline-comparison`, `hook-review`, `seeded-defect`, `outside-feedback`.
- `tasks` is how many tasks or prompts the run covered.
- `baseline` is `none`, `without-component` or `previous-version`.
- `result` is `helped`, `neutral` or `hurt`.
- Name the file `YYYY-MM-DD <Component> eval - <kind>.md`.

## Proposing or changing a component

1. **Check what exists.** Search `Components/` for the idea first. A variant for another stack is a new note named `<Concept> - <Stack>`.
2. **Write one concept per note.** A component note has these frontmatter fields: `maturity`, `maturitySince`, `version`, `componentId`, `category`, `summary`, `updated`, and `tags` with `type/agentic-component` and `agentic-dev`. Add `language` for stack-specific notes, and `origin`, `upstream` and `license` for anything adapted. A stub also has `status: stub`.
3. **Use the usual sections.** A one-line summary callout, then *What it's for*, *Files* (or *Setup*), *Usage*, *Notes*, and a *Promotion log* at the bottom. Put the full definition in the note.
4. **Start at `idea`.** New notes begin at `idea` with `version: "0.1"`. Maintainers move notes between stages.
5. **Say what it was tested on.** Be honest, including "never run".

### Keep the folder self-contained and publishable

- Link only to other notes in this folder. No links out, and no `up` field.
- No employer, client or private project names. No personal paths, accounts or machine names. No secrets, tokens or real credentials, not even in examples; use obvious placeholders.
- Do not paste in upstream text you do not have the right to share. If you adapt something, record the source and its license in the note and add it to `NOTICE.md`. Only MIT, Apache-2.0 and similarly permissive sources can be adapted.
- Keep quotes short and attribute them.

## Note format

**Component notes** (`Components/`) carry these frontmatter fields: `maturity`, `maturitySince`, `version`, `componentId`, `category`, `related`, `summary`, `updated` and `tags` (`type/agentic-component`, `agentic-dev`). One component per note: what it is, when to reach for it, the files or setup, and how to use it.

- `category` is one of `agent`, `subagent`, `tool`, `mcp-server`, `skill`, `hook`, `slash-command`, `memory`, `permission`, `orchestration`, `context-management` or `scheduled-task`.
- `maturity` and `maturitySince` say where the note is and since when. `version` is a quoted string, `"0.1"` until the component is stable and `"1.0"` at promotion. It is separate from any `metadata.version` inside an embedded `SKILL.md`, which versions that file only.
- `componentId` is the name the component reports under in a usage log: a skill's or subagent's `name`, or a hook's script name. It is unique across all notes, and left out for stubs and playbooks.
- Skill notes add `status` (`stub` or `built`; a stub holds frontmatter and a **Build brief** so someone else can finish it), `phase` (`discovery`, `design`, `planning`, `implementation`, `testing`, `review`, `release`, `operations` or `cross-cutting`), `origin` (`new` or `adapt`), `wave` (suggested build order, 1 first), and `upstream` and `license` (where an adapted skill came from and under what terms; original skills say so). An adapted skill also gets a `## Diff from upstream` section that records every deliberate change.
- Hook notes may carry `status: stub` while they hold only a build brief. Built hooks need no `status`.
- Any component note can end with a `## TODO` section of `- [ ]` follow-ups.

**Filing.** The note that explains what a kind of component *is* (`Hook.md`, `Skill.md`) stays directly in `Components/`. Concrete instances live in a pluralized subfolder named after the category: `Components/Hooks/`, `Components/Skills/`, `Components/Subagents/`.

**Naming.** Skills are `<Concept> Skill` and hooks are `<Concept> Hook`. When a component's setup is tied to one language, ecosystem or tool, set `language` in the frontmatter and put the same value in the filename after a dash: `<Concept> Hook - Java`. Do this from the start, because renaming later breaks every link. If one language has more than one viable tool for the same concept, disambiguate with the tool's name in parentheses, for example `Format on Edit Hook - Java (google-java-format)`. A component that is language-agnostic keeps its plain name and has no `language` field. For multi-layer stacks, the layer is the suffix: `- TypeScript` for frontend and backend alike, `- React Native` for mobile only, `- Node` for the API only, and a tool's own name (`- GraphQL`, `- PostgreSQL`) when that tool is what the note is about.

**Writing.**
- Quote free-text frontmatter values.
- Write link targets with plain spaces only. A non-breaking space silently breaks a link.
- Every claim that comes from research links directly to its evidence at the point of the claim, not in a list at the bottom. A "supported" claim links to the page that says so. A "not supported" claim links to a page that says so or conspicuously omits the item, or says plainly that nothing was found after a stated search. Quote or closely paraphrase numbers such as limits and prices, and link their source. Say "not stated" when the docs are silent, and keep that apart from "checked, absent" and "not checked".
- Set `updated` to the date of the research pass and flag inline anything likely to drift, pricing above all.

**Overnight reports** (`Overnight Reports/`) are written by the script in the overnight playbook, not by hand. Their frontmatter is `date`, `project`, `branch`, `requirements`, `done`, `attention`, `needsYou` (counts), `summary` and `tags` (`type/overnight-report`, `agentic-dev`). A re-run for the same date overwrites the note, so add follow-ups below the generated body.

## How a note moves through the stages

Each move is one note at a time, with a dated line under *Promotion log* that says what justified it. The thresholds are starting points and may change.

**Idea to candidate**
1. The definition is complete and the build brief is resolved. A skill's `SKILL.md` has a valid name, a description of at most 1,024 characters, a body under 500 lines and references one level deep. A hook's script runs and fails safe, for example when `jq` is missing.
2. A publish-safe pass is clean: no employer or client names, no private project names, no personal paths or accounts, no secrets.
3. The license is settled: upstream text and attribution are present for adapted material.
4. The note says when the component should trigger and what it does not do.

**Candidate to incubating**
5. It is installed on a real project, with usage logging set up. Installing is what moves it; no run is needed first, because `incubating` is where it gets tested.

**Incubating to stable**
6. At least one real run in a fresh session on a real repository, with the outcome written in an evaluation note. Subagent-only testing does not count.
7. Usage: about 10 real uses across at least 2 projects over at least 3 weeks. A "use" is one session in which the component ran at least once.
8. Evaluation. A skill beats a no-skill baseline on at least 3 representative tasks and passes a trigger test of about 5 prompts that should fire it and 5 that should not. A hook has a reviewed fire and block log with its false positives understood, and adds under about 500 ms. A reviewer subagent catches seeded defects.
9. Stability: no behavior-changing edit across its most recent uses, and no open high-severity issue.
10. Outside feedback: at least one other person has used it and reported back, or a waiver is recorded in the promotion log.
11. Documentation covers when to use it, when not to, prerequisites, known limits and an honest "tested on" line.
12. It is released as version `"1.0"`.

A stable component with a regression goes back to `incubating`. An incubating component that is no longer installed on any project goes back to `candidate`. Anything unused for about 90 days, or superseded, becomes `retired`.

## Pull requests

Keep a pull request to one note or one idea. Say in the description what you tested and where. By contributing, you agree that your contribution is released under the MIT License in `LICENSE`.
