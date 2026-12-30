---
maturity: incubating
maturitySince: 2026-12-14
version: "0.1"
componentId: requirements-to-scenarios
category: skill
status: built
phase: discovery
origin: adapt
wave: 2
upstream: "https://github.com/mattpocock/skills (skills: grill-me and grilling)"
license: "MIT (verified 2026-09-30, Copyright (c) 2026 Matt Pocock) - keep the copyright and license notice"
related:
  - "[[Skill]]"
  - "[[Cucumber BDD Skill]]"
  - "[[Vertical Slice Task Breakdown Skill]]"
  - "[[Design Brainstorm Skill]]"
  - "[[Spike and Decision Record Skill]]"
  - "[[Test-Driven Development Skill]]"
  - "[[Project Setup Skill]]"
summary: "Interviews the requester one question at a time, each with a recommended answer, until ambiguity is gone, then writes the agreed behavior as Given/When/Then scenarios labeled must-have or nice-to-have, with open questions and Draft marking. Adapted from Matt Pocock's grill-me and grilling skills. Includes the adapted SKILL.md and the output template."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Takes a vague ask or a ticket with no acceptance criteria and interviews the requester, one question at a time with a recommended answer for each, looking up anything the repository can answer itself. When the interview is finished it writes the agreed behavior as Given/When/Then scenarios in business language, reusing the wording of existing feature files, each labeled must-have or nice-to-have, with open questions and assumptions listed and any unconfirmed scenario marked Draft. It writes text for review, not code.

> [!info] Status
> Built 2026-09-30. Adapted from the `grill-me` and `grilling` skills in `mattpocock/skills` (MIT). The `SKILL.md` in *Setup* (version 1.2; audited 2026-10-01) was tested by two subagent runs on a small Spring and Cucumber sample: one simulated a full interview with a requester who did not know two answers, the other ran with nobody to ask. A real interview with a live requester has not been done. See *Notes*.

> [!question] Decisions
> **Decided:** **one question at a time** (upstream asks a whole round at once; we keep each question's recommended answer from upstream); output is **draft text first**, then pasted into whichever tracking tool the team uses (Jira, GitHub issues or another) or saved as a feature file, as with [[Vertical Slice Task Breakdown Skill]]; unanswered branches are **parked as open questions with a recommended answer, and dependent scenarios are marked Draft**; coverage is **happy path, edge cases and failures, each labeled must-have or nice-to-have**.
>
> **Open interpretation:**
> - The skill **never marks anything Approved**; the requester or team does that. Scenarios are Draft until the requester confirms the shared understanding in the session, and only non-Draft approved scenarios go to [[Cucumber BDD Skill]].
> - The stub asked whether it writes feature files directly. I kept it to **text only** unless asked, since you chose draft text first. Feature-file authoring belongs to the BDD skill.
> - In an **unattended run** with nobody to ask, it writes scenarios from its own recommended answers, all marked Draft, and tags each as a near-certain or guessed assumption so reviewers can triage.
>
> **This closes the open item on [[Vertical Slice Task Breakdown Skill]]**: acceptance criteria are Given/When/Then scenarios from this skill (confirm that the Vertical Slice note should say so).

## Build brief

- **Lifecycle phase:** discovery
- **Purpose:** Interview the requester until the ambiguity is gone, then emit acceptance criteria as Given/When/Then scenarios that can become Cucumber feature files.
- **When it should trigger:** A new feature, ticket or vague ask arrives before design or code; a ticket has no acceptance criteria; someone says "grill me" or "pin this down".
- **Inputs:** The request or ticket text, links to related material, and the repository (existing `.feature` files, related code).
- **Output:** Confirmed assumptions, open questions with recommended answers, out-of-scope items, new wording needed, and scenarios S1, S2, ... labeled must-have or nice-to-have, with Draft marks, as text for review.
- **Core behaviors:** look up facts in the repository before asking; one question per message with a recommended answer; work down a decision tree; stopping rule with confirmation; scenarios in business language reusing existing wording; proposals kept out of the set; hand-off that names where the scenarios go.
- **Where it fits:** Cucumber/BDD teams with high developer turnover: written scenarios act as team memory and give junior developers an unambiguous target. Output works for Jira, GitHub issues or a feature file.
- **Lineage:** adapted from https://github.com/mattpocock/skills (`skills/productivity/grill-me` and `grilling`), MIT, Copyright (c) 2026 Matt Pocock. Earlier notes called the source "Grill Me" with the repo unlocated; this is it.

## What it's for

Requests arrive as a sentence: "add a loyalty discount". A developer who starts from that guesses at the rules, the boundary (does exactly five past orders count?), the failure cases and how it interacts with everything else, and the guesses get discovered in review or production. Junior developers have the hardest time because they do not know which questions to ask. This skill asks them, in order, and leaves the answers behind in a form the team can approve and automate.

What the skill does:

1. **Reads before asking.** Existing feature files (for wording), related code and docs. It never asks the requester something the repository can answer, and it tells the requester about gaps it found (for example, the repository has no notion of cancelled orders).
2. **Interviews one question at a time.** Each question comes with a recommended answer so "agree" is a valid reply, and the next question is the one that unblocks the most branches. It asks about behavior and outcomes, not classes or endpoints.
3. **Parks what cannot be answered.** "Ask Sam" becomes an open question with a recommended answer and an owner; branches that do not depend on it continue.
4. **Stops properly.** When every branch is answered or parked, it lists what is settled and asks the requester to confirm the shared understanding before writing scenarios.
5. **Writes scenarios for review.** Business language, concrete values chosen to make each rule observable (boundaries, rounding), one behavior each, ids S1, S2, must-have or nice-to-have, Draft where something is unconfirmed, and a *Proposed additions* list for cases the requester did not mention.
6. **Flags what the repository cannot express yet** (a new status, a new kind of record) as *New wording needed*, described as what the actor can observe, so the design step can decide.

### Where it sits in the flow

| Step | Skill | Relationship |
|---|---|---|
| Discovery | This skill | Turns a request into approved scenarios. |
| Design | [[Design Brainstorm Skill]] | Takes the approved scenarios and the *New wording needed* list as input. |
| Open decisions | [[Spike and Decision Record Skill]] | For an open question that needs research or an experiment rather than an answer. |
| Slices | [[Vertical Slice Task Breakdown Skill]] | Acceptance criteria for each slice are scenario ids from here. |
| Automation | [[Cucumber BDD Skill]] | Implements approved, non-Draft scenarios as written and proposes changes for approval. |
| Inner cycles | [[Test-Driven Development Skill]] | Unit-level red-green for the behavior the scenarios need. |

## Setup

### Files

The skill is made of these files:

```
.claude/skills/requirements-to-scenarios/SKILL.md
.claude/skills/requirements-to-scenarios/references/scenario-template.md
.claude/skills/requirements-to-scenarios/NOTICE.md
```

`NOTICE.md` carries the upstream license text. Ship it with every copy.

### Design choices in the frontmatter

- **`name`** `requirements-to-scenarios`. The description carries the triggers: a new feature, change or ticket before design or code, a ticket without acceptance criteria, "grill me" or "pin this down". Upstream `grill-me` sets `disable-model-invocation: true` and is typed by the user; ours is allowed to load on its own when a ticket has no acceptance criteria, and "grill me" still works as a trigger phrase.
- **Description** is 506 of 1,024 characters.
- **No `allowed-tools`.** It reads the repository and, for lookups, may use a sub-agent; grant tool permissions in the project settings.
- **`metadata.version` and `metadata.upstream`** are the two extra fields allowed in every surface, used for drift checks.
- **Output template in `references/`**, so it loads only when scenarios are written, keeping the `SKILL.md` at 63 lines.

### License notice (goes in `NOTICE.md`)

```
This skill is adapted from the "grill-me" and "grilling" skills in
mattpocock/skills (https://github.com/mattpocock/skills), used under the MIT
License.

MIT License

Copyright (c) 2026 Matt Pocock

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
name: requirements-to-scenarios
description: "Interviews the requester one question at a time, each with a recommended answer, until the ambiguity in a feature request or ticket is resolved, then writes the agreed behavior as Given/When/Then scenarios labeled must-have or nice-to-have, in business language, reusing the wording of existing feature files. Settles what the system should do, not how to build it. Use when a ticket has no or vague acceptance criteria, when the expected behavior of a new feature or change is still unclear, or when someone says grill me, pin this down or write the scenarios. Comes before design: how to build it belongs to designing-before-building, and turning approved scenarios into Cucumber code to authoring-cucumber-tests. Outputs reviewable text, not code."
metadata:
  version: "1.3"
  upstream: "mattpocock/skills grilling and grill-me (MIT)"
---

# Requirements to scenarios

Interview the requester until you share one understanding of what the change must do, then write that understanding down as scenarios the team can approve and later automate. Do not design or write code in this skill.

## 1. Start

1. Read the request or ticket and any linked material.
2. **Look up facts yourself.** Before asking anything, read the repository for what it already does: existing `.feature` files (for style and step wording), related code, API docs, nearby tickets. Never ask the requester for something you could find. When a question needs a fact you cannot find, say so and ask.
3. Say in two or three lines what you understood and what you found, including gaps: concepts the ticket assumes that the repository does not have (for example no notion of cancelled orders or past orders), which may mean more work than the ticket suggests. If the ticket is too vague to act on ("make it work properly"), your first question is about the goal and who it is for. Then start the interview.

## 2. The interview: one question at a time

Map the request as a **decision tree**: each open decision leads to others that depend on it. Work it down, asking the question whose answer unblocks the most branches; when two are equal, ask the cheaper one first.

- **One question per message.** Give your **recommended answer** with it, so the requester can reply "agree". Offer choices when there are few real options.
- Raise interactions with other features only when they exist in the repository or the ticket mentions them; do not invent features to ask about.
- Ask about behavior and outcomes in the requester's language: who does what, what they see or get, what must never happen, what happens when something is missing, invalid, duplicated, too late or not allowed. Not about classes, tables or endpoints.
- Cover, in roughly this order: the goal and who it is for; the main flow; the rules and limits (amounts, dates, statuses, permissions); failure and edge cases; what is explicitly out of scope; existing behavior that must not change; anything that affects other systems or another repository.
- When an answer raises a new branch, follow it. When an answer contradicts an earlier one, point it out and ask which stands.
- Separate **must-have** from **nice-to-have** as you go; ask when it is unclear, and if the requester labels only some items, ask about the rest.
- Restate any assumption you are about to rely on and ask for confirmation.

If the requester says "I don't know" or does not answer, do not guess silently: record it as an **open question** with your recommended answer, mark the branch blocked, and move on to branches that do not depend on it.

## 3. Stopping rule

The interview is finished when every branch has an answer or is parked as an open question, and nothing is being assumed silently. Then say so, list what is settled, and ask the requester to confirm that you share the same understanding before you write scenarios. Until they confirm, the scenarios are **Draft**; if they do not reply, say so and deliver them as Draft. If there is nobody to answer (an unattended run or a ticket with no requester), do not invent answers: go straight to section 4 using your recommended answers, and mark every scenario that rests on one as **Draft**. The *Confirmed* list then holds only repository findings, and the open questions carry the real decisions.

## 4. Write the scenarios

Write them as text for review. Use the template in `references/scenario-template.md`.

- The repository's wording wins over the template's example names: match existing feature files, and rely on an existing Background instead of repeating it (say you did).
- Match the wording of existing feature files: reuse their step phrasing and domain words so the steps can be reused. Note any deliberate difference.
- Business language only. No endpoints, field names, SQL, class names or UI element names unless the feature is about them.
- One behavior per scenario; a name that states the outcome; concrete values, not "some" or "valid". Choose values that make the rule observable: boundary values, and amounts that expose rounding. Earlier actions that set up state (past orders, a cancelled order) are history and belong in Given; say what happened in business terms.
- Cover the happy path, the edge cases and the failure cases that came out of the interview. Label each **must-have** or **nice-to-have**. Do not pad the set: a scenario nobody asked for and nobody would miss stays out. A case the requester did not mention goes under *Proposed additions*, not in the set. Unattended, the set holds behavior the ticket states or that is near-certain (a refused request for something that does not exist); everything else is a proposed addition or an open question. Tag each Draft scenario's basis: *assumption, near-certain* or *assumption, guess*, so reviewers can triage.
- Mark a scenario **Draft** if it depends on an open question or an unconfirmed assumption, and name the question. If a blocked branch cannot be expressed without inventing features, leave out the scenario and keep the open question.
- Steps or outcomes the repository cannot express yet (a new status, a new kind of record) go in *New wording needed*, described as what the actor can observe, not as design. They are questions for the design step.
- Give every scenario an id (S1, S2, ...) so tickets, plans and tests can refer to it.

## 5. Hand-off

Present: the confirmed assumptions, the open questions (each with its recommended answer and who can answer it), out-of-scope items, and the scenarios. Then ask where they should go (when nobody can answer, deliver the output as text and put that question in it). Offer: pasted into the tracking tool the team uses (Jira, GitHub issues or another) as a comment or in the ticket's acceptance-criteria field; saved as a feature file in the repository for review; or kept as text. Do not write feature files or step code unless asked. The skill never marks anything *Approved*; that is for the requester or team to do. Only scenarios that are not Draft and have been approved go to the Cucumber implementation step; say this.

## 6. Red flags

- Asking something the repository could answer.
- More than one question in a message.
- A recommended answer missing.
- Scenarios that mention screens, endpoints or tables.
- "Should", "appropriate", "quickly" or "valid" left in a scenario without a concrete value.
- Scenarios written before the requester confirmed the shared understanding (unless nobody can answer).
- Padding the set with cases nobody asked for.
- Changing the wording of approved scenarios later without asking.
````

### references/scenario-template.md

````markdown
# Output template

Keep this structure. Fill every section; write "None" where empty.

```
# <Feature name>: scenarios

Source: <ticket or request>   Date: <date>   Status: Draft (awaiting confirmation) | Draft (open questions remain) | Confirmed (awaiting approval)   (Approved is set by the requester or team, never by the skill)

## Confirmed
- <decision or assumption the requester confirmed, one line each; unattended: repository findings only>

## New wording needed
- <step or outcome the repository cannot express yet, as what the actor can observe>; <or: None>

## Open questions
- Q1: <question> - recommended: <answer> - who can answer: <role, name, or other team or repository> - blocks: S3, S5

## Out of scope
- <item>

## Scenarios

### S1 (must-have): <outcome in plain words>
Given <starting situation with concrete values>
And <more context, only if needed>
When <the one action or event>
Then <the observable outcome>
And <more outcomes, only if needed>

### S2 (must-have, Draft - depends on Q1; assumption, near-certain): <...>
...

### S3 (nice-to-have): <...>
...

## Proposed additions (not in the set)
- <case>: <why it might matter>
```

## Style rules
- Given sets up state, When is one action, Then states what the actor can observe. Do not put an action in a Given or an assertion in a When.
- A When that needs an earlier action treats that action as a Given (history).
- Use the same names for people, products and statuses everywhere: "a customer Ann", "an order of 3 pens at 2.00 each" (unless the repository's feature files word it differently, in which case they win).
- Scenario Outline with an Examples table only when several rows are the same behavior with different data, and say the table is complete.
- A Background only for lines every scenario needs, at most four lines.
- A scenario that cannot fail is not a scenario: each Then must be something that could be false.

## Example

```
### S1 (must-have): Bulk promo code takes 20% off a large order
Given a product "pen" priced at 2.00
And a promo code "BULK" that takes 20% off orders of 10 or more items
When Ann orders 10 pens with the code "BULK"
Then the order total is 16.00

### S2 (must-have): Bulk promo code is refused on a small order
Given a product "pen" priced at 2.00
And a promo code "BULK" that takes 20% off orders of 10 or more items
When Ann orders 9 pens with the code "BULK"
Then the order is refused
And the message says the code needs at least 10 items
```
````

## Usage

### Invoking it

Usually you do not: the description loads it when a ticket arrives without acceptance criteria. You can also say "grill me on this ticket" or "pin this down", or type `/requirements-to-scenarios`.

What you will see: Claude reads the repository, tells you in a few lines what it understood and what it found (including gaps), then asks one question at a time, each with a recommended answer. Reply "agree" or give your answer. When it runs out of questions it lists what is settled, asks you to confirm, and then produces the scenarios document. It then asks where the scenarios should go.

### Examples (from test runs on a small Spring and Cucumber sample)

**A vague ticket with a requester who did not know everything** ("add a loyalty discount to orders"). The simulated interview took 12 questions. Two were answered "ask Sam" (how the discount combines with other discounts, and whether the current order counts toward the five), so they became open questions with recommended answers, and the one scenario that depended on the second was marked Draft. The agent chose a new product price to make the rounding rule observable, and listed the wording the repository did not yet have ("past orders") under *New wording needed*.

**No requester at all** ("customers should be able to cancel an order, make it work properly"). The agent skipped the interview, asked eight open questions with recommended answers and owners, and wrote seven scenarios, all Draft, tagged as near-certain or guessed. It noted that the repository has no cancelled status and described the outcome as what the customer can observe, not as a design.

## Diff from upstream

The upstream `grill-me` skill is a one-line wrapper that calls the `grilling` skill, which holds the method (the design tree, rounds of numbered questions with a recommended answer, sub-agents for facts, a stopping rule). Both were read in full on 2026-09-30. `grilling` is our starting point; the changes are below.

| Upstream | Ours | Why |
|---|---|---|
| Asks the whole frontier of ready questions in one numbered round | One question per message, each with a recommended answer | Decided |
| Output is a shared understanding, nothing written | Output is Given/When/Then scenarios with ids, must-have or nice-to-have, open questions, out of scope | The skill exists to feed the BDD and slice skills |
| "Dispatch a sub-agent to find facts" | Read the repository yourself first, sub-agent optional | Works in every surface, including ones without sub-agents |
| Plan or design stress-testing in general | Requirements for features and tickets, with a coverage list (goal, main flow, rules, failures, out of scope, existing behavior, cross-system effects) | Purpose and audience |
| Done when the frontier is empty; "do not act until the user confirms" | Same rule, plus Draft marking when unconfirmed, open questions with owners, and a defined unattended path | Real tickets often have no one to ask |
| User-invoked only (`disable-model-invocation`) | May load on its own for tickets without acceptance criteria | Team memory: every ticket gets criteria |
| No output style | Business language, existing feature-file wording wins, concrete boundary values, no padding, proposals kept out of the set | Makes the scenarios reusable by the BDD skill |
| None | Never marks anything Approved | Approval belongs to the requester or team |

## Finishing checklist status

- [x] Upstream located (`mattpocock/skills`) and read in full; license confirmed MIT
- [x] Build brief resolved; three interpretations flagged
- [x] `SKILL.md` within limits (description 506 of 1,024 characters; 63 lines against the 500-line guidance)
- [x] Publish-safe pass: no wikilinks, client names or personal paths in the skill files
- [x] Tested by two subagent runs (see *Notes*)
- [ ] Try it with a live requester on a real ticket
- [ ] Decide whether [[Vertical Slice Task Breakdown Skill]] should name this skill as the source of acceptance criteria
- [ ] Decide how scenarios are published to Jira or GitHub issues (a connector would make the hand-off one step)

## Notes

### How it was tested

Two subagent runs on 2026-09-30 in copies of a small Spring and Cucumber sample (one feature file with two scenarios). The agents could read the repository but could not talk to a real requester.

| Scenario | What it exercised | Outcome |
|---|---|---|
| Simulated interview (loyalty discount), requester script with two unknowns | One question at a time, parking unknowns, stopping rule, scenarios, Draft marking | Worked: 12 questions, 8 scenarios, one Draft. Exposed: no defined outcome when the requester does not confirm, no statuses for a mixed set, speculative questions drawn from the skill's own example, no place for wording the repository lacks, an ordering conflict ("unblocks most" versus "cheapest"), values that cannot exercise a rule. Fixed in 1.1. |
| No requester (cancel an order, "make it work properly") | Unattended path, vague ticket | Worked: eight open questions, seven Draft scenarios. Exposed: "Confirmed" meaning nothing when nothing is confirmed, no way to tell near-certain assumptions from guesses, repository wording versus template names, what belongs in the set when nobody asked, where unattended output goes. Fixed in 1.1. |

Caveats: the requester was simulated by the same model family (from a script written to hold two unknowns); the fixes in 1.1 were not re-run; the test repository is tiny.

**Audit 2026-10-01:** Extracted the skill folder; frontmatter, limits, the template path and the publish-safe pass are clean. Fetched upstream `grill-me`, `grilling` and `LICENSE` from GitHub: the *Diff from upstream* table and `NOTICE.md` match (license text identical). Parsed the template's example scenarios with the Gherkin parser and checked the arithmetic. No live interview. Fixed in 1.2: the template's Status line gains *Confirmed (awaiting approval)*, the state after the requester confirms, which had no value; the example's Given now states the 20% rule and drops "valid", which the red flags forbid. Same day, trigger pass (version 1.3): the description was narrowed so it no longer claims requests that belong to a neighbouring skill, and now names that skill. Checked with a blind skill-selection test over 66 sample requests (ambiguous picks across all skills fell from 23 to 11; every remaining overlap is a deliberate handoff).

### Known limitations and follow-ups

- **No live requester yet.** Whether one question at a time feels right for a real person, and how long interviews run, is unknown. If it drags, the Rounds-with-recommendations option from upstream is the fallback, and it would reverse a confirmed choice, so ask first.
- **Tool hand-off is manual.** Pasting into Jira or GitHub issues is left to the user; a Jira connector would make it a step. Not built.
- **Repository lookups** rely on the agent finding the feature files and related code; in a large repository this may be slow or shallow.
- **Design boundary.** *New wording needed* must describe what an actor can observe and stop short of design; the test runs found this easy to cross, so watch it.
- **Dependencies on stubs.** None. [[Spike and Decision Record Skill]] is built.

## Promotion log

- 2026-12-14: idea → incubating. Installed on a React Native app; the project keeps no trace of a run, so real use is unconfirmed. Incubating because it is installed. The idea-to-candidate checks have not been run, and no evaluation note exists yet.
