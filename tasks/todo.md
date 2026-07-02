---
current_bead: tasks/beads/B003-bootstrap-confidence-lane.md
current_state: in_progress
build_lane: PrecodeOS adoption
active_feature_window: Install-ready package baseline
primary_authority: tasks/reference/BOOTSTRAP-CONFIDENCE-PROTOCOL.md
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

- `tasks/beads/B003-bootstrap-confidence-lane.md`
- State: `in_progress`
- Build lane: `PrecodeOS adoption`
- Active feature window: `Install-ready package baseline`

## Done When

- `tasks/reference/BOOTSTRAP-CONFIDENCE-PROTOCOL.md` exists with v1 scope, inputs, output fields, stop conditions, evidence rules, and deferred installer boundaries.
- `scripts/bootstrap-check.py` exists with `--source`, `--target`, `--json`, and `--write-evidence`, read-only by default.
- The checker reports source validity, target validity, target kind, public file groups, excluded paths, conflicts, missing dependencies, recommended next step, and stop conditions.
- `--write-evidence` writes only `logs/bootstrap-check.json` and `logs/bootstrap-check.md` in the source Precode workspace, never the target.
- Guided setup, support runbook, troubleshooting, OS README, and file inventory route first-time setup through the helper.
- Fixture-style self-test checks cover empty target, existing target with conflicts, missing source, missing target, identical source/target, default no-write behavior, JSON output, and explicit evidence writing.

## Primary Authority File

- `tasks/reference/BOOTSTRAP-CONFIDENCE-PROTOCOL.md`

## Files In Play

- `tasks/reference/BOOTSTRAP-CONFIDENCE-PROTOCOL.md`
- `scripts/bootstrap-check.py`
- `docs/PRECODE-GUIDED-SETUP.md`
- `docs/PRECODE-SUPPORT-RUNBOOK.md`
- `docs/PRECODE-TROUBLESHOOTING.md`
- `docs/PRECODE-OS-README.md`
- `docs/PRECODE-PACKAGE-FILE-INVENTORY.md`

## Checks To Run

- `bash scripts/record-check.sh -- bash scripts/validate-memory.sh`
- `bash scripts/record-check.sh -- python3 scripts/version-check.py`
- `bash scripts/record-check.sh -- python3 scripts/file-inventory.py --check`
- `bash scripts/record-check.sh -- python3 scripts/public-repo-check.py`
- `bash scripts/record-check.sh -- python3 scripts/bootstrap-check.py --self-test`

## Explicit Out-of-Scope

- Bootstrap output would be treated as permission to copy, overwrite, install hooks, change CI, or edit active memory.
- Any default or JSON-mode run would mutate the target project.
- `--write-evidence` would write outside `logs/bootstrap-check.json` and `logs/bootstrap-check.md` in the source workspace.
- The thin manifest would imply update-channel, release, or package-manager semantics.
- Secret file contents would be read or printed instead of path-level inspection only.
- Stop condition: pause and ask before crossing any stop condition above.

## Next Up

- Begin `tasks/beads/B003-bootstrap-confidence-lane.md` only within its Done When, Files In Play, and Stop If boundaries.
- If the bead is too broad, split it before implementation.

## Open Questions

- None.

## Noticed

- Promoted from `tasks/beads/B002-product-discovery-validation-docs.md` to `tasks/beads/B003-bootstrap-confidence-lane.md` by `python3 scripts/bead-transition.py --approve` at 2026-07-01 22:06 UTC.

