---
bead_id: B001
status: done
execution_mode: builder
bead_kind: planning
primary_authority: tasks/reference/IDEA-TO-PRD-WORKFLOW.md
depends_on:
  - tasks/beads/B000-install-precode-kernel.md
parent_prd:
  - tasks/prds/PRD-001-product-discovery-validation.md
  - tasks/prds/PRD-002-bootstrap-confidence-lane.md
requirement_ids:
  - PRD-001-FR01
  - PRD-001-FR02
  - PRD-001-FR03
  - PRD-001-FR04
  - PRD-001-FR05
  - PRD-002-FR01
  - PRD-002-FR02
  - PRD-002-FR03
  - PRD-002-FR04
  - PRD-002-FR05
  - PRD-002-FR06
files_in_play:
  - FEATURES.md
  - tasks/prds/PRD-001-product-discovery-validation.md
  - tasks/prds/PRD-002-bootstrap-confidence-lane.md
  - DECISIONS.md
checks:
  - bash scripts/record-check.sh -- bash scripts/validate-memory.sh
  - bash scripts/record-check.sh -- python3 scripts/version-check.py
  - bash scripts/record-check.sh -- python3 scripts/files-in-play-check.py
verification_type:
  - doc validation
  - static advisory
delegation_mode: human_in_loop
test_strategy: not_applicable
review_context: same_session_ok
complexity: narrow
required_planning_depth: PRD
autonomy_level: supervised
---
# B001 — Compile Feature Manifest From Approved PRDs
<!-- ANCHOR: b001-setup-features-manifest -->

> AUTHORITY: Planning bead for compiling the approved PRD-001 and PRD-002 requirement sets into the project's `FEATURES.md` feature inventory.
> NOT_AUTHORITY: Product requirement definition (owned by the source PRDs), route structure, schema definitions, implementation code, or generated progress.
> LOAD_WHEN: Compiling approved PRD shards into `FEATURES.md` before Architecture Shaping or implementation bead proposals.
> CLASS: active-task

Creator: Dan Sears / Recode
Document version: v0.1.0
Last updated: 2026-07-02

## State

- ID: `B001`
- Status: `done`
- Execution mode: `builder`

## Primary Authority

- `tasks/reference/IDEA-TO-PRD-WORKFLOW.md`

## Depends On

- `tasks/beads/B000-install-precode-kernel.md` (accepted — package baseline installed)

## Parent PRD

- `tasks/prds/PRD-001-product-discovery-validation.md` (`status: approved`, `features_status: not compiled`)
- `tasks/prds/PRD-002-bootstrap-confidence-lane.md` (`status: approved`, `features_status: not compiled`)

## Requirement IDs

- `PRD-001-FR01` through `PRD-001-FR05` (Product Discovery Validation)
- `PRD-002-FR01` through `PRD-002-FR06` (Bootstrap Confidence Lane)

## Objective

Compile the stable, approved requirement sets from PRD-001 and PRD-002 into `FEATURES.md` as the project's first real feature inventory, replacing the current `TBD` template row. This is the "Approved PRD -> FEATURES.md compile" handoff named in `tasks/reference/IDEA-TO-PRD-WORKFLOW.md`, and it precedes any Architecture Shaping or implementation bead work.

## Done When

- `FEATURES.md` lists one row per compiled feature for PRD-001 (Product Discovery Validation) and PRD-002 (Bootstrap Confidence Lane), each with source PRD, status, and a short summary.
- `FEATURES.md` no longer contains the placeholder `TBD` row as its only content.
- No PRD narrative is copied wholesale into `FEATURES.md` — only stable feature-inventory rows and functional-requirement references.
- Both source PRDs' `features_status` frontmatter is updated from `not compiled` to `compiled` once the inventory rows exist.
- Any product-constitution or scope questions raised during compilation are logged as PRD amendment notes or `DECISIONS.md` entries rather than resolved silently.

## Files In Play

- `FEATURES.md`
- `tasks/prds/PRD-001-product-discovery-validation.md`
- `tasks/prds/PRD-002-bootstrap-confidence-lane.md`
- `DECISIONS.md`

## Checks

- `bash scripts/record-check.sh -- bash scripts/validate-memory.sh`
- `bash scripts/record-check.sh -- python3 scripts/version-check.py`
- `bash scripts/record-check.sh -- python3 scripts/files-in-play-check.py`

## Verification Type

- doc validation
- static advisory

## Delegation Mode

- `human_in_loop`

## Test Strategy

- `not_applicable`

## Review Context

- `same_session_ok`

## Stop If

- Compiling either PRD into `FEATURES.md` requires inventing a new requirement not already present in the source PRD.
- Architecture Shaping evidence appears to be needed (auth, data model, API, integration, dependency, migration, external service, multi-step workflow, or multi-system risk) — hand off to an Architecture Shaping step instead of compiling past it.
- Any application/product code, route, or schema change is implied by the compile — that belongs to a later implementation bead, not this one.
- A product-constitution conflict surfaces that needs a `DECISIONS.md` entry before compilation can continue.

## Closeout Evidence

- Checks run: `bash scripts/validate-memory.sh` -> pass (exit 0) at 2026-07-01T21:29:59.896970+00:00; log `logs/check-output/20260701T212958Z-bash-scripts-validate-memory.sh.log` | `python3 scripts/version-check.py` -> pass (exit 0) at 2026-07-01T21:30:12.388731+00:00; log `logs/check-output/20260701T213010Z-python3-scripts-version-check.py.log` | `python3 scripts/files-in-play-check.py` -> pass (exit 0) at 2026-07-01T21:30:23.747702+00:00; log `logs/check-output/20260701T213021Z-python3-scripts-files-in-play-check.py.log` | `python3 scripts/run-contract-check.py` -> pass (exit 0) at 2026-07-01T21:34:29.542137+00:00; log `logs/check-output/20260701T213426Z-python3-scripts-run-contract-check.py.log` | `bash scripts/validate-memory.sh` -> pass (exit 0) at 2026-07-01T21:36:03.171573+00:00; log `logs/check-output/20260701T213601Z-bash-scripts-validate-memory.sh.log`
- Result: latest recorded command status is pass (exit 0)
- Manual verification: Who checked: Dan Sears. What was checked: read the compiled `FEATURES.md` feature rows and the `features_status` frontmatter/Feature Link updates in `PRD-001-product-discovery-validation.md` and `PRD-002-bootstrap-confidence-lane.md`. Result: accepted as-is, no changes requested.
- Files changed: 6 changed path(s) at last evidence update
- Next bead: proposed — `B002: Implement Product Discovery Validation protocol and docs (PRD-001-FR01 through FR05)`, per the roadmap's P0 rank-1 priority for Product Discovery Validation and the "Compile -> implementation" step in `tasks/reference/IDEA-TO-PRD-WORKFLOW.md`. Both PRD-001 and PRD-002 architecture-impact fields are `minor` with no Architecture Shaping updates needed, so this can go directly to an implementation-planning bead rather than an Architecture Shaping step. Not yet activated — requires `python3 scripts/bead-transition.py --approve`.
- Review decision: accepted — Dan reviewed the compiled `FEATURES.md` and PRD frontmatter changes and accepted them on 2026-07-02.
- Drift observed: none against declared scope.
- Lesson to promote: `run-contract-check.py` flags B001 (and previously B000) as needing a Run Contract section for a `sensitive_surface` risk reason, but neither bead declares one. Decide whether doc-only/planning-kind beads should be exempt from the Run Contract requirement or need a minimal one added, and update `tasks/reference/RECOVERY-PROTOCOL.md`/bead template accordingly. Parked as advisory, not blocking, since it was not in `completion-check.py`'s promotion blockers.
- Follow-up bead needed: (1) resolve the Run Contract policy question above for planning/doc-only beads. (2) carry forward B000's still-open follow-ups (missing `_maintainer/PUBLIC-REPO-IGNORE-MANIFEST.md`, Run Contract policy for setup-kind beads, `scripts/install-git-hooks.sh` wiring) since they were not resolved by this bead.
- Blocked escape: not needed while status is `done`.
- Evidence source: `logs/check-results.jsonl`

## Handback

- Compile scope is accepted.
- Proposed next bead: `B002 — Implement Product Discovery Validation protocol and docs (PRD-001-FR01 through FR05)`, following the roadmap's P0 rank-1 priority and the compile -> implementation step in `tasks/reference/IDEA-TO-PRD-WORKFLOW.md`.
- Do not activate B002 until Dan approves the transition with `python3 scripts/bead-transition.py --approve`.