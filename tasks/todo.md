---
current_bead: tasks/beads/B002-product-discovery-validation-docs.md
current_state: in_progress
build_lane: PrecodeOS adoption
active_feature_window: Install-ready package baseline
primary_authority: tasks/reference/PRODUCT-DISCOVERY-VALIDATION-PROTOCOL.md
---
# PrecodeOS — Active Work File
<!-- ANCHOR: active-work -->
> AUTHORITY: Current task, done-when target, primary authority file, files in play, checks to run, immediate next-up queue, open questions, and noticed execution facts.
> NOT_AUTHORITY: Resolved decisions, feature requirements, generated progress, or long-range roadmap commitments.
> LOAD_WHEN: Start and end of every session and whenever task scope materially changes.
> CLASS: active-memory
>
> This file is the active execution pointer inside the active memory set.
> AI coding agents read and update this file at the start and end of meaningful work.
> Active memory set: `AGENT.md`, `DECISIONS.md`, and `tasks/todo.md`.
> `AGENT.md` is the entrypoint. `DECISIONS.md` is the decision log. `PROGRESS.md` is generated output only.
> Detailed execution contracts live in `tasks/beads/*.md`.
> Rewrite, don't append.
> Primary Authority File must be exactly one file.
> Files In Play should stay narrow; if it exceeds 20 entries, split the task.
> Open Questions only contains blockers that can change execution, not general curiosities.
> Noticed is facts only, never directives or hidden backlog.

---

## Current Bead

- `tasks/beads/B002-product-discovery-validation-docs.md`
- State: `in_progress`
- Build lane: `PrecodeOS adoption`
- Active feature window: `Install-ready package baseline`

## Done When

- `tasks/reference/PRODUCT-DISCOVERY-VALIDATION-PROTOCOL.md` exists with triggers, non-triggers, methods, evidence ladder, assumption categories, interview guidance, Discovery Summary format, `proceed | pause | narrow | kill` recommendations, promotion path, and guardrails.
- `tasks/reference/WORKFLOW-SELECTION-PROTOCOL.md` and `tasks/reference/IDEA-TO-PRD-WORKFLOW.md` route worth-building uncertainty to Product Discovery Validation before PRD shaping, while staying advisory.
- `tasks/prds/PRD-000-template.md` has a minimal Discovery Evidence bridge (not a full report requirement).
- `tasks/templates/PRODUCT-IDEATION-WORKBOOK.md`, `docs/PRECODE-USER-GUIDE.md`, and `docs/HOW-TO-BUILD-SOFTWARE-WITH-PRECODE.md` teach the discovery prompts and boundaries in beginner-facing language.
- `docs/PRECODE-FILE-INVENTORY.md` lists the new protocol file.

## Primary Authority File

- `tasks/reference/PRODUCT-DISCOVERY-VALIDATION-PROTOCOL.md`

## Files In Play

- `tasks/reference/PRODUCT-DISCOVERY-VALIDATION-PROTOCOL.md`
- `tasks/reference/WORKFLOW-SELECTION-PROTOCOL.md`
- `tasks/reference/IDEA-TO-PRD-WORKFLOW.md`
- `tasks/prds/PRD-000-template.md`
- `tasks/templates/PRODUCT-IDEATION-WORKBOOK.md`
- `docs/PRECODE-USER-GUIDE.md`
- `docs/HOW-TO-BUILD-SOFTWARE-WITH-PRECODE.md`
- `docs/PRECODE-FILE-INVENTORY.md`

## Checks To Run

- `bash scripts/record-check.sh -- bash scripts/validate-memory.sh`
- `bash scripts/record-check.sh -- python3 scripts/version-check.py`
- `bash scripts/record-check.sh -- python3 scripts/file-inventory.py --check`
- `bash scripts/record-check.sh -- python3 scripts/workflow-check.py`

## Explicit Out-of-Scope

- Discovery output would be treated as PRD approval or bead activation authority.
- A tiny task would be forced through heavy discovery ceremony (discovery must stay optional, not mandatory for every PRD).
- A new checker script or scorecard threshold is implied — v1 is docs/protocol hooks only, per `PRD-001-NFR02`.
- Any change would add active-memory files or a new generated authority surface — preserves `PRD-001-NFR01`.
- Discovery guidance would need to reference regulated, financial, medical, legal, safety, personal-data, or sensitive trust surfaces beyond a generic secrets warning.
- Stop condition: pause and ask before crossing any stop condition above.

## Next Up

- Begin `tasks/beads/B002-product-discovery-validation-docs.md` only within its Done When, Files In Play, and Stop If boundaries.
- If the bead is too broad, split it before implementation.

## Open Questions

- None.

## Noticed

- Promoted from `tasks/beads/B001-setup-features-manifest.md` to `tasks/beads/B002-product-discovery-validation-docs.md` by `python3 scripts/bead-transition.py --approve` at 2026-07-01 21:52 UTC.

