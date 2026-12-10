---
maturity: idea
maturitySince: 2026-12-06
version: "0.1"
category: skill
status: built
related:
  - "[[Hook]]"
  - "[[Requirements to Scenarios Skill]]"
  - "[[Spike and Decision Record Skill]]"
  - "[[Design Review Skill]]"
  - "[[Lightweight Threat Model Skill]]"
  - "[[Cloud Cost Check Skill]]"
  - "[[Design Brainstorm Skill]]"
  - "[[Vertical Slice Task Breakdown Skill]]"
  - "[[Implementation Plan Skill]]"
  - "[[Repo Orientation Skill]]"
  - "[[Convention Extractor Skill]]"
  - "[[Cross-Repo Contract Change Skill]]"
  - "[[Contract Testing with Pact Skill]]"
  - "[[Test-Driven Development Skill]]"
  - "[[Systematic Debugging Skill]]"
  - "[[Behavioral Guardrails Skill]]"
  - "[[Frontend Design Skill]]"
  - "[[Library Docs Lookup Skill]]"
  - "[[Characterization Tests Skill]]"
  - "[[Test Gap Analysis Skill]]"
  - "[[Browser Verification Skill]]"
  - "[[Code Review Skill]]"
  - "[[Mentoring Code Review Skill]]"
  - "[[PR Description Skill]]"
  - "[[Infrastructure Change Review Skill - Terraform]]"
  - "[[Migration Safety Skill]]"
  - "[[Release Readiness Skill]]"
  - "[[Incident Triage and Runbook Skill]]"
  - "[[Dependency and CVE Triage Skill]]"
  - "[[Modernization Planner Skill]]"
  - "[[Definition of Done Verifier Skill]]"
  - "[[Session to Skill Retro Skill]]"
  - "[[Planning with Files Skill]]"
  - "[[Org Orientation Skill - Salesforce]]"
  - "[[Apex Authoring Skill - Salesforce]]"
  - "[[Apex Testing Skill - Salesforce]]"
  - "[[Flow Design and Review Skill - Salesforce]]"
  - "[[SOQL and Data Model Skill - Salesforce]]"
  - "[[Permission Model Review Skill - Salesforce]]"
  - "[[Metadata Change Impact Skill - Salesforce]]"
  - "[[Release Readiness Skill - Salesforce]]"
  - "[[Integration Pattern Selection Skill - Salesforce]]"
  - "[[API Limits Budget Check Skill - Salesforce]]"
  - "[[Auth and Integration User Skill - Salesforce]]"
  - "[[Java Client Skill - Salesforce]]"
  - "[[Pub-Sub and CDC Consumer Skill - Salesforce]]"
  - "[[Org Schema Contract Snapshot Skill - Salesforce]]"
  - "[[Bulk Data Load and Sync Skill - Salesforce]]"
summary: "What a Claude skill is: a SKILL.md folder Claude loads on demand. Covers anatomy, progressive loading, frontmatter fields and portability, where skills live (and why Cowork and cloud sessions differ), invocation, arguments, dynamic context, subagents, lifecycle, testing, and how this vault writes, adapts and deploys its own skills."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> A **skill** is a folder containing a `SKILL.md` file (YAML frontmatter with a `name` and a `description`, then Markdown instructions) that Claude loads on demand when a task matches its description, or that you invoke directly as `/skill-name`. Only the short description sits in context all the time; the instructions and any bundled scripts or reference files load only when needed. Skills package a repeatable procedure or body of best practice so it does not have to be re-explained every session. Skills follow the open [Agent Skills](https://agentskills.io) format.

> [!info] Research pass 2026-09-29
> Written from Anthropic's [Claude Code skills docs](https://code.claude.com/docs/en/skills), the [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) and the [authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices). Field names, limits and version-gated behavior drift, so re-check the docs before relying on a specific number. The docs date individual behaviors by Claude Code version (for example live reload and skill syncing); this note leaves those dates out unless they change a decision.

## What it's for

Claude will follow instructions you give it, but instructions pasted into chat are lost when the session ends and cost context every turn if kept in `CLAUDE.md`. A skill is the middle path: **write the procedure once, keep it out of context until it is relevant.** The docs' own test for when to create one: you keep pasting the same instructions, checklist or multi-step procedure into chat, or a section of `CLAUDE.md` has grown from a fact into a procedure ([Claude Code docs](https://code.claude.com/docs/en/skills)).

Skill content comes in two flavors, and it helps to decide which one you are writing:

- **Reference content** adds knowledge Claude applies to current work: conventions, patterns, style guides, domain knowledge. It runs inline alongside the conversation.
- **Task content** gives step-by-step instructions for a specific action, like a deploy, a commit, or a code review. These are often best invoked deliberately with `/skill-name`, with `disable-model-invocation: true` so Claude never triggers them on its own ([types of skill content](https://code.claude.com/docs/en/skills#types-of-skill-content)).

### How a skill differs from its neighbors

| Mechanism | What it is | When it is in context | Reach for it when |
|---|---|---|---|
| **Skill** | Instructions (plus optional scripts and files) Claude follows | Description always (unless hidden); body only when used | A procedure or body of expertise that applies to some tasks, not all |
| **`CLAUDE.md` memory** | Standing facts and rules | Always | A short fact or rule that applies to every task in the project |
| **[[Hook]]** | A script run by Claude Code at a lifecycle event | Never; it is code, not instructions | Behavior that must happen every time, deterministically. The docs' advice when a skill's influence fades is to enforce it with a hook |
| **Slash command** | A named prompt you invoke | Only when invoked | Now merged into skills: a file at `.claude/commands/deploy.md` and a skill at `.claude/skills/deploy/SKILL.md` both create `/deploy` |
| **Subagent** | A separate agent with its own context window | Its own context | Isolating work or specializing a step. Skills can run in one (`context: fork`) and subagents can preload skills |
| **MCP server** | A connection to an external system's tools and data | Tool definitions | Reaching a live system (Jira, Slack, a database). A skill can teach Claude *how and when* to use those tools |
| **Plugin** | A distributable bundle of skills, agents, hooks and MCP servers | Per component | Packaging and sharing several components together |

Sources: [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview), [Claude Code skills docs](https://code.claude.com/docs/en/skills).

### Why we own our skills

We do not install third-party skills, and the notes in this vault (skills, hooks, tools and so on) are published in a public repository so others can read, copy and give feedback on them. Useful public skills are copied into our own definitions after a license check, then tweaked and iterated for our use cases. New skills are also written from scratch where no good public version exists. The public docs support this stance on security grounds too: they say to use skills only from trusted sources (your own or Anthropic's), because a skill can direct Claude to run code and touch files, and to audit every bundled file the way you would audit installed software ([security considerations](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)). The catalog of what we plan to own is in `Components/Skills/` (see the index note).

## Setup

### Anatomy of a skill

```text
my-skill/
├── SKILL.md          (required: frontmatter + instructions)
├── reference.md      (optional: detail loaded only when SKILL.md points to it)
├── examples.md       (optional)
└── scripts/
    └── helper.py     (optional: executed, its output enters context, its code does not)
```

`SKILL.md` is the only required file. Everything else is optional and costs nothing until Claude reads or runs it ([supporting files](https://code.claude.com/docs/en/skills#add-supporting-files)).

### Progressive disclosure: what loads when

| Level | Loads | Cost | Content |
|---|---|---|---|
| 1. Metadata | Session start | About 100 tokens per skill | `name` and `description` only |
| 2. Instructions | When the skill triggers | Aim for under 5k tokens | The `SKILL.md` body |
| 3. Resources | Only when the body references them | None until read or run | Reference files, templates, scripts |

Source: [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview). Two practical limits follow from this. Keep the `SKILL.md` body **under 500 lines** and move detail into separate files. And because Claude may only partially read deeply chained files, link every reference file **directly from `SKILL.md`**, one level deep, rather than `SKILL.md` to `advanced.md` to `details.md` ([best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)).

### Frontmatter

A minimal skill needs only a description:

```yaml
---
name: my-skill
description: What this skill does and when to use it. Use when the user mentions X or asks for Y.
---
```

The fields that matter most day to day ([frontmatter reference](https://code.claude.com/docs/en/skills#frontmatter-reference)):

| Field | Meaning |
|---|---|
| `name` | Command name. In Claude Code it defaults to the directory name. On claude.ai and the API it is required: max 64 characters, lowercase letters, numbers and hyphens only, and it cannot contain the reserved words `anthropic` or `claude` |
| `description` | What the skill does **and when to use it**. Claude uses it to decide when to load the skill. Max 1,024 characters on claude.ai and the API |
| `when_to_use` | Extra trigger phrases or example requests, appended to `description` in the listing |
| `disable-model-invocation` | `true` means only the user can invoke it (use for anything with side effects: deploy, commit, send) |
| `user-invocable` | `false` means only Claude can invoke it (background knowledge, not a command) |
| `allowed-tools` | Tools Claude may use without asking during the turn that invokes the skill. It does not restrict the available tools |
| `disallowed-tools` | Tools removed from Claude's pool while the skill is active (for autonomous skills that must never ask the user, for example) |
| `arguments`, `argument-hint` | Named positional arguments and the autocomplete hint |
| `context`, `agent`, `background` | `context: fork` runs the skill in a subagent; `agent` picks the agent type; `background: false` waits for the result |
| `paths` | Glob patterns; Claude auto-loads the skill only when working with matching files |
| `model`, `effort` | Override the model or effort level while the skill is active |
| `hooks` | Hooks registered when the skill is invoked and kept for the rest of the session |
| `shell` | `bash` (default) or `powershell` for injected commands |
| `license`, `compatibility`, `metadata` | Spec fields for humans and tooling; Claude Code accepts them and does not act on them |

All fields are optional in Claude Code, and only `description` is recommended. Two behaviors are easy to trip over: Claude Code **silently ignores** a field name it does not recognize, and if the YAML between the markers fails to parse, the skill still loads but **with no metadata**, so `/skill-name` works while automatic matching quietly breaks. The combined `description` and `when_to_use` text is truncated at 1,536 characters in the skill listing, so put the key use case first.

> [!warning] Portability
> Claude Code accepts every field above. claude.ai uploads, the Skills API and the `package_skill.py` packager accept **only six**: `name`, `description`, `license`, `compatibility`, `metadata` and `allowed-tools`, and any other key fails the upload with a hard error ([using frontmatter outside Claude Code](https://code.claude.com/docs/en/skills#using-skill-frontmatter-outside-claude-code)). Skills that live only in project repos can use the full field set. Keep to those six only if a skill will also be uploaded to claude.ai, for people who work in Cowork or claude.ai chat rather than Claude Code. Body features that only Claude Code supports, like dynamic context injection, do not work in claude.ai chat or the API.

### Where skills live

| Location | Path | Loads in |
|---|---|---|
| Enterprise | `.claude/skills/<name>/SKILL.md` in the managed settings directory | All users on machines where the organization deploys it |
| Personal | `~/.claude/skills/<name>/SKILL.md` | All your projects on this machine (not Cowork or cloud sessions) |
| Project | `.claude/skills/<name>/SKILL.md` | Sessions in this repo. Commit it so the team gets it |
| Nested | `<subdir>/.claude/skills/<name>/SKILL.md` | Sessions in or below that subdirectory (loads the first time Claude works on files there) |
| Plugin | `<plugin>/skills/<name>/SKILL.md` | Wherever the plugin is enabled, invoked as `/plugin-name:skill-name` |
| claude.ai account | Skills enabled on your claude.ai account | Cowork sessions, cloud sessions, and terminal sessions signed in with that account |

Source: [choose where skills load](https://code.claude.com/docs/en/skills#where-skills-live). Things that matter:

- **Same name in several places:** enterprise beats personal, and personal beats project. A skill also beats an old-style file in `.claude/commands/` of the same name. Plugin skills never collide because they are namespaced.
- **Cowork and cloud sessions do not read `~/.claude/skills/` on your machine.** Cowork loads the skills enabled on your claude.ai account. Cloud sessions additionally load project skills committed to the cloned repo. A skill that exists only in your personal folder is reported as not found by a scheduled cloud run. Desktop scheduled tasks run locally and do load it.
- **Skills do not sync across surfaces.** A skill uploaded to the API, one on claude.ai, and one in Claude Code are separate copies; upload or place each separately ([limitations](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)).
- **Symlinks work:** a skill folder entry in the personal or project location can be a symlink to a directory elsewhere on disk, and Claude Code loads it once even if several paths point at the same target.
- **Reserved names:** do not name a skill folder `synced`, or `anthropic-skills` outside a plugin; Claude Code skips them.
- **Live reload:** Claude Code watches the skill directories and picks up additions, edits and removals within the current session without a restart.

### Writing a good skill

The authoring guidance that matters most, from the [best practices guide](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices):

- **The description is the trigger.** Write it in the third person ("Reviews Terraform plans and..."), say both what the skill does and when to use it, and include the keywords a user would actually say. It has to win a selection among potentially 100+ skills.
- **Be concise.** Claude already knows the fundamentals; challenge every sentence with "does Claude really need this?" Once a skill loads, its content stays in context for the rest of the session, so every line is a recurring cost.
- **Match specificity to fragility.** Narrow-bridge tasks (database migrations) get exact scripts with few parameters; open-field tasks get heuristics and general direction.
- **Use checklists for multi-step workflows** and **validate, fix, repeat** loops for anything with a checkable result. For batch operations, plan, validate the plan, then execute.
- **Scripts should solve problems, not defer them:** handle errors explicitly and justify every constant.
- **One term per concept**, concrete input/output examples, forward slashes in paths, and no time-sensitive statements (or put them in an "old patterns" section).
- **Name skills clearly.** The guide recommends gerund names (`processing-pdfs`) over vague ones (`helper`, `utils`).
- **Develop from evidence:** do the task once without the skill to see what you actually correct, write the skill from that, then test it in a fresh session ("Claude B") and refine from observed behavior, not assumptions. Test with every model you intend to use, because what over-explains for Opus may under-explain for Haiku.

### How our skills are shared: vault and public repository

**Strategy (revised 2026-12-06):** the skills are published as notes in a public GitHub repository whose root is the `Agentic Development` folder. Each note holds the complete definition (the `SKILL.md` plus any scripts and reference files) together with the rationale, so readers can see why a skill is built the way it is and copy a definition for their own use. Install steps are deliberately left out for now and may be added later.

What that strategy implies:

- **The vault is the source of truth.** The vault travels with the maintainer, so it owns every skill. Flow is one way: fixes suggested by others are made in the vault and re-published, and edits made directly in the repository may be overwritten on the next publish.
- **Copies drift.** Anyone who copies a definition into a project repo holds their own copy and nothing updates it. Stamp each skill with a `metadata` map (version, source repo), which is allowed by the spec and ignored by Claude Code. If keeping copies current becomes painful, the docs point to plugins (and managed settings, for an organization-wide rollout) as the mechanisms for reaching a whole team with versioned updates ([choose where skills load](https://code.claude.com/docs/en/skills#where-skills-live)).
- **Precedence surprises.** With the same name, enterprise beats personal and personal beats project. A developer's own personal copy of a skill silently overrides the repo's copy, so avoid keeping personal duplicates and use `/skills` to see what actually loaded.
- **Cross-repo skills need to be in both repos.** Claude Code loads project skills from the directory where it starts and its parents up to the repo root. A skill that spans a backend and a frontend repo (such as [[Cross-Repo Contract Change Skill]]) must be present in each, or the session started with `--add-dir` pointing at a directory that holds it.
- **Who sees repo copies.** Claude Code users and cloud sessions on that repo load them. Cowork and claude.ai chat load skills enabled on the claude.ai account instead, so people working there need a separate upload (six-field frontmatter).
- **Review them like code.** A committed skill applies to everyone who pulls it, and its `allowed-tools` is applied even in a folder you have never trusted. Review skill changes in pull requests the way you would review a build script, and consider `CODEOWNERS` for `.claude/skills/`.

Alternatives considered:

| Option | How | Trade-off |
|---|---|---|
| **Project repo (chosen)** | Commit into `.claude/skills/` | Travels with the repo and reaches the team and cloud sessions; one copy per repo to keep in sync |
| Plugin | Package skills with hooks and agents, distribute through a marketplace | Versioned updates and one place to fix things; more setup |
| claude.ai account | Upload the skill (six-field frontmatter only) | Reaches Cowork and claude.ai chat; managed separately from repo copies |
| Personal skills folder | Copy or symlink into `~/.claude/skills/` | Every local project; not Cowork or cloud sessions; not shared |

## Usage

### Invocation

By default both you and Claude can invoke a skill: you type `/skill-name`, and Claude loads it automatically when the request matches the description. Two fields change that ([control who invokes a skill](https://code.claude.com/docs/en/skills#control-who-invokes-a-skill)):

| Frontmatter | You can invoke | Claude can invoke | In context |
|---|---|---|---|
| (default) | Yes | Yes | Description always; full body when invoked |
| `disable-model-invocation: true` | Yes | No | Nothing until you invoke it |
| `user-invocable: false` | No | Yes | Description always; full body when invoked |

Note that `user-invocable: false` only hides the slash command; to stop Claude from invoking it too, use `disable-model-invocation: true`. Several skills can be stacked at the start of one message (`/write-tests /fix-issue 123`); the trailing text goes to each as its arguments.

### Arguments and substitutions

Text after the skill name is available as `$ARGUMENTS`, positionally as `$0`, `$1`, and so on (or `$ARGUMENTS[N]`), and by name if declared in `arguments`. If no placeholder receives the arguments, Claude Code appends `ARGUMENTS: <value>` to the skill so Claude still sees what you typed. Other useful substitutions are `${CLAUDE_SKILL_DIR}` (the skill's own folder, for referencing bundled scripts), `${CLAUDE_PROJECT_DIR}` and `${CLAUDE_SESSION_ID}` ([string substitutions](https://code.claude.com/docs/en/skills#available-string-substitutions)).

### Dynamic context injection (Claude Code only)

A line like `` !`git diff HEAD` `` inside the skill body runs the command first and replaces the line with its output **before Claude sees the skill**, so the instructions arrive with live data already inlined. Use a fenced block opened with three backticks and an exclamation mark for multi-line commands. Behaviors to know: a failing command (non-zero exit, with a narrow carve-out for search and comparison commands) **aborts the whole invocation**; commands never prompt for permission and are checked against your permission rules, so unmatched ones abort unless pre-approved via `allowed-tools`; and a policy setting can disable the feature entirely ([inject dynamic context](https://code.claude.com/docs/en/skills#inject-dynamic-context)).

### Pre-approving tools

`allowed-tools` grants permission for the listed tools **during the turn that invokes the skill**; the grant clears at your next message. It does not restrict anything, and your permission settings still govern everything else. It works well with `${CLAUDE_SKILL_DIR}` so a skill can run its own bundled script without a prompt. Because a project skill can grant itself tool access, review `allowed-tools` in skills checked into a repo before running Claude Code there ([pre-approve tools](https://code.claude.com/docs/en/skills#pre-approve-tools-for-a-skill)).

### Running in a subagent

`context: fork` runs the skill in an isolated subagent that receives the skill body as its task and **does not see your conversation history**, so the instructions must stand on their own. `agent` picks the type (`Explore`, `Plan`, `general-purpose`, or a custom one from `.claude/agents/`). By default it runs in the background; set `background: false` to wait for the result. A skill that is only guidelines with no task returns nothing useful when forked ([run skills in a subagent](https://code.claude.com/docs/en/skills#run-skills-in-a-subagent)).

### Lifecycle: skills stay in context

When invoked, the rendered `SKILL.md` enters the conversation as one message and **stays there for later turns**; Claude Code does not re-read the file. Write guidance meant to last through a task as standing instructions, not one-time steps. On auto-compaction, the most recent invocation of each skill is re-attached, keeping the first 5,000 tokens of each within a combined 25,000-token budget, most recently used first, so older skills can be dropped after compaction in a long session. If a skill seems to stop influencing behavior, re-invoke it, strengthen its description, or enforce the behavior with a hook ([skill content lifecycle](https://code.claude.com/docs/en/skills#skill-content-lifecycle)).

### Keeping the skill list healthy

Every skill's description costs context on every turn. The listing has a character budget of about 1% of the model's context window, and when it overflows, descriptions are dropped starting with the least-used skills, which removes the keywords Claude needs to match them ([descriptions cut short](https://code.claude.com/docs/en/skills#skill-descriptions-are-cut-short)). Useful controls:

- `/skills` lists what is loaded; `/doctor` estimates the listing's context cost; `/skill-doctor` reports each skill's cost and how often it is used, and flags never-used ones.
- `skillOverrides` in settings sets a skill to `on`, `name-only`, `user-invocable-only` or `off` without editing its file.
- Permission rules `Skill(name)` and `Skill(name *)` allow or deny specific skills; denying `Skill` disables them all.

### Testing and iterating

Seeing a skill trigger only proves Claude found it. The docs' method is a baseline comparison: run a few realistic prompts in a fresh session with the skill and again with it disabled, and compare. The Anthropic `skill-creator` plugin automates this (test cases in `evals/evals.json`, isolated runs, grading, with-versus-without benchmarks, blind A/B between versions, description tuning) ([evaluate and iterate](https://code.claude.com/docs/en/skills#evaluate-and-iterate-on-a-skill)). It comes from Anthropic's official marketplace, which is worth weighing against the no-third-party-installs preference; the manual baseline comparison needs nothing installed. Troubleshooting order for a skill that will not trigger: check the description contains natural keywords, check it appears when asking "What skills are available?", rephrase, then invoke it directly. Run with `--debug` to see a YAML parse error, or `claude plugin validate` on the skills directory to find unparseable frontmatter.

### Worked example (illustrative)

A small task skill that only the user can trigger and that pulls live data into the prompt. This is a teaching sketch, not the finished [[PR Description Skill]].

````markdown
---
name: pr-description
description: Drafts a pull-request title and description from the current branch's diff. Use when the user asks for a PR description or is about to open a pull request.
disable-model-invocation: true
allowed-tools: Bash(git diff *) Bash(git log *)
---

## Branch context
- Commits: !`git log --oneline origin/main..HEAD`
- Diff summary: !`git diff origin/main...HEAD --stat`

## Instructions
Write a PR title and body: what changed and why, how it was tested, risks and rollback, and where the reviewer should focus. Describe behavior changes, not a file list. Never claim testing that was not run. Extra guidance from the user: $ARGUMENTS
````

## Finishing a skill note

Every note in `Agentic Development/Components/Skills/` starts as a stub with frontmatter and a **Build brief**. To finish one:

1. Read the note's **Build brief** and its `related` notes. Treat the brief as the source of truth for intent; ask the maintainer before changing it.
2. If `origin: adapt`, fetch the upstream definition named in `upstream`, confirm the license in `license` (keep the copyright and license notice for MIT or Apache-2.0 material), and copy the definition into *Setup* as the starting point. Never copy material that is source-available but not open source (for example Anthropic's docx, pdf, pptx and xlsx skills); use those as reference only.
3. Write *What it's for* (purpose and when to reach for it), *Setup* (ending with a complete, copy-ready `SKILL.md` in a fenced block, plus any scripts or references it needs), *Usage* (a worked example, ideally on a Java, React and AWS stack), and *Notes* (pitfalls, trade-offs, what would make it fail). Use a four-backtick fence around a `SKILL.md` that itself contains code fences.
4. Hold the `SKILL.md` to the constraints in [[#Setup]]: a specific third-person `description` that says what and when (max 1,024 characters), a body under 500 lines with references one level deep, gerund-style lowercase-hyphen `name`, and frontmatter limited to the six portable fields unless the skill is Claude Code only. Decide `disable-model-invocation` deliberately: `true` for anything with side effects.
5. For adapt skills, record every deliberate change under *Diff from upstream*, so the lineage stays auditable.
6. **Publish-safe pass** before a note is published (the `Agentic Development` folder is the root of a public repository). The note, and above all the `SKILL.md`, scripts and reference files inside it, must contain no employer or client names, no private project names, no personal paths or accounts, and no secrets. The `SKILL.md`, scripts and reference files must also be self-contained, with no vault wikilinks, because a reader copies those blocks out of the note. For adapted skills, carry the upstream license text and attribution with the skill: an MIT or Apache-2.0 skill that is redistributed still needs its notice, and Apache-2.0 also expects modified files to say they were changed, which is what *Diff from upstream* records. Obsidian-only syntax (wikilinks, most callouts, Dataview) does not render on GitHub, so anything a reader is meant to copy goes in plain Markdown.
7. Follow the note format in `CONTRIBUTING.md`: quote free-text frontmatter, use plain spaces in links, and write claims with inline evidence links when they come from research.
8. Set `status: built` and refresh `updated`.

**Frontmatter fields specific to skill notes:** `status` (`stub` or `built`), `phase` (lifecycle phase: discovery, design, planning, implementation, testing, review, release, operations, cross-cutting), `origin` (`new` or `adapt`), `wave` (suggested build order: 1 first, 2 later), `upstream` (source of an adapted skill, or a note that it is original), and `license`. These describe the vault note, not the deployable `SKILL.md`, whose own frontmatter is covered above.

## Notes

- **Instructions are advisory; hooks are mandatory.** A skill is text Claude may weight differently as a session grows. If something must happen every time, enforce it with a [[Hook]]; use the skill for the judgment and the how.
- **The description does two jobs and both fail quietly.** Vague or keyword-poor descriptions never trigger, overly broad ones trigger too often (fix by tightening, or by `disable-model-invocation: true`), and descriptions can be silently truncated when many skills are loaded.
- **Silent frontmatter failures.** A malformed YAML block loads with no metadata, and an unknown field name is ignored without a warning. Both look like "the skill just does not work." Validate with `claude plugin validate` or `--debug`.
- **Cost accumulates.** A loaded body persists across turns, and every installed skill's description is paid on every turn. Prune unused skills; keep bodies short; push detail into reference files.
- **Session type decides availability.** Personal skills are invisible to Cowork and cloud sessions. Decide per skill where it needs to run before choosing where to deploy it (see *How our skills move* under *Setup*).
- **Trust and review.** Skills can run code and grant their own tool permissions. That is the core reason for owning our skills rather than installing others'. Read every bundled script; review `allowed-tools` in any project skill before running in an unfamiliar repo.
- **Skills change behavior a hook cannot.** Because a skill's text stays in context and shapes later turns, an over-long or contradictory skill degrades everything after it, not just its own task. Test in a fresh session and compare against running without it.
- **Shared means public.** These notes were written as personal working notes and mention the maintainer's stack. Anything published needs the publish-safe pass in *Finishing a skill note*. The same applies to the hook, tool and other component notes, several of which are specific to one personal setup.
- **Licenses matter more once skills are redistributed.** Copying an MIT or Apache-2.0 skill for personal use is low-stakes; putting it in a public repo is redistribution, so keep the license file and attribution with it. Never copy source-available skills such as Anthropic's docx, pdf, pptx and xlsx. If in doubt about a license, ask the upstream project or a lawyer.
- **Not yet decided:** how the vault publishes to the public repo (manual sync or a script that also runs the publish-safe checks), and whether to use the Anthropic `skill-creator` plugin for evals or stick to manual baseline comparisons.
