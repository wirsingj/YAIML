<!-- yaiml-revision: 0.77.275456c83dc849cc -->
# YAIML Documentation

Start with [setup](../reference/prompts/init-yaiml.md) or the [current example](../examples/current-memory/README.md). The pages here explain the convention and its evidence; they are optional reading alongside the reusable methods.

## Learn And Use

| Guide | What it answers |
| --- | --- |
| [Concepts](guides/CONCEPTS.md) | What does YAIML preserve, and what are its tradeoffs? |
| [Adoption and updates](guides/ADOPTION_AND_UPGRADES.md) | How do setup, host instructions, discovery and upgrades work? |
| [Memory files and headers](guides/CORE_DOCUMENT_FAMILY.md) | Which document owns a fact, and how should readers find it? |
| [Context and maintenance](guides/PRUNING_AND_LIFECYCLE.md) | What should an agent read, retain, update or prune? |
| [Evidence and uncertainty](guides/AMBIGUITY_AND_EVIDENCE.md) | How should intent, checks, disagreement and unknowns be recorded? |
| [Skills and project lifecycle](guides/SKILLS_AND_LIFECYCLE.md) | When do specialized methods and supporting memory help? |

The agent instructions live in [reference/](../reference/README.md): the shared operating guide, methods, setup prompts and templates. These explanatory pages are not another installation package.

## Evidence And Development

- [Current evidence and open gaps](evaluation/COLD_START_REVIEW.md): a summary with complete reports grouped by adoption, concurrency, and source/publication checks.
- [Evaluation methods](evaluation/EVALUATION.md): trial designs, acceptance criteria and reporting guidance; [case studies](evaluation/case-studies/) retain project-specific evidence.
- [Roadmap](../ROADMAP.md), [contributing](../CONTRIBUTING.md) and [publication procedure](development/RELEASE.md).

## Background

[Prior art](about/PRIOR_ART.md) · [Project independence](about/PROJECT_INDEPENDENCE.md) · [AI assistance](about/AI_USAGE.md)

YAIML's own development memory and audit live in [.yaiml/](../.yaiml/). Contributors use that context; adopters receive the reusable reference material and create their own project facts.
