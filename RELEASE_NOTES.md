# `ecifl2html` v1.0.2 — release candidate

Package uploads reject existing filenames rather than assuming they contain the
same build. If upload succeeds but a later release job fails, rerun only failed
jobs in that same workflow run; do not rerun the successful upload job.

## Public release automation correction — 2026-11-26

Release publishing now runs locally using the built-in GitHub token, after any
existing deployment job succeeds. It verifies the current main commit matches
staging's tree and refuses to reuse a version tag from another commit. GitHub
generates release notes from repository history. No internal workflow access or
RPAT is needed for this release job.

The separate release-log workflow is removed: generated release notes replace
its bookkeeping. Existing log files remain as history. This job does not rewrite
main/staging, delete feature branches, or update a production branch. Existing
package deployment steps are preserved. Validate hosted checks before promotion;
publication is a separate outcome to verify after merge.

The earlier preparation records below are historical; their shared-template and
RPAT prerequisites are superseded for these two workflows.

Prepared from staging for human review on 2026-11-19. No tag, release, or deployment has been published.

## Included change record

- dependency: Align pytest across install environments.
- release: Validate package distributions with Twine 6.2.0.

These candidate notes are prepared on the release branch for review before promotion.

## Net change inventory

- `requirements.txt`

## Promotion

Enable auto-merge to start PR validation. Implementation and VERSION-only
preparation PRs must pass required checks and receive approval before merging
into staging. Once their acceptance criteria are met, promote through the guarded
staging → main release PR and merge queue; no second approval is required.
Preserve explicit draft or auto-merge holds until they are lifted. Release/CD jobs
may publish packages, update production branches, and build/push images after
promotion.
