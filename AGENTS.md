# Fluent Helm Charts Agent Instructions

## Working on charts

- Each chart lives under `charts/<chart-name>/`; keep changes scoped to the relevant chart.
- When adding or changing values, document them in `values.yaml` using the existing helm-docs comment conventions.
- Add a changelog entry in the chart’s `CHANGELOG.md` for chart changes.
- Chart `README.md` files are generated; update their source files and regenerate them with `just docs` rather than editing generated output directly.

## Validation

- Run `just docs` after changing chart documentation or values, and review the generated changes.
- Run `just mdlint` for Markdown changes and `just yamlfmt` for YAML changes.
- CI validates changed charts; check the PR workflow for the current chart validation coverage.

## Releasing

- Bump the chart `version` in `Chart.yaml`.
- Add an entry to `CHANGELOG.md` for the new version (this usually involves placing it below the `## [UNRELEASED]` heading).
- Keep the changelog release links definitions up to date.
- Release a chart by creating a PR with the changes; the CI workflow will handle the release process.
