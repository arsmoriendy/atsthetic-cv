# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2026-12-23

### Breaking Changes

#### Features

- `generate-blocks` now validates its arguments against a schema using
  [valkyrie](https://typst.app/universe/package/valkyrie), with parsing scoped
  to `generate-blocks` arguments. Built-in defaults were removed, so callers
  must pass configuration values explicitly.
- `header` now accepts `profile-image` as a `path` instead of a rendered content
  block and validates the provided type.

#### Refactors

- `socials` now takes an array of `(type, display, url)` dictionaries instead
  of a dictionary mapping labels to `(url, display)` tuples.
- `summary` is rendered as provided content; the summary heading and separator
  are now supplied by the template rather than the library.
- `profile-block` has been removed.

### Non-Breaking Changes

#### Features

- Profile image height is now computed dynamically to match the header content.
  Image width is capped at 40% of the available width, and the image is rendered
  with `fit: "contain"` to preserve its aspect ratio and avoid runaway layouts.

## [0.1.0] - 2026-09-18

### Features

- ATS-friendly, single-column CV/resume template for Typst.
- Aesthetic layout with accent colors, muted rounded section bars, dotted
  separators, and pill-style skill chips.
- Two template variants: with and without a profile image (`with-image.typ` and
  `main.typ`).
- `generate-blocks` factory with built-in defaults for name, title, contact
  information, colors, font family, font size, and socials.
- Automatic skill registry with inline `#s(...)` tags and a `#skills()` renderer,
  including deduplication warnings via
  [uniwarn](https://typst.app/universe/package/uniwarn).
- Optional hidden skill registration and skill weights.
- Support for publications defined in `publications.yml`.
- A `profile-block` helper for rendering profile images.
- README documentation with examples and quick-start instructions.
- MIT license.
