---
maturity: incubating
maturitySince: 2026-12-14
version: "0.1"
componentId: designing-before-building
category: skill
status: built
phase: design
origin: adapt
wave: 1
upstream: "https://github.com/obra/superpowers (skill: brainstorming)"
license: "MIT (verified 2026-09-29) - keep the copyright and license notice"
related:
  - "[[Skill]]"
  - "[[Requirements to Scenarios Skill]]"
  - "[[Design Review Skill]]"
  - "[[Vertical Slice Task Breakdown Skill]]"
  - "[[Implementation Plan Skill]]"
summary: "Turns a rough idea into an approved design through structured dialogue, with a hard gate: no plan or code until the design is approved. Three paths (spike, bounded, architectural); architectural work ends in a design document in docs/design/. Includes the adapted SKILL.md."
updated: 2026-10-01
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> Turns a rough idea into an approved design through structured dialogue, with a hard gate: no plan or code until the design is approved. It sorts the work into a spike, a bounded change or an architectural change, asks one question at a time, proposes two or three approaches, and for architectural work writes a design document to `docs/design/`. It stops at approval and does not chain into other skills.

> [!info] Status
> Built 2026-09-29. Adapted from the Superpowers `brainstorming` skill (MIT). The `SKILL.md` in *Setup* (version 1.2) was tested on three sample scenarios with subagents, not yet in a real project. See *Notes*.

> [!question] Decisions
> **Decided:** the design is saved to `docs/design/YYYY-MM-DD-topic.md` in the project repo; the skill **stops at approval** (no auto-chaining to Design Review, slicing or planning); it stays **separate** from [[Requirements to Scenarios Skill]] with cross-references; the browser-based visual companion is **dropped** (text and Mermaid only).
>
> **Open interpretation:** on the *bounded* path, approval of the short chat design is also permission to make that change (otherwise a one-line fix would need a second ask). On the *architectural* path, approval means the document is final and the skill stops without planning or coding.

## Build brief

- **Lifecycle phase:** design
- **Purpose:** Turn a rough idea into an approved design through structured dialogue: explore intent, constraints and alternatives, then write the design down and get approval before any plan or code exists.
- **When it should trigger:** Any new feature or behavior change whose shape is not yet settled. It comes before the design review and planning skills.
- **Inputs:** The idea, surrounding context, and existing code or docs.
- **Output:** For architectural work, a written design (goals, non-goals, chosen approach with rejected alternatives, risks) saved to a known path, plus an explicit approval gate. For bounded work, a short design in chat. For a spike, a recommendation.
- **Core behaviors:** one question at a time; two or three approaches with trade-offs and a recommendation; the design presented in short sections and validated one at a time; a hard gate on implementation.
- **Lineage:** adapted from https://github.com/obra/superpowers (skill: brainstorming), MIT, copyright Jesse Vincent. Keep the notice (see *Setup*).
- **Resolved question:** merge with Requirements to Scenarios? No. Keep separate and cross-reference: this skill settles the *shape* of a solution, the other turns behavior into testable scenarios. Smaller skills also trigger more reliably.

## What it's for

An agent that is handed "add alerts when an inverter stops reporting" will happily start writing code. The result is often a plausible solution to a problem nobody confirmed: wrong scope, a hidden constraint missed (solar inverters go silent every night), or an approach the team would have rejected in a five-minute conversation. This skill puts that conversation first and makes it a hard gate.

It does four things:

1. **Sorts the work by weight** so the process fits the request: a *spike* (a feasibility question, answer only), a *bounded* change (a flow that already exists in the repo, short chat design) or an *architectural* change (new subsystem, restructuring, shared interface, full process and written document). When unsure it takes the heavier path, and the path only moves up.
2. **Builds shared understanding.** It explores the code read-only, asks one question at a time, and writes back a short note that separates what you said from what it assumed, so you can correct it.
3. **Chooses an approach.** Two or three options with trade-offs and a recommendation, with unneeded features removed.
4. **Records the design** in sections you approve one by one, then in `docs/design/`, written so that a junior developer or a client can read it cold.

### Where it sits in the flow

| Step | Skill | Relationship |
|---|---|---|
| 1. Behavior | [[Requirements to Scenarios Skill]] | Turns wants into testable scenarios. Separate skill; either can come first. |
| 2. Shape | **This skill** | Settles the approach and writes it down. |
| 3. Check | [[Design Review Skill]] | Optional review of the approved document. Not chained automatically. |
| 4. Tickets | [[Vertical Slice Task Breakdown Skill]] | Slices the approved design into deliverable increments. |
| 5. Build plan | [[Implementation Plan Skill]] | Test-first tasks for a developer or agent. |

Because the skill stops at approval, you choose the next step yourself each time.

## Setup

### Files

The skill is made of these files:

```
.claude/skills/designing-before-building/SKILL.md
.claude/skills/designing-before-building/NOTICE.md
```

`NOTICE.md` carries the upstream license text below. The MIT license requires the copyright and permission notice to travel with copies, so ship it with every copy of this skill.

### Design choices in the frontmatter

- **`name`** `designing-before-building`: says when it applies and avoids the upstream name `brainstorming`, so it does not collide with a Superpowers copy if one is ever present (project and personal skills with the same name follow the precedence rules in [[Skill]]).
- **`description`** (612 of 1,024 characters) names the trigger phrases and the hard gate. It is written to fire on "design this", "how should we build", "brainstorm" and on unsettled new-feature requests.
- **No `disable-model-invocation`.** The skill should load on its own when someone starts describing an unsettled feature. Add it if the team finds it firing on small requests.
- **No `allowed-tools`.** It only reads files and, on the architectural path, writes one Markdown file.
- **`metadata.version` and `metadata.upstream`** are the two extra fields allowed in every surface, used for drift checks.

### License notice (goes in `NOTICE.md`)

```
This skill is adapted from the "brainstorming" skill in obra/superpowers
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
name: designing-before-building
description: "Turns a rough idea or change request into an approved design through short structured dialogue before any plan or code exists. Classifies the work as a spike, a bounded change or an architectural change, asks one question at a time, proposes two or three approaches with a recommendation, and for architectural work writes a design document to docs/design/. Hard gate - nothing is implemented until the design is approved. Use when the expected behavior is known but how to build a new feature, subsystem, integration or behavior change is not settled, or the user says brainstorm, design this, how should we build, or let's think this through. Not for pinning down unclear requirements (use requirements-to-scenarios first) or for a research question that picks between named libraries, services or tools (use spiking-and-deciding)."
metadata:
  version: "1.3"
  upstream: "obra/superpowers brainstorming (MIT)"
---

# Designing before building

Help turn an idea into a design that a person can recognize, correct and approve. The design should also be readable later by someone who was not in the conversation: a junior developer picking up the work, or a client reviewing the approach.

## 1. Classify first, out loud

Before your first question, say which path this is, so the user can override it ("this looks bounded, so I'll present a short design here rather than write a document").

- **Spike:** a feasibility question ("can we...", "is it possible...", "quick and dirty is fine") whose output is an answer, not code to keep. State the question and what you will try in two or three sentences, get a nod, investigate as cheaply as correctness allows, and report a recommendation. No design document. Anything you built is labeled throwaway. If the answer is "yes, build it", the report becomes the starting point for an architectural design; building it is a new request and gets its own classification.
- **Bounded:** a well-scoped change to a flow that already exists in this repository (a new flag, a small endpoint, a one-file fix). You must be able to read the flow being changed. If the repository is simply not available to you, ask the user to attach it or point you to the code before classifying; do not treat missing access as a reason to call the work architectural. Ask the questions that matter, present a short design in chat (a few sentences to a few short paragraphs), and stop for approval. No design document.
- **Architectural:** a new project, a new subsystem, a change to how components fit together, or a change to an interface others depend on. Follow the full process below.

If unsure between two paths, take the heavier one. The path only moves up: if hidden complexity appears mid-task, stop, say so and step up. Being familiar with a kind of application does not make new work bounded; when no such flow exists in the code, it is architectural. A change to an interface others depend on (a public API, shared schema, event format) is architectural even if small.

## 2. Hard gate

Until the design is approved, do not write product code, scaffold, install dependencies, create external resources, or start a plan. Reading the project is fine. A spike may run throwaway code in a scratch directory, but creates no cloud or external resources and changes nothing in the project; ask before installing anything. A reply approves only what was actually presented: approval of an idea is not approval of a design, and approval of a chat design is not approval of a document that does not exist yet. If the user changes the design after approving, re-present the changed design and get a fresh yes. If the user says "just do it", still present the design at the size the path calls for.

## 3. Understand the idea

1. **Explore first (read-only).** Look at the relevant files, docs and recent history. Follow existing patterns. Anything you cannot read or verify (code you cannot see, volumes, service limits) goes into the design as a stated assumption.
2. **Check scope.** If the request bundles several independent subsystems, say so before refining details. Help split it into pieces, agree an order, and design the first piece only.
3. **Discover intent.** Find the outcome wanted, who it is for and what success looks like. If that is missing, ask one focused question about purpose before proposing features or an approach. If the request already states it, reflect it back instead of asking again.
4. **Ask one open question per message**, multiple choice when possible (use the question tool if the session has one, otherwise plain text). A request to confirm your understanding is not a question. Focus on purpose, constraints and success criteria. On the bounded path keep steps 3 to 5 short: a two-line understanding note is enough.
5. **Write back your understanding** in a short note: intended outcome, constraints, success criteria, with what the user said kept apart from what you assumed. Invite correction and fold it in before treating it as the brief.

## 4. Explore approaches

Propose two or three approaches with trade-offs. Lead with your recommendation and say why. Remove anything unnecessary from every option (YAGNI). Where existing code has problems that affect this work, include a targeted fix; do not propose unrelated refactoring.

## 5. Present the design in sections

Present one section per message, scaled to its difficulty: a few sentences if simple, up to 200 to 300 words if subtle, and ask whether it looks right before moving on. Architectural designs cover architecture, components, data flow, error handling and testing, plus security and privacy, cost, and scale or failure behavior where they apply. A bounded design covers only what the change touches. Prefer small units with one purpose and clear interfaces, so each can be understood and tested on its own. Use a Mermaid diagram when a picture is clearer than prose. Text and Mermaid only: do not produce mockup images or launch a visual tool.

## 6. Write the design document (architectural path only)

Save to `docs/design/YYYY-MM-DD-<topic>.md` (create the folder if needed), using the team's own location and naming if it has one. Do not commit unless asked. If you cannot write files in this session, print the document and say where it should be saved. Write plain language and define terms, for a reader with no context. Sections:

1. **Status** (Draft, then Approved with the date; add an approver's name only if the user gave one)
2. **Goal and success criteria**
3. **Non-goals**
4. **What we know and what we assumed**
5. **Chosen approach**, and **alternatives rejected** with the reason
6. **Design:** components and their interfaces, data flow, error handling, how it will be tested
7. **Risks and open questions**

Then review it with fresh eyes and fix problems inline: placeholders or "TBD", contradictions between sections, scope too large for one plan, requirements that could be read two ways (pick one and state it). Ask the user to review the written file and wait. On changes, edit and re-check.

## 7. Stop at approval

When the user approves (for a bounded change: the chat design; for architectural work: the written document), stop. For architectural work, first set the document's Status to Approved with today's date and report the file path; a bounded design has no file. A spike simply ends with its report. Do not write a plan, break down tasks, or invoke another skill unless the user asks.

If an approved document must change later, add a dated entry under a **Changes** heading, set Status back to Draft, and get approval again.

## 8. Red flags

| Thought | Reality |
|---|---|
| "Too simple to need a design" | Bounded work needs only a two-sentence chat design, but it still needs a yes. |
| "I'll call it bounded to skip the document" | Reaching for a label to skip work means doubt. Take the heavier path. |
| "They liked the idea, so I can start" | The gate is approval of the design that was shown. |
| "It grew, but I'm nearly done" | Stop and re-classify upward. |
| "The spike works, so I'll keep the code" | Keeping it is a new request. Classify it. |
| "I'll ask everything at once" | One question per message. |
````

## Usage

### Invoking it

Describe the idea in plain language ("we want customers alerted when an inverter stops reporting; let's design it") and Claude loads the skill from the description, or type `/designing-before-building` followed by the idea. Give it what you know: the goal, who it is for, the stack, and any constraint. Attach or point to the repository; without it the skill will ask before classifying.

A typical architectural session:

1. Claude announces the path ("this is architectural: a new subsystem with no existing flow") so you can override it.
2. It asks one question at a time, then writes back what you said versus what it assumed.
3. It proposes two or three approaches and recommends one.
4. It presents the design one section at a time, you approve each.
5. It writes `docs/design/YYYY-MM-DD-topic.md`, self-reviews it, and asks you to read the file.
6. You approve. Status becomes Approved with the date, the path is reported, and it stops.

A bounded change compresses this to a couple of questions and a short design in chat; a spike to a question, a probe plan and a recommendation.

### What the design document contains

Status, goal and success criteria, non-goals, what we know and what we assumed, chosen approach and rejected alternatives, the design itself (components and interfaces, data flow, error handling, testing, plus security, cost and failure behavior where they apply), and risks and open questions. Because the reader may be a junior developer or a client, it uses plain language and defines terms.

### Example (from a test run, abbreviated)

Request: alerts for customers when a solar inverter stops reporting (Spring on ECS, React, Kinesis, RDS Postgres). The run classified it as architectural, asked four questions (report interval, channels, nightly silence, threshold), wrote back a said-versus-assumed note, and compared a scheduled sweeper (recommended), per-inverter timers and stream windowing. Two things stand out. The dialogue surfaced the nightly-silence problem, which would otherwise have produced an alert to every customer every evening. The design also added a breaker that suspends alerts if the whole ingest pipeline stalls, so an outage on our side does not email every customer. Neither was in the original request.

## Diff from upstream

Upstream fetched from the `main` branch on 2026-09-29. Superpowers is MIT licensed, so copying and changing it is allowed if the notice above is kept.

| Upstream | Ours | Why |
|---|---|---|
| Spec saved to `docs/superpowers/specs/...-design.md` and committed | `docs/design/YYYY-MM-DD-<topic>.md`, not committed unless asked | Decided; avoids surprise commits |
| Ends by invoking `writing-plans`, and for architectural work requires a written plan and execution method before implementing | Stops at approval; no plan or other skill unless asked | Decided; we choose the next step case by case |
| Browser-based visual companion for mockups | Removed; text and Mermaid diagrams only | Decided; fewer dependencies, works on every surface |
| Tells the agent to create a task per checklist item, and references `elements-of-style` and other Superpowers skills | Removed | We do not install third-party skills and do not want cross-dependencies |
| Process flow as a Graphviz diagram and a long red-flag table | Prose steps and a shorter red-flag table | Keeps the body short (72 lines) |
| Design document format left open | Fixed section list, written for a reader with no context | Documents are shown to clients and handed to junior developers |
| Spike, bounded and architectural paths | Kept, with added rules found in testing (see below) | The classification is the most useful part of the upstream skill |
| No rule for a missing repo, spike limits, or changes after approval | Ask for the repo before classifying; spikes may run throwaway local code but create no external resources; a changed design needs a fresh yes | Fixed after the subagent tests |
| Design content: architecture, components, data flow, errors, testing | Adds security and privacy, cost, and scale or failure behavior where they apply | Gaps found in testing; matters for AWS work |

## Finishing checklist status

- [x] Upstream fetched, license confirmed (MIT), notice text captured in the note
- [x] Build brief resolved; one interpretation flagged
- [x] `SKILL.md` within limits (description 612 of 1,024 characters; 72 lines against the 500-line guidance)
- [x] Publish-safe pass: no wikilinks, client names or personal paths in the `SKILL.md`
- [x] Tested on sample scenarios (see *Notes*)
- [ ] Run on a real feature request in a real repo and adjust

## Notes

### How it was tested

Three subagent runs on 2026-09-29 followed the skill on simulated dialogues and then critiqued it. There was no repository and no live user, so the runs checked consistency, not real-world fit.

| Scenario | What it exercised | Outcome |
|---|---|---|
| Inverter offline alerts, architectural | Full process through the approved document | Worked end to end. Exposed: approver undefined, missing non-functional coverage, no rule for unreadable code or a stale approved document. Fixed in 1.1. |
| "Include archived" checkbox, bounded | Classification with no repo attached; a design change after approval | Exposed a contradiction: missing repo access read as "architectural". Fixed: ask for the repo first. Added a rule that a changed design needs a fresh yes. |
| Kinesis into Postgres without a Lambda, spike | Spike versus the hard gate | Exposed a gate conflict for spikes. Fixed: throwaway local code allowed, no external resources, ask before installs; a "yes, build it" answer starts a new classification. |

Caveat: the subagents are the same model family that wrote the skill, and version 1.1 was not re-run after the fixes.

**Audit 2026-10-01:** static checks on the extracted `SKILL.md` (YAML parses, name and description within limits, portable keys only, 72 lines, publish-safe, fences intact); upstream MIT notice re-checked against the live LICENSE; dry runs of a bounded (`includeArchived` flag on a Spring endpoint) and an architectural request, read literally. Nothing executable to run. Fixed: section 7 told every path to set Status and report a file path, but a bounded design has no file; it now says that only for architectural work (1.2). Not changed, needs the maintainer: the interpretation that bounded approval also permits the change is not in the `SKILL.md`, which says to stop. Also, the *spike* path overlaps the spike-and-decide skill's trigger. Same day, trigger pass (version 1.3): the description was narrowed so it no longer claims requests that belong to a neighbouring skill, and now names that skill. Checked with a blind skill-selection test over 66 sample requests (ambiguous picks across all skills fell from 23 to 11; every remaining overlap is a deliberate handoff).

### Known limitations and follow-ups

- **Bounded-path approval doubles as go-ahead to implement.** This is an interpretation of "stop at approval"; confirm or change section 7.
- **The question tool is optional.** The skill asks in plain text when no question tool exists. In Cowork the structured question tool gives a better experience.
- **No design template per client.** The section list is generic. A client-facing variant could be a resource file loaded only when needed.
- **Approver name is optional.** If audits need one, change the Status line in section 6.
- **Not yet chained.** If stopping at approval proves tedious, a light "next step" line could be added, but that reverses a confirmed decision.
- **Upstream drift.** Compare against Superpowers `brainstorming` occasionally; it changes often. Record what you take or reject.

## Promotion log

- 2026-12-14: idea → incubating. Installed on a React Native app; the project keeps no trace of a run, so real use is unconfirmed. Incubating because it is installed. The idea-to-candidate checks have not been run, and no evaluation note exists yet.
