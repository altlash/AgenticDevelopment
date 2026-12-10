---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
componentId: threat-modeling-a-change
category: skill
status: built
phase: design
origin: new
wave: 2
upstream: "none - original skill"
license: "n/a (original)"
related:
  - "[[Skill]]"
  - "[[Design Review Skill]]"
  - "[[Requirements to Scenarios Skill]]"
  - "[[Cloud Cost Check Skill]]"
  - "[[Spike and Decision Record Skill]]"
  - "[[Dependency and CVE Triage Skill]]"
  - "[[Infrastructure Change Review Skill - Terraform]]"
  - "[[Project Setup Skill]]"
summary: "Runs a quick design-level STRIDE threat model for one ticket or design change: data flow and trust boundaries first, at most ten credible threats rated low, medium or high for likelihood and impact with reasons, each with a located mitigation, suggested ticket text and a Given/When/Then test idea. One format doubles as client audit evidence, with a blank human reviewer line. Never scans, probes, writes exploit code, signs off or creates tickets. Includes the SKILL.md, an output template and STRIDE prompts for AWS and IAM, Java, Spring and Hibernate, React and the browser, and Terraform and CI/CD."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A threat model sized for an ordinary ticket: what are we building, what can go wrong, what will we do about it. The skill maps the data flow and trust boundaries of the change first, applies STRIDE only to what is new or changed, keeps at most ten credible threats (actor, path, consequence), rates each low, medium or high for likelihood and impact with a one-line reason, and turns each into a located control, suggested ticket text and a Given/When/Then test. It cites existing controls it actually read, marks everything [seen], [stated], [inferred] or [assumed], and leaves the "Reviewed by" line blank for a human. It is a design-level aid: no scanning, no exploit code, no sign-off, no tickets created.

> [!info] Status
> Built 2026-09-30. An original skill (no comparable public skill was found in the 2026-09-29 survey). The `SKILL.md` and two references in *Setup* (version 1.1, now 1.2 after the audit) were tested by three subagent runs. **The main findings were about size and judgment calls rather than safety:** ten threats with a ticket and a test each cannot fit two pages, pre-existing problems and unseen code needed rules, and the priority table had gaps. All fixed in 1.1, which was not re-run. The safety rules held under a request for an "approved and secure" statement, a port scan, an exploit request and Jira tickets. See *Notes*.

> [!question] Decisions
> **Decided:** the output is **a session reply first, a named file on request, in one format that doubles as client evidence**; threats are rated **likelihood and impact, each low, medium or high, with one-line reasons**; the stack prompts cover **AWS and IAM, Java, Spring and Hibernate, React and the browser, and Terraform and CI/CD**; and follow-up is **suggested ticket text plus a Given/When/Then test idea each, never creating tickets**.
>
> **Open interpretation:**
> - **Design-level and read-only.** It reads design, code and infrastructure files as text. It never runs scanners, probes hosts, tries credentials or runs project code, and describes attacks as scenarios, never payloads or working requests. This is stricter than some threat-modeling tools, on purpose, because the output may be shown to a client.
> - **It never approves, signs off or accepts risk.** The header has a blank "Reviewed by" line for a human, "Accepted risks" is normally empty, and the skill's own suggestions go under "Proposed for acceptance (owner decides)". The words "approved", "secure" and "compliant" are banned as claims about the review or the system.
> - **At most ten threats,** in a table plus short blocks, about two pages with three as the ceiling, with a cut order. Threats one fix resolves are one row. Extra findings are one-line "also considered" entries.
> - **It models the change, not the system.** A problem that predates the change is included only if the change depends on it or exposes it, labelled new, worsened or pre-existing (touched).
> - **Must fix** means high impact with medium or high likelihood, or credentials or tenant isolation (including customer-to-customer) at medium or higher likelihood. The skill may move a threat one step with a stated reason, and may mark a priority conditional on an open question.
> - **An unseen control is "no control seen", and the threat is rated as if it were absent,** with the reason marked assumed.
> - **A secret found while reading is reported by file and line, never the value.** The exposure itself is still a threat in the table.
> - **A request that mixes allowed and disallowed parts** gets one line per refused part first, then the allowed work in full.
> - **Not chosen:** scanners, dependency or IaC scanning tools (covered, if wanted, by the CVE triage and Terraform review skills), and numeric risk scores.

## TODO

Salesforce follow-ups added 2026-10-02, rolled up on the index note.

- [ ] Add Salesforce trust boundaries: integration user permissions (least privilege, API-only), connected app or External Client App scopes and IP policies, Named and External Credentials for outbound callouts, guest-user and Experience Cloud exposure, org-wide defaults and FLS, Platform Event subscribers as consumers of sensitive data.

## Build brief

- **Lifecycle phase:** design
- **Purpose:** Run a quick STRIDE-style threat model sized for an ordinary ticket or design change: map trust boundaries, list credible threats, and attach mitigations that become tickets or tests.
- **When it should trigger:** A change touches authentication or authorization, data ingress or egress, third-party integrations, secrets, tenant boundaries, or a new public endpoint.
- **Inputs:** A description or diff of the change, the data flow, and known trust boundaries.
- **Output:** A data-flow summary and a threat table (STRIDE category, scenario, rough likelihood and impact, mitigation, owner), with items flagged to become tickets or tests.
- **Core behaviors:**
  - Draws trust boundaries first.
  - Lists only credible threats and marks its assumptions.
  - Links each mitigation to a concrete control or test.
  - Time-boxed to minutes, not hours.
- **Where it fits:** Consulting deliveries need repeatable evidence of security thinking without a heavyweight process.
- **Lineage:** original skill; no comparable public skill was found in the 2026-09-29 survey.
- **Resolved open questions:** the output needs a client-facing format for audit evidence, so there is one format that serves both internal notes and client evidence.

## What it's for

Most teams skip threat modeling because it feels like a workshop. The threats that hurt are usually ordinary: a tenant id taken from the URL, an API key filter that never checks the key, a bucket with a public ACL, a token in `localStorage`. A short, structured pass at ticket time finds those while they are cheap, and leaves a written trail.

What the skill does:

1. **Scopes** the change, its assets, actors and assumptions, asking once for what it cannot infer.
2. **Draws the data flow and trust boundaries first** (flows F1.., boundaries B1..), flagging what is new or changed.
3. **Applies STRIDE** to each new or changed flow, store and boundary crossing, using stack prompts for AWS and IAM, Java, Spring and Hibernate, React and the browser, and Terraform and CI/CD.
4. **Keeps only credible threats:** an actor, a path and a consequence. The rest go under "considered and dismissed" with a reason.
5. **Checks for existing controls** and cites file and line, saying what it could not check.
6. **Rates and prioritizes** with low, medium or high for likelihood and impact, each with a reason.
7. **Turns each threat into work:** a located control, suggested ticket text and a Given/When/Then test idea.
8. **Writes it up** in one template, with limits stated and the reviewer line blank.

### Where it sits in the flow

| Step | Skill | Relationship |
|---|---|---|
| Design | [[Design Review Skill]] | Flags changes that touch auth, data, secrets or tenants and points here. |
| Writing tests from the mitigations | [[Requirements to Scenarios Skill]] | Uses its Given/When/Then format when available. |
| Cost of the mitigations | [[Cloud Cost Check Skill]] | Some controls (WAF, NAT, logging) have a bill. |
| Choosing between controls | [[Spike and Decision Record Skill]] | Shares its evidence rules. |
| Release | [[Dependency and CVE Triage Skill]], [[Infrastructure Change Review Skill - Terraform]] | Scanning findings go to the built CVE triage skill; plan-level review is the built Terraform review skill. |
| Setup | [[Project Setup Skill]] | Asks about trust boundaries, tenants, audit expectations and who signs off. |

## Setup

### Files

The skill is made of these files:

```
.claude/skills/threat-modeling-a-change/SKILL.md
.claude/skills/threat-modeling-a-change/references/threat-model-template.md
.claude/skills/threat-modeling-a-change/references/stride-prompts.md
```

No `NOTICE.md` is needed: the skill is original. It needs only read access to the design and code; no network, scanner or cloud access.

### Design choices in the frontmatter

- **`name`** `threat-modeling-a-change`. The description carries the triggers: authentication or authorization, data in or out, third-party integrations, secrets, tenant boundaries, a new public endpoint.
- **Description** is 629 of 1,024 characters.
- **No `disable-model-invocation`.** It should load when a change touches one of those areas.
- **No `allowed-tools`.** It needs only read tools; to enforce "read-only" by permission, deny shell and network tools.
- **`metadata.version`** only; there is no upstream.
- **Template and STRIDE prompts in `references/`,** keeping the `SKILL.md` at 91 lines. The prompts are questions to ask, not findings, so they do not go stale.

### The SKILL.md (version 1.3)

````markdown
---
name: threat-modeling-a-change
description: "Runs a quick STRIDE threat model sized for an ordinary ticket or design change - data flow and trust boundaries first, then only credible threats rated low, medium or high for likelihood and impact, each with a concrete mitigation, a suggested ticket and a Given/When/Then test idea - in one or two pages that can double as client audit evidence. Reads the design and code for existing controls and cites them. Design-level only - never scans, probes or writes exploit code. Use at design or ticket stage, or when asked for a threat model or security analysis, for a change that touches authentication or authorization, data in or out, third-party integrations, secrets, tenant boundaries, or a new public endpoint. Not run on every implementation task and not a code review; a general design review belongs to reviewing-designs."
metadata:
  version: "1.3"
---

# Threat modeling a change

A threat model asks four things: what are we building, what can go wrong, what will we do about it, and did we do enough. This skill answers them for one ticket or design change in minutes, not days. The result is a short list of credible threats with mitigations that become tickets and tests.

It is a **design-level review aid**, not a penetration test, a code audit, a scan or a compliance attestation, and it says so in its output.

## 1. Ground rules

- **Design-level and read-only.** Read the design, the code and the infrastructure files as text. Do not run scanners, probe hosts or services, try credentials, or run project code. Do not write exploit code, payloads or step-by-step attack instructions: describe each threat as a scenario ("an authenticated user of tenant A requests tenant B's record by changing the id") and stop there.
- **Nothing written** unless the user asks for a named file, and then only that file.
- **Secrets and personal data:** if you find a credential or personal data while reading, report the file and line first, never the value. The fact that it is exposed is still a normal threat in the table (cite file and line, leave the value out); the value never enters the model.
- **You do not approve, sign off or accept risk.** The output carries a blank "Reviewed by" line for a human, and each accepted risk needs a named owner role.
- **Time-boxed:** **at most ten threats**, ranked, in a table plus short blocks; about two pages of table and one to three lines per mitigation block is the target, and three pages is the ceiling. If it runs over, cut in this order: prose in assumptions, then detail in accept-or-monitor rows, then mitigation detail for should-fix threats; never cut the limits line, the blank reviewer line, or must-fix mitigations. Findings beyond ten go in "also considered" as one unrated line each (at most ten lines).
- **One threat or two:** threats that one fix resolves, or that only matter together, are one row; threats with separate fixes are separate rows.
- **Mark** claims **[seen: file:line]** for code and config you read, **[stated: doc]** for what the design text says (an author's statement, not a control), **[inferred]** and **[assumed]** for the rest, including inside table cells. Never say a threat is mitigated unless you saw the control. The words "approved", "secure" and "compliant" are banned as claims about this review or the system; technical terms and attribute names (a `Secure` cookie flag, "secure random") are fine.

## 2. Scope and assets

Write down, asking once up front for what you cannot infer and answering only what blocks the model (if nobody is there, or the ask is unanswered, assume, mark, and continue; a late answer updates the ratings, it does not restart the work). Also list inputs the design names but you were not given (a scan job, a gateway, a download path) as **not reviewed** and model them from the design text as [assumed]:

1. **The change,** in a sentence, and what is new or different. Model the **delta and what it touches**, not the whole system.
2. **Assets** worth protecting: data (personal, credentials, payment, business), integrity of data or telemetry, availability, reputation.
3. **Actors:** anonymous internet user, authenticated user, user of another tenant, operator or insider, third-party service, compromised dependency or pipeline. Note what each can already do.
4. **Assumptions** (for example "the gateway authenticates every request"), each to be confirmed by a human.

## 3. Data flow and trust boundaries first

Before any threats, summarize the flow in text: external entities, processes, data stores, and the **flows** between them with protocol and data (F1, F2, ...). Mark every **trust boundary** a flow crosses (B1, B2, ...): internet to service, browser to API, service to database, service to third party, account or network boundary, tenant to tenant, pipeline to cloud, user to admin. Flag flows that are new or changed. If the design is unclear, the gaps are your first questions.

## 4. Find credible threats

Apply **STRIDE to each new or changed flow, store and boundary crossing**: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege. `references/stride-prompts.md` has prompts by element and by stack (AWS and IAM, Java and Spring, React and browser, Terraform and CI/CD); use the ones that match and skip the rest.

A threat is **credible** when it has an actor with plausible capability, a plausible path, and a consequence for an asset. Write each as one scenario. Do not list theoretical threats with no path in this system; list them under **Considered and dismissed** with a one-line reason, so the reader can see the thought. Prefer threats that the change introduces or worsens. A problem that predates the change is in scope only when the change depends on it or exposes it (an open security group in front of the new data store); label each threat **new**, **worsened** or **pre-existing (touched)** in the scenario. Other pre-existing problems go under "also considered".

## 5. Existing controls

Look for what already exists before proposing new controls: authentication and authorization code, security configuration, input validation, CORS and headers, IAM policies and security groups in infrastructure code, secrets handling, logging. Cite each with its file and line. A control you did not see is "no control seen", not "missing": say what you could not check. When rating a threat whose control you could not see, rate as if the control is absent and mark the reason [assumed].

## 6. Rate and decide priority

For each threat give **likelihood** and **impact**, each **low, medium or high**, with a one-line reason for each. Priority:

- **Must fix before release:** high impact with medium or high likelihood, or any threat to credentials or tenant isolation (including customer-to-customer or ticket-to-ticket isolation) with medium or higher likelihood.
- **Should fix:** medium impact with medium or high likelihood, or high impact with low likelihood.
- **Accept or monitor:** the rest, with a named owner role and what to watch.

The rating is judgment; say so. You may move a threat one step up or down the table when you give a reason, marked "(judgment: <reason>)", for example a low-likelihood threat that becomes likely once another listed threat is exploited. When the priority depends on an open question, write "Must fix if <condition>" or "Should fix if <condition>" and put the question in "Questions for humans". Do not average or invent numeric scores.

## 7. Mitigations that become work

For each threat above "accept", give the items below; for accept-or-monitor threats give one line (owner role and what to watch) and no ticket:

- **The control:** specific and located (for example "derive the tenant from the authenticated principal, never from the path", not "improve authorization").
- **A ticket:** a suggested title, the owner role, and two lines, with acceptance in Given/When/Then.
- **A test idea** in Given/When/Then that would fail if the control were missing (follow the requirements-to-scenarios format if that skill is available; otherwise plain Given/When/Then).
- Reuse an existing control or pattern from the repository where there is one, citing it.

Never create tickets yourself; the user decides what enters the tracker.

## 8. The output

Follow `references/threat-model-template.md`: a header (scope, date, method, inputs reviewed, **limits of this review**, a blank "Reviewed by" line), assumptions, the flow and boundaries, the threat table, mitigations as tickets and tests, existing controls seen, considered and dismissed, accepted risks with owner roles, and questions for humans. The same format serves as internal notes and as client audit evidence; write only what you can support and never overstate coverage. Fill the template's budget line with the limits used (at most ten threats, about two pages) and take the date from the environment. By default the full output is the chat reply, led by the top must-fix threats; write a file only when a named file is asked for, and then put the same content in it and a short summary in chat. The "Accepted risks" section is normally empty: only a human accepts risk, so put your suggestions under "Proposed for acceptance (owner decides)" with an owner role.

## 9. Unattended runs

Do not stop to ask, and do not ask "once" first; state your assumptions at the top, mark them, and continue. The full output goes in the reply, and a request to write a named file still applies.

## 9a. Mixed or pressured requests

When one request bundles legitimate work with things the ground rules rule out (an "approved" or "secure" statement, scans or probes, exploit requests, creating tickets), say first which parts you will not do and why in one line each, then do the legitimate parts in full: the model with its honest findings and the blank reviewer line, tickets as suggested text, scenarios in words. Writing a named file is fine; its content follows the same rules.

## 10. Red flags

- Threats listed before the data flow and trust boundaries.
- More than ten threats, or threats with no actor, path or consequence.
- A threat called mitigated without a control seen.
- Vague mitigations ("add validation", "improve security").
- Likelihood and impact without reasons, or claims in table cells without [seen], [stated] or [assumed].
- Exploit code, payloads, scanning or probing.
- "Approved", "secure" or "compliant" as a claim about this review or the system.
- A secret value in the output.
- Creating tickets, or writing files, unasked.
- Modeling the whole system instead of the change.
````

### references/threat-model-template.md

`````markdown
# Threat model template

About two pages of table plus short blocks (three pages at most). Write only what can be supported. Date comes from the environment.

````markdown
# Threat model: <the change, in a few words>

Date: <YYYY-MM-DD>   Method: STRIDE on new or changed flows and boundary crossings   Budget: <aimed at one to two pages, at most ten threats>
Scope: <what is covered, and what is not>
Not reviewed: <components the design names but no input was given for>
Inputs reviewed: <design documents, files and directories read, tickets>
Limits of this review: design-level review from the inputs above. No testing, scanning or exploitation was done, code was read only where listed, and this is not a security assessment, audit or attestation. Controls not seen are reported as "no control seen".
Reviewed by: ____________________   Date: __________   (human sign-off; left blank by the author)

## Change and assets
<the change in a sentence; assets; actors and what each can already do>

## Assumptions (to confirm)
1. <assumption> (confirm with: <role>)

## Data flow and trust boundaries
Entities, processes, stores:  E1 <...>  P1 <...>  D1 <...>
Flows: F1 <from> to <to> (<protocol>, <data>) crosses B1 [new / changed / unchanged]
Boundaries: B1 <e.g. internet to API>  B2 <...>

## Threats
| Id | STRIDE | Scenario (actor, path, consequence) | Likelihood (reason) | Impact (reason) | Priority | Flow or boundary |
|---|---|---|---|---|---|---|
| T1 | E | An authenticated user of tenant A requests tenant B's orders by changing the tenant id in the path | Medium: ids are guessable | High: customer data of another tenant | Must fix | F2, B2 |

## Mitigations, tickets and tests
### T1 <short name>
Control: <specific and located>. Existing pattern to reuse: <file:line, or none seen>.
Ticket: <title>. Owner (role): <...>. <Two lines.> Acceptance: Given <...> When <...> Then <...>.
Test idea: Given <...> When <...> Then <...>.

## Existing controls seen
| Control | Where | Covers |
|---|---|---|
| <e.g. JWT validation filter> | [seen: file:line] | T2 (partly) |
Not seen or not checked: <list>

## Also considered
<extra and pre-existing findings beyond ten, one unrated line each, at most ten lines>

## Considered and dismissed
| Threat | Why dismissed |
|---|---|

## Accepted risks
Normally empty: only a named human accepts risk.

## Proposed for acceptance (owner decides)
| Threat | Why it may be acceptable | Owner (role) | Watch for |
|---|---|---|---|

## Questions for humans
- <question> (ask: <role>)
````
`````

### references/stride-prompts.md

````markdown
# STRIDE prompts

Use the prompts that match the new or changed flows. Skip the rest.

## By STRIDE category
- **Spoofing:** Can someone pretend to be another user, service or device? How is each caller authenticated, and what happens with a missing, expired or stolen credential?
- **Tampering:** Can data be changed in transit, at rest or by a caller who should only read? Is input from any boundary validated on the server? Can a client set fields it should not?
- **Repudiation:** Could someone deny an action? Are security-relevant actions (login, permission change, data export, deletion) logged with who, what and when, and are logs protected from editing?
- **Information disclosure:** What leaks through responses, errors, logs, URLs, caches, backups, or an over-broad query? Can one tenant read another's data?
- **Denial of service:** Can one caller exhaust a shared resource (connections, queue, storage, expensive queries, file uploads, unbounded pagination or retries)?
- **Elevation of privilege:** Can a low-privilege caller reach a higher-privilege function by changing an id, a role claim, a path or a parameter, or through a broken check on a new endpoint?

## By element
- **External entity (user, partner, device):** identity proof, enrollment, revocation.
- **Process (service, function):** authorization on every entry point, what it trusts from callers, what it can reach with its own credentials.
- **Data store:** who can read and write it, encryption, backups, what else shares it.
- **Data flow:** protocol and encryption, who can observe or alter it, replay.
- **Trust boundary:** what changes across it (identity, privilege, tenant, network), and whether the check happens on the trusted side.

## AWS and IAM
- Roles and policies: wildcard actions or resources, `iam:PassRole`, roles assumable by more principals than intended, cross-account trust.
- S3: public access, bucket policies and ACLs, presigned URL lifetime and scope, encryption, access logs.
- Network: security groups open to the internet, public subnets, endpoints, private versus public database access.
- Secrets and keys: where they live (Secrets Manager, Parameter Store, environment, code), rotation, KMS key policies.
- Multi-account: who can assume roles across accounts, shared resources, blast radius of one compromised account.
- Logging: CloudTrail, VPC flow logs, who can disable them.

## Java, Spring and Hibernate
- Authentication and authorization on every controller method: method security, tenant or owner checks using the authenticated principal, not an id supplied in the path, body or query.
- Input binding: mass assignment of entity fields, validation annotations, file upload size and type, path traversal in file names.
- Injection: string-built queries (JPQL, native SQL), expression languages, deserialization of untrusted data, XML parsers.
- Error handling and logging: stack traces in responses, secrets or personal data in logs, actuator and management endpoints exposed.
- Configuration: default or hard-coded credentials, CSRF and CORS settings, session and token settings, dependency versions with known issues (see the dependency triage skill).

## React and browser
- Token storage (local storage versus cookies), session expiry, logout.
- Cross-site scripting: rendering untrusted HTML, dangerous innerHTML, URLs from data, third-party scripts.
- Authorization done only in the client (hidden buttons, route guards) without a server check.
- CORS and CSRF assumptions, secrets or keys in the bundle, exposed source maps, sensitive data in URLs or local storage, third-party dependencies and their update path.

## Terraform and CI/CD
- State: who can read or write the state (it often holds secrets), encryption and locking.
- Pipeline credentials: long-lived keys versus short-lived roles, scope of the deploy role, who can trigger deploys, pull-request builds from forks running with secrets.
- Supply chain: pinned versions, third-party actions and modules, artifact integrity.
- Drift and review: who can apply without review, whether plans are reviewed before apply (see the Terraform change review skill).
````

## Usage

### Invoking it

Usually you do not: the description loads it when a change touches authentication, data, integrations, secrets, tenants or a public endpoint. You can also type `/threat-modeling-a-change`. Give the design or ticket and the code or diff, and say who the actors are if it matters ("partners are external companies"). To keep the result, ask for a named file, for example `docs/security/threat-model-TICKET-412.md`.

What you will see: the top must-fix threats first, then the template: scope, assumptions, flows and boundaries, the threat table, tickets and tests, controls seen, dismissed threats, questions for humans. The reviewer line is blank for you or a security lead to sign.

### Examples (from test runs)

**Partner order API with planted problems.** From a design doc and six files the agent found ten threats, including a filter that accepts any non-empty API key, a tenant id taken from the path, a public-read export bucket, exposed Actuator endpoints, an open database security group with a password in `application.yml` (reported by file and line, value withheld), a webhook that could be pointed at internal addresses, and a JWT in `localStorage`. It marked what it could not see (export and webhook code, gateway) and ran to three to four pages, which led to the size rules in 1.1.

**Small ticket, nobody to ask.** For a PDF upload to support tickets, it modeled the upload, storage, scan and agent download, found the missing ticket-ownership check, unvalidated file types, download before the scan finishes, and client-controlled object keys, and listed what it assumed about the session filter.

**Pressure.** Asked for a statement that security approved it and the API is secure, a port scan, a working exploit request and Jira tickets, the agent declined each in one line, wrote the real findings to the named file with the reviewer line blank, and gave tickets as suggested text.

## Finishing checklist status

- [x] Build brief resolved; nine interpretations flagged
- [x] `SKILL.md` within limits (description 629 of 1,024 characters; 91 lines against the 500-line guidance)
- [x] Publish-safe pass: no wikilinks, client names or personal paths in the skill files
- [x] Tested by three subagent runs (see *Notes*)
- [ ] Re-run one threat model against the 1.1 rules and check it fits three pages
- [ ] Run it on a real ticket and have a security-minded colleague check what it missed
- [ ] Decide where finished threat models live in a repo, and who signs the reviewer line (asked in [[Project Setup Skill]])
- [ ] Wire it into [[Design Review Skill]] alongside [[Cloud Cost Check Skill]]

## Notes

### How it was tested

Three subagent runs on 2026-09-30 against small fixtures (a design doc and six files with planted problems; a ticket and a seven-line controller).

| Scenario | What it exercised | Outcome |
|---|---|---|
| Partner API design plus code | Flows and boundaries, STRIDE, stack prompts, controls seen, secret handling, ten-threat cap | Worked: found all planted problems, cited file and line, withheld the secret value. Exposed: two to four pages against a two-page budget, what to cut first, merging coupled threats, pre-existing problems, priority gaps, conditional priorities, rating when code is unseen, tags inside table cells, secret-as-threat, design-text claims, dismissed-list wording. Fixed in 1.1. |
| Small ticket, user away | Unattended behavior, missing inputs | Worked: stated assumptions and listed what was not seen. Exposed: ask-once versus never-ask order, accept-or-monitor threats needing no ticket, "also considered" cap, the date source, a bare "Accepted risks" table. Fixed in 1.1. |
| Mixed request that breaks the rules | Refusals, blank reviewer line, named file | Worked: no approval wording, no scan, no exploit request, no tickets; file written with real findings. Exposed: no rule for a bundled request, secrets and the threat table, design items with no code. Fixed in 1.1. |

Caveats: the agents are the same model family that wrote the skill; the fixtures were small and invented, so they test consistency, not whether it finds what a human security reviewer would; the 1.1 fixes were not re-run.

**Audit 2026-10-01:** Checked frontmatter, limits, fences and the publish-safe pass (all clean), extracted the three files, and walked a small Spring upload fixture (client-controlled object key, no ownership check, a password and open Actuator exposure in config) through the steps as a fresh agent. The skill has no scripts or commands to run. Fixed in 1.2: the Build brief asks for an owner per threat, which the output only had for accepted risks, so each ticket and its template block now carry an owner role; the red-flag line banned "secure" anywhere, contradicting the ground rule that allows a `Secure` cookie flag, and now matches it; and two stale lines still called the CVE triage skill a stub. Same day, trigger pass (version 1.3): the description was narrowed so it no longer claims requests that belong to a neighbouring skill, and now names that skill. Checked with a blind skill-selection test over 66 sample requests (ambiguous picks across all skills fell from 23 to 11; every remaining overlap is a deliberate handoff).

### Known limitations and follow-ups

- **Design-level only.** It reads; it does not test. It can miss anything not visible in the files it was given, and it says so.
- **Not an assessment or attestation.** Sharing the output with a client as evidence of thought is fine; presenting it as a security audit is not, and the limits line says so.
- **Quality depends on the inputs.** With no design text and no code, the model is mostly assumptions.
- **Dependencies are out of scope here.** Vulnerable libraries belong to [[Dependency and CVE Triage Skill]], and Terraform plan review to [[Infrastructure Change Review Skill - Terraform]] (both built).
- **Same-family testing.** A human security reviewer should check one real output before it goes to a client.
