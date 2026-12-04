---
yaiml-revision: "0.72.fcf5c6fc92523af2"
yaiml: 0.2
kind: architecture
title: YAIML Architecture
purpose: Preserve YAIML's durable conceptual model, artifact responsibilities, and tooling boundaries.
belongs-here: conceptual architecture, artifact responsibilities, role boundaries, deferred approaches.
not-here: current priorities, command procedures, complete file inventory.
durability: durable; update when roles, artifact responsibilities, or deferred tooling boundaries change.
budget: About 800 words; preserve necessary design constraints if exceeded.
read-with: SoTY; YAIML Maintainer Guide.
agent-guidance: Verify repository shape before claiming artifacts. Surface conflicts. Preserve human direction.
---

# YAIML Architecture

Include any [pending corrections](changes.md).

## System Model

YAIML is project-owned file memory and agent-executed methods, without a runtime or background service. One networked prompt executes bootstrap; its self-contained offline peer embeds minimal memory/record rules without fetching skills. Both connect supported future sessions. Natural language selects work; optional native commands depend on host support.

This repository develops and uses YAIML. `reference/` is the reusable product; `docs/` explains/evaluates it; `examples/` teaches with fictional projects; root `ROADMAP.md` exposes direction. `.yaiml/` holds our current understanding, audit and local methods. Discovery links to existing artifacts without moving or duplicating them; stamps do not determine ownership.

Init consumes only reusable guidance and required notices, never source-project memory, policies, completed examples or release plans as adopter facts. Source-project maintenance and consumer behavior require separate evidence. The source-only workflow advances `latest` after approved stable-main updates, with no GitHub Release; numbered tags remain immutable. It is not distributed or required by adopters.

## Owners And Boundaries

| Owner | Responsibility |
| --- | --- |
| SoT | Current direction, capabilities, priorities, risks and uncertainty |
| Architecture | Durable responsibilities, invariants and design rationale |
| Maintainer Guide | Procedures, checks, recovery and current adaptation notes |
| changes.md | Retained audit navigation and exact incorporation receipt |
| Supporting memory | Recurring specialist knowledge or distinct retention |
| `skills/yaiml-*/SKILL.md` | Reusable task methods |
| `YAIML_GUIDE.md` / `CHANGE_RECORDS.md` | Shared loop / records and ownership-based consolidation |
| Catalog / native routes | Selection / host activation and argument forwarding |
| Init / Bootstrap | Setup, acquisition and repair |
| Templates / prompts | Dormant writing aids / alternative method entry points |

Each fact has one detailed owner. Methods read project facts rather than embed them; native entries are thin routes. Here `.agents/skills/` points to `reference/skills/`; adopters normally keep acquired material in `.yaiml/`. Preserve established layouts and legacy discovery; relative paths resolve from their map. Other hosts use their supported mechanisms. [Core roles](../docs/guides/CORE_DOCUMENT_FAMILY.md) and [adoption compatibility](../docs/guides/ADOPTION_AND_UPGRADES.md) own details.

## Lifecycle

The seed identifies the official source without prior YAIML context. Init/refresh defaults to `refs/tags/latest`, peeled once to a commit throughout acquisition. A branch of the same name is not the tag; missing or ambiguous resolution never falls back to main. Alternative sources require explicit requests. Prompt stamps are not target release versions. Bootstrap owns acquisition, product provenance and target-grounded setup; source release plans are never consumer inputs.

The offline acquired base includes methods, shared/revision rules, coordination guidance, starters and notice. Discovery also indexes relevant target documents. Catalog acquisition need not read every skill body or execute it. Templates remain dormant until useful. Refresh preserves local adaptations/skills and unresolved conflicts; healthy repeats change nothing.

The shared guide owns context, authorized work, verification and maintenance. Reuse current context; load specialized methods and exceptional migration/integration rules only when relevant. `read-with` is a relevance hint, not recursive loading.

Composition carries one task's scope and evidence through methods. Audit accepts perspectives; to-do bounds original items; loop preserves counted sequences; do-it continues feasible work from established direction without requiring counts. Child completion does not end do-it. None grants delegation, publication or expanded scope; read-only and unchanged requests remain respected.

Diagram output is derived, editable evidence, not another memory owner. Portable format notes are reusable; completed diagrams remain outside acquisition. Packaging defines a recipient handoff using available tools. These methods add no runtime, scheduler or required installation.

Grow specialist memory or local methods only for demonstrated recurring needs; update an existing owner first. Avoid empty artifacts and speculative rules. [Skills lifecycle](../docs/guides/SKILLS_AND_LIFECYCLE.md) owns fuller guidance.

## Evidence And Integration

Files present, configured routes, observed invocation and fresh-session behavior are distinct evidence. Public init cannot retrieve unpublished edits. Missing access means partial setup, not fabricated completion. No unattended maintenance is promised.

[Revision lineage](../reference/VERSIONING.md) distinguishes guidance, discovery and local counters. Changed managed Markdown is stamped and every affected path audited. [Change Records](../reference/CHANGE_RECORDS.md) combines snapshots with pending corrections: sole ownership permits consolidation; overlap/uncertainty defers factual writes. Repair navigation immediately and retain completed records. No mode switch, global worker detector or automatic conflict decision is implemented. A clean merge does not resolve conflicting authority or evidence.

## Deferred And Retired Approaches

YAIMLACP uses existing host subagents after scoped affirmative confirmation. It adds no server and claims no MCP interoperability. Skills work single-agent; host controls govern enforceable limits.

`SPEC.md` as normative center, schemas for free-form memory, JSON-LD, conformance machinery, custom file formats and provider implementations remain outside scope. The record frontmatter contract serves external consumers; YAIML adds no parser, SDK, validator or semantic merger. Preserve [licensing](../LICENSE.md), earlier grants and [independence](../docs/about/PROJECT_INDEPENDENCE.md); tooling, terms and governance changes remain human decisions.
