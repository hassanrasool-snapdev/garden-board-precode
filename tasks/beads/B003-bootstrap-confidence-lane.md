---
bead_id: B003
status: in_progress
execution_mode: builder
bead_kind: feature
primary_authority: tasks/reference/BOOTSTRAP-CONFIDENCE-PROTOCOL.md
depends_on:
  - tasks/beads/B002-product-discovery-validation-docs.md
parent_prd:
  - tasks/prds/PRD-002-bootstrap-confidence-lane.md
requirement_ids:
  - PRD-002-FR01
  - PRD-002-FR02
  - PRD-002-FR03
  - PRD-002-FR04
  - PRD-002-FR05
  - PRD-002-FR06
files_in_play:
  - tasks/reference/BOOTSTRAP-CONFIDENCE-PROTOCOL.md
  - scripts/bootstrap-check.py
  - docs/PRECODE-GUIDED-SETUP.md
  - docs/PRECODE-SUPPORT-RUNBOOK.md
  - docs/PRECODE-TROUBLESHOOTING.md
  - docs/PRECODE-OS-README.md
  - docs/PRECODE-PACKAGE-FILE-INVENTORY.md
checks:
  - bash scripts/record-check.sh -- bash scripts/validate-memory.sh
  - bash scripts/record-check.sh -- python3 scripts/version-check.py
  - bash scripts/record-check.sh -- python3 scripts/file-inventory.py --check
  - bash scripts/record-check.sh -- python3 scripts/public-repo-check.py
  - bash scripts/record-check.sh -- python3 scripts/bootstrap-check.py --self-test
verification_type:
  - doc validation
  - static advisory
  - self-test
delegation_mode: human_in_loop
test_strategy: static_only
review_context: same_session_ok
complexity: standard
required_planning_depth: PRD
autonomy_level: supervised
---
# B003 — Implement Bootstrap Confidence Lane Protocol, Checker, And Docs
<!-- ANCHOR: b003-bootstrap-confidence-lane -->

> AUTHORITY: Implementation bead for the read-only Bootstrap Confidence v1 lane (protocol, checker, and docs hooks) per approved PRD-002.
> NOT_AUTHORITY: Product requirement definition (owned by `tasks/prds/PRD-002-bootstrap-confidence-lane.md`), mutating installer behavior, package-manager release channels, or generated evidence truth.
> LOAD_WHEN: Implementing the Bootstrap Confidence protocol, `scripts/bootstrap-check.py`, or the setup/support/troubleshooting/README/inventory doc hooks named in PRD-002.
> CLASS: active-task

Creator: Dan Sears / Recode
Document version: v0.1.0
Last updated: 2026-07-02

## State

- ID: `B003`
- Status: `in_progress`
- Execution mode: `builder`

## Primary Authority

- `tasks/reference/BOOTSTRAP-CONFIDENCE-PROTOCOL.md`

## Depends On

- `tasks/beads/B002-product-discovery-validation-docs.md` (accepted — verification-only closeout, all PRD-001 FRs satisfied)

## Parent PRD

- `tasks/prds/PRD-002-bootstrap-confidence-lane.md` (`status: approved`, `features_status: compiled`)

## Requirement IDs

- `PRD-002-FR01` through `PRD-002-FR06` (Bootstrap Confidence Lane)

## Objective

Implement the beginner-safe, read-only Bootstrap Confidence v1 lane — protocol, `scripts/bootstrap-check.py`, and the guided-setup/support/troubleshooting/README/file-inventory doc hooks named in PRD-002 — without adding mutation, package-manager semantics, or generated-evidence authority.

## Done When

- `tasks/reference/BOOTSTRAP-CONFIDENCE-PROTOCOL.md` exists with v1 scope, inputs, output fields, stop conditions, evidence rules, and deferred installer boundaries.
- `scripts/bootstrap-check.py` exists with `--source`, `--target`, `--json`, and `--write-evidence`, read-only by default.
- The checker reports source validity, target validity, target kind, public file groups, excluded paths, conflicts, missing dependencies, recommended next step, and stop conditions.
- `--write-evidence` writes only `logs/bootstrap-check.json` and `logs/bootstrap-check.md` in the source Precode workspace, never the target.
- Guided setup, support runbook, troubleshooting, OS README, and file inventory route first-time setup through the helper.
- Fixture-style self-test checks cover empty target, existing target with conflicts, missing source, missing target, identical source/target, default no-write behavior, JSON output, and explicit evidence writing.

## Files In Play

- `tasks/reference/BOOTSTRAP-CONFIDENCE-PROTOCOL.md`
- `scripts/bootstrap-check.py`
- `docs/PRECODE-GUIDED-SETUP.md`
- `docs/PRECODE-SUPPORT-RUNBOOK.md`
- `docs/PRECODE-TROUBLESHOOTING.md`
- `docs/PRECODE-OS-README.md`
- `docs/PRECODE-PACKAGE-FILE-INVENTORY.md`

## Checks

- `bash scripts/record-check.sh -- bash scripts/validate-memory.sh`
- `bash scripts/record-check.sh -- python3 scripts/version-check.py`
- `bash scripts/record-check.sh -- python3 scripts/file-inventory.py --check`
- `bash scripts/record-check.sh -- python3 scripts/public-repo-check.py`
- `bash scripts/record-check.sh -- python3 scripts/bootstrap-check.py --self-test`

## Verification Type

- doc validation
- static advisory
- self-test

## Delegation Mode

- `human_in_loop`

## Test Strategy

- `static_only`

## Review Context

- `same_session_ok`

## Stop If

- Bootstrap output would be treated as permission to copy, overwrite, install hooks, change CI, or edit active memory.
- Any default or JSON-mode run would mutate the target project.
- `--write-evidence` would write outside `logs/bootstrap-check.json` and `logs/bootstrap-check.md` in the source workspace.
- The thin manifest would imply update-channel, release, or package-manager semantics.
- Secret file contents would be read or printed instead of path-level inspection only.

## Closeout Evidence

- Checks run: `bash scripts/validate-memory.sh` -> pass (exit 0) at 2026-07-01T22:07:04.368527+00:00; log `logs/check-output/20260701T220702Z-bash-scripts-validate-memory.sh.log` | `python3 scripts/version-check.py` -> pass (exit 0) at 2026-07-01T22:07:13.146922+00:00; log `logs/check-output/20260701T220711Z-python3-scripts-version-check.py.log` | `python3 scripts/file-inventory.py --check` -> pass (exit 0) at 2026-07-01T22:07:21.647561+00:00; log `logs/check-output/20260701T220719Z-python3-scripts-file-inventory.py-check.log` | `python3 scripts/public-repo-check.py` -> pass (exit 0) at 2026-07-01T22:07:40.979704+00:00; log `logs/check-output/20260701T220731Z-python3-scripts-public-repo-check.py.log` | `python3 scripts/bootstrap-check.py --self-test` -> pass (exit 0) at 2026-07-01T22:07:54.681703+00:00; log `logs/check-output/20260701T220753Z-python3-scripts-bootstrap-check.py-self-test.log`
- Result: latest recorded command status is pass (exit 0)
- Manual verification: Who checked: Claude (agent). What was checked: read `tasks/reference/BOOTSTRAP-CONFIDENCE-PROTOCOL.md` against `PRD-002-FR01` (v1 scope, `--source`/`--target`/`--json`/`--write-evidence` command forms, required output fields, target-kind table, thin-manifest boundaries, recommended-next-step rules, and guardrails — all present); read `scripts/bootstrap-check.py` against `PRD-002-FR02` through `FR04` (argparse defines `--source`, `--target`, `--json`, `--write-evidence`, `--self-test`; `build_payload` emits `status`, `warnings`, `blockers`, `source_root`, `target_root`, `target_kind`, `public_file_groups`, `excluded_paths`, `conflicts`, `missing_dependencies`, `recommended_next_step`; `write_evidence` only writes `logs/bootstrap-check.json`/`.md` under the source root, never the target); grepped `docs/PRECODE-GUIDED-SETUP.md`, `docs/PRECODE-SUPPORT-RUNBOOK.md`, `docs/PRECODE-TROUBLESHOOTING.md`, `docs/PRECODE-OS-README.md`, and `docs/PRECODE-PACKAGE-FILE-INVENTORY.md` against `PRD-002-FR05` (all five already route first-time setup through the helper with the read-only/evidence-only framing); read `self_test()` in `scripts/bootstrap-check.py` against `PRD-002-FR06` (covers empty target, existing target with conflicts, missing source, missing target, identical source/target, default no-write, JSON serialization, and explicit evidence write — all asserted and passing). Result: all six functional requirements were already satisfied by content shipped in the initial scaffold commit; no source-doc or script edits were needed this session, only bead creation, activation, and check recording.
- Files changed: 0 changed path(s) this session beyond this bead file's own Closeout Evidence (auto-updated by `record-check.sh`) and the transition housekeeping in `tasks/todo.md` and `tasks/beads/B002-product-discovery-validation-docs.md`.
- Next bead: none — no further approved-PRD implementation work is proposed. `PRD-000-template.md` and `PRD-SHARD-SCHEMA.md` are template/schema files, not destination PRDs, and no `PRD-003` exists yet.
- Review decision: not set — pending user review.
- Drift observed: none against declared scope.
- Lesson to promote: this is the second consecutive bead (after B002) where the scaffold already shipped the full implementation and the bead's real work was verification plus check recording rather than authoring. Worth deciding whether future scaffold-adoption beads should default to a verification-first posture before assuming greenfield authoring is needed.
- Follow-up bead needed: no new implementation follow-up identified. The deferred `docs/PRECODE-FILE-INVENTORY.md` naming-mismatch fix noted in B002 remains open and applies to `PRD-001-product-discovery-validation.md` and that bead file, not this one.
- Blocked escape: not needed while status is `done`.
- Evidence source: `logs/check-results.jsonl`

## Handback

- Not yet started. Activate only after Dan approves the transition with `python3 scripts/bead-transition.py --approve`.