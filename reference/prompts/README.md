<!-- yaiml-revision: 0.72.fcf5c6fc92523af2 -->
# Setup And Common Requests

## Setup

Choose one complete prompt and include its notice:

- [Set up YAIML](init-yaiml.md): acquire the reusable methods and establish project memory.
- [Set up without downloads](init-yaiml-offline.md): establish memory with embedded guidance; no skill collection is fetched.

## After Setup

Ask for the work normally. These examples select installed methods; ordinary work already includes relevant context and memory maintenance.

| Request | Owning method |
| --- | --- |
| “Recover the project context, then continue this task.” | [yaiml-orient](../skills/yaiml-orient/SKILL.md) |
| “Update project memory with these decisions.” | [yaiml-maintain](../skills/yaiml-maintain/SKILL.md) |
| “Audit this project against the available evidence.” | [yaiml-audit](../skills/yaiml-audit/SKILL.md) |
| “Compress stale or repetitive project memory.” | [yaiml-compress](../skills/yaiml-compress/SKILL.md) |
| “Update the installed YAIML guidance.” | [yaiml-refresh](../skills/yaiml-refresh/SKILL.md) |
| “Realign project memory with this approved change of direction.” | [yaiml-realign](../skills/yaiml-realign/SKILL.md) |

Read and follow the selected installed method and its required references, preserving the user's scope, arguments, permissions and local adaptations. Reuse current context. An audit does not authorize fixes; realignment needs an approved direction; compression preserves human decisions, evidence, uncertainty and governed records.

If required local guidance is missing, follow [init](init-yaiml.md) to resolve the exact release tag and acquire bootstrap at that commit. Never substitute a same-named branch; another source requires an explicit request. Report unavailable access without inventing guidance or claiming completion.

The [skill catalog](../skills/INDEX.md) also covers implementation batches, loops, diagrams, packaging and Git work. Supported native invocation depends on the host.
