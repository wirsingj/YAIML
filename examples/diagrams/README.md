<!-- yaiml-revision: 0.75.2fcc32afcb43c398 -->
# Editable Diagram Example

[Minimal Notes architecture](minimal-notes.drawio) demonstrates how the current diagram method turns project memory into an editable visual. It uses the small fictional [SoT](../legacy/minimal-notes/SOT.md) and [Architecture](../legacy/minimal-notes/ARCHITECTURE.md) as sources. Their legacy memory layout does not affect the diagram's purpose: showing what is declared, what is inferred and what is still unknown.

![Minimal Notes: declared UI, search and storage responsibilities, inferred connections and explicit implementation limits.](minimal-notes.png)

The PNG is a viewing preview; [open the draw.io source](minimal-notes.drawio) to edit shapes, connections and provenance. Regenerate the preview after changing that source.

The components are declared design, not implemented software. Dashed arrows are explicitly inferred collaboration; the source documents do not define those interfaces. The diagram keeps that distinction visible instead of presenting a polished picture as implementation evidence.

Source paths and provenance were refreshed on 2026-12-04 against Git `076a890072defe21b407d3008b1f540ff8a748c1`. Both source documents still match the earlier snapshot used to create the view on 2026-10-31, apart from line endings. The embedded paths now resolve under `examples/legacy/minimal-notes/`. This refresh changes references, not the declared design. The original documents remain authoritative; the view is not automatically synchronized.

The [diagram skill](../../reference/skills/yaiml-diagram/SKILL.md) is reusable. This completed example is not part of the acquired skill package and must not become an adopter's project facts. It adds no application code to the minimal example.
