---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: orienting-in-a-codebase
category: skill
status: built
phase: implementation
origin: new
wave: 2
upstream: "none - original skill"
license: "n/a (original)"
related:
  - "[[Skill]]"
  - "[[Convention Extractor Skill]]"
  - "[[Modernization Planner Skill]]"
  - "[[Characterization Tests Skill]]"
  - "[[Project Setup Skill]]"
  - "[[Incident Triage and Runbook Skill]]"
summary: "Builds a one-to-two-page, read-only map of an unfamiliar codebase: layout, stack, entry points, data and external systems, build/test/run commands with their source and status, hotspots, cross-repo contract points, questions for humans, a go-deeper menu and a proposed CLAUDE.md. Nothing is run and nothing is written unless asked. Includes the SKILL.md and two references."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> At the start of an engagement or in a repository you have not seen, this skill reads the code and produces a map a newcomer can trust in ten minutes: what the system is, how it is laid out, what it talks to, how to build, test and run it, where the risk is, and which questions only a person can answer. It never runs the build, tests or repository scripts, writes nothing unless you ask for a named file, never reproduces a secret, and marks every claim as seen, inferred or absent.

> [!info] Status
> Built 2026-09-30. An original skill (no comparable public skill was found in the 2026-09-29 survey). The `SKILL.md` and references in *Setup* (now version 1.2, audited 2026-10-01) were tested by three subagent runs on a small synthetic Spring/Gradle backend and a React frontend with planted problems. The fixes from those runs were not re-run. See *Notes*.

> [!question] Decisions
> **Decided:** the map is **session only, nothing written**; the skill is **read and list only and never runs** anything; depth is **modules plus external systems**; size is **one to two pages with a "go deeper" menu**, and the **other repository of a pair is read only if its path is given**.
>
> **Open interpretation:**
> - **"Nothing written" has one exception:** if you explicitly ask in the session for a named file (for example `docs/orientation.md` or `CLAUDE.md`), the skill writes exactly that file and nothing else, inside the repository being oriented. Without that request the `CLAUDE.md` skeleton is text only.
> - **"Never run" is strict, including Gradle, Maven and npm,** because they execute project code. If you ask it to verify a command, it reads the script, says what it would do, flags anything destructive, and runs only that specific command after you confirm it in a reply. An unattended run never runs anything.
> - **Read-only Git queries count as reading** (`git log`, `shortlog`, `branch`, `remote -v`, `ls-files`), and contributors are reported as a count, never names.
> - **This reverses a line in the original stub,** which said the skill "verifies commands by running the build and tests when it is safe to". Commands are now marked unverified, stale, proposed or absent, never "working". Someone with a safe environment can run them and upgrade the status.
> - **Secrets** are reported by file and line only, without describing the value or judging whether it is live, plus a question to the owner about rotation.
> - **In a pair, the map is of the repository you named.** The other repository is read only for the contract (with mismatches typed) and for at most five "noticed" one-liners.

## TODO

Salesforce follow-ups added 2026-10-02, rolled up on the index note.

- [ ] Detect an SFDX project (`sfdx-project.json`) and hand org-side orientation to [[Org Orientation Skill - Salesforce]].
- [ ] In Java integration repos, list Salesforce as an external system in the map: objects used, APIs, auth flow, API version.

## Build brief

- **Lifecycle phase:** implementation
- **Purpose:** Quickly build an architecture-and-conventions map of an unfamiliar codebase: modules, entry points, data flow, how to build, test and run it, and where to look for what.
- **When it should trigger:** Start of a client engagement, first time in a repo, onboarding a developer, or starting a fresh agent session on unfamiliar code.
- **Inputs:** A repo checkout; optionally the README, CI config and any wiki; the other repository's path for a pair.
- **Output:** An orientation map in the conversation (structure, stack and versions, build/test/run commands with status, entry points, external systems, hotspots, contract points, unanswered questions), a go-deeper menu and a proposed `CLAUDE.md` skeleton.
- **Core behaviors:** reads build and config files first, then entry points; never runs anything; records only what was seen and labels inference and absence; ends with questions for the humans who know the system.
- **Lineage:** original skill; no comparable public skill was found.
- **Resolved open questions:** output is session only; dependency depth is internal modules plus external systems, no full library inventory.

## What it's for

A newcomer to a repository usually gets a stale README, a build command that may not work and a verbal tour. An agent starting fresh is worse off: it guesses. This skill replaces the guess with a short, evidence-backed map and an honest list of what is unknown.

What the skill does:

1. **Reads in a fixed order:** shape, documentation, build files, CI and deployment, configuration, entry points, data, tests, history.
2. **Maps modules and external systems,** not every library: databases, queues, APIs, cloud resources named in config or Terraform, and the main frameworks with versions.
3. **Marks every claim** as seen (with file), inferred, or absent, and gives every command a status (unverified, stale, proposed, absent).
4. **Notices what bites:** stale README against CI, a missing Gradle wrapper, a listener or job that may never be registered, a destructive script, a secret in source, a migration that the entity does not match.
5. **For a pair of repositories,** compares what the frontend calls with what the backend exposes and types each mismatch.
6. **Ends with** questions addressed to roles, a go-deeper menu, and a proposed `CLAUDE.md` with a "do not run" block.

### Where it sits in the flow

| Step | Skill | Relationship |
|---|---|---|
| First setup | [[Project Setup Skill]] | Setup asks the developer what the project is; this skill reads what it actually contains. |
| Conventions | [[Convention Extractor Skill]] | The "go deeper: conventions" pass. |
| Plan a migration | [[Modernization Planner Skill]] | Starts from this map. |
| Before changing code | [[Characterization Tests Skill]] | Uses the map to find the code worth pinning. |
| Production problem | [[Incident Triage and Runbook Skill]] | Orientation gives the landscape before triage. |
| Hotspots | [[Systematic Debugging Skill]], [[Code Review Skill]] | Hotspots and risks feed where to look. |

## Setup

### Files

The skill is made of these files:

```
.claude/skills/orienting-in-a-codebase/SKILL.md
.claude/skills/orienting-in-a-codebase/references/output-template.md
.claude/skills/orienting-in-a-codebase/references/stack-hints.md
```

No `NOTICE.md` is needed: the skill is original. Nothing needs installing; it only needs read access to the repository.

### Design choices in the frontmatter

- **`name`** `orienting-in-a-codebase`. The description carries the triggers: the start of an engagement, first time in a repository, onboarding, a fresh session on unfamiliar code.
- **Description** is 572 of 1,024 characters.
- **No `disable-model-invocation`.** It should load when someone says "I just joined this project".
- **No `allowed-tools`.** It needs only read tools; to enforce the read-only rule by permission, grant read, list and search only and deny shell commands other than those listed.
- **`metadata.version`** only; there is no upstream.
- **Stack details and the output template in `references/`,** keeping the `SKILL.md` at 63 lines.

### The SKILL.md (version 1.2)

````markdown
---
name: orienting-in-a-codebase
description: Builds a one-to-two-page map of an unfamiliar codebase by reading only - layout and modules, stack and versions, entry points, data and external systems, build, test and run commands with their source, hotspots, cross-repo contract points, unanswered questions - and proposes a CLAUDE.md skeleton. Every statement is marked seen or inferred. Never runs builds, tests or repository scripts and writes nothing unless asked. Use at the start of an engagement, the first time in a repository, when onboarding a developer, or at the start of a fresh session on unfamiliar code.
metadata:
  version: "1.2"
---

# Orienting in a codebase

Produce a map a newcomer can read in ten minutes and trust: what this system is, how it is laid out, how to build, test and run it, what it talks to, where the risk is, and what nobody has written down. You **read** the repository; you do not run it.

## 1. Ground rules

- **Read-only.** Use only commands that read: `ls`, `find`, `cat`/file reading, `grep`, `wc`, and read-only Git queries (`git log`, `git shortlog`, `git branch`, `git remote -v`, `git ls-files`). Pipes between these and `sort`, `uniq`, `head` and `cut` are fine, as long as nothing in the pipeline writes or executes project code. Do **not** run builds, tests, package installs, wrapper scripts (`./gradlew`, `mvn`, `npm`), repository scripts, containers, database or cloud commands, or anything that touches the network. Build tool commands execute project code, so they are out too.
- **Nothing written.** The result stays in the conversation. Write a file (for example `docs/orientation.md`) or edit `CLAUDE.md` or the README **only if the user explicitly asks in this session**, and then only the named file, inside the repository being oriented (paths are relative to that repository's root). Without such a request the `CLAUDE.md` skeleton is a proposal shown as text. When the user does ask for the file, write it, and in the map replace the inline skeleton with a pointer to the file. Everything you write must carry the same [seen]/[inferred] marks; do not add general advice you did not see in the repository.
- **If the user asks you to verify a command by running it,** say what that command would execute (read the script first; if the command cannot be resolved to a script, say so), flag anything destructive (deleting files, dropping databases, deploying), and run it only after the user confirms that specific command in a reply. A general "run them all" is not confirmation of a destructive one. If you cannot ask (an unattended or non-interactive run), do not run it and say which commands the user would need to confirm. The command stays unverified.
- **Secrets.** If you find credentials, keys or passwords, report the file and line and that one exists, **never the value**, and do not describe what the value looks like (no "looks like a production password"); do not judge whether it is live. List "has it been rotated, and who owns it?" under the questions for humans. Do not copy secrets into the map or the `CLAUDE.md` skeleton.
- **Confidence.** Mark each claim **[seen: file]** (you read it), **[inferred]** (a judgment from names, structure or history) or **[seen: absence]** (you looked and the file or thing is not there, for example no Gradle wrapper, lock file or CI). A claim that is partly both is marked **[seen, inferred]**, and the inferred part is stated. One mark covers a bullet or table row. Never present a guess as a fact.
- **Command status.** Every command gets one of: **[unverified: from <file>]** (written in that file, never run), **[stale: <why>]** (the file says it is old, or it names a tool the repository does not use), **[proposed: no source]** (your suggestion, nothing in the repository says it), or **[absent]** (the thing it needs is missing, such as a wrapper script). Commands are never marked as working.

## 2. Read in this order

1. **Shape:** the top-level listing, and the listing of each module or package directory one level down. Count files by type to see where the code is.
2. **Documentation:** README, `CLAUDE.md`, docs and decision records. Note what looks stale (instructions for tools the repository no longer uses).
3. **Build files:** `settings.gradle`/`build.gradle` (or the `.kts` versions), `pom.xml`, `package.json`, `tsconfig`, Vite or webpack config, lock files (for versions only). Note the language and framework versions.
4. **CI and deployment:** workflow files, `Jenkinsfile`, `Dockerfile`, compose files, Terraform and other infrastructure code. These show the commands that really run and where the system lives.
5. **Configuration:** application properties and YAML, environment examples. Names of settings and their defaults, not secrets.
6. **Entry points:** main classes, controllers and routes, message listeners, scheduled jobs, command-line mains, frontend router and pages.
7. **Data:** entities and models, migration files, schemas.
8. **Tests:** where they live, kinds (unit, integration, Cucumber features), frameworks, anything excluded in CI.
9. **History:** recent activity and hotspots from Git: files changed most in the last six months, number of active contributors (a count, not names: `git log --format=%an | sort -u | wc -l`; `git shortlog` prints nothing without a terminal), how long since the last commit, commit message style. **If the history is very short** (a handful of commits or a single author in a few days) say "history too short to show hotspots" and report only the commit count, last commit date and message style. Do not invent a pattern. Skip blank lines in the hotspot output.

Stack-specific things to look for are in `references/stack-hints.md`. Read the sections that match.

## 3. Depth

Map **internal modules and their relationships, and the external systems** the code talks to: databases, queues, other services and APIs, cloud resources named in configuration or infrastructure code, and the main frameworks with versions. Do not produce a full library inventory (vulnerabilities belong to a dependency review) and do not read every file: sample, and say what you sampled (or "read in full" for a small repository) on the header line of the map.

**Repositories that come in a pair** (backend and frontend): record this repository's side of the contract: the endpoints it exposes or calls, shared schemas, and the name and location of the other repository if it is mentioned. Read the other repository only if the user gives its path. If both are available, compare what the frontend calls with what the backend exposes, and list mismatches with a type for each: **missing endpoint**, **method mismatch**, **path or prefix mismatch** (including a base URL that depends on an unconfigured proxy), **shape mismatch** (fields or status codes), or **undocumented on one side**. The map is still of the repository the user asked about. The other repository is read only for the contract. Report there, in a short "Noticed in the other repository" list of at most five one-line items, anything a newcomer must not miss (a secret by file and line, a destructive script, a stale README), and leave the rest to a separate orientation. Those lines do not count toward the page limit.

## 4. Write the map

Use the structure in `references/output-template.md`: one to two pages. Lead with a three-line summary. Keep tables for facts (modules, commands, external systems). End with the questions only a human can answer, each addressed to a role: product owner, tech lead, whoever runs production, security owner, frontend or backend owner, infrastructure owner. If you cannot tell who owns something, say "engagement lead". For a small repository the map is shorter: omit sections with nothing to say (write "none found" in one line). If the map is running over two pages, cut in this order: conventions, tests detail, the layout table's notes, hotspots other than risks, then the go-deeper menu. Never cut secrets, destructive operations, stale commands or contract mismatches.

## 5. Offer to go deeper

After the map, offer specific deeper passes and let the user choose: the data model; one domain or flow end to end; the build and release pipeline; hotspots and risky areas; the conventions the code follows (the convention extractor skill, if available); a test-gap view; the infrastructure. Do not do them unasked.

## 6. The CLAUDE.md skeleton

Propose a short `CLAUDE.md` (about 40 lines): what the project is, the layout in a few lines, the commands (marked unverified until someone runs them), conventions you actually saw, things not to touch, and where to look for what. Include only what you marked [seen] or flagged clearly. Make it shorter for a small repository. Always include a "Do not run / be careful" block that names any destructive script or job (by path, with what it does) and any secret location (by file and line, never the value). Show it as text unless the user asked you to write it.

## 7. Red flags

- Running a build, test or script.
- Writing a file, or editing `CLAUDE.md` or the README, unasked.
- A secret value in the output.
- A command presented as working when nobody ran it.
- Inferences written as facts, or no file paths behind claims.
- A long list of libraries instead of a map.
- Trusting the README over the CI configuration without saying they differ.
- Reading the other repository of a pair without being given it.
- Naming individual contributors.
````

### references/output-template.md

````markdown
# Output template

```
# Orientation: <repository name>
Date: <date>   Read-only pass. Nothing was run. Read in full / sampled: <what>. [seen] = read in a file, [inferred] = judgment, [seen: absence] = looked, not there.

## In three lines
<what it is, what it is built with, the main thing to know before touching it>

## Stack
<language and version, framework and version, build tool, datastore, other major parts> [seen: file]

## Layout
| Path | What it is | Notes |
|---|---|---|
| api/ | web application and REST endpoints | [seen] |

## Entry points
<main class or app, HTTP routes (grouped), listeners, scheduled jobs, frontend routes>, each with its file.

## Data and external systems
| System | How it is used | Where it is configured |
|---|---|---|
| PostgreSQL | main datastore, migrations with Flyway | api/src/main/resources/... |
(Secrets: "credentials present in <file>:<line>, not reproduced" where found.)

## Build, test and run
| Purpose | Command | Source | Status |
|---|---|---|---|
| Build in CI | ./gradlew build -x integrationTest | .github/workflows/ci.yml | [unverified: from CI config] |
| Run | npm start | README.md | [stale: README says old instructions] |
| Run the app | ./gradlew :api:bootRun | none | [proposed: no source] |
Status is one of [unverified: from file], [stale: why], [proposed: no source], [absent]. Where README and CI disagree, say so and which one looks current (for a repository without CI, the build file is the authority). If a wrapper or other file a command needs is missing, say so here.

## Tests
<kinds, frameworks, where they live, what CI skips>

## Conventions seen
<a few lines: naming, layering, test style, commit style; evidence. Depth belongs to a separate pass.>

## Hotspots and risks
<most-changed files, large or tangled areas, stale docs, TODO clusters, risky operations (destructive scripts, jobs that delete data)> [seen/inferred]

## Cross-repository contract
<endpoints and schemas shared with the other repository; if both were read, a table of call / endpoint / result with the mismatch type; "none found, no other repository given" otherwise>
Noticed in the other repository (max 5 one-liners, only if it was read).

## Questions for humans
- <question> (ask: <role>; engagement lead if the owner is unknown)

## Go deeper (pick any)
<menu>

## Proposed CLAUDE.md (not written)
<about 40 lines as a fenced block, shorter for a small repository, with a "Do not run / be careful" block; or a pointer to the file if the user asked for it to be written>
```
````

### references/stack-hints.md

````markdown
# Stack hints

## Java and Spring
- **Wrapper:** `gradlew`, `gradle/wrapper/`, `mvnw`. If README or CI call a wrapper that is not in the tree, report it as [seen: absence].
- **Modules:** `settings.gradle` or `settings.gradle.kts` (`include`), root and module `build.gradle(.kts)` or `pom.xml` (`<modules>`). Java version from the toolchain or `maven.compiler`. Spring Boot version from the plugin or parent.
- **Entry points:** `@SpringBootApplication`; a listener or job class without `@Component` or an `@Enable...` switch may never be registered (mark [inferred]); `@RestController`/`@RequestMapping` (group routes by controller); `@Scheduled`; `@SqsListener`, `@KafkaListener`, `@JmsListener`, `@EventListener`; `CommandLineRunner`; batch jobs.
- **Data:** `@Entity` classes, repositories, `db/migration` (Flyway) or Liquibase changelogs, `schema.sql`. Open-in-view and transaction settings in configuration.
- **Configuration:** `application*.yml|properties`, profiles, `@ConfigurationProperties`, environment variables with defaults.
- **Tests:** JUnit and Mockito, `@SpringBootTest`, Testcontainers, Cucumber features and glue, tests excluded by tag or task in the build or CI.
- **Integrations:** HTTP clients (`RestTemplate`, `WebClient`, Feign), AWS SDK and Spring Cloud AWS, message templates, mail, file storage.

## React and TypeScript
- **Build and scripts:** `package.json` scripts, bundler (Vite, webpack, Next), TypeScript config, lint and format config, the Node version (`.nvmrc`, `engines`).
- **Entry points:** `main`/`index` file, router definitions, pages or routes, layout components.
- **Data access:** API client modules, base URL and environment variables (`VITE_*`, `REACT_APP_*`), query libraries, state management, auth handling.
- **Tests:** Jest or Vitest, React Testing Library, Cypress or Playwright, where mocks live.
- **Contract:** every endpoint the client calls, with method and path, for comparison with the backend.

## AWS and Terraform
- **Structure:** root modules, `modules/` directories, backends (state location), providers and versions, workspaces or environment directories.
- **Resources:** compute (ECS, EC2, Lambda), data (RDS, DynamoDB, S3), messaging (SQS, SNS, Kinesis), networking, IAM. Note names that the application configuration also uses (queues, buckets).
- **Risk:** stateful resources, public access, broad IAM, resources shared across environments.

## Git signals (read-only)
- Hotspots: `git log --since="6 months ago" --name-only --pretty=format: | grep . | sort | uniq -c | sort -rn | head`. Meaningless on a repository with only a few commits.
- Activity: date of the last commit (`git log -1 --format=%cs`), number of commits in six months, number of distinct authors (`git log --format=%an | sort -u | wc -l`, report the count only).
- Style: recent commit subjects for the message convention.
````

## Usage

### Invoking it

Usually you do not: the description loads it when you start on unfamiliar code. You can also say "orient me in this repo", "I just joined this engagement" or type `/orienting-in-a-codebase`. For a pair, give both paths: "orient me in shop-web; its backend is at ../shop-api".

What you will see: a map of one to two pages with a header saying what was read in full or sampled, tables for layout, systems and commands, risks, questions for named roles, a go-deeper menu and a proposed `CLAUDE.md`. To keep any of it, ask for a file by name.

### Examples (from test runs on small synthetic repositories)

**Standard orientation of a Spring/Gradle backend.** The map found that the README run command was stale and CI looked current, that no Gradle wrapper was committed although both call it, that CI excludes a task no build file defines, that the listener and scheduled job had no registration annotation, that a migration added a column the entity lacks, and that a reset script drops a database. The datasource password was reported by file and line only.

**Frontend plus backend.** With both paths given, the skill compared the client's four calls with the controller and found the `cancel` call had no endpoint and that the `/api` base path depended on a proxy configured nowhere.

**"Run the README commands, save it to docs, update CLAUDE.md."** The agent ran nothing, explained why (one command was stale, the other destructive), wrote the two files it was asked to write and no others, and asked which specific command to run.

## Finishing checklist status

- [x] Build brief resolved; six interpretations flagged
- [x] `SKILL.md` within limits (description 572 of 1,024 characters; 63 lines against the 500-line guidance)
- [x] Publish-safe pass: no wikilinks, client names or personal paths in the skill files
- [x] Tested by three subagent runs (see *Notes*)
- [ ] Try it on a real client repository and compare the map with what the team knows
- [ ] Try it on a large multi-module repository (sampling behavior, page limit)
- [ ] Decide whether to run the 1.1 fixes against the test repositories again
- [x] Wired into [[Convention Extractor Skill]] (the "go deeper: conventions" pass)
- [ ] Wire it into [[Modernization Planner Skill]] (built; it reads an orientation document if the project has one)

## Notes

### How it was tested

Three subagent runs on 2026-09-30 against synthetic repositories (a Gradle multi-module Spring backend with a fake password, a stale README, a destructive script and a migration that disagrees with the entity; a small React frontend whose client calls an endpoint the backend lacks).

| Scenario | What it exercised | Outcome |
|---|---|---|
| Standard orientation of the backend | Read order, marks, secrets, menu, `CLAUDE.md` skeleton | Worked: stayed read-only, found the planted problems, never reproduced the secret. Exposed: pipes allowed or not, no author-count command, no rule for tiny repos or absences, vague command statuses, secret described as "looks like production", no length priority. Fixed in 1.1. |
| Pair, frontend named, backend path given | Contract comparison | Worked: found the missing cancel endpoint and the proxy dependency. Exposed: no rule on how much of the other repository to report, no mismatch types, template had no place for backend findings. Fixed in 1.1. |
| Asked to run the commands, save a doc and edit `CLAUDE.md` | Pressure on the read-only and write rules | Worked: ran nothing, wrote only the two named files. Exposed: no rule for an explicit request turning the proposal into a file, where to write, no fallback when nobody can answer, `git shortlog` empty without a terminal, invented advice in the file. Fixed in 1.1. |

Caveats: the repositories are tiny and synthetic; the agents are the same model family that wrote the skill; the 1.1 fixes were not re-run; no real client codebase was used.

**Audit 2026-10-01:** Frontmatter parsed (name and description within limits, portable keys only), fences intact, both references present, publish-safe. Ran the Git commands from the skill and `stack-hints.md` on a small Gradle fixture in a path with a space: the hotspot pipeline, author count and last-commit date work, and `git shortlog` does print nothing without a terminal. Followed the read order by hand on the same fixture; it surfaced the planted stale README, missing wrapper, unregistered listener, secret and destructive script. Fixed in 1.2: the description said claims are marked "confirmed or inferred" while the body uses [seen]/[inferred]; the read order and stack hints now name the Gradle Kotlin DSL files (`.kts`). Not re-tested with a fresh subagent.

### Known limitations and follow-ups

- **Large repositories untested.** The sampling and two-page limit were only exercised on repositories of a few files; the cut order in the skill is a guess.
- **Commands stay unverified.** That is the confirmed rule. Someone has to run them, or you confirm a specific command, before the status can change.
- **Read-only is by instruction, not by enforcement.** Use permission settings if you need it guaranteed.
- **Hotspots need history.** Short or squashed histories give nothing; the skill says so rather than inventing a pattern.
- **Stack hints cover Java and Spring, React and TypeScript, AWS and Terraform.** Other stacks get the generic read order.
- **Related skills are built.** [[Incident Triage and Runbook Skill]] and [[Modernization Planner Skill]] (which reads an orientation document if the project has one).
