# Third-party notices

This repository is released under the MIT License (see `LICENSE`). Some skill and hook notes are adapted from open-source projects. Each adapted note records its upstream in its `upstream` and `license` frontmatter fields. The notes were rewritten for this collection, not copied wholesale, and where a note carries its own `NOTICE.md` or attribution text, that text stays with it.

The sources are listed below with the licenses they were published under. License names were checked against each project's license file where one could be read; items that could not be confirmed are marked **open**.

## MIT-licensed sources

| Source | Copyright | Adapted into |
|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | Copyright (c) 2025 Jesse Vincent | Code Review, Definition of Done Verifier, Design Brainstorm, Implementation Plan, Inline Plan Execution, Subagent-Driven Execution, Systematic Debugging and Test-Driven Development skills |
| [nearform/skills](https://github.com/nearform/skills) (test-pact) | Copyright (c) 2026 Nearform Ltd. | Contract Testing with Pact skill |
| [upstash/context7](https://github.com/upstash/context7) | Copyright (c) 2021 Upstash, Inc. | Library Docs Lookup skill (the idea, adapted) |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | Copyright 2026 Ahmad Adi | Planning with Files skill |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Copyright (c) 2026 Matt Pocock | Requirements to Scenarios skill |

The MIT License requires that the copyright and permission notice be kept with copies or substantial portions of the work. The MIT text in `LICENSE` is this repository's own; each source above carries its own copyright line, quoted here.

## Apache-2.0 sources

| Source | Copyright | Adapted into |
|---|---|---|
| [anthropics/skills](https://github.com/anthropics/skills): `skill-creator` | Copyright 2026 Anthropic, PBC. | Session to Skill Retro skill |
| [anthropics/skills](https://github.com/anthropics/skills): `webapp-testing` | Copyright 2026 Anthropic, PBC. | Browser Verification skill |
| [anthropics/skills](https://github.com/anthropics/skills): `frontend-design` | none named in its `LICENSE.txt` | Frontend Design skill (and, through it, the React Native variant) |
| [snyk/studio-recipes](https://github.com/snyk/studio-recipes): `snyk-fix` | none named (the license file holds only the template placeholder) | Dependency and CVE Triage skill |

Licensed under the Apache License, Version 2.0 (https://www.apache.org/licenses/LICENSE-2.0). **Statement of changes:** the notes above are modified from their upstream skills. They were restructured, rewritten and extended, and renamed to avoid clashing with the originals. They are not the upstream files.

## Open items

- **[forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)** (its canonical home has since moved to multica-ai) declares MIT under a License heading in its README, and third-party catalogs list it as MIT. Its LICENSE file and copyright line could not be read, so no copyright line is recorded here. The Behavioral Guardrails skill is adapted from it. Open the repository's `LICENSE` file and add its copyright line to this notice before that note leaves `idea`. If no LICENSE file exists, ask the author to add one, or rewrite the skill so it no longer depends on that text.
- The copyright lines above were read from each project's license file through a web fetch tool, which returns summaries, not from a checkout. A last look at each `LICENSE` file before a first release is cheap insurance.

## Planned, not yet adapted

Some stub notes name sources they intend to adapt, but no upstream text has been copied into them yet: [Jaganpro/sf-skills](https://github.com/Jaganpro/sf-skills) (MIT, to be confirmed) and [forcedotcom/afv-library](https://github.com/forcedotcom/afv-library) (Apache-2.0). Their entries move to the tables above when the notes are built.

## Referenced only

Other projects are cited as documentation or prior art (for example Maestro, Checkstyle and Spotless). Nothing was copied from them.
