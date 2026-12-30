# Agentic Development

A working collection of definitions and design notes for agentic coding with Claude Code: **skills**, **hooks**, **subagents** and **playbooks**, each written up as a note with the reasoning behind it. It is documentation first. You read a note, decide whether the idea fits your project, and copy the definition you want into your own `.claude/` folder.

It is a work in progress and says so. Every item carries a maturity stage, and most of it is still at the first stage. Some skills, subagents and hooks are now `incubating`.

## What is in here

| Folder | What it holds |
|---|---|
| `Components/` | One note per component. `Hook.md` and `Skill.md` explain what each kind of component is; the concrete ones live in `Components/Hooks/`, `Components/Skills/` and `Components/Subagents/`. |
| `Playbooks/` | Step-by-step setups that combine components, such as the overnight autonomous run. |
| `Evaluations/` | One note per evaluation run: a real-use trial, a trigger test, a baseline comparison, a hook log review, a seeded-defect run or outside feedback. |
| `NOTICE.md` | Attribution for the open-source projects some notes were adapted from. |

Many notes come in stack-specific variants, named `<Concept> - <Stack>` (for example `... - Java`, `... - TypeScript`, `... - React Native`). Some are stubs: a build brief that says what the component should do and what is still undecided. A stub's `status` field says `stub`.

## Maturity stages

Every note has a `maturity` field in its frontmatter. That field is the source of truth for where a note stands.

| Stage | Meaning |
|---|---|
| `idea` | Being fleshed out: a stub with a build brief, or a draft not yet judged ready to try. |
| `candidate` | Complete enough to try, but not in use. A holding stage. |
| `incubating` | Installed on a real project and under test. Usage and evaluation evidence is being collected. |
| `stable` | Passed the stable gate. Changes are versioned. |
| `retired` | No longer recommended. Kept, with a pointer to what replaced it. |

Every note started at `idea` on 2026-12-06. Notes move one at a time (installing a set on a project moves them together), and each move is recorded under a `## Promotion log` heading at the bottom of the note with the evidence for it. The gates for each move are in [CONTRIBUTING.md](CONTRIBUTING.md).

## How honest the testing claims are

Each built note says what it was tested on. In short: the scripts were run against throwaway repositories, the skills were run as subagent trials on invented projects, and several checkers were run against real tool versions. Day-to-day use has only just begun: notes at `incubating` are installed on a real project, and each one's promotion log says whether a run has been confirmed. No evaluation notes exist yet. Treat anything here as a starting point to review, not a drop-in.

## Using a note

Each skill, subagent and hook note includes its full definition: the `SKILL.md` text, the agent definition, or the hook script and its settings entry. Copy what you need into your own project or user-level `.claude/` folder and change it to fit. Install steps are left out for now; they may be added later.

Read a hook before registering it. Hooks run shell commands automatically, and several of these can block edits or commands.

## Reading the notes

The notes are plain Markdown written in Obsidian style. Links between notes use `[[double brackets]]`, which GitHub shows as plain text; open the folder as a vault in [Obsidian](https://obsidian.md) to follow them, or search by note name. Obsidian is optional, since the notes read fine on their own.

## Contributing

Feedback, corrections, evaluation reports and new components are welcome through issues and pull requests. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT, see `LICENSE`. Some notes are adapted from other MIT and Apache-2.0 projects; see `NOTICE.md`.
