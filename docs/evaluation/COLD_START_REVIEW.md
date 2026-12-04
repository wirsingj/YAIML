---
yaiml-revision: "0.77.275456c83dc849cc"
yaiml: 0.2
role: review
title: Current Evidence And Open Gaps
purpose: Explain what YAIML evidence supports and route readers to complete trial reports.
belongs-here: Current synthesis, unresolved acceptance gaps and evidence navigation.
not-here: Repeated trial narratives, operating instructions or universal reliability claims.
durability: Update the synthesis as evidence changes; retain the underlying reports.
read-with: Evaluation Methods And Acceptance.
update-when: New evidence changes a conclusion, an acceptance gap or reader navigation.
agent-guidance: Keep failures and contrary evidence visible; attribute results to their actual source and conditions.
---

<a id="cold-start-review"></a>

# Current Evidence And Open Gaps

YAIML has bounded evidence for setup, repository-carried context, ordinary maintenance and recall in Codex CLI, alongside failed and blocked attempts. It remains an early experiment. These results do not establish independent adoption, general reliability, human usability, productivity gains or token savings.

This page summarizes the evidence and its limits. [Evaluation methods](EVALUATION.md) provides trial designs and acceptance criteria. The [reports below](#complete-report-index) retain the original conditions, revisions, costs, failures, repairs and unresolved questions; grouping them does not rerun or upgrade their evidence.

## What Has Been Observed

| Question | Evidence | What remains uncertain |
| --- | --- | --- |
| Can setup produce usable memory and methods? | [Clean CLI lifecycle](reports/ADOPTION_AND_MAINTENANCE.md#clean-cli-lifecycle-trial) and [published bootstrap](reports/ADOPTION_AND_MAINTENANCE.md#published-bootstrap-and-ordinary-sessions) tested specific older sources. | Current init and adapted-copy repair need clean behavioral replay. The [recent repair failed](reports/ADOPTION_AND_MAINTENANCE.md#do-it-first-execution): invalid YAML, a wrong receipt field and duplicate host instructions. Offline initialization was blocked before writes; both workers had inherited source context. |
| Can ordinary work preserve decisions and recall them later? | [Workshop planning](reports/ADOPTION_AND_MAINTENANCE.md#published-non-software-workshop-trial), [ordinary requests](reports/ADOPTION_AND_MAINTENANCE.md#ordinary-project-request) and [verification-status trials](reports/ADOPTION_AND_MAINTENANCE.md#verification-status-maintenance) provide bounded fresh-session evidence. | Stale verification claims survived some initial runs. Focused repairs supplement those failures; they do not establish sustained pruning or reliability across hosts. |
| Does YAIML improve results over existing documentation? | In the [prepared comparison](reports/ADOPTION_AND_MAINTENANCE.md#prepared-comparison), both sessions met the same criteria. | No correctness advantage or savings was observed. Preparation cost was not isolated; an equally informative ordinary-doc condition, repeated trials and independent reviewers are still needed. |
| Do records help with concurrent work? | [Five-contributor conflicts](reports/CONCURRENCY_AND_RECORDS.md#five-contributor-merge-stress-test), the [prototype replay](reports/CONCURRENCY_AND_RECORDS.md#intent-record-prototype) and [unified workflow](reports/CONCURRENCY_AND_RECORDS.md#unified-records-and-review-preparation) document conflict mechanics, recall and reconciliation. | Lower memory-conflict counts came with extra reading and deferred work. Different task mixes are not paired comparisons; hidden overlap, competing authority, atomic exclusion and sustained histories remain open. |
| Are resources isolated from this source project's memory? | [Distribution checks](reports/SOURCE_AND_PUBLICATION.md#structural-distribution-check), [publication reviews](reports/SOURCE_AND_PUBLICATION.md#revision-batch-audit) and [navigation review](reports/SOURCE_AND_PUBLICATION.md#repository-navigation-review) checked specified snapshots and packages. | Artifact integrity and host-delivered metadata do not establish fresh execution, menus or unassisted adoption. The [diagram review](reports/SOURCE_AND_PUBLICATION.md#diagram-skill-review) is a controlled source/artifact exercise. |
| What do real projects and external tools show? | [YTMMOCC](case-studies/YTMMOCC.md), [portfolio checks](reports/SOURCE_AND_PUBLICATION.md#portfolio-compatibility-and-disclosure) and [StateMesh](case-studies/STATEMESH.md) retain project-specific evidence. | Maintainer-owned use is dogfooding. Read compatibility is distinct from writer compatibility; StateMesh's repaired context input does not establish autonomous semantic merging. |

## Open Acceptance Work

- Replay both current init variants and adapted-copy repair in uncontaminated fresh sessions. Keep the original failed and blocked attempts alongside any later success.
- Exercise an additional host through setup, ordinary maintenance and fresh recall using the [bounded cross-host protocol](EVALUATION.md#post-review-cross-host-trial-gate-2026-10-24). Later executable discovery narrowed an environment blocker; it did not test authentication, model access or behavior.
- Measure recurring maintenance and reading cost, oversized-memory recovery and longer histories. Preserve necessary facts and uncertainty while evaluating whether upkeep is worthwhile.
- Test remaining concurrency and source-selection cases under their actual authority and isolation conditions. Mechanical checks and lead-assisted recovery cannot substitute for fresh-agent adherence.
- Obtain independent owner/new-reader feedback and repeat comparisons against equally informative ordinary documentation, including preparation and maintenance costs. [Simulated readers](reports/ADOPTION_AND_MAINTENANCE.md#simulated-newcomer-reading) generated presentation hypotheses, not human usability evidence.

Historical disclosure remains a separate unresolved issue: a profile path was publicly retrievable in an external portfolio registry's history despite current-file cleanup. The [bounded disclosure review](reports/SOURCE_AND_PUBLICATION.md#portfolio-compatibility-and-disclosure) withheld values and did not rewrite history or establish comprehensive secret detection.

## Review Scope And Publication

On 2026-12-04, [PR #8](https://github.com/wirsingj/YAIML/pull/8) merged the earlier README/navigation work at `025622bdbbbce20ab512c02f4d24f946553e08e4`. This reorganization starts from that unchanged merged tree plus the authorized local cleanup. Product identity remains experimental 0.6.0. The [November portfolio refresh](reports/SOURCE_AND_PUBLICATION.md#publication-and-portfolio-refresh) used its earlier pinned source; merging the README work does not rerun those adopter checks or establish the current `latest` tag.

The December documentation work reorganizes retained evidence and adds reader navigation. Preservation, local-link, revision and package checks cover source artifacts. It adds no new agent trial, independent reader study, additional-host run or external-project revalidation. Current source-chat instruction/skill delivery and actual method use remain distinct from fresh-adopter execution.

## Complete Report Index

Reports are grouped by the question they answer rather than one file per run. Every previous cold-start section is linked below; its former fragment remains a navigation entry for saved links. Dates, tested versions and environment limits live with each report, including historical instructions that have since changed.

### Adoption And Maintenance Trials

Setup, ordinary work, recall, comparison, upgrades and failed or blocked attempts.

<a id="do-it-first-execution"></a>

- [Do-It First Execution](reports/ADOPTION_AND_MAINTENANCE.md#do-it-first-execution)

<a id="simulated-newcomer-reading"></a>

- [Simulated Newcomer Reading](reports/ADOPTION_AND_MAINTENANCE.md#simulated-newcomer-reading)

<a id="adopter-path-boundaries-and-partial-updates"></a>

- [Adopter Path Boundaries And Partial Updates](reports/ADOPTION_AND_MAINTENANCE.md#adopter-path-boundaries-and-partial-updates)

<a id="saved-init-and-moving-upstream"></a>

- [Saved Init And Moving Upstream](reports/ADOPTION_AND_MAINTENANCE.md#saved-init-and-moving-upstream)

<a id="prepared-comparison"></a>

- [Prepared Comparison](reports/ADOPTION_AND_MAINTENANCE.md#prepared-comparison)

<a id="legacy-and-repeated-maintenance"></a>

- [Legacy And Repeated Maintenance](reports/ADOPTION_AND_MAINTENANCE.md#legacy-and-repeated-maintenance)

<a id="published-non-software-workshop-trial"></a>

- [Published Non-Software Workshop Trial](reports/ADOPTION_AND_MAINTENANCE.md#published-non-software-workshop-trial)

<a id="lighter-ordinary-work-trial"></a>

- [Lighter Ordinary-Work Trial](reports/ADOPTION_AND_MAINTENANCE.md#lighter-ordinary-work-trial)

<a id="clean-cli-lifecycle-trial"></a>

- [Clean CLI Lifecycle Trial](reports/ADOPTION_AND_MAINTENANCE.md#clean-cli-lifecycle-trial)

<a id="published-bootstrap-and-ordinary-sessions"></a>

- [Published Bootstrap And Ordinary Sessions](reports/ADOPTION_AND_MAINTENANCE.md#published-bootstrap-and-ordinary-sessions)

<a id="verification-status-maintenance"></a>

- [Verification-Status Maintenance](reports/ADOPTION_AND_MAINTENANCE.md#verification-status-maintenance)

<a id="ordinary-project-request"></a>

- [Ordinary Project Request](reports/ADOPTION_AND_MAINTENANCE.md#ordinary-project-request)

<a id="earlier-installation-upgrade"></a>

- [Earlier Installation Upgrade](reports/ADOPTION_AND_MAINTENANCE.md#earlier-installation-upgrade)

<a id="growth-composition-and-refresh"></a>

- [Growth, Composition And Refresh](reports/ADOPTION_AND_MAINTENANCE.md#growth-composition-and-refresh)

### Concurrency And Record Trials

Branch conflicts, retained history, ownership, reconciliation and the evolution of the record workflow.

<a id="main-review-and-transition-checks"></a>

- [Main Review And Transition Checks](reports/CONCURRENCY_AND_RECORDS.md#main-review-and-transition-checks)

<a id="concurrency-edge-cases-and-receipt-growth"></a>

- [Concurrency Edge Cases And Receipt Growth](reports/CONCURRENCY_AND_RECORDS.md#concurrency-edge-cases-and-receipt-growth)

<a id="concurrent-reconciliation"></a>

- [Concurrent Reconciliation](reports/CONCURRENCY_AND_RECORDS.md#concurrent-reconciliation)

<a id="five-contributor-merge-stress-test"></a>

- [Five-Contributor Merge Stress Test](reports/CONCURRENCY_AND_RECORDS.md#five-contributor-merge-stress-test)

<a id="intent-record-prototype"></a>

- [Intent-Record Prototype](reports/CONCURRENCY_AND_RECORDS.md#intent-record-prototype)

<a id="opt-in-team-mode-lifecycle"></a>

- [Opt-In Team Mode Lifecycle](reports/CONCURRENCY_AND_RECORDS.md#opt-in-team-mode-lifecycle)

<a id="unified-records-and-review-preparation"></a>

- [Unified Records And Review Preparation](reports/CONCURRENCY_AND_RECORDS.md#unified-records-and-review-preparation)

<a id="revision-and-legacy-upgrade-review"></a>

- [Revision And Legacy Upgrade Review](reports/CONCURRENCY_AND_RECORDS.md#revision-and-legacy-upgrade-review)

### Source And Publication Reviews

Repository navigation, package boundaries, publication integrity, portfolio checks and disclosure limits.

<a id="repository-navigation-review"></a>

- [Repository Navigation Review](reports/SOURCE_AND_PUBLICATION.md#repository-navigation-review)

<a id="publication-and-portfolio-refresh"></a>

- [Publication And Portfolio Refresh](reports/SOURCE_AND_PUBLICATION.md#publication-and-portfolio-refresh)

<a id="revision-batch-audit"></a>

- [Revision Batch Audit](reports/SOURCE_AND_PUBLICATION.md#revision-batch-audit)

<a id="repository-navigation"></a>

- [Repository Navigation](reports/SOURCE_AND_PUBLICATION.md#repository-navigation)

<a id="diagram-skill-review"></a>

- [Diagram Skill Review](reports/SOURCE_AND_PUBLICATION.md#diagram-skill-review)

<a id="052-publication-review"></a>

- [0.5.2 Publication Review](reports/SOURCE_AND_PUBLICATION.md#052-publication-review)

<a id="structural-distribution-check"></a>

- [Structural Distribution Check](reports/SOURCE_AND_PUBLICATION.md#structural-distribution-check)

<a id="adopter-distribution-boundary"></a>

- [Adopter Distribution Boundary](reports/SOURCE_AND_PUBLICATION.md#adopter-distribution-boundary)

<a id="earlier-review-baseline"></a>

- [Earlier Review Baseline](reports/SOURCE_AND_PUBLICATION.md#earlier-review-baseline)

<a id="review-branch-publication-preparation"></a>

- [Review-Branch Publication Preparation](reports/SOURCE_AND_PUBLICATION.md#review-branch-publication-preparation)

<a id="stabilization-against-main"></a>

- [Stabilization Against Main](reports/SOURCE_AND_PUBLICATION.md#stabilization-against-main)

<a id="two-audience-security-and-trimming-audit"></a>

- [Two-Audience Security And Trimming Audit](reports/SOURCE_AND_PUBLICATION.md#two-audience-security-and-trimming-audit)

<a id="source-selection-review"></a>

- [Source Selection Review](reports/SOURCE_AND_PUBLICATION.md#source-selection-review)

<a id="published-main-regression-review"></a>

- [Published-Main Regression Review](reports/SOURCE_AND_PUBLICATION.md#published-main-regression-review)

<a id="maintenance-prompt-coverage"></a>

- [Maintenance Prompt Coverage](reports/SOURCE_AND_PUBLICATION.md#maintenance-prompt-coverage)

<a id="structural-checks"></a>

- [Structural Checks](reports/SOURCE_AND_PUBLICATION.md#structural-checks)

<a id="portfolio-compatibility-and-disclosure"></a>

- [Portfolio Compatibility And Disclosure](reports/SOURCE_AND_PUBLICATION.md#portfolio-compatibility-and-disclosure)

<a id="publication-and-remaining-acceptance-gaps"></a>

- [Publication And Remaining Acceptance Gaps](reports/SOURCE_AND_PUBLICATION.md#publication-and-remaining-acceptance-gaps)

### Other Case Studies And Trial Conditions

- [Additional-host availability and manual offline fixture](reports/ADOPTION_AND_MAINTENANCE.md#post-review-cross-host-trial-gate-2026-10-24)
- [StateMesh and document reconciliation](case-studies/STATEMESH.md)
- [Local adoption exercises and contamination limits](case-studies/ADOPTION_TRIAL.md)
- [YTMMOCC repository evidence](case-studies/YTMMOCC.md)
