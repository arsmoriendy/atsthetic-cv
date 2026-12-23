# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2026-12-23

### Added

- ATS-friendly, single-column CV/resume template for Typst.
- Aesthetic layout with accent colors, muted rounded section bars, dotted
  separators, and pill-style skill chips.
- Two template variants: with and without a profile image (`with-image.typ` and
  `main.typ`).
- `generate-blocks` factory for customizing name, title, contact information,
  colors, font family, font size, and profile image height.
- Automatic skill registry with inline `#s(...)` tags and a `#skills()` renderer,
  including deduplication warnings via
  [uniwarn](https://typst.app/universe/package/uniwarn).
- Optional hidden skill registration and skill weights.
- Support for publications defined in `publications.yml`.
- README documentation with examples and quick-start instructions.
- MIT license.
