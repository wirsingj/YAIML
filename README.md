<!-- yaiml-revision: 0.73.34335371b90148b2 -->
# YAIML

**Pick up the project. Skip the recap.**

**Yet Another AI Markup Language** is shared project memory for humans and AI agents, kept in ordinary Markdown files alongside the work. It preserves what you are building, why decisions were made, what actually works, and what still needs attention—so the next conversation, contributor, or tool has a useful starting point.

YAIML combines a small family of memory documents with written instructions for reading, using, verifying, and maintaining them. Your existing agent follows those instructions using its own tools. There is no separate YAIML application, server, or runtime to install.

**[Set up YAIML →](reference/prompts/init-yaiml.md)** · [See a complete example](examples/current-memory/README.md) · [Read the documentation](docs/README.md)

[Why it exists](#why-yaiml-exists) · [The core files](#the-core-files) · [Everyday use](#how-it-works-day-to-day) · [Setup](#get-started) · [Tools and teams](#using-yaiml-with-your-tools-and-team) · [Repository map](#this-repository-and-your-project)

## Why YAIML Exists

A project accumulates understanding that is easy to lose between conversations: a requirement corrected by its owner, the reason a design was rejected, a test that only passed in one environment, or the next step after an interrupted session. Chat history holds some of this, but mixes lasting decisions with experiments and obsolete plans.

YAIML gives that understanding a durable, reviewable home. It is intended to help people and agents resume ongoing work, hand a project to someone else, and change tools without rebuilding the explanation from scratch. Software projects are the main setting explored so far; the files can also describe a project whose deliverables are documents or other artifacts.

Its central intentions are:

- **Keep human direction visible.** What the owner wants and what the implementation currently does may differ. Preserve that distinction.
- **Keep current understanding useful.** Replace stale summaries, remove resolved active items, and retain meaningful history separately.
- **Keep knowledge portable.** People and agents can read, edit, search, and review the same files using ordinary repository tools.

Existing specs, issues, READMEs, and design documents still own their subject matter. YAIML connects that evidence to a current picture of the project, reusing useful documents and linking to detail instead of duplicating it. A project whose existing documentation already does this well may need little additional structure. [Concepts and tradeoffs](docs/guides/CONCEPTS.md) explain the design; [prior art](docs/about/PRIOR_ART.md) places it alongside other documentation practices.

## The Core Files

YAIML organizes memory into **four roles: three current summaries and a retained change audit**.

| File | What it helps the next reader understand |
| --- | --- |
| `SOT.md` | The current state of the project: purpose, human direction, capabilities, active risks, priorities, and unresolved questions. SoT means “State Of The”; a project may use its own name, such as this repository's `SoTY.md`. |
| `ARCHITECTURE.md` | How the project is organized, where responsibilities and boundaries sit, and why important design decisions were made. Distinguishes implemented, intended, and uncertain design. |
| `MAINTAINER_GUIDE.md` | How to work on the project: setup, commands, checks, environment assumptions, troubleshooting, and release or recovery procedures. |
| `changes.md` | Where to find the retained change records, and which changes have been incorporated into the current summaries. Records preserve intent, affected paths, and actual checks; pending corrections remain part of current context. |

For a new project, the memory portion normally looks like this:

```text
.yaiml/
├── yaiml.yml             # Locates the memory and supporting documents
├── SOT.md                # Current state and direction
├── ARCHITECTURE.md       # Structure and design rationale
├── MAINTAINER_GUIDE.md   # Working procedures and checks
├── changes.md           # Which changes the summaries include
└── changes/             # Retained records of material changes
```

The small YAML file is a map; the memory bodies are free-form Markdown. Short document headers explain each file's responsibility, when to update it, and how to read its claims. Existing equivalent filenames and layouts are preserved.

Full setup also saves reusable guides, skills, templates, and a license notice. A supported project instruction file, such as `AGENTS.md`, tells future sessions where to read and maintain the memory; other agent applications use their supported entry points. **Memory describes your project; skills describe ways to work on it.** The installed collection does not all need to be read for every task.

Add supporting documents when there is concrete recurring knowledge to preserve, such as a domain glossary, product principles, or security constraints. Keep one detailed home for each fact and load supporting material when relevant. See [memory roles and headers](docs/guides/CORE_DOCUMENT_FAMILY.md) or the [annotated example and complete fictional project](examples/current-memory/README.md).

## How It Works Day To Day

After setup, ask for work normally. The intended working loop is:

1. **Recover context.** The agent follows project instructions, reads the relevant current memory and pending corrections, and selects any deeper references needed for the task.
2. **Do and verify the work.** It uses your existing tools and permissions, checking important claims against available evidence and preserving unresolved differences between intent and implementation.
3. **Maintain understanding.** Before finishing material work, it updates the affected knowledge and records the change. Current summaries are consolidated when ownership permits; overlapping work leaves pending corrections for reconciliation.

For example, useful memory might say:

```text
Decided: The app must work without an account.
Verified: The packaged app launched on the developer's Windows machine.
Unknown: Launch on a clean machine has not been tested.
Next: Check the recipient's first-run experience.
```

The next reader can distinguish a requirement, an observation, and unfinished work. A successful local check does not silently become a claim about every environment.

Humans can edit these files directly and review their changes alongside the work. Saved instructions are intended to carry this practice into later sessions; they do not transfer a chat's internal state or guarantee that an agent follows every instruction. Relevant context should stay concise and be reused while current. [The operating guide](reference/YAIML_GUIDE.md) owns the detailed loop; [context and maintenance](docs/guides/PRUNING_AND_LIFECYCLE.md) explains selective reading and pruning.

## Get Started

1. Open your project in an agent that can read and write its files. An existing project or an idea in an empty folder can be a starting point.
2. Copy the **[complete setup prompt](reference/prompts/init-yaiml.md)** into that project's agent session. Include any project-specific goals or constraints it needs.
3. Review the resulting memory, connected instructions, and reported gaps, then continue working normally. In a later session, check that the agent recovers the relevant context without another recap.

Full setup retrieves the published `latest` revision, records the exact source commit, creates or reuses useful memory, and connects supported agent instructions and skill discovery. It preserves existing project knowledge and local rules. You do not need to clone this source repository into your project or manually copy its populated memory.

The **[offline setup prompt](reference/prompts/init-yaiml-offline.md)** embeds the minimal memory and record guidance and performs no downloads. It does not install the skill collection; the AI service you use may still need a network connection.

Ordinary work uses the installed local guidance. A later guidance update is a separate request. [Adoption and updates](docs/guides/ADOPTION_AND_UPGRADES.md) covers existing installations, host connection, source selection, and repair.

## When You Want A Specific Workflow

Named skills make recurring work explicit. Natural requests and supported native skill commands select the same methods; ordinary use does not require memorizing commands.

| Example request | Relevant method |
| --- | --- |
| “Audit this project against its requirements and evidence.” | [yaiml-audit](reference/skills/yaiml-audit/SKILL.md) |
| “Complete the next five feasible priorities, then verify them.” | [yaiml-to-do](reference/skills/yaiml-to-do/SKILL.md) |
| “Keep making progress on the direction already recorded.” | [yaiml-do-it](reference/skills/yaiml-do-it/SKILL.md) |
| “Clean up stale or repetitive project memory.” | [yaiml-compress](reference/skills/yaiml-compress/SKILL.md) |

The [skill catalog](reference/skills/INDEX.md) also covers verification, diagrams, packaging, Git work, and repeated sequences. Methods operate within the requested scope and existing permissions. They are agent instructions, not background jobs or a workflow service.

## Using YAIML With Your Tools And Team

YAIML relies on an agent that can work with project files and follow persistent instructions. Setup connects the agent application through its supported mechanisms; automatic loading and skill menus vary between applications. File availability, configured instructions, and observed use in a fresh session are different checks. A saved folder alone does not prove the integration works.

For a team, memory can travel through the repository's normal access controls and review process. Human owners retain authority over goals and decisions. Contributors should reconcile conflicting claims and pending changes with their evidence; a clean Git merge alone does not resolve disagreement. [Change records](reference/CHANGE_RECORDS.md) explains that workflow.

**Data and tools:** YAIML provides no hosted storage or telemetry service. The agent and model provider still determine how project content is processed, which tools run, and what usage costs apply. Local files do not guarantee local processing. Review what belongs in the repository, keep sensitive values out of shared examples and public reports, and use your existing permissions and security controls. [Security and privacy](SECURITY.md) explains the boundaries.

**Controlled sources:** teams can explicitly select a reviewed internal mirror and pinned revision instead of the public source. Offline setup is another option. [Retrieval and internal mirrors](docs/guides/ADOPTION_AND_UPGRADES.md#security-review-retrieval-and-internal-mirrors) describes source control and review considerations. Organizational approval remains part of the organization's own process.

**Licensing:** the [custom source-available license](LICENSE.md) allows commercial/client use and free sharing with attribution; selling YAIML or paid forks is restricted. Your project's own material keeps its license. These are not MIT or OSI-approved open-source terms; earlier MIT grants remain intact.

## This Repository And Your Project

This repository develops YAIML **and uses YAIML to manage its own development**. Its product material and its own project memory have different purposes:

| Location | What to find there |
| --- | --- |
| [reference/](reference/README.md) | Reusable setup prompts, canonical skills, shared guides, and templates—the material used for adoption. |
| [docs/](docs/README.md) | Explanations, background, evaluation evidence, and development notes. |
| [examples/](examples/README.md) | A current fictional project, editable diagrams, and explicitly labeled legacy upgrade examples. |
| [.yaiml/](.yaiml/) | YAIML's own current project memory, local methods, and retained audit. |
| [.agents/skills/](.agents/skills/) | Host discovery shortcuts to canonical methods, plus project-local skills. |

Repeated skill names are routes to one method. Repeated memory filenames in examples demonstrate those roles in separate fictional projects. Adoption creates your project's facts; it does not import ours. `.github/` contains this repository's publication automation.

## Evidence And Limits

YAIML is an **early public experiment**. Maintainer-run trials report some fresh-session recall and memory maintenance, alongside missed updates and excessive reading. Sustained reliability, broader host support, and productivity gains remain unproven. Treat saved memory as reviewable project knowledge and check consequential claims against evidence.

The [evidence and limitations](docs/evaluation/COLD_START_REVIEW.md) and [roadmap](ROADMAP.md) describe what has been tested and what still needs work. To help improve it, [report a concrete experience](https://github.com/wirsingj/YAIML/issues) or [contribute](CONTRIBUTING.md). Share only information appropriate for a public repository.

---

By **Jeff Wirsing**, a [personal, independent project](docs/about/PROJECT_INDEPENDENCE.md) developed with [AI assistance](docs/about/AI_USAGE.md).
