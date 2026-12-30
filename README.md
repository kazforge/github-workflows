# KazForge GitHub workflows

Shared, versioned reusable GitHub Actions workflows for KazForge projects.

## Publish documentation

`publish-docs.yml` packages `docs/site/`, uploads the archive to a product
release, and notifies the `jsonapi-docs` portal. Pass `release-tag` to publish
docs from a software release tag, or omit it for a docs-only update pushed to
`main` that changed only `docs/site/`.

Product repositories keep guides in `docs/site/` (with `index.md` and
`nav.yml`) and their version in `.release-please-manifest.json`. Set the
`RELEASE_APP_CLIENT_ID` repository variable and
`RELEASE_APP_PRIVATE_KEY` secret; the App needs Contents-write access to the
product repository and `jsonapi-docs`.

Call it from the product repository, pinning a reviewed commit by full SHA:

```yaml
name: Publish documentation revisions

on:
  push:
    branches: [main]
    paths: ['docs/site/**']

permissions:
  contents: read

jobs:
  publish:
    uses: kazforge/github-workflows/.github/workflows/publish-docs.yml@<FULL_COMMIT_SHA> # v0.1.0
    with:
      app-client-id: ${{ vars.RELEASE_APP_CLIENT_ID }}
    secrets:
      app-private-key: ${{ secrets.RELEASE_APP_PRIVATE_KEY }}
```

For a software release, call the same workflow from a `docs-publish` job after
publication and pass `release-tag` (for example the Release Please tag) with
the same credentials.

## Versioning

Releases use semantic versions and immutable `vX.Y.Z` tags, created by Release
Please from Conventional Commits. Pin callers to a full commit SHA from a
reviewed release, never a moving branch or tag.

This repository lints workflows with actionlint, validates Conventional
Commits, and runs dependency review on pull requests. Renovate keeps pinned
actions up to date.
