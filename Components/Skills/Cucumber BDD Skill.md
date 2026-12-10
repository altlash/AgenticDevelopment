---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: authoring-cucumber-tests
category: skill
status: built
phase: testing
origin: new
wave: 1
upstream: "none - original skill"
license: "n/a (original)"
related:
  - "[[Skill]]"
  - "[[Project Setup Skill]]"
  - "[[Requirements to Scenarios Skill]]"
  - "[[Test-Driven Development Skill]]"
  - "[[Characterization Tests Skill]]"
  - "[[Implementation Plan Skill]]"
  - "[[Vertical Slice Task Breakdown Skill]]"
  - "[[Test Gap Analysis Skill]]"
  - "[[Definition of Done Verifier Skill]]"
  - "[[Test Gate Hook - Java]]"
  - "[[Test on Edit Hook - Java]]"
summary: "Writes and maintains Cucumber acceptance tests from approved scenarios on Maven or Gradle: reuses existing steps before adding new ones, defaults to API-boundary steps against a real database, runs red then green, and reports flaky patterns with suggested fixes. Does not install Cucumber. Includes the SKILL.md and three reference files."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Takes approved Given/When/Then scenarios and turns them into running Cucumber (JVM) tests: feature files, step definitions and Spring glue. It looks at the existing steps first and reuses them, writes new steps at the API boundary against a real database unless the repository already does something else, runs the scenarios red and then green, and reports flaky patterns (sleeps, shared state, clock dependence and so on) with a suggested fix for each. It works on Maven or Gradle, and leaves installing Cucumber to a separate project setup skill.

> [!info] Status
> Built 2026-09-30. An original skill (no upstream). The `SKILL.md` in *Setup* (version 1.2; audited 2026-10-01) was tested by subagents reading and editing a small Spring and Gradle sample, but **no Cucumber scenario was ever executed**: Maven Central was blocked from the cloud workspace and the linked computer has no Maven, Gradle or dependency access. The commands were checked against the official `cucumber-junit-platform-engine` README only. See *Notes*.

> [!question] Decisions
> **Decided:**
> - **Scope.** A separate setup skill will create whatever is needed (such as Cucumber itself) when it is missing. This skill does **not** bootstrap; it stops and says so. It **authors** new scenarios and steps, **evaluates and reuses** existing steps, and **suggests removal of flaky patterns**.
> - **Default step level** (when the repository has no pattern): the API boundary against the running Spring context and a real database (Testcontainers or in-memory), faking only external services.
> - **Scenario authority:** approved scenarios are implemented as written; any change or addition is proposed and needs a yes.
> - **Legacy setups:** follow what exists. JUnit Platform (Suite plus `cucumber-junit-platform-engine`) only for new setups; migration from JUnit 4 is mentioned as a separate task.
>
> **Open interpretation:** "author any new scenarios" I read as "write the feature files and steps for approved scenarios, and propose extra scenarios (gaps, error paths) for approval", consistent with your authority answer. The skill never adds a scenario on its own. Two consequences found in testing are now rules: a requirement mentioned in passing is not an approved scenario, and adding a tag such as `@smoke` counts as changing the approved files.
>
> **Setup skill:** built as [[Project Setup Skill]] (installs and wires Cucumber, Testcontainers, WireMock, Awaitility and the like). This skill points to it by description only.

## Build brief

- **Lifecycle phase:** testing
- **Purpose:** Author and maintain Cucumber acceptance tests from approved scenarios, with step reuse and flaky-pattern reporting.
- **When it should trigger:** Implementing approved scenarios, adding or changing features or steps, running or debugging Cucumber tests, or reviewing the suite for duplicate steps and flakiness.
- **Inputs:** Approved Given/When/Then scenarios (from [[Requirements to Scenarios Skill]], a ticket or the user), plus the repository's existing Cucumber setup.
- **Output:** Feature files and step definitions that run red then green; a report of steps reused and added, proposals awaiting approval and flaky patterns found.
- **Core behaviors:** orient on build tool, runner, layout and existing steps; implement scenarios as written; reuse before adding; API-boundary default; red first, for the right reason; review mode that reports before changing anything; never install or restructure.
- **Where it fits:** Java with Spring Boot on Maven or Gradle, Cucumber on the JUnit Platform (or legacy JUnit 4), Testcontainers and WireMock for real-database and fake-service tests.
- **Lineage:** original. The Cucumber run commands come from the `cucumber-junit-platform-engine` README.

## What it's for

Acceptance tests are where junior developers and agents do the most damage slowly: a second copy of a step that already exists, a `Thread.sleep` to make a scenario pass, a static field that leaks between scenarios, a scenario reworded until it fits the step someone already wrote. This skill keeps the scenario layer tidy and honest.

What the skill does:

1. **Orients first.** Build tool, runner style, feature and glue layout, Spring wiring, every existing step, tags, and the real test command.
2. **Implements approved scenarios as written.** Gaps and improvements become a written proposal (scenario text, why, cost) that waits for a yes.
3. **Reuses before writing.** It searches existing step expressions for the same meaning, prefers a parameter over a near-duplicate, and only then adds a step, in the class for its domain and with a thin body.
4. **Defaults to the API boundary.** Random-port Spring context, real HTTP calls, a real database, external services faked. It follows the repository's own level when there is one.
5. **Goes red then green.** The new scenarios must fail because the behavior is missing, not because a step is undefined or the context did not start. Inner unit cycles follow [[Test-Driven Development Skill]].
6. **Reviews the suite.** On request it produces a severity-ordered report of correctness and weak-assertion problems, duplicate and unused steps, and flaky patterns, and applies fixes by group only after approval.
7. **Stays in its lane.** It stops if Cucumber is not set up, never changes the runner style, and treats edits to approved scenario text, the Background, tags or the build file as needing a yes.

### Where it sits in the flow

| Step | Skill | Relationship |
|---|---|---|
| Scenarios | [[Requirements to Scenarios Skill]] | Produces the approved Given/When/Then text this skill implements. |
| Slices and plan | [[Vertical Slice Task Breakdown Skill]], [[Implementation Plan Skill]] | Acceptance criteria and plan steps point at the scenarios; the scenario step is red before the code steps start. |
| Inner cycles | [[Test-Driven Development Skill]] | Unit-level red-green for the behavior the scenario needs. |
| Legacy code | [[Characterization Tests Skill]] | Pins existing behavior before it is changed. |
| Hooks | [[Test on Edit Hook - Java]], [[Test Gate Hook - Java]] | Cucumber runs under the same `test` task, so the hooks and the gate see it. |
| Audit | [[Test Gap Analysis Skill]] | Finds behavior that no test would catch; this skill writes scenarios once approved. |
| Finish | [[Definition of Done Verifier Skill]] | Checks the scenarios ran and passed. |

## Setup

### Files

The skill is made of these files:

```
.claude/skills/authoring-cucumber-tests/SKILL.md
.claude/skills/authoring-cucumber-tests/references/running.md
.claude/skills/authoring-cucumber-tests/references/flaky-patterns.md
.claude/skills/authoring-cucumber-tests/references/spring-steps.md
```

No `NOTICE.md` is needed: the skill is original. The Cucumber project is MIT licensed, but nothing is copied from it beyond standard property names and command forms.

### Design choices in the frontmatter

- **`name`** `authoring-cucumber-tests`; the description carries the triggers (implementing approved scenarios, adding steps, running or debugging Cucumber, reviewing for duplicates and flakiness) and the limit (does not install Cucumber).
- **Description** is 582 of 1,024 characters.
- **No `disable-model-invocation`.** It should load when Cucumber work starts.
- **No `allowed-tools`.** It runs the project's build and edits test files; grant permissions in the project settings.
- **`metadata.version`** only; there is no upstream to record.
- **References, not one big file.** The run commands, the flaky-pattern table and the Spring glue notes load only when needed, keeping the `SKILL.md` at 82 lines.

### The SKILL.md (version 1.2)

````markdown
---
name: authoring-cucumber-tests
description: Writes and maintains Cucumber (JVM) acceptance tests - feature files, step definitions and Spring glue - from approved Given/When/Then scenarios, on Maven or Gradle. Reuses existing steps before adding new ones, runs the scenarios red then green, and reports flaky patterns such as sleeps, shared state and clock dependence with suggested fixes. Use when implementing approved scenarios, adding or changing features or steps, running or debugging Cucumber tests, or reviewing the suite for duplicate steps and flakiness. Does not install Cucumber; if it is missing, stop and say so.
metadata:
  version: "1.2"
---

# Authoring Cucumber tests

Turn approved scenarios into running Cucumber tests, reuse what already exists, and keep the suite free of flaky patterns. Unit-level red-green work inside the implementation belongs to the test-first development skill; this skill owns the scenario layer.

## 1. Inputs and stop conditions

You need approved scenarios (Given/When/Then text from the user, a ticket or a scenarios document). Without them, ask for them or ask whether to draft candidates for approval. Do not invent requirements. A requirement mentioned in passing ("also reject zero items") is not an approved scenario: propose it with scenario text and ask. A plain "how do I run X" question needs only a short answer, not the full report in section 9.

If the repository has no Cucumber dependency, or no runner (a suite class, a JUnit 4 runner class or engine configuration), stop. Say Cucumber is not set up here and that a project setup step must add it first. Do not add dependencies or restructure the build on your own.

## 2. Orient first (read before writing)

Find and note:
- **Build tool:** `pom.xml` (Maven) or `build.gradle` / `build.gradle.kts` (Gradle), and the wrapper (`./mvnw`, `./gradlew`) if present.
- **Runner style:** JUnit Platform (a `@Suite` class with `@IncludeEngines("cucumber")`, or `cucumber-junit-platform-engine` alone) or legacy JUnit 4 (`@RunWith(Cucumber.class)` with `@CucumberOptions`). Follow what exists. Use the JUnit Platform style only for a brand-new setup. If legacy, mention migration as a separate task and do not start it.
- **Layout:** where `.feature` files live (usually `src/test/resources/features`), the glue package, the naming of feature files and step classes, `junit-platform.properties` or `cucumber.properties`.
- **Spring wiring:** a class annotated `@CucumberContextConfiguration` with `@SpringBootTest`, and how the database and external services are handled in tests.
- **Existing steps:** list every step definition with its expression and class (`grep -rn "@Given\|@When\|@Then\|@And\|@But" src/test`).
- **Tags in use** and the project's test command (check the build file or README).

## 3. Scenario authority

Implement the approved scenarios as written. Do not change their wording, merge or split them, or add new ones without a yes. When you see a gap (an edge case, a missing error path, a wording that cannot be automated), write the proposal down as a short list: the scenario text, why it matters, and what it would cost. Ask for approval, then add only what is approved. If nobody can answer, implement only what was approved and put the proposals in your final report.

If the approved text overlaps the Background or leans on it (a scenario that restates a Given the Background already supplies, or depends on data it creates), implement as written and mention it in the report; changing either needs approval. Tags on existing scenarios (for example `@smoke`) also change the approved files, so propose them first.

Feature-file style: one behavior per scenario, names that state the outcome, business language instead of UI or technical words, a short Background only for setup every scenario needs, Scenario Outline only when the rows are the same behavior with different data.

## 4. Reuse before writing

For each step in the approved scenarios:
1. Search the existing step expressions for one that means the same thing. Use it, even if the scenario wording differs slightly, only when the user has approved rewording; otherwise write the new step as a thin expression that delegates to the same helper method.
2. If an existing step is close, prefer a Cucumber expression with a parameter over a second near-duplicate.
3. Only when nothing fits, add a step. Put it in the step class for its domain (not one giant class), keep the body short, and move logic into helpers or page-like client classes.

Report the result per scenario: steps reused, steps added, and any near-duplicates you found. Do not rewrite existing steps that other features depend on unless asked. If existing steps keep state in a static field, do not add new static state: reuse the existing holder so the new steps work with the old ones, and report it as a flaky pattern with the scenario-scoped fix as a proposal.

## 5. Default level: the API boundary

When the repository has no established pattern, write steps at the API boundary: start the Spring application context with a random port (`@SpringBootTest(webEnvironment = RANDOM_PORT)`), call the HTTP endpoints, and assert on responses and on what landed in a real database (Testcontainers, or an in-memory database if that is what the project uses). Fake only external services you do not own (for example with WireMock). Do not call service classes directly from steps, do not mock the database, and do not drive a browser unless the repository already does. Follow the existing level when there is one. See `references/spring-steps.md`.

## 6. The loop

1. Write or update the feature file with the approved scenarios.
2. Run the feature and confirm the new scenarios fail **for the right reason**: steps are defined, and the failure is the missing behavior. Undefined or pending steps, a glue or context error and a wiring exception are not a valid red. Fix those first. Show the failing scenario names and messages before writing production code. If you cannot run the build at all (no network, no build tool), write the feature and steps, leave production code alone, and report plainly that nothing was run, what you checked by reading (step expressions against scenario text, endpoints against the controllers), and the exact commands to run for red and green. Never claim a red or green you did not see.
3. Implement the behavior with unit-level red-green cycles (follow the test-first development skill if it is available).
4. Re-run the feature until green, then run the whole Cucumber suite and the wider build test task so nothing else broke.
5. Commit the feature, steps and code together only when the plan, user or repository workflow calls for it, in the repository's commit style. Never commit a red scenario as done.

Run commands for Maven, Gradle and legacy runners are in `references/running.md`. Read it before running a single scenario or a tag filter. Check that a tag exists before filtering on it; a filter that matches nothing is a finding, not a pass. If the question is about a different build tool than the repository's, answer from the reference and change nothing.

## 7. Review mode: reuse and flakiness report

When asked to review or clean up the suite (or when you notice problems while working), produce a report and stop for approval before changing anything. The report is the deliverable; when nobody is there to approve, end with the proposed fix groups and change nothing. If you could not run the suite, say the findings are from reading only (static) and that the unused-step list comes from search, not from the usage plugin.

Format: for each finding, severity (High: a scenario can pass wrongly or fail at random; Medium: slow, brittle or hides failures; Low: style and duplication), file and line, the pattern, why it matters, and the suggested fix. Then fix groups that can be approved one at a time. Edits to approved scenario text, the Background or tags need the scenario approval in section 3; edits to build files need their own yes.
- **Correctness and weak assertions:** a scenario that may check the wrong thing, setup steps that ignore error responses, steps that assert only a status code, money compared as doubles with a tolerance.
- **Duplicate and near-duplicate steps:** same meaning, different wording; unused steps (use the `usage` plugin or a dry run, see `references/running.md`); steps doing too much.
- **Flaky patterns:** see `references/flaky-patterns.md`. For each finding give file and line, the pattern, why it flakes, and the suggested replacement.
- **Structure:** oversized Background, scenarios that depend on each other, feature files that mix many behaviors.

Order findings by likely harm. Apply fixes only after approval, one group at a time, re-running the suite after each group. A refactor of steps must not change what any scenario checks.

## 8. Red flags

- A scenario passes the first time you run it with no production change: find out why before going on (the step may assert nothing).
- A step that only logs or returns without asserting.
- `Thread.sleep` or a fixed timeout added to "make it pass".
- Editing scenario wording to fit an existing step without approval.
- Adding Cucumber dependencies or changing the runner style yourself.
- Making a scenario green by loosening its assertion.

## 9. Report

Finish with: scenarios implemented, steps reused and added, the commands you ran and their results (counts of passed, failed, skipped), proposals waiting for approval, flaky patterns noticed, and anything you could not run.
````

### references/running.md

````markdown
# Running Cucumber on Maven and Gradle

Use the wrapper (`./mvnw`, `./gradlew`) when the repository has one; without one, use `mvn` or `gradle` and note that the installed version must suit the build. Names below assume the JUnit Platform engine (`cucumber-junit-platform-engine`). Cucumber runs as part of the normal test task, so `mvn test` and `./gradlew test` include it.

## Everything
- Maven: `mvn test`
- Gradle: `./gradlew test`

## One scenario, one feature, a tag or a name
Cucumber properties are read from system properties, `junit-platform.properties` or the `@ConfigurationParameter` annotations. Keys: `cucumber.features` (path, optionally `:line`), `cucumber.filter.tags`, `cucumber.filter.name`, `cucumber.plugin`, `cucumber.glue`. The line in `path:line` is the line of the `Scenario:` keyword (or of an Examples row, to run just that row). Combine a tag and a name filter with both properties; combine a line selector with a tag only if you check the count.

**Maven** (Surefire passes `-D` options through):
- In a repository whose runner is a `@Suite` class, `-Dsurefire.includeJUnit5Engines=cucumber` makes Maven run the Cucumber engine directly and skip the suite, so that `cucumber.features` and the tag filter select what runs and nothing runs twice. If the runner is the legacy JUnit 4 style, leave that flag out.
- One scenario: `mvn test -Dsurefire.includeJUnit5Engines=cucumber -Dcucumber.features=src/test/resources/features/orders.feature:12`
- Tag: `mvn test -Dsurefire.includeJUnit5Engines=cucumber -Dcucumber.filter.tags="@smoke and not @wip"`

**Gradle** does not forward `-D` options to the test JVM by default. The build needs:

```kotlin
tasks.test {
    useJUnitPlatform()
    listOf("cucumber.features", "cucumber.filter.tags", "cucumber.filter.name", "cucumber.plugin", "cucumber.execution.dry-run")
        .forEach { key -> System.getProperty(key)?.let { systemProperty(key, it) } }
}
```

Groovy form:

```groovy
test {
    useJUnitPlatform()
    ['cucumber.features', 'cucumber.filter.tags', 'cucumber.filter.name', 'cucumber.plugin', 'cucumber.execution.dry-run'].each { key ->
        if (System.getProperty(key)) { systemProperty key, System.getProperty(key) }
    }
}
```

When running selected scenarios, also restrict Gradle to the Cucumber engine (`useJUnitPlatform { includeEngines("cucumber") }`, only for that run, or by a separate task) so a `@Suite` class does not run the whole suite as well. This is the expected behavior and has not been run here; confirm from the scenario count. Gradle skips an up-to-date test task, so repeat runs need `--rerun` (Gradle 7.6 and later) or `cleanTest`. Then `./gradlew test -Dcucumber.features=src/test/resources/features/orders.feature:12`. The `--tests` filter does not select individual scenarios. If the build does not forward these, tell the user and propose the change; do not edit the build file without a yes.

## Dry run and unused steps
- Undefined steps without running them: add `-Dcucumber.execution.dry-run=true` (same way as above). On Gradle the build must forward this key too; a build that forwards only the four filter and plugin keys silently runs the scenarios for real.
- Unused and slow steps: use the `usage` plugin, for example `-Dcucumber.plugin="usage:target/usage.txt"` (Gradle: a `build/` path).

## Reports
- JUnit XML appears in `target/surefire-reports` (Maven) or `build/test-results/test` (Gradle). Cucumber scenarios are included.
- Extra Cucumber plugins via `cucumber.plugin`, for example `pretty, html:build/reports/cucumber.html, json:build/reports/cucumber.json`.

## Legacy JUnit 4 runner
`@RunWith(Cucumber.class)` with `@CucumberOptions(features = ..., glue = ..., tags = ..., plugin = ...)`. Run with the same tasks. To run one scenario, use `-Dcucumber.features=path:line` (Cucumber reads it over the annotation) or temporarily narrow the `tags`; restore the file afterward. Follow the existing style; mention migration to the JUnit Platform as a separate task.

## New JUnit Platform setup (only when the project has none and setup is approved)
Dependencies in test scope: the Cucumber BOM, `io.cucumber:cucumber-junit-platform-engine`, `org.junit.platform:junit-platform-suite`, plus `cucumber-spring` for Spring. Suite class:

```java
import org.junit.platform.suite.api.ConfigurationParameter;
import org.junit.platform.suite.api.IncludeEngines;
import org.junit.platform.suite.api.SelectClasspathResource;
import org.junit.platform.suite.api.Suite;

import static io.cucumber.junit.platform.engine.Constants.GLUE_PROPERTY_NAME;

@Suite
@IncludeEngines("cucumber")
@SelectClasspathResource("features")
@ConfigurationParameter(key = GLUE_PROPERTY_NAME, value = "com.acme.steps")
public class RunCucumberTest {}
```

Do not add these yourself if the skill is only authoring; the project setup step owns it.

## Reading the result
A run with zero scenarios executed is a failure of setup (wrong engine, glue, path or tag), not a pass. Check the scenario count in the output. If you cannot run anything, say so and give the commands instead of results.
````

### references/flaky-patterns.md

````markdown
# Flaky patterns in Cucumber suites

For each finding report: file and line, pattern, why it flakes, suggested replacement. Do not change anything until approved.

| Pattern | Why it flakes | Suggested fix |
|---|---|---|
| `Thread.sleep` or fixed waits | Too short on a slow machine, wasteful on a fast one | Poll for the condition with Awaitility (bounded timeout), or make the work synchronous in tests |
| Shared static or singleton state | Scenarios leak into each other; order matters | Scenario-scoped state: a `@Component` with `@ScenarioScope` (`io.cucumber.spring.ScenarioScope`, from `cucumber-spring`), or a fresh object in `@Before` |
| Leftover data between scenarios | A later scenario sees earlier rows | Clean in `@Before`/`@After` explicitly. `@Transactional` rollback does not cover requests handled on the server's threads |
| Non-unique test data | Collisions on unique keys, parallel runs | Generate unique values per scenario (UUID suffix), never reuse fixed ids |
| Wall-clock and time zone dependence | Fails near midnight, month ends, DST, other zones | Inject a `Clock`; fix the time in the test; use UTC |
| Fixed ports | Port already in use | `RANDOM_PORT`, and read the port from the context |
| Uncontrolled external services | Network, rate limits, changing responses | Fake them (WireMock or similar) and assert on the calls made |
| Eventual consistency asserted immediately | Async listeners, queues, caches | Await the result with a bounded poll, or run the listener synchronously in tests |
| Unordered results compared by position | Database or set ordering changes | Sort in the assertion or use order-insensitive matchers |
| Scenarios that depend on each other | Breaks under filtering, reruns, parallel | Each scenario sets up its own data |
| Large Background or heavy shared setup | Slow, hides what the scenario needs | Move setup into the scenario; keep Background to the few lines every scenario needs |
| Randomness without a seed | Different input every run | Seed it and log the seed |
| Assertions that swallow failure (try/catch, `assertTrue(true)`) | Green without testing | Remove; assert the real outcome |
| Setup steps that ignore error responses | A failed setup call shows up later as a confusing mismatch | Assert the status and that an id came back |
| Money as `double` with a tolerance | Hides rounding errors | `BigDecimal`, compared exactly |
| Tag `@ignore`/`@wip` left on forever | Hidden coverage loss | Report; ask whether to fix or delete |

Retry-on-failure plugins and rerun files hide flakiness. Report them; do not add them.
````

### references/spring-steps.md

````markdown
# Spring glue for API-boundary steps

Use this when the repository has `cucumber-spring` or you were asked to add Spring steps. Follow the project's existing glue first.

- One class annotated `@CucumberContextConfiguration` and `@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)` in the glue package. Only one such class may exist.
- Step classes are plain classes in the glue package; inject the `TestRestTemplate`, `WebTestClient` or the project's HTTP client, `@LocalServerPort`, and repositories for assertions.
- Per-scenario state (last response, created ids) lives in a bean annotated `@Component` and `@ScenarioScope` (`io.cucumber.spring.ScenarioScope`), not in static fields.
- Database: Testcontainers with `@ServiceConnection` or `@DynamicPropertySource`, or the in-memory database the project uses. Reset data in `@Before` (truncate or delete by scenario-owned ids). Do not rely on `@Transactional` rollback: the server handles requests on other threads.
- External services: fake with WireMock (random port, stubs set per scenario, reset in `@After`), and point the application at it through properties.
- Time: inject a `Clock` bean and replace it in tests when a scenario depends on the date.
- Authentication: obtain a token or use the project's test-auth helper in a Given step; never hard-code production credentials.
- Assert on responses (status, body fields) and on stored state through repositories or read endpoints; a step that only checks the status code is usually too weak.

Keep step bodies short: parse arguments, call a helper or client, store the result. Put request building and assertions in helper classes so steps read the same way across domains.
````

## Usage

### Invoking it

Usually you do not: the description loads it when Cucumber work starts. You can name it ("implement these scenarios in Cucumber", "review our Cucumber steps for flakiness") or type `/authoring-cucumber-tests`.

What you will see: Claude states the build tool, runner and layout it found, lists what it will reuse and add per scenario, runs the feature and shows the failing scenarios, implements the behavior (handing inner unit cycles to the test-first skill), and reports counts. Extra scenarios it thinks are needed arrive as a proposal, never as silent additions. In review mode you get a report and a list of fix groups to approve.

### Examples (from test runs on a small Spring and Gradle sample)

**Implementing two approved scenarios plus a passing mention.** The agent reused every existing step for the first scenario (including a step whose wording differed only by order), added one thin step for the promo-code scenario, and left the zero-quantity rule as a written proposal because it was only a sentence, not a scenario. It noted that a scenario relied on the Background for its customer and that the existing steps kept state in a static field, and reported both instead of changing them. It stopped short of production code because it could not run the build, and said so.

**Reviewing a suite.** The agent produced a report with nine findings and seven fix groups and changed nothing. The most useful finding was not a flaky pattern: a scenario that probably checked the wrong order because the step only remembered the latest one. That led to the "correctness and weak assertions" category in 1.1.

**Running one scenario.** The agent gave the Gradle and Maven forms, noticed that the Gradle build did not forward the properties (so the filter would have been silently ignored and the whole suite run), and proposed the build change instead of making it. That led to the tag-exists check and the Suite-versus-engine notes in 1.1.

## Finishing checklist status

- [x] Build brief resolved; one interpretation flagged
- [x] `SKILL.md` within limits (description 582 of 1,024 characters; 82 lines against the 500-line guidance)
- [x] Publish-safe pass: no wikilinks, client names or personal paths in the skill files
- [x] Tested by three subagent runs on a sample repo (reading and editing only)
- [ ] **Run it for real** on a Java repository with Cucumber (Gradle and Maven): the commands, the Gradle property forwarding, the Suite-versus-engine behavior and the scenario counts are unverified
- [x] Project setup skill built: [[Project Setup Skill]]
- [x] [[Requirements to Scenarios Skill]] built; it hands approved, non-Draft scenarios to this skill

## Notes

### How it was tested

Three subagent runs on 2026-09-30 in copies of a small Spring Boot and Gradle sample with one feature, one step class (with a sleep, a static field, a duplicate step and unchecked responses planted), a Spring config and a Suite runner. The agents could read and edit files but could not run Gradle.

| Scenario | What it exercised | Outcome |
|---|---|---|
| Implement two approved scenarios and a passing requirement | Authority, reuse, thin new step, proposals | Worked. Exposed: a mention in passing versus approval, Background overlap with "as written", new steps forced onto static state, no fallback when nothing can run. Fixed in 1.1. |
| Review the suite | Report-first review mode | Worked and found all planted problems. Exposed: no category for scenarios that may check the wrong thing, no report format or severity scale, unclear approval for Background edits, no "static only" marking. Fixed in 1.1. |
| Run one scenario, run a tag, answer for Maven | Run commands, build-file rule | Worked. Exposed: tags that match nothing, which line to use, Suite versus engine, Gradle up-to-date skipping, no Groovy form, no wrapper fallback. Fixed in 1.1. |

Caveats: the agents are the same model family that wrote the skill; nothing was executed, so **red and green behavior is untested**; the fixes in 1.1 were not re-run.

**Audit 2026-10-01:** Extracted the skill folder; frontmatter, limits, reference paths and publish-safe pass all clean. Ran both Gradle forwarding snippets (Kotlin and Groovy) offline: the keys reach the test task, and `--rerun` exists on Gradle 8. Compiled the Suite class against stub annotations. Ran the step-listing `grep` on a fixture. No Cucumber run (Maven Central still blocked). Fixed in 1.2: the forwarding snippets now include `cucumber.execution.dry-run` (without it a Gradle "dry run" ran the scenarios for real), the `grep` also finds `@But`, the stop condition also covers a missing dependency or runner when feature files exist, and the Suite class shows its imports.

### Known limitations and follow-ups

- **Never run against real Cucumber.** Maven Central returned 403 from the cloud workspace (an organization network policy, not worked around), and the linked computer has Java but no Maven or Gradle and no network for dependencies. The first real use should be watched; expect wording fixes in `references/running.md`.
- **Suite versus engine.** With a `@Suite` runner, running selected scenarios may run the Cucumber engine twice or run the whole suite unless the engine is restricted (`includeJUnit5Engines` on Maven, `includeEngines("cucumber")` on Gradle). The skill says to confirm the scenario count.
- **Setup is a separate skill ([[Project Setup Skill]], built 2026-10-01, never run against a real build).** This skill stops when Cucumber is absent and names the gap; the setup skill adds Cucumber and the Gradle test task that forwards the Cucumber properties.
- **Step reuse is text-based.** It finds same-meaning steps by reading expressions, not by a tool; very large suites may need the `usage` plugin output.
- **No UI level.** Browser-driven steps are out unless the repository already has them; [[Browser Verification Skill]] is the neighbor and is built.
- **Parallel execution** is treated only as a flakiness risk, not configured.
- **Dependencies on other skills.** Characterization Tests, Definition of Done Verifier and Test Gap Analysis are built.
