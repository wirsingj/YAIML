---
yaiml-revision: "0.69.2e4f6fc0487eb8b9"
yaiml: 0.2
kind: sot
title: SoTY
purpose: Preserve YAIML's current meaning, direction, risks, and immediate priorities.
belongs-here: current project identity, purpose, artifact set, strengths, weaknesses, risks, priorities, divergence, useful lessons.
not-here: complete history, permanent architecture, command reference.
durability: volatile; synthesize and prune aggressively.
budget: About 1000 words; preserve necessary evidence and direction if exceeded.
read-with: YAIML Architecture; YAIML Maintainer Guide.
update-when: project concept, core artifacts, active risks, or priorities change materially.
agent-guidance: Verify repository shape. Preserve human direction. Mark uncertainty. Surface conflicts. Prune stale rewrite history.
---

# SoTY

Include any [pending corrections](changes.md).

## North Star And Human Direction

YAIML means Yet Another AI Markup Language: project-owned understanding in ordinary Markdown, shared by humans and agents across chats/models. Lead with file-based memory, explain missing concepts and remove redundancy. “Softerware” means agents read, act, check and maintain understanding. Memory, skills, records and init serve that purpose; broader-domain usefulness remains unverified.

Maintainer direction: one prompt establishes useful context and discoverable methods without prior YAIML knowledge. Ordinary conversation maintains memory without reminders; commands are optional. The approved [yaiml-do-it](../reference/skills/yaiml-do-it/SKILL.md) advances direction already recorded, auditing, implementing, verifying and maintaining until useful authorized work is exhausted or needs the user. It requires neither a new brief nor iteration counts.

Stabilize as an early public experiment, not a runtime or formal specification. Optional diagram, packaging, loop and do-it methods are approved additions; judge their benefit against reading/maintenance cost. No independent adoption is known; the maintainer's brother's feedback remains pending. Semantic merge tools and validators are external consumers, not adoption dependencies. Preserve one workflow without a maintenance mode switch.

Product-first navigation: reusable resources in `reference/`, explanations/evaluation in `docs/`, teaching in `examples/`, public direction in `ROADMAP.md`; `.yaiml/` holds only our memory, audit and local methods. Init distributes agnostic resources and notices, never our populated context. Preserve mature adopter layouts, local knowledge and offline/networked entry points. Full acquisition defaults to exact `refs/tags/latest` resolved once; alternatives need explicit requests.

Preserve [independence](../docs/PROJECT_INDEPENDENCE.md), confidentiality, attribution and [custom licensing](../LICENSE.md): commercial/client use is permitted; selling YAIML or charging for forks is restricted. Earlier grants remain intact. No unsupported professional conclusions. [YAIMLACP](../reference/YAIMLACP.md) requires scoped affirmative confirmation before coordination. [Versioning](../reference/VERSIONING.md) preserves changed-path records and lineage; unchanged/read-only work creates none. Work uses revision-cycle branches; product-version decisions are separate. Approved stable-main publication advances public-ready `latest` without a GitHub Release; numbered tags stay fixed.

## Current State And Evidence

Experimental [0.6.0](../docs/development/RELEASE.md) labels the local guidance. [Publication evidence](../docs/evaluation/COLD_START_REVIEW.md#revision-batch-audit) applies to the pre-label merge at `0273501`; it does not validate later draft methods or behavioral changes. Do-it and this iteration await integration/publication.

[Current run](../docs/evaluation/COLD_START_REVIEW.md#do-it-first-execution) observed same-chat host metadata discovery and actual do-it invocation, not fresh-session activation. One authorized repair worker preserved original facts and acquired methods, but failed acceptance: invalid discovery YAML, a wrong receipt field and duplicate host instructions. The offline worker was blocked before writes. Both inherited source context; neither is clean fresh-session evidence. Init verification now explicitly addresses those failures; behavioral revalidation remains open. The [workshop](../examples/current-memory/README.md) supplies a complete authored offline layout, not executed init output.

[Diagram checks](../docs/evaluation/COLD_START_REVIEW.md#diagram-skill-review) cover package closure, rendering and a controlled update. Loop has assisted same-session use; packaging execution is unverified. [StateMesh's input repair](../docs/evaluation/EVALUATION.md#statemesh-input-repair-2026-11-07) extracted actual branch context; autonomous candidate acceptance/merging remains unverified. One earlier comparison found no advantage. Simulated readers and source artifact checks do not establish human usability, effectiveness or token savings.

## Active Risks And Gaps

- **Process weight and pruning:** stamps, exact-path records and receipts add work. Trials overread versioning; reported oversized memory and architecture drift motivate measuring recurring cost. Contract changes require human direction. Source synthesis alone does not prove adopter pruning reliability.
- **Adoption and presentation:** legacy teaching families remain upgrade inputs. Unassisted setup, adapted-copy repair, recall and additional-host reliability are open. Copilot is now discoverable on PATH; execution/access remains untested. Prior absence remains a dated observation.
- **Consumer compatibility:** [pending correction now incorporated](changes/0.65.037598fcdb3d0ac7.md) reports ShepAIrd's two layouts enumerate audit records, pending IDs reach handoffs, and direct continuation blocks before writes; 64 tests and build smoke passed in that separate task. Revision-aware writing, revision-first discovery without a map, the ARCS label and deployment remain unresolved. This session did not recheck external projects.
- **Historical disclosure:** a profile path was retrievable in public registry history despite targeted current-file cleanup. No history repair was authorized; this is not comprehensive secret detection.
- **Concurrency and evidence:** records cannot detect silent overlap or enforce atomic writes. Competing consolidators/authority and interruption/revert recovery remain difficult; sustained scalability is unproven. Agent agreement, internally consistent tests and unrelated passes do not settle disputed behavior. A reported depth-order regression remains uninspected here.

## Immediate Priorities

1. Revalidate both init forms and adapted-copy repair in uncontaminated fresh sessions, using exact sources and independent artifact checks. Current draft changes need behavioral replay; native menus and fresh recall remain separate.
2. Establish actual additional-host access and run the [cross-host trial](../docs/evaluation/EVALUATION.md#post-review-cross-host-trial-gate-2026-10-24); retain source-selection, interruption/revert and longer-sequence gaps.
3. Track separately authorized consumer repairs and the historical-disclosure decision before broader portfolio rollout. External work is not a prerequisite for independent YAIML use.
4. Repeat the [comparison](../docs/evaluation/EVALUATION.md#ready-to-run-comparison) against equally informative ordinary docs, including setup cost; obtain independent owner/new-reader feedback.
5. Measure recurring maintenance cost and under-pruning in an authorized adopter. Continue focused simplification without adding speculative rules or weakening approved records.

## Open Questions

Should discovery be essential? Which supporting roles recur enough for templates? What evidence justifies [maturity milestones](../ROADMAP.md)? Does coordination repay its cost? Which external consumers need record integration? Runtime tooling remains outside scope. [Architecture](ARCHITECTURE.md) retains boundaries; [changes](changes.md) retains audit history.
