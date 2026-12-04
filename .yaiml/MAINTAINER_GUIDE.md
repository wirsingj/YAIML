---
yaiml-revision: "0.77.275456c83dc849cc"
yaiml: 0.2
kind: maintainer
title: YAIML Maintainer Guide
purpose: Preserve current procedures for evolving YAIML without drifting from the living-memory concept.
belongs-here: current commands, review procedures, artifact maintenance, failure playbooks.
not-here: project identity, conceptual architecture, complete history.
durability: current-only; remove dead commands and obsolete paths.
budget: About 1000 words; preserve necessary procedures and evidence if exceeded.
read-with: SoTY; YAIML Architecture.
update-when: repository structure, prompts, templates, or procedures change.
agent-guidance: Verify command claims when practical. Surface conflicts. Preserve human direction.
---

# YAIML Maintainer Guide

Include any [pending corrections](changes.md).

Documentation repository; no application build/test suite. [Navigation review](../docs/evaluation/reports/SOURCE_AND_PUBLICATION.md#repository-navigation-review) records source checks and fresh-chat instruction/metadata delivery with orientation use. The [do-it review](../docs/evaluation/reports/ADOPTION_AND_MAINTENANCE.md#do-it-first-execution) retains same-chat invocation and failed/blocked trials. The catalog has sixteen native routes; loop has assisted use, packaging execution remains unverified. [Publication evidence](../docs/evaluation/reports/SOURCE_AND_PUBLICATION.md#publication-and-portfolio-refresh) identifies the November portfolio pin; local source checks do not establish fresh-adopter reliability.

## Review Procedure

Review substantial revisions:

1. **Adopter experience:** start with init alone and no YAIML context; trace public source or labeled draft through bootstrap, local methods and fresh sessions. Check [lifecycle scenarios](../docs/evaluation/EVALUATION.md#one-prompt-skills-lifecycle). Record extra context, reminders and manual repairs as assistance.
2. **Source project:** keep reusable material in `reference/`, explanation/evaluation/development documents in `docs/`, fictional projects in `examples/` and public direction in root `ROADMAP.md`. Reserve `.yaiml/` for our working context/audit/local methods; discovery may point out to project artifacts. Shared-method changes require adopter and self-use review. Check affected routes, Markdown links/anchors, plain-text paths, commands, reading hints and discovery maps after moves. Preserve historical record bytes and label old paths as history.
3. **Evidence and retention:** distinguish source checks, internal dogfooding, isolated product trials and independent adoption. Apply [synthesis](../docs/guides/PRUNING_AND_LIFECYCLE.md#sot-lifecycle); remove superseded history without disguising or relocating it.
4. **Package and mechanical review:** check acquired-set links/anchors with source-only files absent, not just in the full checkout. Review document ownership as well as reachability/hashes; check the whole `reference/` tree without `.yaiml/` present, verify embedded revision placeholders, README prompt links and standalone/canonical init parity, and index relevant target docs. Check headers, fences, placeholders, whitespace and sensitive/location values. Parse saved YAML with duplicate-key rejection; verify required receipt fields and single host sections/stamps. Text-extracted links alone cannot validate discovery.
5. **Reader introduction:** preserve [README editorial responsibilities](../CONTRIBUTING.md#readme-and-navigation); explain the core before optional workflows. Review the whole entry page after edits, not just the latest topic.
6. **Final diff:** check scope, licensing and phase boundaries; commit/push when authorized. Report checks and limits.

Use the linked lifecycle scenarios for setup, repair, repeat use, path boundaries and concurrency. Fresh-session trials must disclose preloaded context: no chat history alone does not establish a clean reader. Distinguish configured routes, actual reads, invocation and fresh recall; preserve blocked/failed first outcomes after later fixes.

For [YAIMLACP](../reference/YAIMLACP.md), check scoped approval, limits, cancellation and unavailable tools. Manual review proves wording coverage only; worker agreement is not independent verification. Reuse approval only within its disclosed scope.

Ground expected outcomes in independent requirements; unrelated passes and shared agent conclusions do not resolve regressions.

Count affected whole-document whitespace-delimited words, including headers. Report growth reasons and overages outside memory. Preserve necessary knowledge and governed records; budgets never require padding or destructive pruning. Word counts do not prove token savings.

Use isolated snapshots for adoption exercises; record tested revisions, compare original-file hashes and repeat-run changes. Keep raw fixtures, session profiles, logs and generated reports outside this repo or in ignored `.yaiml/tmp/`; commit only reviewed, scoped summaries. [Comparison tasks](../docs/evaluation/EVALUATION.md#ready-to-run-comparison) require fresh sessions; manual review cannot establish fresh-agent behavior.

## Useful Commands

Run at repository root; requires Git and ripgrep.

```powershell
git status --short --branch
rg --files --hidden -g '!.git/**'
git diff --check
git diff --stat
```

For terminology or phase changes, search the specific old wording and inspect each hit in context. References to retired approaches are not themselves violations.

```powershell
rg -n 'SPEC|schema|conformance|validator|parser' README.md reference docs .yaiml
rg -n 'documents:|discovery|version' .yaiml/yaiml.yml reference docs examples
```

Commands are procedures, not passes. Record executed checks and scope in the review note. Use `git diff --cached --check` for staged changes; inspect the commit range after committing.

For diagram-method changes, check isolated format-note acquisition, XML/reference integrity, evidence labels and preservation of human edits. Render with existing local tools when available; distinguish structural checks from visual acceptance. [Diagram review](../docs/evaluation/reports/SOURCE_AND_PUBLICATION.md#diagram-skill-review) records the tested scope.

## Propagating Revisions

The shared guide owns ordinary work; skills add specialized methods; prompts/host entries route to their owners. Update owners and callers together. Check seed parity, isolated package closure, skill metadata/arguments, links/anchors, eleven starters, notice and [coverage](../docs/evaluation/reports/SOURCE_AND_PUBLICATION.md#maintenance-prompt-coverage). Keep:

- SoTY current when meaning, risks, priorities, or evidence changes;
- Architecture current when roles or artifact boundaries change;
- this guide current when procedures change;
- [changes.md](changes.md) complete for material iterations under [VERSIONING.md](../reference/VERSIONING.md);
- [Cold Start Review](../docs/evaluation/COLD_START_REVIEW.md) current after a substantial reader-path revision.

Use [Adoption And Updates](../docs/guides/ADOPTION_AND_UPGRADES.md#discovery-layout-compatibility) for discovery compatibility. Ordinary Markdown edits and path repairs do not require a discovery-version bump. In adopters, a convention refresh preserves local memory and does not copy this repository wholesale.

## Common Failure Modes

| Symptom | Correction |
| --- | --- |
| Init is hard to find | Put a direct init link near the README title; show setup/upgrades before conceptual details; keep deeper references optional |
| Core memory becomes a diary or catalog | Use the compression prompt; preserve current decisions, evidence, risks, and lessons |
| Every task loads every document | Restore task-based selection; treat `read-with` as a hint |
| Templates produce empty sections | Omit irrelevant headings and add supporting files only for concrete knowledge |
| A prompt treats an inference as permission | Establish authorized direction and scope before dependent changes |
| Guides drift from prompts or examples | Find the owning explanation, correct it, then update dependent artifacts |
| Tooling or formal specification appears | Check the phase and retired approaches in Architecture before proceeding |

## Sensitive Changes

Preserve [licensing](../LICENSE.md) and prior grants. Maintainer approval governs terms, headers and ownership/trademark/endorsement claims. Obtain professional review before publication.

Follow [SECURITY.md](../SECURITY.md) and [Project Independence](../docs/about/PROJECT_INDEPENDENCE.md). Preserve the maintainer declaration; exclude confidential material and machine-specific reference locations. Do not turn agent-written notes into legal or security assurances.

Case studies must retain dates, evidence sources, ownership, and limits. A documentation edit does not revalidate an external repository or store listing. Before a public pilot, verify that the private reporting route in Security still works; do not submit a dummy vulnerability report to test it.

## Branch Review

Use the [branch workflow](../docs/guides/PRUNING_AND_LIFECYCLE.md#concurrent-branches-and-review) and [record procedure](../reference/CHANGE_RECORDS.md). Check ordinary consolidation, overlap deferral, pending recall, navigation repair, retained history and preparation for review. Preserve unresolved authority. Apply this source project's updates under actual task ownership; acquiring guidance grants no exclusivity.

## Publication

Review the worktree before staging; preserve unrelated work and shared history. Ask the maintainer before every push to `origin` and await approval for that push; prior blanket approvals no longer apply. Check remote state and preserve concurrent changes.

Collect work on revision-cycle branches; test/review the batch before merging. Choose any product-version bump separately under [release guidance](../docs/development/RELEASE.md). `main` is stable development; merging there is the maintainer's public-ready decision. The source-only [latest workflow](../.github/workflows/latest.yml) advances only `refs/tags/latest` after main updates, without creating a GitHub Release. Numbered tags, if used, stay immutable. Publish resources with the seed, then verify the workflow and public retrieval at the resolved commit. If tag rules or token permissions block advancement, report the failure; do not bypass protections. A manual workflow rerun on main can retry after the maintainer resolves the cause.

`reference/BOOTSTRAP.md` owns consumer product identity; [RELEASE.md](../docs/development/RELEASE.md) owns source readiness. Project-memory-only changes need no product-version bump. Current synthesis and links to retained topic reports belong in [Cold Start Review](../docs/evaluation/COLD_START_REVIEW.md); local checks cannot prove publication.
