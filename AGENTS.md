# Agent Guidelines

## Changelog Maintenance

- Update `CHANGELOG.md` for notable user-facing changes.
- Follow [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
  [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
- Use a release heading of the form `## [x.y.z] - YYYY-MM-DD`, matching the
  version in `typst.toml`. Keep unreleased changes under `## [Unreleased]`.
- Always group breaking changes under `### Breaking Changes`, no matter what —
  even if there are no non-breaking changes or the change also fits a feature,
  fix, or refactor category.
- When a release has both breaking and non-breaking changes, also group the
  non-breaking changes under `### Non-Breaking Changes`.
- If a release has only non-breaking changes, omit both grouping headings and
  use the category headings directly, promoting them to `###`.
- Categorize changes under conventional commit type headings, using the plural
  form, for example:
  - `#### Features` (`feat`)
  - `#### Fixes` (`fix`)
  - `#### Perf` (`perf`)
  - `#### Refactors` (`refactor`)
  - `#### Styles` (`style`)
  - `#### Docs` (`docs`)
  - `#### Tests` (`test`)
  - `#### Builds` (`build`)
  - `#### CI` (`ci`)
  - `#### Chores` (`chore`)
- Only include category headings that have entries.
- Use `####` for category headings nested under a grouping heading, and `###`
  when category headings are used directly.
- Classify breaking API, template, or behavior changes under
  `### Breaking Changes`, even when they are also features, fixes, or refactors.
- Keep entries concise and user-facing. Do not list internal-only changes unless
  they affect contributors or consumers.
- Do not add reference or footer links to versions.
