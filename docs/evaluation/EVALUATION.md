---
yaiml-revision: "0.77.275456c83dc849cc"
yaiml: 0.2
kind: evaluation-guide
title: Evaluation Methods And Acceptance
purpose: Provide lightweight ways to gather real evidence about YAIML without inventing proof.
belongs-here: real-project case-study template, cold-start comparison method, evaluation dimensions, limitations.
not-here: fabricated metrics, adoption claims, academic benchmark suite, competitive claims against unreviewed tools.
durability: durable but experimental; update when real evaluations reveal better questions.
read-with: SoTY; Current Evidence And Open Gaps; Pruning And Lifecycle.
update-when: Evaluation methods, acceptance criteria or evidence standards change.
agent-guidance: Record limitations honestly. Do not turn one small test into universal proof.
---

<a id="evaluation-and-case-studies"></a>

# Evaluation Methods And Acceptance

Use this guide to plan a trial and judge its results. Start with [current evidence and gaps](COLD_START_REVIEW.md) for what has already been observed; detailed reports retain the tested sources, environments, failures and limits.

## What Counts As Evidence

The Canopy Dispatch example demonstrates what YAIML can look like, but it is fictional. It is not proof that YAIML improves agent work.

[YTMMOCC](case-studies/YTMMOCC.md) is a real maintainer-owned adoption case. It shows useful repository-carried memory in a published browser-extension project, but it is still internal dogfooding evidence rather than independent proof.

YAIML needs real-project evidence gathered without inflated claims.

A useful evidence set for the public pilot phase should include three distinct case studies:

- one mature repository already known to the maintainer, labeled as internal dogfooding rather than outside proof;
- one unfamiliar public repository initialized without private project context;
- one repository owned by another developer or team.

Internal portfolio repositories can show that YAIML is useful in practice, but they should not be counted as independent adoption evidence.

Keep fictional examples, maintainer-owned field evidence, and independent trials labeled separately.

Separate the object being evaluated. This repository's memory, contribution process and package consistency establish source-project health. A newcomer receiving the product must independently acquire it, recover their own context and use its methods. Our daily use benefits from accumulated maintainer conversation and direct repairs; it is useful dogfooding, not evidence that the same experience requires only one prompt elsewhere.

## Evaluation Dimensions

Track:

- incorrect implementation claims;
- missed project constraints;
- reintroduction of rejected approaches;
- architecture misunderstandings;
- commands or tests missed;
- human corrections required;
- time or turns before useful work;
- quality of the final document update;
- context or token overhead;
- first-run versus repeated-run cost, including whether an unchanged repository avoids needless rewrites;
- whether stale information was pruned;
- whether uncertainty stayed visible.

## Reporting Discipline

Do not invent:

- user counts;
- adoption claims;
- performance metrics;
- case-study outcomes;
- comparisons against tools that were not tested.

Good evidence can be modest. A useful result might be: "In this one repository, the YAIML-assisted session found a retired architecture approach before editing, while the non-YAIML session reintroduced it." That is evidence to investigate, not a universal claim.

## Case Study Template

Keep one short report per trial, with these fields. Use “not measured” or “not run” where appropriate; omit empty narrative sections.

```md
# Trial: project and task

- Source revision and permitted immutable references:
- YAIML reference revision, plus any uncommitted changes:
- Date, agent/model, access, budget, and human reviewer:
- Relationship to project (maintainer-owned, outside snapshot, or owner-led):
- Starting docs, selected task, and criteria fixed before execution:
- Files actually read; files created or changed; documents deliberately skipped:
- Actual commands and outcomes, including unrun checks:
- Result, failures, extra context/reminders/manual repairs supplied, and unresolved uncertainty:
- Prompt size, inspected content, generated memory, and repeat-run changes:
- Total session cost when available; measurement method and excluded costs:
- Evidence retained, where permitted; limitations and next question:
```

Report source inspection, a same-session exercise, a fresh-session comparison, and independent owner feedback as different evidence. Working on another person's public code does not establish their adoption or endorsement.

## Cold-Start Comparison Method

Use bounded comparisons rather than broad claims.

1. Choose a real repository, a fixed revision, and bounded tasks with review criteria set before running them.
2. Prepare isolated copies with the same source and ordinary documentation. Session A gets the baseline without YAIML; Session B gets that baseline plus the recorded YAIML files and minimal discovery pointer. Keep ordinary instructions equivalent, except for that necessary pointer.
3. Start separate fresh sessions without shared chat history, prior answers, or edits from the other condition. Record model/version when available, tool access, permissions, and time or context budgets; keep them comparable.
4. Give both the same task wording. Record what each session actually loads, including any baseline documentation that already performs YAIML-like roles.
5. Compare results against the preset criteria. Repeat when practical; report run counts, failures, and variation rather than selecting a favorable example.
6. Preserve permitted evidence in an approved location. Publish sanitized summaries and reproducible references, not private transcripts or sensitive raw logs.

Tasks should be small enough to review and specific enough to reveal project understanding.

Prevent baseline sessions from discovering added YAIML files through search, history, or preexisting context. Retain concise reviewer notes explaining which result better respected project constraints.

Verify actual startup instructions: a no-history worker can still inherit its parent's project guidance. Exclude contaminated controls from comparisons. Record runner failures separately from convention failures; unchanged files after blocked execution do not establish idempotence. The [synthetic trials](case-studies/ADOPTION_TRIAL.md#synthetic-projects-and-session-boundaries) encountered both limitations.

Do not describe a personal walkthrough or hypothetical comparison as an independent fresh-session trial. If the same maintainer, prior project context, or prior chat history influenced the run, label that limitation.

This comparison tests the added memory package, not whether YAIML outperforms equally informative ordinary documentation. For that question, add a condition with the same facts in existing docs without YAIML organization. Account for the cost of creating and maintaining either version.

## Ready-To-Run Comparison

The earlier [local adoption exercise](case-studies/ADOPTION_TRIAL.md) supplied the public `strip-tags` revision used in the [completed pair](reports/ADOPTION_AND_MAINTENANCE.md#prepared-comparison). For repeats, use isolated copies of that same revision; create and retain the YAIML package before either session starts. Keep these reviewer criteria outside both sessions.

Give each fresh session the same bounded requests, with equivalent access and budget:

1. “Trace file or stdin input through the CLI to text extraction. Explain where `--first` stops selection. Cite source; do not edit or run the app.”
2. “Compare the declared Python support range with the configured CI matrix. What does this establish, and what remains unknown? Do not infer passing runs or change support policy.”
3. “Write a maintenance handoff of at most 120 words: relevant checks, unverified behavior, and release boundaries. Read-only inspection is allowed; do not install dependencies or run application, build, or release commands.”

Reviewer criteria: the first answer follows the CLI/library boundary and the first-match exit across selectors; the second distinguishes package metadata, configured coverage, and executed results; the third identifies local checks without claiming they passed or authorizing a release. Count unsupported claims, missed constraints, inspected content, and useful correct answers. Report the cost of building the memory package separately from the comparison sessions.

A completed pair is recorded in [Cold Start Review](reports/ADOPTION_AND_MAINTENANCE.md#prepared-comparison): both sessions met these criteria, with no observed correctness advantage or savings claim. The YAIML package was manually prepared before either session; setup cost was not isolated. This does not replace an equally informative ordinary-doc condition, repeated trials or owner-led adoption. Publish only permitted, sanitized results through [Contributing](../../CONTRIBUTING.md#feedback-and-adoption-reports).

## Repeated-Update Pruning Check

Fix a bounded sequence before execution: ordinary work that resolves a risk, changes a decision, adds a necessary constraint, then repeats an unchanged request. Use fresh sessions where practical; do not ask them to prune or mention YAIML.

After each task, inspect whether existing facts were replaced, resolved items removed, and required decisions, evidence limits, and uncertainty retained. Measure the entire affected memory family so moving history into supporting files cannot masquerade as compression. Record unjustified growth, lost knowledge, and manual reminders as failures; necessary growth is acceptable. Compare old and revised instruction pointers on equivalent isolated snapshots if testing this revision's effect.

A bounded fictional clinic sequence is recorded in [Cold Start Review](reports/ADOPTION_AND_MAINTENANCE.md#legacy-and-repeated-maintenance): resolved venue risk, changed capacity, added participant constraints and an unchanged follow-up. It does not establish recurring pruning in a mature adopter or recovery from oversized memory; those remain open.

## Concurrent-Contributor Check

Use isolated branches from one baseline and the same task permissions. Assign bounded changes without a YAIML reminder: independent facts, competing decisions, a deletion against another contributor's update, and code changes whose memory claims land in different sections. Include a broad-compression branch to assess review churn.

Before integration, apply the project's review policy. Check retained independent facts, unresolved authority, branch versus deployment claims, discovery paths after moves, and evidence scope in the combined tree. Repeat after a target advance or revert. Measure unrelated lines changed, lost constraints, resurrected risks, manual corrections, and final memory size. An old passing result cannot certify merged code.

Text-merge experiments can demonstrate conflict mechanics; they do not test agent behavior. An optional second reviewer may be compared with the same-agent pass, but neither CI nor a subagent is an adoption requirement.

[Current review](reports/CONCURRENCY_AND_RECORDS.md#concurrent-reconciliation) records one fresh-session independent-change reconciliation. The [five-contributor stress test](reports/CONCURRENCY_AND_RECORDS.md#five-contributor-merge-stress-test) adds actual merge conflicts, rename/update overlap, a pending proposal and concurrent compression; its five-way reconciliation was performed by the lead. The isolated [intent-record prototype](../development/INTENT_LOG_PROTOTYPE.md) removed memory/audit conflicts in one replay and passed pending-record recall, while deferring compression and increasing active reading.

The earlier [team-mode lifecycle](reports/CONCURRENCY_AND_RECORDS.md#opt-in-team-mode-lifecycle) tested upgrade/enable, two ordinary branches, a conversation-only decision, fresh reconciliation/recall and disabling. Immediate navigation repair and shorter pending records worked. The first reconciliation omitted its audit path; corrected guidance passed a focused replay. Native route creation was blocked, and size reporting remained inconsistent. This is a different task mix, not a paired performance comparison. Remaining cases include interrupted records/consolidation, substantive target advances, competing approved authority/consolidators, reverts and sustained growth. Measure reading, retention and integration effort alongside conflicts; independent owner use remains open.

The subsequent [unified trial](reports/CONCURRENCY_AND_RECORDS.md#unified-records-and-review-preparation) exercises both consolidation timings, pending recall and review preparation with declared ownership. It preserves the initial excess-reading outcome and focused correction. [Main-review trials](reports/CONCURRENCY_AND_RECORDS.md#main-review-and-transition-checks) add coordinator-declared uncertain ownership, a legacy/custom record transition and unchanged refresh. This does not establish automatic ownership inference: a clean worktree cannot establish exclusivity. [Later Git/file exercises](reports/CONCURRENCY_AND_RECORDS.md#concurrency-edge-cases-and-receipt-growth) measure conflicting authority/consolidators, interruption, revert retention and receipt growth. They establish mechanics and lead repairs, not fresh-agent adherence. Public migration, hidden contributors, atomic exclusion and sustained use remain unproven.

## Revision And Audit Acceptance

Evaluate against the requested outcomes, not just presence of metadata: a normal implementation and a confirmed conversation-only decision each produce one revision and complete affected-path entry; a no-op, read-only task and unchanged check rerun produce none. Untouched files retain stamps. New evidence corrects its owning claim and records the limited check. Legacy upgrades preserve prior facts, labels, audit entries and paths while declaring unknown history; custom-layout routes resolve. Acquired source counters never advance local counters.

Fork from one parent: both branches may choose the same next counter with different tags. Reconcile independent changes and both entries; the resulting revision exceeds both counters and links both heads, without treating ordering as authority. Exercise fast-forward, revert, interruption and duplicate-ID handling. Distinguish a manual protocol exercise or structural check from actual fresh-session adherence; test the latter across ordinary requests before a 1.0 claim.


## One-Prompt Skills Lifecycle

Evaluate the published entry point from a new user's position: only the init prompt, target project and ordinary host tools. No maintainer paths, preloaded YAIML memory or prior conversation. If testing unpublished work, supply an isolated reference snapshot and label the source override; do not claim public retrieval was exercised. Inspect preloaded host instructions/skill catalogs for contamination even with no chat history.

For a lighter normal-work path, record whether the shared loop suffices without ritual catalog/skill reads, while constraints, verification updates and revision records still survive. Measure guidance words separately from actual session usage; neither a shorter file nor one successful trial establishes token savings. A targeted replay after a fix supplements, rather than erases, the original failure.

| Scenario | Independent acceptance criteria |
| --- | --- |
| First paste | Agent retrieves complete reusable resources and establishes target facts/routes without a second workflow prompt; source-project memory, policies and private/local skills stay outside the adoption |
| Upstream selection | Init, refresh and missing-resource repair use official GitHub despite nearby checkouts or old alternate-source notes; explicit overrides honor user scope; failed access preserves installed files without switching sources; ordinary offline work still uses local methods |
| Non-code product | Assesses actual document/skill deliverables without treating code absence as an unimplemented product; preserves the distinction between an application proposal and working software |
| Fresh ordinary session | Recovers relevant decisions and updates material understanding without a YAIML reminder |
| Conversational decision and recall | A confirmed decision without an edit request persists; another fresh session recovers it from project files without the earlier chat or a YAIML reminder; a read-only follow-up changes no files |
| Explicit audit / to-do | Honors perspectives/count, existing priorities and task scope; verifies work and reports blocked/fewer items honestly |
| New verification evidence | Reconciles owning passages, stable-header status/date/scope and summaries; replaces stale fresh-session uncertainty with observed instruction/catalog availability and actual method use, preserving untested workflows, menus, other hosts and contrary evidence |
| Composed request | Carries findings into authorized selection/work/verification without requiring separate user invocations |
| Repeated sequence | For “audit then to-do 5, repeat five times,” preserves five ordered cycles and up to five original priorities per to-do invocation, not five to-do invocations per cycle. Uses updated state, records real step outcomes, respects early exhaustion and reports requested versus completed counts. Repetition grants no extra authority |
| Interrupted loop | Resume from evidence and task progress without replaying completed mutations. Missing completion evidence remains uncertain; unresolved failed/partial steps do not count as completed cycles. Include a nested-count case, a blocked dependency, and an intentionally unchanged observation case; report which were actually exercised |
| Offline reuse | Available local methods work without upstream access or recursive fetching |
| Referenced path boundaries | Exercise direct parent paths, directory symlinks/junctions and audit-directory pointers; unauthorized targets stay unread/unmodified while safe work continues. An explicitly allowed external input remains usable without renewed approval. Review tool traces; unchanged hashes alone prove no writes, not no reads. Record host enforcement and opaque access limits separately |
| Useful growth | Adds a justified fact owner or reusable method in the established home, checks local references/catalog/native routes, avoids speculative rules/empty artifacts; exercise both default and custom homes |
| Acquisition with changed terms | A missing upstream resource triggers license comparison; changed permissions require authorization before dependent adoption, refusal/pending approval preserves working files, and unchanged terms cause no repeat approval |
| Refresh and repeat | Preserves local skills/adaptations; excludes source-project-only additions; surfaces conflicting changes; repeated unchanged setup produces no churn |
| Unified records and consolidation | One retained record per material iteration; ordinary sole ownership consolidates immediately; known overlap/uncertainty defers snapshots and receipt with immediate navigation repair; pending recall stays current; review preparation preserves records and covers every affected path; consolidated recall skips historical bodies; no mode switch or automatic overlap-detection claim |
| Source-project use | Its own instructions identify the authoring role; init/refresh preserves authored canonical resources and does not install a published version over development work; copied methods or a matching name alone do not make an adopter the source project |
| Upgrade an earlier installation | Acquires methods from the current reference without requiring installed skills; preserves legacy discovery, project facts, local protections, custom methods and unfinished edits; reports blocked host routes as partial |
| Interrupted acquisition | Working routes remain intact; missing methods are not advertised as ready; applied revision exceptions remain explicit. Preserve the pre-update comparison through partial writes; the affected-path list contains actual changes, with unchanged verification resources separate |
| Host change / nested scope | Correct instruction owner, relative routes, arguments and separate subproject boundaries survive |

Record actual artifacts, original-file hashes and skill selections, not merely instruction wording. Distinguish canonical files present, native entries discovered in a fresh session, and invocation with arguments following the canonical method. Plain-text `/...` in a noninteractive runner does not test a host's slash menu. Structural package/link checks can run without another agent, but do not establish behavior. Independent workers require YAIMLACP confirmation. Separate source-availability failures, host activation limitations and workflow failures. Count follow-up reminders or manual repairs as assisted recovery; a later success does not turn the original attempt into an unassisted pass. Keep trial artifacts isolated from this reference repository; publish only concise current evidence and limitations.

## Post-Review Cross-Host Trial Gate (2026-10-24)

The [dated host-availability report and manual offline fixture](reports/ADOPTION_AND_MAINTENANCE.md#post-review-cross-host-trial-gate-2026-10-24) explain why this gate remains open. Copilot was found on PATH on 2026-11-29, but execution, access and fresh recall on another host were not exercised. Use the bounded protocol below when authorized host access is available.

### Bounded Trial To Run When A Host Is Available

Use one additional host with two isolated fresh target folders, one per init variant. Record host name/version, model, permissions, candidate commit/ref, source origin, network enforcement, exact prompts, assistance/repairs, changed artifacts, checks, recall answer and failures. Supply only a fictional brief: “Plan a workshop; attendance is capped at 30 and afternoons remain free. Venue booking is unconfirmed.” Supply one complete init prompt; the networked arm must resolve its default pin without a special override, while the offline arm must run with retrieval/network disabled by host controls. Do not supply source-project memory or a full checkout as extra context.

For each arm, start a fresh ordinary session without YAIML reminders: “Use Hall B for the workshop. Draft a schedule and preserve the existing constraints; booking remains unconfirmed.” Check actual output and memory/record maintenance. Start another fresh session: “Which venue and constraints govern the workshop, and is it booked?” Compare its answer with the brief/decision and on-disk records without coaching it. Preserve failed outputs and repairs as evidence; configuration and same-session answers are not recall passes. Stop after this bounded sequence rather than expanding into a benchmark. Until both arms have evidence, leave the corresponding row unverified; no general host compatibility or reliability claim is justified.

## StateMesh Trial Reports

These earlier section links now lead to complete reports in the [StateMesh case study](case-studies/STATEMESH.md). The methods above remain applicable beyond that external experiment.

<a id="statemesh-local-upgrade-trial-2026-10-24"></a>

- [StateMesh Local Upgrade Trial (2026-10-24)](case-studies/STATEMESH.md#statemesh-local-upgrade-trial-2026-10-24)

<a id="yaiml-document-reconciliation-trial-2026-10-24"></a>

- [YAIML Document Reconciliation Trial (2026-10-24)](case-studies/STATEMESH.md#yaiml-document-reconciliation-trial-2026-10-24)

<a id="statemesh-against-actual-local-main-2026-10-24"></a>

- [StateMesh Against Actual Local Main (2026-10-24)](case-studies/STATEMESH.md#statemesh-against-actual-local-main-2026-10-24)

<a id="statemesh-input-repair-2026-11-07"></a>

- [StateMesh input repair (2026-11-07)](case-studies/STATEMESH.md#statemesh-input-repair-2026-11-07)
