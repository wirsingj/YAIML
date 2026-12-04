---
yaiml-revision: "0.72.fcf5c6fc92523af2"
yaiml: 0.2
kind: core-family-guide
title: Core Document Family
purpose: Explain memory roles, supporting documents and the stable headers that orient their readers.
belongs-here: core roles, supporting document split criteria, fact placement, stable header meaning and compatibility.
not-here: current project state, command procedures, complete examples, implementation tooling.
durability: durable; update when document responsibilities or split criteria change.
read-with: Concepts; Ambiguity And Evidence; Pruning And Lifecycle.
update-when: core roles, supporting-document boundaries or stable header guidance changes.
agent-guidance: Keep roles semantically firm and syntactically flexible. Avoid creating mandatory document inventories.
---

# Core Document Family

YAIML starts with four distinct core roles, normally in four Markdown documents: three current-memory owners and a retained change record. Reuse existing files that already serve those roles; local filenames and headings may vary.

Skills are reusable methods for working with this memory family. They read current project facts rather than owning competing copies. Shared operating rules, dormant templates and optional coordination guidance support those methods; they are not additional project-state documents. Add a specialist fact owner or project-specific skill only when recurring knowledge or work gives it a concrete purpose.

Project memory describes the work; it is not a replacement home for the work itself. Product documentation, examples, specifications and other deliverables stay in their normal project locations. Discovery can link to those authoritative artifacts without moving or copying them into `.yaiml/`. A Markdown header or revision stamp does not determine which side of that boundary a document belongs on.

New memory and reusable guidance use the established memory home, otherwise project-root `.yaiml/`; later specialist documents follow it. Preserve existing locations unless [re-init relocation](ADOPTION_AND_UPGRADES.md#default-placement) is confirmed; keep discovery/host instruction routes. A default directory or filename grants no overwrite or relocation permission. Inspect collisions, choose a nonconflicting path and record it in discovery. Set role-appropriate budgets for new memory; existing equivalent headers remain valid.

| Role | Owns | Does not own |
| --- | --- | --- |
| SoT | Current identity, human direction, capabilities, risks, priorities, verification limits, divergence, useful lessons | Full history, command reference, durable component model |
| Architecture | Components, data flow, ownership, invariants, current and intended design, relevant rejected approaches | Current task list, procedures, full file inventory |
| Maintainer Guide | Setup, commands, checks, diagnostics, environment assumptions, release and recovery | Product manifesto, architecture rationale, run history |
| changes.md | Completed iterations, parents, intent, affected paths and scoped verification | Transcripts, raw logs, current backlog, duplicated current facts |

## SoT

SoT means **State Of The**. Use `SOT.md` within the chosen memory home, defaulting to `.yaiml/SOT.md`. Project-specific names such as `SoTC.md` (State Of The Captions) or this repository’s `SoTY.md` (State Of The YAIML) are also supported. Name it for the whole project, not the current subsystem or task.

Keep the current engineering situation readable. Completed work belongs as present capability or a lesson that still changes decisions. A recent-verification summary may record consequential checks with their scope; replace it when superseded instead of appending a test log.

Human direction and verified behavior should remain distinguishable. [Ambiguity And Evidence](AMBIGUITY_AND_EVIDENCE.md) explains how to preserve disagreement.

## Architecture

Explain where responsibilities live and why important boundaries exist. Separate current, intended, transitional, uncertain, and retired architecture.

A known implementation violation belongs beside the relevant design boundary. Retain rejected designs only when the reason still helps prevent their accidental return.

## Maintainer Guide

Give the next contributor actionable procedures and the assumptions they depend on. Distinguish source-defined commands from successfully executed checks; include conditions and limits for results that matter.

Remove dead commands and obsolete paths. Link detailed operational references rather than copying them into several documents.

## Changes

Use `.yaiml/changes.md` or an established audit owner. [Versioning](../../reference/VERSIONING.md) defines local stamps and lineage; [Change Records](../../reference/CHANGE_RECORDS.md) defines retained records, pending context and consolidation. This fourth role locates records and their incorporation receipt, preserving older inline entries. The other three owners synthesize current truth when task ownership permits; pending corrections supplement them until then. Repair navigation immediately. Read the receipt and pending records routinely, deep history selectively. Retain records unless explicit retention/privacy authority permits a traceable correction or archival.

## Adding Supporting Documents

Split a topic out when recurring knowledge would bloat the core, needs a distinct owner, or follows a different retention rule. Security constraints, domain vocabulary, product principles, and release procedures are common examples; the list is open.

A supporting document should immediately hold concrete useful knowledge. Do not create files just because a template exists. Each document’s [stable header](#stable-headers) explains its responsibility, exclusions, and lifecycle.

Keep brief summaries or pointers in the core when readers need awareness of a specialist constraint. Let the supporting document own the detail. Product language, for example, can differ deliberately from internal code terminology; a product document can preserve that decision without duplicating architecture.

## Keeping The Family Small

Read the core for meaningful work and supporting material when task-relevant. Deep history should not become default context; see [Context Loading](PRUNING_AND_LIFECYCLE.md#context-loading).

Adapt templates as writing aids. Remove empty headings and consolidate overlapping sections. A template’s possible sections are not a required inventory.

Write for a person returning to the project as well as an agent: explain project-specific terms on first use, use short connected prose, and link evidence without turning every sentence into metadata. A small project can start with a few useful sections per document.

When a fact changes, update its owning document and any consequential summary or pointer. Prefer links over repeated explanations. Follow [Pruning And Lifecycle](PRUNING_AND_LIFECYCLE.md), including any governed retention rules.

## Stable Headers

Every YAIML memory document begins with a small stable header. This includes declared core and supporting memory, not every Markdown file in a repository. Entry pages, licenses, agent instruction files, and copyable prompts keep their own formats.

The header is an operating guide for future AI chats and coding agents. It is not primarily machine metadata, not a rigid YAML schema, and not a promise that every project uses byte-for-byte identical fields.

The body beneath the header remains free-form Markdown suited to the project.

### Required Meaning

A stable header should answer:

- document identity;
- purpose and responsibility;
- what belongs in the document;
- what does not belong in the document;
- how durable or volatile the contents are;
- related YAIML documents to consult;
- when and why the document should be updated;
- reader instructions for evidence, uncertainty, conflicts, pruning, and human direction;
- the document's last change revision, distinct from verification evidence.

These are semantic responsibilities. Projects may phrase them differently.

Enterprise projects may also include concise owner, reviewer, or higher-authority-source notes when those help agents route material changes through normal review controls. Keep those notes short; do not turn the stable header into a governance form.

### Recommended Shape

Use a compact YAML-like block for readability:

```md
---
yaiml: 0.2
role: sot
title: SOT
purpose: Current engineering state and direction for the project.
belongs-here: goals, current capabilities, active risks, priorities, divergence, recent lessons.
not-here: durable architecture, command reference, full history.
durability: volatile; synthesize and prune aggressively.
read-with: Architecture; Maintainer Guide.
update-when: direction, verified reality, risks, priorities, or useful engineering lessons change.
last-verified: 2026-09-05 at a1b2c3d; capability and risk sections checked against source.
agent-guidance: Verify implementation claims. Preserve human intent. Mark uncertainty. Surface conflicts. Prune stale detail.
---
```

This is a recommended header shape, not a serialization protocol. Add `yaiml-revision: "0.27.1f463a82b7dc905e"` for the last completed local iteration; this value is illustrative. [VERSIONING.md](../../reference/VERSIONING.md) governs assignment, skills/entry-page spellings, source-resource provenance and baseline migration. Revision changes do not update `last-verified` automatically.

`last-verified` is optional. Record consequential verification beside the relevant claims; a header can summarize a document-level review when useful. State the date, relevant revision, and scope actually checked. The example above is illustrative, not evidence about the adopting project. A file timestamp or a newly edited header does not revalidate its contents. Update verification notes only when checks support them; preserve older results with their limits. A partial review must not make unrelated claims appear current.

`role` is the example spelling; existing `kind` fields are equivalent for reader orientation. The optional `yaiml: 0.2` hint identifies the header's convention family. It is not the discovery-format version, a document revision, or a requirement to migrate equivalent headers. Omit it when it adds no useful context. Preserve legacy hints during the separate revision-stamp migration; they do not replace `yaiml-revision`.

`read-with` names relevant companions, not mandatory recursive imports. Read a selected document's header before its body; do not load every listed companion regardless of the task. Resolve document names through the discovery map or explicit local links. Missing optional companions are not instructions to create them.

New memory documents should declare a role-appropriate word budget in a `budget` field or equivalent prose. Existing headers need no cosmetic migration. A budget is a working size target, not permission to delete necessary facts or governed records. Use [Pruning And Lifecycle](PRUNING_AND_LIFECYCLE.md#word-budgets) for counting and overages.

### Minimum Healthy Header

If a project wants fewer fields, the header should still make these clear:

```text
This is SoT.
It owns current engineering state, risks, priorities, divergence, and recent lessons.
It does not own architecture, commands, or full history.
It changes often and should be pruned aggressively.
Read it with Architecture and Maintainer Guide.
Update it when work changes current understanding.
Verify implementation claims and preserve human intent.
```

Markdown prose is acceptable if it reliably orients the agent. Keep it visibly separate from the current-state body so later edits preserve the document's role.

### Header Discipline

Keep headers short. If the header becomes a policy document, move the policy into the body or a supporting guide.

Do not add ceremony unless it improves agent behavior.

Do not use the header to encode a project-management database, issue tracker, or exhaustive file inventory.

### Compatibility

Current YAIML requires no header parser and claims no parser compatibility. Readers should understand equivalent wording and project-specific vocabulary. If a future tool requires a narrower format, it must document that limitation rather than treating this guide as a machine contract.
