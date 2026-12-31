# Contributing

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for
PR titles and commits. Choose the squash commit type based on who is affected,
not which file changed.

The reusable workflows and their scripts are the product. Use `feat` for new
capabilities, `fix` for corrections and dependency updates affecting callers,
and `perf` or `revert` when appropriate. These changes trigger a release.

Use `ci` for this repository's own checks and `chore` for internal dependency
updates and maintenance. These changes do not trigger a release.

For example, updating an action in a reusable workflow is a `fix`; updating
Commitlint's lockfile is a `chore(deps)`.
