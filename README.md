# KazForge GitHub workflows

Product-independent repository for shared, versioned GitHub Actions workflows
used across KazForge projects.

## JSON:API documentation publishing

`publish-docs.yml` is specific to the JSON:API documentation portal
(`jsonapi-docs`). It packages `docs/site/` from a product repository and
publishes it to a product release. Pass `release-tag` to publish docs from a
software release tag, or omit it for a docs-only update pushed to `main` that
changed only `docs/site/`. New originals are published using `release-tag`.
Documentation revisions require a valid original from the current stable
release and also accept valid legacy originals.

Product repositories keep guides in `docs/site/` (with `index.md` and
`nav.yml`) and their version in `.release-please-manifest.json`. Set
`RELEASE_APP_CLIENT_ID` as an Actions variable and `RELEASE_APP_PRIVATE_KEY` as
an Actions secret; the App needs Contents-write access to the product
repository and `jsonapi-docs`. `jsonapi-docs` must share the product
repository's owner.

Call the workflow from the product repository, pinned to a reviewed commit by
full SHA:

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
publication and pass `release-tag` with the same credentials.

## Maven Central snapshots

Publish Gradle snapshots with `publish-snapshots.yml`. Each snapshot
uses the version `<version>-<sha>-SNAPSHOT`.

Your repository needs the Gradle task
`publishAllPublicationsToCentralSnapshotsRepository`. The workflow uses Java 21.
You decide when to publish in your calling workflow.

- **Manual:** Run from a protected branch and pass `next_version` (e.g. `1.2.0`).
- **Automatic:** Call on pushes to protected `main` and omit `next_version`.
  The workflow uses the pending Release Please version and skips publishing
  if no unique release PR exists or `main` has moved on.

Automatic publishing expects a Release Please root package named after
its repository. Pass the Maven Central credentials as shown below.

```yaml
jobs:
  snapshot:
    permissions:
      contents: read
      pull-requests: read
    uses: kazforge/github-workflows/.github/workflows/publish-snapshots.yml@<FULL_COMMIT_SHA> # vX.Y.Z
    with:
      next_version: ${{ inputs.next_version }} # omit on automatic push jobs
    secrets:
      CENTRAL_USERNAME: ${{ secrets.CENTRAL_USERNAME }}
      CENTRAL_PASSWORD: ${{ secrets.CENTRAL_PASSWORD }}
```

## Versioning

Releases use semantic versions and immutable `vX.Y.Z` tags, created by Release
Please from Conventional Commits. Pin callers to a full commit SHA from a
reviewed release, never a moving branch or tag.
