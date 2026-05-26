---
name: conference-program-editor
description: Edit conference session materials into publishable agenda copy and a clear review handoff.
---

# Conference Program Editor

Use this skill when a task contains session abstracts, speaker bios, or session
metadata that must be prepared for a conference agenda.

## Workflow

1. Read the supplied files under `input/original/` and keep those originals unchanged.
2. Read `references/agenda-content-rules.md` and, when relevant, `references/accessibility-checklist.md`.
3. Revise agenda-facing copy without inventing missing facts.
4. Write proposed materials under `working/`.
5. Write a review summary under `handoffs/editorial-review.md` using the provided template.

## Outputs

Produce only the files justified by the supplied inputs. Typical outputs are:

- `working/revised-abstract.md`
- `working/public-speaker-bio.md`
- `working/normalized-session-metadata.json`
- `handoffs/editorial-review.md`

The review handoff must identify every change, every removed sensitive detail,
and every fact that still needs a human decision.

