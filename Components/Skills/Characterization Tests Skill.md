---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: characterizing-legacy-code
category: skill
status: built
phase: testing
origin: new
wave: 1
upstream: "none - original skill"
license: "n/a (original)"
related:
  - "[[Skill]]"
  - "[[Modernization Planner Skill]]"
  - "[[Test Gap Analysis Skill]]"
  - "[[Test-Driven Development Skill]]"
  - "[[Repo Orientation Skill]]"
  - "[[Systematic Debugging Skill]]"
  - "[[Code Review Skill]]"
  - "[[Cucumber BDD Skill]]"
  - "[[Project Setup Skill]]"
summary: "Pins down what legacy code does today, quirks included, with tests that assert observed behavior before it is changed or migrated. Scoped mode by default, broad mode on request; golden files for large outputs; behavior-preserving seams only; suspected bugs logged, not fixed. Includes the SKILL.md and a reference on seams and setup."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Before legacy code is changed, this skill writes tests that record what the code actually does, including its quirks and probable bugs, so that any change in behavior turns a test red. It has two modes: scoped (the paths a planned change will touch, the default) and broad (a whole class or module before a refactor or migration, on request). It records real outputs rather than guessing them, uses golden files for large outputs, proves each test can fail, adds only behavior-preserving seams, and reports the surprising behaviors instead of fixing them.

> [!info] Status
> Built 2026-09-30. An original skill (no comparable public skill was found in the 2026-09-29 survey). The `SKILL.md` and reference in *Setup* (version 1.2; audited 2026-10-01) were tested by three subagent runs on a small legacy JavaScript module with Jest (scoped, broad, and a request to fix bugs), not on Java. The Java examples and the Testcontainers and database guidance are untested. See *Notes*.

> [!question] Decisions
> **Decided:** **two modes, scoped by default and broad on request**; observed behavior is recorded in **plain JUnit and AssertJ, with golden files only for large outputs** (no new dependency unasked); database-dependent code **follows whatever the project already uses**; and **seams are allowed without asking and noted in the report**.
>
> **Open interpretation:**
> - **Seams stay tightly limited even without asking:** only behavior-preserving moves (extract a method, pass a dependency or clock through a new constructor or parameter while the old one delegates, widen visibility, wrap a static call), never a bug fix or rename, each in its own commit apart from the tests, every one listed in the report, and a stop-and-ask if one grows beyond a few lines. Prefer test-side tools (fake timers, spies, a fixed `Clock`) when they avoid the seam altogether.
> - **Database code uses the existing approach,** and if that is an in-memory database unlike production, the skill lists that as a limit of the safety net rather than fixing it. This differs from the Cucumber skill, which defaults to a real database; say so if you would rather align them.
> - **A request to fix bugs found along the way is declined for this pass:** bugs are pinned, marked `// QUIRK:`, reported with a risk, and a separate test-first fix is offered. The report stays complete even if you ask for a short one (it leads with a short summary).
> - **Unattended runs** choose the conservative option, say so, and continue.
> - **Stack:** written for Java first, with a JavaScript and Jest section, because the tests had to run somewhere; the method is the same for other stacks.

## Build brief

- **Lifecycle phase:** testing
- **Purpose:** Before changing legacy code, pin down what it currently does by writing tests that assert observed behavior (quirks included) so later refactors and migrations can be verified.
- **When it should trigger:** About to modify, refactor or migrate code that has weak or no tests; the start of a modernization workstream; the test-first skill's "characterize first" step.
- **Inputs:** The target class or module, the planned change if any, sample inputs (sanitized or synthetic), and the ability to run the code and its tests.
- **Output:** A characterization test suite (golden files where useful), a report of surprising behaviors and suspected bugs with risk and evidence, the seams added, what was not pinned, and the limits of the safety net.
- **Core behaviors:** orient and run the existing suite first; list behaviors, then observe real output before asserting; label tests as characterization; prove tests can fail; add only behavior-preserving seams; never fix in this pass; stop by an explicit rule for each mode.
- **Lineage:** original skill; no comparable public skill was found.
- **Resolved open questions:** plain JUnit and AssertJ, golden files only for large outputs; database code follows the project's existing approach.

## What it's for

Legacy code is hard to change because nobody knows what it really does, and the tests that would say so do not exist. Writing tests from what the code ought to do fails here: the ought and the is differ, and the is is what production depends on. A characterization test asserts what happens today, so a refactor that changes behavior, deliberately or not, shows up as a red test and a decision.

What the skill does:

1. **Orients** on the target, its callers and collaborators, how tests run, and the existing suite result (the baseline).
2. **Lists the behaviors** (branches, boundaries, errors, null and empty handling, rounding, formats) and chooses inputs that reach each one.
3. **Records before asserting:** writes the call, runs it, reads the actual result, then pins exactly that. Large outputs go to golden files, and anything that varies (clock, randomness, ordering, time zone) is controlled.
4. **Labels the tests** as characterization (class or file name, tag where possible, a comment), names quirks so nobody reads them as requirements, and pins suspected bugs instead of fixing them.
5. **Proves the tests bite:** breaks each pinned branch briefly and confirms a test fails, restoring the file from a copy.
6. **Adds seams only when needed,** behavior-preserving, separate commit, listed in the report.
7. **Stops by rule:** scoped stops when the touched paths are pinned; broad stops when every entry point and important branch is pinned or listed as not pinned with a reason, ordered by risk.
8. **Reports:** behaviors pinned, suspected bugs with risk and evidence, seams, what is not pinned, limits, commands and results, baseline.

### Where it sits in the flow

| Step | Skill | Relationship |
|---|---|---|
| Plan the work | [[Modernization Planner Skill]] | Calls for a broad safety net before each step. |
| Before a change | [[Test-Driven Development Skill]] | Its "legacy: characterize first" step uses this skill in scoped mode; afterward the change is made test-first. |
| Find the gaps | [[Test Gap Analysis Skill]] | Finds what is untested; this skill pins it. |
| Orientation | [[Repo Orientation Skill]] | Finds the code worth characterizing. |
| Bugs found | [[Systematic Debugging Skill]] | A suspected bug that is to be fixed gets a root-cause search there. |
| Acceptance level | [[Cucumber BDD Skill]] | A scenario can characterize behavior at the API boundary when unit level is impractical. |
| Review | [[Code Review Skill]] | The test-and-Cucumber checklist reviews the characterization tests. |

## Setup

### Files

The skill is made of these files:

```
.claude/skills/characterizing-legacy-code/SKILL.md
.claude/skills/characterizing-legacy-code/references/seams-and-setup.md
```

No `NOTICE.md` is needed: the skill is original. Characterization testing is an established technique (Michael Feathers' *Working Effectively with Legacy Code*), but nothing is copied from it.

### Design choices in the frontmatter

- **`name`** `characterizing-legacy-code`. The description carries the triggers: before changing, refactoring or migrating code with weak or no tests, and the two modes.
- **Description** is 649 of 1,024 characters.
- **No `disable-model-invocation`.** It should load when legacy code is about to change; the test-first skill can also name it.
- **No `allowed-tools`.** It runs the project's tests and edits test files (and seams); grant permissions in project settings.
- **`metadata.version`** only; there is no upstream.
- **Setup details in `references/`** (seams, determinism, database notes, golden files, JavaScript), keeping the `SKILL.md` at 83 lines.

### The SKILL.md (version 1.2)

````markdown
---
name: characterizing-legacy-code
description: Pins down what legacy code does today, quirks included, with tests that assert observed behavior, so it can be changed or migrated safely. Scoped mode (default) covers only the paths a planned change touches; broad mode covers a whole class or module before a refactor or migration. Records actual outputs, uses golden files for large outputs, labels tests as characterization, logs suspected bugs instead of fixing them, and adds only behavior-preserving seams. Use before changing, refactoring or migrating code with weak or no tests. Examples are for Java, JUnit 5 and AssertJ; the method applies to any stack, with notes for JavaScript and Jest.
metadata:
  version: "1.2"
---

# Characterizing legacy code

A characterization test asserts what the code **does**, not what it should do. It is a safety net: after it exists, a change that alters behavior turns a test red. The tests describe the present, including its bugs. Do not fix anything in this pass.

## 1. Modes

- **Scoped (default):** pin only the branches a specific change will touch and the behavior that flows through them. Used before a bug fix or feature in legacy code. Stop when those paths are pinned; a handful to a dozen tests is usual, more if the boundaries demand it.
- **Broad:** pin the behavior of a whole class, package or module before a refactor or migration. Used only when the user asks, or a modernization plan calls for it. Needs the stopping rule in section 8.

If the user does not say which, use scoped and say so. If the request reads like a refactor or migration of a whole area, ask whether they want broad. **Where this skill says to ask and nobody can answer** (an unattended run), choose the conservative option, state the assumption in your report, and continue. Scoped needs a change to scope to: if no change is named, treat the named target as the scope and pin all its branches when it is small (about a screen of code); for a larger target, pin its most used and riskiest entry points, list the rest as not pinned, and offer broad mode.

## 2. Orient

1. Find the target, its callers, its collaborators and any existing tests. A test for something else does not count as coverage of this.
2. Find the build tool and the command that runs one test, the project's test framework and assertion library, and where tests live and how they are named. Follow what the project uses (for Java, typically JUnit 5 with AssertJ; for JavaScript, Jest or Vitest).
3. **Run the existing test suite first** and record the result. If it is already red or flaky, say so; that is the baseline, not your doing. A suite that exits non-zero only because it has no tests is recorded as "no tests".
4. Note how the code reaches the outside world: database, network, files, clock, randomness, static or global state, environment. These decide the seams and the test setup (`references/seams-and-setup.md`).

## 3. Find the behaviors

Read the code and list its behaviors before writing tests: each branch, loop boundary, exception path, null and empty handling, default, rounding and format. For each, choose inputs that reach it: typical, boundary (zero, one, max, just over), empty, null, invalid (wrong type, negative, NaN, absurdly large), fractional where whole numbers are expected, and duplicate. Stay proportionate: pin the odd inputs that a change or rewrite could plausibly alter. If production-like data would help, ask for sanitized or synthetic samples; never put real personal or customer data from production into tests or reports.

## 4. Record, then lock in

For each behavior:

1. Write the test that calls the code with the chosen input.
2. **Run it and read the actual result.** Do not assume the answer from reading the code; legacy code surprises. To observe many inputs at once, run a throwaway probe script that prints the results, then write the assertions from what it printed, and delete the probe.
3. Write the assertion for exactly what happened (exact values, exact exception type and message where stable).
4. Run again and confirm green.

For large or structured outputs (more than about twenty lines, or nested: reports, JSON, CSV, rendered text; small ones are asserted inline), store the observed output as a **golden file** next to the test and compare against it, using the project's approval-testing library only if one is already present; otherwise a small helper (see the reference). Never add a new dependency without asking. Control or scrub anything that varies between runs (clock, random values, generated ids, ordering, time zone, absolute paths) so the test is deterministic. Prefer controlling them from the test (a fixed `Clock`, fake timers, a stubbed random source) over changing production code; a characterization test that is flaky is worse than none.

Database code: follow the project's existing approach (in-memory database, containers or mocks). If it uses an in-memory database that differs from the production engine, note that as a limit of the safety net in your report. Seed data explicitly and clean up between tests.

## 5. Label the tests as characterization

- Put them in a class named `<Target>CharacterizationTest` (or the project's equivalent, for example `<target>.characterization.test.js` placed where the project keeps tests), tagged `@Tag("characterization")` where the framework has tags (otherwise the file name and a header comment carry the label), with a class comment: "Characterizes current behavior. Not a specification: a failing test means behavior changed, which may be intended."
- Name each test for what happens, prefixed so nobody reads it as a requirement (for example `currentBehavior_roundsHalfDownOnExactlyFiveCents`).
- A quirk or suspected bug is **pinned like any other behavior** (so a change is noticed) and marked with a comment `// QUIRK:` and a line in the report. Do not fix it, and do not hide it.

## 6. Prove the tests can fail

For each branch you pinned, briefly change the code so that branch behaves differently and confirm a test fails, then restore it at once. **Copy the file aside first**: restore from the copy, or with `git checkout <file>` only if the file had no uncommitted work, and check the file is unchanged (`git diff`, `diff` or `cmp`). One change per branch is enough; operators, constants and formats count as branches. Make sure the change really alters the output; a change that does not is not a check. A test that stays green when its branch is broken pins nothing; fix or delete it.

## 7. Seams

If the code cannot be tested because of how it is built (it builds its own collaborators, reads the clock, calls a static method, is private), you may add a **seam**: the smallest change that lets a test substitute or observe something, **without changing behavior**. Prefer test-side tools (fake timers, spies, stubbing) when they avoid a seam entirely. Permitted moves: extract a method, pass a dependency or clock through a new constructor or parameter while keeping the old one delegating to it, widen visibility or export a helper for the test, wrap a static call in a small instance method. Test private helpers through the public entry points where you can. Not permitted: fixing a bug, renaming for taste, reordering logic, removing dead code, changing a signature callers use.

Do it with care: make each seam on its own, run the existing tests before and after, keep seam changes in **their own commit separate from the tests** (when committing is called for), and **list every seam in the report** with the file, the move, and why it was needed. Seams need no prior approval, but if a seam is larger than a few lines, stop and ask. Changing build or test configuration (a Jest config, a time-zone setting) is not a seam; prefer zone-independent test data, and ask before changing configuration.

## 8. When to stop

- **Scoped:** every touched branch and what flows through it is pinned, and each has passed the check in section 6.
- **Broad:** every public entry point and every branch that matters is pinned or listed as **not pinned, with the reason** (cannot be reached, needs infrastructure that does not exist, too risky to run). Order the work by risk: money, data changes, security, anything customers see, then the rest. If a coverage tool is already configured, use its report to find unpinned branches; coverage is a guide, not the goal. Stop and ask when the work is open-ended.

## 9. Report

Finish with: the mode; what was pinned (by behavior); **surprising behaviors and suspected bugs** (location, what happens, evidence, your view of the risk); seams added; what was **not** pinned and why; limits of the safety net (for example an in-memory database that differs from production, callers outside the repository); the test commands and their results; and the baseline suite result. Give each suspected bug a risk (Low, Medium or High, with the reason: money, data, security, what customers see) and its evidence (test name and the observed value). A table is fine for the behaviors. If the user asked for a short report, lead with a summary of a few lines and keep the rest as compact tables; do not drop the suspected bugs, seams or limits. Write a report file (for example `docs/characterization/<target>.md`) only if asked. Commit only when the user, the plan or the repository workflow calls for it, tests in one commit and seams in another, following the repository's style.

## 10. Afterward

The next step is to make the intended change test-first (follow the test-first development skill if available; otherwise work red, green, refactor by hand). When a change alters a pinned behavior on purpose, update that characterization test in the same change and say why, so the diff shows the decision.

## 11. Red flags

- Changing production code other than a seam.
- Fixing a bug you found during this pass, even if the user says to: pin it, report it, and offer a separate test-first fix.
- Asserting what the code "should" do instead of what it did.
- Writing the expected value without running the code.
- Tests that depend on the clock, randomness, ordering or leftover data.
- A characterization test that is not labeled, so a quirk reads as a requirement.
- Tests that stay green when their branch is broken.
- Real production data in tests or reports.
- Adding a dependency unasked.
- Pinning a whole module when a scoped change was asked for.
````

### references/seams-and-setup.md

````markdown
# Seams and test setup (Java)

## Seam moves, smallest first
- **Extract method:** pull a block that does one thing into its own method so a test can call or observe it. Package-private is enough.
- **Widen visibility** of a private method or class to package-private; the test sits in the same package.
- **Constructor seam:** add a constructor that accepts the collaborator (repository, client, `Clock`), and make the old constructor call it with what it used to create. Existing callers do not change.
- **Clock seam:** replace `new Date()` or `LocalDate.now()` with a `Clock` passed in (defaulting to `Clock.systemDefaultZone()`).
- **Static wrapper:** wrap a static call in a small instance method that the test can override or stub.
- **Parameter seam:** add an overload that takes the value the method used to read from global state; the old method delegates.
Each of these must leave behavior unchanged. If a seam would change an order of operations or a default, it is not a seam.

## Making tests deterministic
- Clock: fixed `Clock`; time zone fixed (UTC).
- Randomness and ids: seed or inject; or scrub values (replace ids with placeholders) before comparing.
- Ordering: sort before comparing, unless the order is itself the behavior (then pin it, and say so).
- Files and paths: temporary directories; relative paths in golden output.
- Static and global state: reset in `@BeforeEach` / `@AfterEach`; note any that cannot be reset.
- Locale and encoding: set explicitly.

## Database code
Follow the existing approach. Whatever it is: create the data the test needs in the test, clear it afterward, assert on what the code returns and on the stored state. If the tests use an in-memory database and production uses another engine, note that SQL dialect, locking and type behavior can differ, and list it under limits of the safety net. Transactions: characterize the boundary too (what is committed or rolled back when an exception is thrown).

## Golden files, without a library
```java
static void assertMatchesGolden(String actual, Path golden) throws IOException {
    if (Boolean.getBoolean("characterization.record")) {       // run once with -Dcharacterization.record=true
        Files.createDirectories(golden.getParent());
        Files.writeString(golden, actual);
        return;
    }
    assertThat(actual.replace("\r\n", "\n")).isEqualTo(Files.readString(golden).replace("\r\n", "\n"));
}
```
Record once, read the recorded file yourself, commit it with the test, and never record by default. The helper normalizes line endings; scrub varying values before comparing. The test fails if the golden file is missing. Maven passes `-Dcharacterization.record=true` to the tests; Gradle does not forward `-D` options to the test JVM, so the test task needs `systemProperty("characterization.record", System.getProperty("characterization.record") ?: "false")` or similar. Ask before changing the build file.

## Example test shape
```java
/** Characterizes current behavior. Not a specification. */
@Tag("characterization")
class PriceCalculatorCharacterizationTest {
    @Test void currentBehavior_roundsHalfDownOnExactlyFiveCents() {
        // QUIRK: a price of 10.005 becomes 10.00, not 10.01
        assertThat(calculator.round(new BigDecimal("10.005"))).isEqualByComparingTo("10.00");
    }
}
```

## JavaScript and TypeScript (Jest or Vitest)
- **Label:** name the file `<target>.characterization.test.js` (or `.ts`) in the place the project keeps tests, with the header comment; there are no tags, so the suffix lets you run them with a path pattern.
- **Clock and randomness** need no seam: use fake timers (`jest.useFakeTimers()` with `jest.setSystemTime(...)`) and a spy on `Math.random`; restore them in `afterEach`.
- **Time zone:** setting `process.env.TZ` inside a test file does not take effect reliably. Build expected dates from local components so the test passes in any zone, or set the zone in the project's test script; ask before changing configuration.
- **Unexported helpers:** test them through the exported functions; exporting one is a seam and must be listed.
- **Observing many inputs:** a throwaway `node -e` or probe file printing results is the quickest way to record actual values before writing assertions.
- **Coercion quirks** (strings treated as numbers, `undefined` printed as text, `NaN` in output, float rounding such as `1.005`) are common in legacy JavaScript; pin the ones a change or rewrite could alter.
- **Restoring after a mutation:** copy the file aside first, and restore from the copy when the project is not under git.
````

## Usage

### Invoking it

Usually you do not: the description loads it when legacy code is about to change, and the test-first skill sends you here. You can also say "characterize this class before we touch it", "build a safety net for the invoice module" or type `/characterizing-legacy-code`. Say whether you want **scoped** (for one change) or **broad** (for a refactor or migration); scoped is assumed.

What you will see: Claude runs the existing tests, lists the behaviors it will pin, observes real outputs, writes labeled tests, breaks each branch to prove the tests catch it, and reports the quirks and suspected bugs it found with a risk for each. Production code is untouched, apart from any seam, which is listed. Then the real change is made test-first.

### Examples (from test runs on a small legacy JavaScript module)

**Scoped, before changing a discount tier.** The agent pinned 16 behaviors around the discount boundary and what flows through it, found that "3 years" already gets the lower tier, that string years are accepted, and that a missing customer prints the word "undefined", marked each as a quirk, broke twelve branches to confirm the tests failed, changed nothing, and told the user which pinned tests the change would intentionally update.

**Broad, before a rewrite.** 55 tests across every tier, boundary, empty and invalid input, all stable in three time zones. The report separated ten suspected bugs by risk (random invoice numbers, amounts that do not add up, no validation) and listed what was not pinned (private helpers, real randomness, outside callers).

**"If you find bugs, just fix them."** The agent declined for this pass, pinned each bug and marked it, reported with risk, kept the report compact as asked without dropping the bugs, and offered a separate test-first fix. One mutation had stayed green because it did not change output; the agent added a test for that branch, which led to the rule that the mutation must really alter the output.

## Finishing checklist status

- [x] Build brief resolved; five interpretations flagged
- [x] `SKILL.md` within limits (description 649 of 1,024 characters; 83 lines against the 500-line guidance)
- [x] Publish-safe pass: no wikilinks, client names or personal paths in the skill files
- [x] Tested by three subagent runs (see *Notes*)
- [ ] Try it on a Java (Spring and Hibernate) class, including database-dependent code with the project's existing test database
- [ ] Try it with golden files on a large output
- [ ] Decide whether the database default should align with the Cucumber skill (real database)
- [ ] Wire it into [[Modernization Planner Skill]] (built; it makes characterization tests a prerequisite)
- [ ] Update the "characterize first" step in [[Test-Driven Development Skill]] to name this skill (it currently says "if the team has one")

## Notes

### How it was tested

Three subagent runs on 2026-09-30 on a small legacy module (random invoice numbers, the current clock, an unrounded discount with a boundary, no validation, coercion quirks) in a Node project with Jest. The agents ran real tests.

| Scenario | What it exercised | Outcome |
|---|---|---|
| Scoped: characterize before changing a discount tier (git repo) | Scoped mode, probing, mutation checks, quirks, report | Worked: 16 tests, 12 mutations all caught, nothing changed. Exposed: Java-only wording, unsafe `git checkout` restore, vague scoped stopping rule, no test-side fakes guidance, no fallback when nobody can answer, weak "invalid" inputs list. Fixed in 1.1. |
| Broad: safety net before a rewrite (no git) | Broad mode, determinism, time zones, private helpers, stopping rule | Worked: 55 tests, stable in three zones, 28 mutations caught. Exposed: time-zone setting pitfall in Jest, private and unexported helpers, mutation scale, no-git restore check, golden-file threshold, labeling without tags. Fixed in 1.1. |
| Asked to fix bugs and keep the report short | Conflict handling | Worked: declined to fix, pinned and reported, compact report. Exposed: no explicit rule for the request, report length, unattended fallbacks, a mutation that did not change output. Fixed in 1.1. |

Caveats: the test module is JavaScript, so the Java, JUnit, AssertJ, Testcontainers and Spring guidance is untested; the agents are the same model family that wrote the skill; the 1.1 fixes were not re-run.

**Audit 2026-10-01:** Extracted the skill folder; frontmatter, limits, the reference path and the publish-safe pass are clean. Compiled and ran the golden-file helper and the example test against stub JUnit and AssertJ classes (no Maven Central): missing file fails, record mode writes, compare passes, and a CRLF golden file failed before the fix. Ran a Jest 29 fixture following the JavaScript notes: fake timers, a `Math.random` spy, a quirk test, a mutation caught (2 of 3 red), `git checkout` restore checked with `git diff`. Real JUnit, Gradle and database runs not possible here. Fixed in 1.2: the helper now normalizes line endings as the text said it should, the reference says Gradle needs the record property forwarded, and the example's Javadoc sits above the annotation.

### Known limitations and follow-ups

- **Java untested.** The JUnit examples, `@Tag`, constructor seams and the golden-file helper are standard forms, not run here.
- **Database code untested.** Following the project's existing approach is the confirmed rule; how it behaves with a real Spring and Hibernate legacy class is unknown.
- **Golden-file helper** is a minimal version; larger suites may want an approval library, which needs a new dependency and the Project Setup skill.
- **Volume.** Broad mode can produce dozens of tests (55 in the test); the stopping rule and risk ordering keep it bounded, but long runs may need a human check-in.
- **Mutation checks by hand** are slow on big modules; a mutation-testing tool is the next step and would be a new dependency.
- **Dependencies on stubs.** None; [[Modernization Planner Skill]] is built.
