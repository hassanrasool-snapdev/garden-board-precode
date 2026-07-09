---
bead_id: B002
status: done
execution_mode: builder
bead_kind: feature
primary_authority: tasks/reference/PRODUCT-DISCOVERY-VALIDATION-PROTOCOL.md
depends_on:
  - tasks/beads/B001-setup-features-manifest.md
parent_prd:
  - tasks/prds/PRD-001-product-discovery-validation.md
requirement_ids:
  - PRD-001-FR01
  - PRD-001-FR02
  - PRD-001-FR03
  - PRD-001-FR04
  - PRD-001-FR05
files_in_play:
  - tasks/reference/PRODUCT-DISCOVERY-VALIDATION-PROTOCOL.md
  - tasks/reference/WORKFLOW-SELECTION-PROTOCOL.md
  - tasks/reference/IDEA-TO-PRD-WORKFLOW.md
  - tasks/prds/PRD-000-template.md
  - tasks/templates/PRODUCT-IDEATION-WORKBOOK.md
  - docs/PRECODE-USER-GUIDE.md
  - docs/HOW-TO-BUILD-SOFTWARE-WITH-PRECODE.md
  - docs/PRECODE-FILE-INVENTORY.md
checks:
  - bash scripts/record-check.sh -- bash scripts/validate-memory.sh
  - bash scripts/record-check.sh -- python3 scripts/version-check.py
  - bash scripts/record-check.sh -- python3 scripts/file-inventory.py --check
  - bash scripts/record-check.sh -- python3 scripts/workflow-check.py
verification_type:
  - doc validation
  - static advisory
delegation_mode: human_in_loop
test_strategy: static_only
review_context: fresh_context_recommended
complexity: standard
required_planning_depth: PRD
autonomy_level: supervised
---
# B002 — Implement Product Discovery Validation Protocol And Docs
<!-- ANCHOR: b002-product-discovery-validation-docs -->

> AUTHORITY: Implementation bead for the Product Discovery Validation reference protocol and its workflow/docs hooks, per approved PRD-001.
> NOT_AUTHORITY: Product requirement definition (owned by `tasks/prds/PRD-001-product-discovery-validation.md`), route structure, schema definitions, or generated progress.
> LOAD_WHEN: Implementing the Product Discovery Validation protocol, workflow routing, PRD template bridge, or beginner docs named in PRD-001.
> CLASS: active-task

Creator: Dan Sears / Recode
Document version: v0.1.0
Last updated: 2026-07-02

## State

- ID: `B002`
- Status: `done`
- Execution mode: `builder`

## Primary Authority

- `tasks/reference/PRODUCT-DISCOVERY-VALIDATION-PROTOCOL.md`

## Depends On

- `tasks/beads/B001-setup-features-manifest.md` (accepted — Product Discovery Validation compiled into `FEATURES.md`)

## Parent PRD

- `tasks/prds/PRD-001-product-discovery-validation.md` (`status: approved`, `features_status: compiled`)

## Requirement IDs

- `PRD-001-FR01` through `PRD-001-FR05` (Product Discovery Validation)

## Objective

Implement the beginner-safe, advisory Product Discovery Validation reference protocol and wire it into the existing workflow-selection, Idea-to-PRD, PRD template, workbook, beginner guide, and file-inventory surfaces named in PRD-001, without making discovery mandatory or letting it approve PRDs or activate beads.

## Done When

- `tasks/reference/PRODUCT-DISCOVERY-VALIDATION-PROTOCOL.md` exists with triggers, non-triggers, methods, evidence ladder, assumption categories, interview guidance, Discovery Summary format, `proceed | pause | narrow | kill` recommendations, promotion path, and guardrails.
- `tasks/reference/WORKFLOW-SELECTION-PROTOCOL.md` and `tasks/reference/IDEA-TO-PRD-WORKFLOW.md` route worth-building uncertainty to Product Discovery Validation before PRD shaping, while staying advisory.
- `tasks/prds/PRD-000-template.md` has a minimal Discovery Evidence bridge (not a full report requirement).
- `tasks/templates/PRODUCT-IDEATION-WORKBOOK.md`, `docs/PRECODE-USER-GUIDE.md`, and `docs/HOW-TO-BUILD-SOFTWARE-WITH-PRECODE.md` teach the discovery prompts and boundaries in beginner-facing language.
- `docs/PRECODE-FILE-INVENTORY.md` lists the new protocol file.

## Files In Play

- `tasks/reference/PRODUCT-DISCOVERY-VALIDATION-PROTOCOL.md`
- `tasks/reference/WORKFLOW-SELECTION-PROTOCOL.md`
- `tasks/reference/IDEA-TO-PRD-WORKFLOW.md`
- `tasks/prds/PRD-000-template.md`
- `tasks/templates/PRODUCT-IDEATION-WORKBOOK.md`
- `docs/PRECODE-USER-GUIDE.md`
- `docs/HOW-TO-BUILD-SOFTWARE-WITH-PRECODE.md`
- `docs/PRECODE-FILE-INVENTORY.md`

## Checks

- `bash scripts/record-check.sh -- bash scripts/validate-memory.sh`
- `bash scripts/record-check.sh -- python3 scripts/version-check.py`
- `bash scripts/record-check.sh -- python3 scripts/file-inventory.py --check`
- `bash scripts/record-check.sh -- python3 scripts/workflow-check.py`

## Verification Type

- doc validation
- static advisory

## Delegation Mode

- `human_in_loop`

## Test Strategy

- `static_only`

## Review Context

- `fresh_context_recommended`

## Stop If

- Discovery output would be treated as PRD approval or bead activation authority.
- A tiny task would be forced through heavy discovery ceremony (discovery must stay optional, not mandatory for every PRD).
- A new checker script or scorecard threshold is implied — v1 is docs/protocol hooks only, per `PRD-001-NFR02`.
- Any change would add active-memory files or a new generated authority surface — preserves `PRD-001-NFR01`.
- Discovery guidance would need to reference regulated, financial, medical, legal, safety, personal-data, or sensitive trust surfaces beyond a generic secrets warning.

## Closeout Evidence

- Checks run: `bash scripts/validate-memory.sh` -> pass (exit 0) at 2026-07-01T21:58:38.286348+00:00; log `logs/check-output/20260701T215836Z-bash-scripts-validate-memory.sh.log` | `python3 scripts/version-check.py` -> pass (exit 0) at 2026-07-01T21:58:49.343497+00:00; log `logs/check-output/20260701T215847Z-python3-scripts-version-check.py.log` | `python3 scripts/file-inventory.py --check` -> pass (exit 0) at 2026-07-01T21:59:00.766303+00:00; log `logs/check-output/20260701T215858Z-python3-scripts-file-inventory.py-check.log` | `python3 scripts/workflow-check.py` -> pass (exit 0) at 2026-07-01T21:59:11.540446+00:00; log `logs/check-output/20260701T215909Z-python3-scripts-workflow-check.py.log`
- Result: latest recorded command status is pass (exit 0)
- Manual verification: Who checked: Claude (agent). What was checked: read `tasks/reference/PRODUCT-DISCOVERY-VALIDATION-PROTOCOL.md` against `PRD-001-FR01` (triggers, non-triggers, Core Four methods, evidence ladder, assumption categories, interview guidance, Discovery Summary format, `proceed | pause | narrow | kill` recommendations, promotion path, guardrails — all present); read `tasks/reference/WORKFLOW-SELECTION-PROTOCOL.md` and `tasks/reference/IDEA-TO-PRD-WORKFLOW.md` against `PRD-001-FR02` (both already route worth-building uncertainty to Product Discovery Validation before PRD shaping, advisory-only); read `tasks/prds/PRD-000-template.md` against `PRD-001-FR03` (minimal Discovery Evidence bridge fields present, not a full report); read `tasks/templates/PRODUCT-IDEATION-WORKBOOK.md`, `docs/PRECODE-USER-GUIDE.md`, and `docs/HOW-TO-BUILD-SOFTWARE-WITH-PRECODE.md` against `PRD-001-FR04` (beginner-facing discovery prompts, boundaries, and copyable prompts present); confirmed `PRD-001-FR05` intent is met by `docs/PRECODE-PACKAGE-FILE-INVENTORY.md`, which already lists the protocol file (the bead/PRD text names a `docs/PRECODE-FILE-INVENTORY.md` path that does not exist under that name — see Lesson to promote). Result: all five functional requirements were already satisfied by content shipped in the initial scaffold commit; no source-doc edits were needed this session, only check recording.
- Files changed: 0 changed path(s) this session beyond this bead file's own Closeout Evidence (auto-updated by `record-check.sh`).
- Next bead: proposed — `B003: Implement Bootstrap Confidence Lane protocol, checker, docs hooks, inventory entry, and fixture self-tests (PRD-002-FR01 through FR06)`, per `PRD-002-bootstrap-confidence-lane.md`'s own Bead Proposals table (`B002-bootstrap-confidence-v1`, renumbered to B003 since B002 is now taken). Not yet activated — requires `python3 scripts/bead-transition.py --approve`.
- Review decision: accepted — Dan reviewed the verification findings (all five FRs already satisfied by shipped scaffold content, all declared checks passing) and accepted B002 as done on 2026-07-02.
- Drift observed: none against declared scope.
- Lesson to promote: `PRD-001-FR05` and this bead's `Done When`/`Files In Play` name `docs/PRECODE-FILE-INVENTORY.md`, but the real file shipped in the scaffold is `docs/PRECODE-PACKAGE-FILE-INVENTORY.md` (it already lists the protocol at the correct row). Dan asked to fix the PRD/bead wording as a follow-up rather than now.
- Follow-up bead needed: yes — small doc-correction follow-up to fix the `docs/PRECODE-FILE-INVENTORY.md` -> `docs/PRECODE-PACKAGE-FILE-INVENTORY.md` naming mismatch in `PRD-001-product-discovery-validation.md` and this bead file, deferred per Dan's request.
- Blocked escape: not needed while status is `done`.
- Evidence source: `logs/check-results.jsonl`

## Handback

- Verification scope is accepted; no source-doc edits were needed.
- Proposed next bead: `B003 — Implement Bootstrap Confidence Lane protocol, checker, docs hooks, inventory entry, and fixture self-tests`, per `PRD-002-bootstrap-confidence-lane.md`'s Bead Proposals table.
- Do not activate B003 until Dan approves the transition with `python3 scripts/bead-transition.py --approve`.