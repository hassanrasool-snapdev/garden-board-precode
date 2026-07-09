---
bead_id: B000
status: done
execution_mode: builder
bead_kind: setup
primary_authority: tasks/reference/IDEA-TO-PRD-WORKFLOW.md
depends_on: []
parent_prd: null
requirement_ids: []
files_in_play:
  - *.md
  - .github
  - .gitignore
  - adapters
  - docs-html
  - NOTICE
  - scripts
  - tasks
  - TRADEMARK
checks:
  - bash scripts/record-check.sh -- bash scripts/validate-memory.sh
  - bash scripts/record-check.sh -- python3 scripts/version-check.py
  - bash scripts/record-check.sh -- python3 scripts/file-inventory.py --check
  - bash scripts/record-check.sh -- python3 scripts/public-repo-check.py
  - bash scripts/record-check.sh -- python3 scripts/files-in-play-check.py
  - bash scripts/record-check.sh -- python3 scripts/completion-check.py
verification_type:
  - doc validation
  - static advisory
---
# B000 — Install Precode Package Baseline
<!-- ANCHOR: b000-install-precode-kernel -->

> AUTHORITY: Starter bead for installing and validating the PrecodeOS active-memory kernel in a target project.
> NOT_AUTHORITY: Product feature scope, app implementation, route structure, schema definitions, or generated progress.
> LOAD_WHEN: Bootstrapping a clean PrecodeOS project.
> CLASS: active-task

Creator: Dan Sears / Recode
Document version: v0.1.3
Last updated: 2026-06-03

## State

- ID: `B000`
- Status: `done`
- Execution mode: `builder`

## Primary Authority

- `tasks/reference/IDEA-TO-PRD-WORKFLOW.md`

## Depends On

- none

## Parent PRD

- none

## Requirement IDs

- none

## Objective

Install and review PrecodeOS as an install-ready package baseline, including the active-memory kernel, package docs, agent shims, adapters, reference protocols, support scripts, generated-output policy, and public/private package boundary.

## Done When

- Active memory remains exactly `AGENT.md`, `DECISIONS.md`, and `tasks/todo.md`.
- PrecodeOS is documented as an install-ready package, with the repository root as the workspace.
- Package-owned root docs, agent shims, adapters, reference protocols, support scripts, and package hygiene checks are in scope for B000.
- Generated reports such as `OS-HEALTH.md`, `PRECODE-HELP.md`, `PROGRESS.md`, and files under `logs/` are treated as generated evidence, not package source or active memory.
- Private local planning material remains outside public package scope.
- Project-specific package checks are listed in the active bead and recorded before acceptance.
- Manual verification and review evidence explicitly cover the broad package baseline so it is accepted as current-bead work, not drift.

## Files In Play

- `*.md`
- `.github`
- `.gitignore`
- `adapters`
- `NOTICE`
- `scripts`
- `tasks`
- `TRADEMARK`

## Checks

- `bash scripts/record-check.sh -- bash scripts/validate-memory.sh`
- `bash scripts/record-check.sh -- python3 scripts/version-check.py`
- `bash scripts/record-check.sh -- python3 scripts/file-inventory.py --check`
- `bash scripts/record-check.sh -- python3 scripts/public-repo-check.py`
- `bash scripts/record-check.sh -- python3 scripts/files-in-play-check.py`
- `bash scripts/record-check.sh -- python3 scripts/completion-check.py`

## Verification Type

- doc validation
- static advisory

## Stop If

- Product app code or external runtime setup needs to be changed.
- Product feature scope appears before PRD approval.
- A new unresolved project decision appears that belongs in `DECISIONS.md`.
- Package-readiness work crosses into a new product feature, installer mutation flow, external publishing, deployment, or repository-host mutation.

## Closeout Evidence

- Checks run: `bash scripts/validate-memory.sh` -> pass (exit 0) at 2026-07-01T20:51:24.422866+00:00; log `logs/check-output/20260701T205122Z-bash-scripts-validate-memory.sh.log` | `python3 scripts/version-check.py` -> pass (exit 0) at 2026-07-01T20:51:34.994717+00:00; log `logs/check-output/20260701T205133Z-python3-scripts-version-check.py.log` | `python3 scripts/file-inventory.py --check` -> pass (exit 0) at 2026-07-01T20:51:44.493685+00:00; log `logs/check-output/20260701T205142Z-python3-scripts-file-inventory.py-check.log` | `python3 scripts/public-repo-check.py` -> pass (exit 0) at 2026-07-01T20:52:06.230468+00:00; log `logs/check-output/20260701T205156Z-python3-scripts-public-repo-check.py.log` | `python3 scripts/files-in-play-check.py` -> pass (exit 0) at 2026-07-01T20:52:23.514033+00:00; log `logs/check-output/20260701T205220Z-python3-scripts-files-in-play-check.py.log` | `python3 scripts/completion-check.py` -> pass (exit 0) at 2026-07-01T20:52:42.164632+00:00; log `logs/check-output/20260701T205239Z-python3-scripts-completion-check.py.log` | `bash scripts/validate-memory.sh` -> pass (exit 0) at 2026-07-01T21:03:34.735705+00:00; log `logs/check-output/20260701T210333Z-bash-scripts-validate-memory.sh.log`
- Result: latest recorded command status is pass (exit 0)
- Manual verification: Who checked: Codex. What was checked: reviewed the support-engineer false-approval procedure in `docs/PRECODE-SUPPORT-RUNBOOK.md`, the matching symptom path in `docs/PRECODE-TROUBLESHOOTING.md`, the student-facing Claude Code recovery prompt in `docs/CLAUDE-CODE-FIELD-GUIDE.md`, and regenerated `docs-html/` output for those Markdown changes. Environment: local repository root `/Users/danielsears/Projects/precode-os` on 2026-05-31. Result: pass for the documented Claude checkpoint false-approval support guidance after fresh recorded checks. Remaining uncertainty: `completion-check.py` still warns that active-bead evidence is newer than the latest session close; next bead selection remains intentionally unactivated.
- Files changed: `tasks/beads/B000-install-precode-kernel.md` only (auto-updated Closeout Evidence on each recorded check); no other tracked files touched this session.
- Next bead: proposed — `B001: Compile FEATURES.md from approved PRD-001 (Product Discovery Validation) and PRD-002 (Bootstrap Confidence Lane)`, per `tasks/reference/IDEA-TO-PRD-WORKFLOW.md`'s "Approved PRD -> FEATURES.md compile" handoff. Both PRDs are `status: approved` with `features_status: not compiled`, so this is the correct next workflow step ahead of any implementation or Architecture Shaping bead. Not yet activated — requires `python3 scripts/bead-transition.py --approve`.
- Review decision: accepted — Dan reviewed B000 package-baseline scope and closeout evidence and accepted it on 2026-07-02.
- Drift observed: none against declared scope. One adjacent action was proposed and explicitly declined: running `scripts/install-git-hooks.sh` (would set `git config core.hooksPath .githooks`) was considered but not run because it is not a declared B000 check and mutates local git config outside doc-validation/static-advisory scope — held for a follow-up decision instead of executed.
- Lesson to promote: (1) `public-repo-check.py` warns `_maintainer/PUBLIC-REPO-IGNORE-MANIFEST.md` is missing and it is falling back to `.gitignore` only — decide if that manifest should exist or if `.gitignore`-only is the intended steady state. (2) `completion-check.py` and `next-step.py` both warn this bead's risk level expects a Run Contract section/frontmatter, but B000 declares none — decide whether setup-kind beads should be exempt or need one added. (3) `next-step.py` also flags an adaptive-depth warning that a high-risk/multi-system bead like this should have runtime/manual/external verification; only doc-validation and static-advisory checks are recorded so far. (4) `scripts/install-git-hooks.sh` exists but isn't wired into B000's declared checks or scope — surfaced but intentionally not run.
- Follow-up bead needed: (1) resolve the missing `_maintainer/PUBLIC-REPO-IGNORE-MANIFEST.md` (create it or confirm `.gitignore`-only is final). (2) decide Run Contract policy for setup-kind beads and update `tasks/reference/RECOVERY-PROTOCOL.md`/bead template accordingly. (3) if runtime/manual verification is still required for B000 risk level, run and record it before promotion. (4) decide whether/when `scripts/install-git-hooks.sh` should be run and by which bead, since it mutates local git config and was intentionally left out of B000.
- Blocked escape: not needed while status is `in_progress`
- Reference follow-through: resolved because PRD-023, affected protocols, public docs, package inventory, log taxonomy, maintainer changelog, roadmap journal, roadmap maintenance, generated PRD HTML, generated docs HTML, and roadmap HTML were reviewed or refreshed for the implemented-bead reversal workflow.
- Evidence source: `logs/check-results.jsonl`

## Handback

- Package-baseline scope is accepted.
- Proposed next bead: `B001 — Compile FEATURES.md from approved PRD-001 (Product Discovery Validation) and PRD-002 (Bootstrap Confidence Lane)`, following the "Approved PRD -> FEATURES.md compile" handoff in `tasks/reference/IDEA-TO-PRD-WORKFLOW.md`.
- Do not activate B001 until Dan approves the transition with `python3 scripts/bead-transition.py --approve`.
- Do not activate a next bead until the project owner/user approves a separate transition proposal with `python3 scripts/bead-transition.py --approve`.
- In an adopted project, approval authority belongs to that project's owner; PrecodeOS creator attribution does not make Dan Sears the install's approval gate.
