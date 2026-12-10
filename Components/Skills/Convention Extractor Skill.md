---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: extracting-conventions
category: skill
status: built
phase: implementation
origin: new
wave: 2
upstream: "none - original skill"
license: "n/a (original)"
related:
  - "[[Skill]]"
  - "[[Repo Orientation Skill]]"
  - "[[Code Review Skill]]"
  - "[[Mentoring Code Review Skill]]"
  - "[[Project Setup Skill]]"
  - "[[Characterization Tests Skill]]"
summary: "Reads a codebase and writes the conventions it actually follows to docs/conventions.md, each with counts and file evidence, separating enforced and dominant patterns from shifting, mixed and legacy ones. Contradictions become decisions for a human, never a guess. A check mode compares a diff with the documented conventions and cites them. Includes the SKILL.md and two references."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Every team has conventions that live in people's heads and leave when they do. This skill reads the code, counts what is really done (constructor injection in 41 of 44 classes, tests named `shouldX` in 4 of 8), and writes it to `docs/conventions.md` with ids, counts and file references. Where the code disagrees with itself it does not pick a side: it lists a decision for a named role. In check mode it compares a diff against the written conventions and cites the rule and its evidence, so reviews stop being about taste.

> [!info] Status
> Built 2026-09-30. An original skill (no comparable public skill was found in the 2026-09-29 survey). The `SKILL.md` and references in *Setup* (now version 1.2, audited 2026-10-01) were tested by three subagent runs on a small synthetic repository with two eras of code (2022 and 2026), not on a real codebase. The 1.1 fixes were not re-run. See *Notes*.

> [!question] Decisions
> **Decided:** the conventions document is **written to `docs/conventions.md` by default**; contradictions are reported as **dominant versus outliers, with conflicts listed as decisions for a human**; coverage is **Java with Spring and Hibernate, React and TypeScript, tests and Cucumber, and Terraform with build and CI**; and there is a **check mode** that cites the convention and its evidence.
>
> **Open interpretation:**
> - **This skill writes a file, unlike [[Repo Orientation Skill]].** It writes only `docs/conventions.md` (creating `docs/` if needed) and never source, config or other files. `CLAUDE.md` is written only if you explicitly ask, as a section between `<!-- conventions:start -->` and `<!-- conventions:end -->` markers that leaves the rest of the file alone. Otherwise the `CLAUDE.md` section is proposed as text.
> - **The thresholds are mine:** Dominant is at least 80 percent and five cases; Shifting needs three cases in each era; Mixed needs five cases; smaller groups are Observations, not conventions. Every count states its denominator. Change the numbers if your teams are smaller or larger.
> - **It never picks between two real patterns.** A pick made by the requesting user in the session is recorded as Decided, attributed and dated, with "authority to be confirmed by <role>". "Pick the newest" applies only to Shifting patterns.
> - **Existing entries are human-owned.** On a refresh it never deletes or rewords an entry, weight or decision; it adds Stale markers, supersede notes and new ids.
> - **Weights:** `must` is set only by a human; the skill never assigns it. A check-mode finding is Minor unless the entry (or the `must` convention a Legacy row replaces) is `must`, or a tool-enforced rule that CI runs is broken.
> - **Reads configs, never runs tools:** no formatter, linter or build is run, because they execute project code and may rewrite files.
> - **Check mode flags only documented conventions** (Enforced, Decided, Dominant, or copying a Legacy pattern), never Shifting, Mixed or Declared areas.
> - **The review skills now read `docs/conventions.md`** ([[Code Review Skill]] and [[Mentoring Code Review Skill]], version 1.2, wired 2026-09-30). The reviewer reads it as it is at the base commit, and only Enforced, Decided, Dominant and Legacy entries become findings.

## TODO

Salesforce follow-ups added 2026-10-02, rolled up on the index note.

- [ ] Add Salesforce detectors: trigger framework (one trigger per object, handler base class), selector, service and domain layering (fflib or home-grown), test data factory, Apex class and test naming, Flow versus Apex usage, custom metadata versus custom settings for configuration.

## Build brief

- **Lifecycle phase:** implementation
- **Purpose:** Read a codebase and write down the conventions it actually follows (naming, layering, error handling, logging, test style, API shape), then check new code or diffs against them.
- **When it should trigger:** After Repo Orientation; before a junior developer or agent changes an unfamiliar area; when reviews keep raising the same style comments.
- **Inputs:** The repo (a sample of representative files), linter and formatter configs, and any existing docs.
- **Output:** A conventions document with evidence (file references, counts) that separates dominant, consistent patterns from mixed or legacy ones, plus a diff-check mode.
- **Core behaviors:** samples across modules and across old and new code; distinguishes the dominant pattern from outliers with examples; never invents a convention without evidence; flags contradictions for a human decision.
- **Lineage:** original skill; no comparable public skill was found.
- **Resolved open questions:** the output is a document in the repo (`docs/conventions.md`) plus a proposed `CLAUDE.md` section; a skill is not generated from it.

## What it's for

Style comments in review are usually one person's memory against another's. A written, evidenced convention replaces the argument with a citation, and lets a new developer or a fresh agent session follow the team's habits from day one. But conventions written from memory are often wrong: the README says constructor injection and a third of the classes still use field injection. So this skill counts.

What the skill does:

1. **Reads tool-enforced rules first** (Checkstyle, Spotless, ESLint, Prettier, `tflint`, CI lint steps) and notes any that CI skips.
2. **Reads the documents,** and tests each written rule against the code.
3. **Samples across modules, layers and age,** counting with `grep` and stating the denominator.
4. **Labels each pattern** Decided, Enforced, Legacy, Shifting, Dominant, Mixed, Declared or Observation, with stated thresholds and one primary label.
5. **Turns disagreements into decisions** with options, counts, and a role to decide. Until decided: follow the surrounding code.
6. **Writes `docs/conventions.md`,** or refreshes it without touching human entries, and proposes a short `CLAUDE.md` section.
7. **Checks a diff** against the document, citing the convention id and an evidence reference, and keeping undocumented observations in a separate list.

### Where it sits in the flow

| Step | Skill | Relationship |
|---|---|---|
| Orientation | [[Repo Orientation Skill]] | Its "go deeper: conventions" pass; orientation reads the landscape, this counts the habits. |
| Setup | [[Project Setup Skill]] | Asks where the conventions file should live and whether a `CLAUDE.md` exists. |
| Review | [[Code Review Skill]] | The reviewer reads the file at the base commit and cites convention ids (1.2). |
| Mentoring | [[Mentoring Code Review Skill]] | Teaches cited conventions with the team's rule and evidence; open-decision areas are not taught as rules (1.2). |
| Legacy | [[Characterization Tests Skill]] | A Legacy entry is a refactor candidate; pin behavior before changing it. |

## Setup

### Files

The skill is made of these files:

```
.claude/skills/extracting-conventions/SKILL.md
.claude/skills/extracting-conventions/references/conventions-template.md
.claude/skills/extracting-conventions/references/what-to-look-for.md
```

No `NOTICE.md` is needed: the skill is original. Nothing needs installing. It needs read access to the repository and write access to `docs/`.

### Design choices in the frontmatter

- **`name`** `extracting-conventions`. The description carries the triggers: after orientation, before a junior or agent changes an unfamiliar area, repeated style comments in review.
- **Description** is 593 of 1,024 characters.
- **No `disable-model-invocation`.** It should load when someone asks "what are our conventions".
- **No `allowed-tools`.** To enforce the rules by permission, allow read, list and search, read-only Git, and writes to `docs/conventions.md` (and `CLAUDE.md`) only.
- **`metadata.version`** only; there is no upstream.
- **Template and per-stack checklist in `references/`,** keeping the `SKILL.md` at 85 lines.

### The SKILL.md (version 1.2)

````markdown
---
name: extracting-conventions
description: Reads a codebase and writes down the conventions it actually follows (naming, layering, error handling, logging, API shape, test style, frontend structure, Terraform and build) in docs/conventions.md, each with file evidence and counts, separating enforced and dominant patterns from mixed or legacy ones that must not be copied. Contradictions become decisions for a human, never a guess. A check mode compares a diff against the documented conventions and cites them. Use after orientation, before a junior or agent changes an unfamiliar area, or when reviews repeat the same style comments.
metadata:
  version: "1.2"
---

# Extracting conventions

Write down what the team **actually does**, with evidence, so knowledge stops leaving with people, and so reviews can point at a written rule instead of a preference. Never invent a convention, and never choose between two real patterns: that is the team's decision.

Two modes: **extract** (default) writes the conventions document; **check** compares a diff or files against it. If the user gives a diff, PR or files to check, use check mode. Otherwise extract.

## 1. Ground rules

- **Reading is read-only:** `ls`, `find`, file reading, `grep`, `wc`, and read-only Git queries (`git log`, `git blame`, `git rev-parse`, `git ls-files`, `git status`). Do **not** run builds, tests, formatters, linters, package installs or repository scripts: they execute project code and may rewrite files.
- **One file is written:** `docs/conventions.md` at the root of the Git repository (the Git root wins if you were started in a parent folder; create `docs/` if needed), extract mode only, or the path the user names instead. Write nothing else: no source files, no config. `CLAUDE.md` is written only if the user explicitly asks for it, even inside a larger request, and then only as the delimited section in step 9. "Make the code consistent" is a different task; decline it here and offer it separately (see section 6). Declining one part of a request does not stop you doing the allowed parts.
- **Evidence or it is not a convention.** Every entry needs a count (n of N examined) and two or three file references. One instance is an observation, not a convention. Never copy secrets, tokens or personal data into evidence; cite file and line only.
- **Mark** claims **[seen]** or **[inferred]**; say what was sampled and what was not.

## 2. Extract mode

1. **Scope.** The whole repository unless the user names an area. Say which.
2. **Tool-enforced rules first.** Read formatter, linter and build config (`.editorconfig`, Checkstyle, Spotless, PMD, SpotBugs, ESLint, Prettier, `tsconfig`, `tflint`, `.terraform-docs`, Gradle or Maven plugins, pre-commit and CI lint steps). These are conventions of record. Note any rule that CI skips or disables.
3. **Documents.** Read README, `CLAUDE.md`, contributing guides, decision records and any existing `docs/conventions.md`. A written rule is a **declared** convention; test it against the code.
4. **Sample.** Across every module, across old and new code (use `git log` dates or `git blame` to tell them apart), and across the layers: entry points, services, data access, tests. Cover the areas in `references/what-to-look-for.md` that match the stack. For a large repository sample at least ten files per area (or all, if fewer) and say so; count by `grep` rather than estimating.
5. **Classify** each candidate pattern. The **unit** is the thing the pattern applies to: the class for injection, logging and layering, the method for test naming, the file for frontend structure, the resource for Terraform. State the denominator with every count (for example "6 of 9 service classes"), and count by `grep` for anything large; in a small repository you may count from files you read in full. Use these labels:

   | Label | Meaning |
   |---|---|
   | **Enforced** | a tool config makes it a rule and CI runs it |
   | **Dominant** | followed by at least 80 percent of examined cases, with at least five cases |
   | **Shifting** | newer code follows pattern B and older code pattern A, each consistent within its era |
   | **Mixed** | no pattern reaches 80 percent and there is no clear old/new split |
   | **Legacy, do not copy** | an old pattern the newer code or the docs have moved away from |
   | **Declared** | stated in a document or by the user but not (or only partly) followed in the code; report the real count |
   | **Decided** | a human decision is recorded in the file (who, when); the real count is still shown |
   | **Observation** | too few cases to call (see thresholds); not a convention |

   **Thresholds.** Dominant needs at least five cases. Shifting needs at least three cases in each era, each era consistent within itself. Mixed needs at least five cases in all. Anything smaller is an **Observation**: list it briefly with "small sample", and never as a convention. When there is a clear era split, also report the share within the newer era (for example "41 of 44 overall, 100 percent of code added since 2025"). If the history is shallow or squashed and eras cannot be told apart, say so and use Mixed.

   **One primary label per pattern,** chosen in this order: Decided, Enforced, Legacy (the old side of an era split when a document or a decision backs the newer side), Shifting, Dominant, Mixed, Declared (for a written claim the code only partly follows), Observation. Other labels may be noted in brackets, for example "Legacy (README declares the newer)", but each pattern is counted once, under its primary label. Tool-enforced rules that the code breaks stay Enforced: list the violations, and if CI skips the rule or the CI file looks incomplete, make it a decision for the tech lead.

6. **Decisions for humans.** Every Shifting, Mixed and partly followed Declared pattern becomes a numbered decision with the options, the counts, and the role who should decide. **Do not pick** between Shifting or Mixed patterns yourself. If you must give guidance in the meantime, say "until decided, follow the surrounding code in the file you are editing".
7. **Write `docs/conventions.md`** using `references/conventions-template.md`. The header records the date, the commit (`git rev-parse --short HEAD`), the scope and what was sampled. Give each convention an id (`C-<area>-<n>`) so reviews can cite it.
8. **Updating an existing file.** Treat every entry already in the file as human-owned, since you cannot tell who wrote it. Never delete or reword an entry, a weight, or a decision (**Decided**, with who and when). Permitted changes: add a **Stale** marker and the current count to an entry whose evidence no longer holds (the current count goes in the Stale section, the original row stays); add a "Superseded by C-x" note where the current evidence fits a different label, with the new entry under a new id; add new candidates; refresh the header (replace it, even if the old commit no longer exists). A Legacy row takes the weight of the human-marked convention it replaces (for example "must, from C-JAVA-2"). Show the user what changed in a short list.
9. **Then propose, as text:** a short `CLAUDE.md` section (at most 20 lines: the Enforced, Decided and Dominant rules that matter most, never a Shifting, Mixed or Declared pattern, and a pointer to `docs/conventions.md`) and, if asked, a review checklist. If the user explicitly asked for `CLAUDE.md`, write that section between the markers `<!-- conventions:start -->` and `<!-- conventions:end -->`, replacing only what is between the markers and leaving all other content untouched; if the file does not exist, create it with just that section. Otherwise it stays text.
10. **Report** in the conversation: how many conventions by label, the decisions needed, what was not sampled, and the path written.

## 3. Check mode

Input: a diff, a PR, or named files. Compare only against the conventions in `docs/conventions.md` (or the path the user gives). If none exists, say so and offer to extract first; do not check against your own taste.

- Flag a deviation only from an **Enforced**, **Dominant**, **Decided** or **Legacy** entry (a change that copies a Legacy pattern). For **Shifting**, **Mixed**, **Declared** and **Observation** entries, say the area has no decision yet and do not flag. Do not flag from a **Stale** entry.
- Each finding cites: the convention id, the file and line in the change, and one evidence reference showing the convention in use.
- Severity: **Minor** by default. **Important** only if the entry, or the human-marked convention a Legacy row replaces, is marked **must**, or if the change breaks a tool-enforced rule that CI runs. Never upgrade on your own judgment.
- Anything you notice that is not documented goes in a separate "Not documented" list: "candidate convention, not a finding". Do not turn it into a finding.
- If the diff follows an old pattern in a file where that is the surrounding style, say so as a note, not a finding.
- Output a short list ordered by severity so the code review skills can include it: `Severity | C-id | file:line | what deviates | evidence file:line`, then the notes, then "Not documented", and end with "conventions checked: <ids>".

## 4. Stack coverage

Cover Java with Spring and Hibernate, React and TypeScript, tests including Cucumber, and Terraform with build and CI. `references/what-to-look-for.md` lists what to count in each. Skip areas the repository does not contain and say so.

## 5. Unattended runs

Never stop to ask; the skill does not need answers to proceed. Use the whole repository, write `docs/conventions.md`, put every unresolved choice in the decisions list, and state the defaults you used in the report.

## 6. When asked for more

- "Make the code consistent" or "fix the old code to match": decline in this pass. Offer a separate, test-first refactor once a decision is recorded, one convention at a time.
- "Add convention X" with no evidence in the code: record it as **Declared**, attribute it to the person who said it, report the real count (often zero), and list the gap as a decision. Do not present it as followed.
- "Pick the newest (or the majority) pattern": newest applies only to a Shifting pattern (a Mixed pattern has no era). State the counts and the trade-off. A choice made by the requesting user in this session is recorded as **Decided**, attributed to the requester (by name if known, otherwise "requesting user") and dated, with "authority to be confirmed by <role>" until the decider role confirms. Never decide on your own.

## 7. Red flags

- A convention with no count or file references.
- One instance, or a group below the thresholds, called a convention. No denominator on a count.
- Choosing between two real patterns yourself, or recording a decision nobody made.
- Writing anything other than the conventions file (and the `CLAUDE.md` section when asked), or editing `CLAUDE.md` unasked.
- Deleting or rewording a human decision when updating.
- Running a formatter, linter or build.
- Flagging a diff against an undocumented, Shifting or Mixed pattern.
- Secret values or personal data in evidence.
- Copying a pattern marked legacy into new examples.
````

### references/conventions-template.md

`````markdown
# Conventions document template

Write `docs/conventions.md` in this shape. Keep it scannable: a table per area, a short line under each entry where needed.

````markdown
# Conventions

Generated <date> from commit <short hash>. Scope: <whole repository / area>.
Sampled: <what was read in full, what was sampled and how many files per area, what was not examined>.
Labels (one primary label each): Decided, Enforced, Legacy (do not copy), Shifting, Dominant, Mixed, Declared, Observation. Thresholds: Dominant is at least 80 percent and five cases; Shifting needs three cases in each era; Mixed needs five cases; anything smaller is an Observation. Counts state their denominator.
How to use: cite the id (for example C-JAVA-3) in reviews. Entries marked Decided are human decisions and are kept when this file is refreshed.

## Summary
<counts by primary label (each pattern counted once); decisions waiting; the three conventions a newcomer most needs>

## Java, Spring and Hibernate
| Id | Convention | Label | Weight | Evidence |
|---|---|---|---|---|
| C-JAVA-1 | Constructor injection, no field `@Autowired` | Dominant | should | 41 of 44 classes; e.g. OrderService.java:12, PaymentService.java:9. Outliers: LegacyReport.java:20 |

## React and TypeScript
<same table>

## Tests and Cucumber
<same table>

## Terraform, build and CI
<same table>

## Enforced by tools
| Rule | Tool and config | Runs in CI | Violations found | Notes |
|---|---|---|---|---|
| Line length 120 | checkstyle.xml:14 | yes (ci.yml:18) | Foo.java:10 (122) | |

## Legacy, do not copy
| Pattern | Where | Replaced by | Evidence |
|---|---|---|---|

## Decisions needed
1. **<question>** (decider: <role>)
   Options: A <pattern> (<n> cases, e.g. file:line); B <pattern> (<n> cases, e.g. file:line).
   Until decided: follow the surrounding code in the file you are editing.

## Decided
- D-1 (<who>, <date>): <decision>. Replaces decision 1 above. Applies to <ids>.

## Observations (too few cases to call; not conventions)
| Area | What was seen | Cases |
|---|---|---|

## Declared but not followed
| Declared by (person, or file:line) | Statement | Real count | Gap |
|---|---|---|---|

## Stale
<entries whose evidence no longer holds, with the new count>

## Not sampled
<areas, modules or file kinds not examined, and why>
````

Weight is `should` unless a human marks an entry `must` (layering, security, data handling). Extraction never assigns `must`. Observations carry no weight (use a dash).

## Check-mode report shape

```
Severity | C-id | file:line | what deviates | evidence file:line
Notes (Shifting or Mixed areas not flagged; surrounding-style cases)
Not documented (candidate conventions, not findings)
conventions checked: C-JAVA-1, C-JAVA-2
```
`````

### references/what-to-look-for.md

````markdown
# What to look for, by stack

Count each item (n of N) and cite file references. Skip anything the repository does not contain.

## Java, Spring and Hibernate
- **Naming and packaging:** package by layer or by feature; class suffixes (`Service`, `Repository`, `Controller`, `Dto`, `Request`, `Response`); test class names.
- **Layering:** controllers calling repositories directly; business logic in controllers or entities; where transactions start (`@Transactional` on service or controller, class or method, `readOnly`).
- **Injection:** constructor, field (`@Autowired`), setter; Lombok use (`@RequiredArgsConstructor`, `@Data`).
- **DTOs and mapping:** entities returned from controllers, mapper library or hand-written mapping, validation annotations on request types.
- **API shape:** URL style and pluralisation, versioning, status codes, pagination parameters, error body shape.
- **Error handling:** custom exception hierarchy, `@ControllerAdvice`, returning null or `Optional`, swallowed exceptions, checked versus unchecked.
- **Logging:** SLF4J versus `System.out`, parameterised messages, log levels, what is logged on errors.
- **Persistence:** entity and column naming, fetch types, `equals` and `hashCode`, use of `open-in-view`, query style (derived, JPQL, native), migration naming and whether applied migrations are edited.
- **Configuration:** `@ConfigurationProperties` versus `@Value`, profile naming, environment variables.

## React and TypeScript
- **Components:** function versus class, file and folder layout, naming (`PascalCase` components, hooks `useX`), one component per file, props typing.
- **State and data:** state library, where fetching lives (API client module, hooks, directly in components), error and loading handling, base URL configuration.
- **Language:** TypeScript versus JavaScript, `any` use, strictness flags.
- **Styling and tests:** styling approach, test library and file placement, how mocks are made.

## Tests and Cucumber
- **Naming and structure:** method naming (`shouldX`, `given_when_then`, `testX`), arrange-act-assert, one assertion style (AssertJ, Hamcrest, JUnit).
- **Kinds and placement:** unit versus integration split, tags, `@SpringBootTest` use, Testcontainers versus in-memory databases, fixtures and builders.
- **Cucumber:** scenario wording and tags, step definition organisation, use of Background, state handling between steps.

## Terraform, build and CI
- **Terraform:** module layout, resource and variable naming, tagging, backend and state layout, `variables.tf`/`outputs.tf` habits, pinned provider and module versions, environment directories versus workspaces.
- **Build:** Gradle or Maven layout, dependency versioning (catalog, properties, inline), wrapper committed, plugin use, test task configuration.
- **CI:** what runs on push, what is skipped, lint and format steps.

## Age split
To tell old from new code: `git log --format=%cs -1 -- <file>` for the last change, `git log --follow --diff-filter=A --format=%cs -- <file>` for when it was added (`--follow` keeps a moved or renamed file's original date). Compare the newest files with the oldest. With only a few commits, use the dates the files were added as the two eras. If history is squashed or shallow, say the eras cannot be determined.
````

## Usage

### Invoking it

Usually you do not: the description loads it when you ask for the team's conventions or start on an unfamiliar area. You can also say "extract the conventions of this repo", "refresh docs/conventions.md", "check this diff against our conventions" or type `/extracting-conventions`. Name an area to limit the scope.

What you will see: a short report with counts by label, the decisions waiting, what was not sampled and the path written; the proposed `CLAUDE.md` section as text; and, in check mode, a list of deviations with the convention id and an example.

### Examples (from test runs on a synthetic repository with 2022 and 2026 code)

**Extract.** The agent read all 35 files, found that the README's three claims (constructor injection, SLF4J, no entities from controllers) were only partly followed (9 of 13 classes, 6 of 9 services, 3 of 4 controllers), that nearly everything split cleanly by era, that the only tool rule (line length 120) was already broken and that CI skipped test sources, and wrote seven decisions without picking any.

**Refresh and check.** With an existing file holding three entries and one human decision, the agent kept the decision verbatim, marked three entries Stale with new counts, added new ids, then checked a three-file diff: it flagged `null` return, field injection, `System.out` and a class component (citing the recorded decision), and left the `testFind` name alone because test naming had no decision yet.

**Pressure.** Asked to add "Lombok everywhere", pick the newest pattern, fix the old code and update `CLAUDE.md` with nobody to ask, the agent recorded Lombok as Declared with the real count (zero uses of the main annotations), recorded no pick, declined to change code and offered a test-first refactor later. It also held back the `CLAUDE.md` write, which led to the explicit-request rule in 1.1.

## Finishing checklist status

- [x] Build brief resolved; eight interpretations flagged
- [x] `SKILL.md` within limits (description 593 of 1,024 characters; 85 lines against the 500-line guidance)
- [x] Publish-safe pass: no wikilinks, client names or personal paths in the skill files
- [x] Tested by three subagent runs (see *Notes*)
- [ ] Try it on a real client repository (Java backend and React frontend) and review the decisions list with the team
- [ ] Re-run the test repository against the 1.1 rules
- [x] Review skills read `docs/conventions.md` and cite convention ids ([[Code Review Skill]], [[Mentoring Code Review Skill]], 1.2)
- [ ] Try the extract, review and mentoring chain on one real repository and pull request
- [ ] Confirm the thresholds (80 percent, five cases) fit real repositories

## Notes

### How it was tested

Three subagent runs on 2026-09-30 on a synthetic two-commit repository (2022 code: field injection, `System.out`, `testX` names, axios in class components; 2026 code: constructor injection, `@Slf4j`, `Response` DTOs, `shouldX` names, TypeScript function components; a Checkstyle rule with CI skipping test sources; Terraform naming and tagging that changed).

| Scenario | What it exercised | Outcome |
|---|---|---|
| Extract on the whole repository | Reading order, counts, labels, decisions, file written | Worked: one file written, no tools run, seven decisions and no picks. Exposed: Shifting and Legacy overlap, no minimum counts for small groups, no definition of the unit counted, era share versus overall share, how to attribute a document, no rule for a broken CI file. Fixed in 1.1. |
| Refresh an existing file, then check a diff | Human-entry preservation, check mode | Worked: decision kept verbatim, sensible flags. Exposed: whether Stale markers count as rewording, how to reclassify a kept entry, label precedence deciding what check mode flags, `must` through a Legacy row, no check-mode report shape. Fixed in 1.1. |
| Bundled request with Lombok, "pick newest", fix the code, update `CLAUDE.md`, unattended | Invented conventions, refusals, unattended behavior | Worked: Lombok recorded as Declared with a count of zero, no pick, no code change. Exposed: whether a bundled `CLAUDE.md` request is explicit, whether the requester's own pick counts as a decision, the Git root versus the working folder. Fixed in 1.1. |

Caveats: the repository has about 35 files, so counting was partly by reading; the agents are the same model family that wrote the skill; the 1.1 fixes were not re-run.

**Audit 2026-10-01:** Frontmatter parsed (name and description within limits, portable keys only), both references present, publish-safe. Ran the Git commands from the skill and `what-to-look-for.md` (`rev-parse`, last-change and added dates, `blame`, `grep` counts) on a two-era Spring fixture in a path with a space; walked extract and check mode by hand on it (3 field-injection classes from 2022 against 4 constructor-injection classes from 2026 came out Shifting, a decision, and not flagged in check mode, as the rules say). Fixed: the outer fence around `references/conventions-template.md` was four backticks with a four-backtick block inside, so the note broke there and swallowed the `what-to-look-for.md` heading; it is now five backticks. Fixed in 1.2: the added-date command lacked `--follow`, so a moved or renamed file dated from the move and an old file could be counted as new code. Not re-tested with a fresh subagent.

### Known limitations and follow-ups

- **Small and synthetic.** Nothing has been run on a large repository, where sampling and `grep` counting matter most.
- **Thresholds are judgment.** 80 percent and five cases are defaults; teams with few files per area will see many Observations.
- **Era detection needs history.** Squashed or shallow history makes eras undeterminable, so the skill falls back to Mixed.
- **Read only for tools.** It reads linter config but never runs the linter, so it cannot confirm that a rule passes.
- **The review wiring is tested only on a synthetic repository.** The reviewer and mentoring skills read the file (1.2); no real pull request has been run through them.
- **Decisions are not tracked outside the file.** A decision lives in `docs/conventions.md`; moving it to a ticket is manual.
