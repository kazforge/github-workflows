# Repository guide

Start with the [README](README.md) for calling examples and [versioning](README.md#versioning).
This repository owns the shared publishing workflows. Callers own triggers, branch protection,
secret access, and their product build and release jobs. Preserve the shared checks on trusted refs
and release provenance.

## Workflow changes

- Prefer complete reusable workflows and built-in GitHub Actions features. Remove duplication where it
  simplifies the workflow, and extract shared code only when there is a concrete need.
- Preserve caller inputs, secrets, and publishing behavior. Pin external actions and cross-repository
  reusable workflow calls to full commit SHAs. Relative workflow calls within the same repository use
  the caller commit without a ref. Pin container images by digest and grant only the permissions each
  job or token needs.

## Checks and releases

- Use [actionlint](.github/workflows/actionlint.yml) for workflow changes and `bash -n scripts/publish-docs.sh`
  when editing the publishing script. For Markdown-only changes, check headings, links, and `git diff --check`.
- Write in plain English. Lead with the reader's task and link to the canonical instructions.
- Follow [CONTRIBUTING.md](CONTRIBUTING.md) for commit and PR titles. Consumer-facing workflow and script
  changes can trigger a release. Internal CI and maintenance changes do not.
- Get maintainer authorization before merging or releasing. Keep `main` linear and avoid merge commits.
