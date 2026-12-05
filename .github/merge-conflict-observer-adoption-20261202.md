# Source-only merge-conflict observer adoption

## Proposed scope

This record accompanies `.github/workflows/merge-conflict-reconcile.yml` for
`edithatogo/B4SC-` on `main`. The source baseline is
`ac6865c3d65dda58badba1bb976aa1ce80060982` (tree `927e6f98bd4193f6525a23894739e3c17ee26171`).
The preparation belongs to the repositories-with-other-open-PRs rollout cohort;
that census classification is not a fresh assertion that every PR is conflict-free.

This addition applies only to edithatogo/B4SC-, the user-owned fork of COMPASS-UoA/B4SC-. No SAS or R analysis, cohort definition, source dataset, archive or aggregate result is changed or executed. The isolated source checkout contains only the repository workflow context needed for this addition.

## Fixed shared workflow

The caller and `standards_revision` input both select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`. The selected reusable workflow is
`.github/workflows/reusable-merge-conflict-reconcile.yml`, Git blob
`8f05c4e0f48445c1c45da0027a9f3541a2dd49f2`, SHA-256
`6d88a693cd681cbe03b426679deb68c1b780948c87e8467931eca636a46c90a4`.

The caller grants only `contents: read` and `pull-requests: read`. It has no
local checkout or steps and inherits no secrets. The selected shared job checks
out only its fixed central source with credential persistence disabled; it may
acquire bounded public Git objects and construct at most two isolated proposals
per invocation. Its actual job timeout is 12 minutes. Source, branch and PR
writes, merges, model execution and automatic acceptance are not authorized.

PR events, default-branch pushes, eligible workflow wake-ups, a daily check and
manual invocation request reconciliation. A self-loop guard excludes the three
central reconciliation workflow names. Serial GitHub concurrency may coalesce
pending events; this does not promise an independent run for every event.

## Ownership and validation

The complete current open-PR file lists were checked: #2 (`ee2bf894e9fc`), #4 (`9ff559ca16d9`), #5 (`df3e699e16ea`).
None claims either proposed path. Both paths are additive; no existing workflow,
shared plan, registry, settings, native source or test gate is changed.

Local qualification passed on the proposed caller: actionlint 1.7.12,
Zizmor 1.31.1 (`--offline --persona pedantic`), exact canonical caller/source
checks, and 16 negative controls covering mutable or unknown source, mismatched
input, write permissions, inherited secrets, caller execution, timeout,
serialization, event guard, branch, duplicate keys and shared checkout controls.
The shared workflow's exact source bytes and 12-minute bound were verified.
Whitespace and the exact additive diff are checked before publication handoff.

The existing privacy workflow and final proposed-head GitHub checks remain required before normal integration. SAS/R analysis and clinical-data validation were not run and are not claimed; the scientific sources and data are unchanged.

## Integration and rollback

- [x] Prepare a reviewable source-only caller and local qualification evidence.
- [ ] Recheck the current base, path ownership and applicable native checks on the published PR.
- [ ] Merge through the repository's normal PR workflow after its required checks pass.
- [ ] Observe a receiving-default-branch run before describing the observer as deployed.

Rollback removes only this new caller; existing application, analysis, archive,
release and repository policies retain their current owners and behavior.
No installation on a user computer or upstream fork is implied.

## Applicable source context

- [.github/pull_request_template.md](https://github.com/edithatogo/B4SC-/blob/ac6865c3d65dda58badba1bb976aa1ce80060982/.github/pull_request_template.md)
