# `ecifl2html` v1.0.2 — release candidate

Package uploads reject existing filenames rather than assuming they contain the
same build. If upload succeeds but a later release job fails, rerun only failed
jobs in that same workflow run; do not rerun the successful upload job.

## Release workflow

Public deployment uses the repository's built-in GitHub token; it does not
require the private organization token. Optional package uploads retain their
existing PyPI credential. Branch publication uses the built-in token with
`contents: write` to update `production`, `v1` and synchronize `staging`.
Existing branch protections still apply: publication fails if that identity
cannot perform the guarded staging update.

The final GitHub release job runs only after branch publication succeeds. It
uses the built-in GitHub token to create the release and generated notes, and
rejects a version tag that points to a different commit. The previous
release-log workflow is no longer used; existing logs are historical.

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
