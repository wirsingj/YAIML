<!-- yaiml-revision: 0.72.fcf5c6fc92523af2 -->
# Reusable YAIML Material

Start with a [setup prompt](prompts/README.md#setup). Setup selects the resources needed for a project; there is no need to copy this entire directory manually.

| Location | Purpose |
| --- | --- |
| [prompts/](prompts/README.md) | Two complete setup prompts and a short reference for later requests |
| [skills/](skills/INDEX.md) | Canonical methods for selected tasks; read the ones relevant to the work |
| [templates/core/](templates/core/) | Starters for the four memory roles |
| [templates/supporting/](templates/supporting/) | Optional starters for recurring specialist knowledge |

## Shared Guides

- [Using YAIML](YAIML_GUIDE.md): the ordinary context, work, verification and maintenance loop.
- [Bootstrap](BOOTSTRAP.md): setup, resource acquisition, host connection and repair.
- [Versioning](VERSIONING.md): revision assignment and completing an iteration.
- [Change records](CHANGE_RECORDS.md): retained history, pending corrections and consolidation.
- [YAIMLACP](YAIMLACP.md): optional coordination through existing host capabilities, with scoped approval.

Guides own shared rules; skills refer to them. Templates are writing aids, not extra memory files to create by default. Host-native skill entries route to these canonical methods rather than maintaining another implementation.
