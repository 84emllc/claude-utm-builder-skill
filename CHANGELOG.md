# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `github` as a recognized cross-site `utm_source`: a repo README or issue linking to an owned site maps to `utm_source=github`, `utm_medium=referral`. Added to the guess heuristics table and the cross-site conventions bullet.

## [0.1.0] - 2026-07-23

### Added

- Initial `utm-builder` agent skill (`SKILL.md`), extracted from 84EM's private skill collection: interactive UTM URL builder with per-param guess heuristics, lowercase/hyphen formatting conventions, and a mandatory guess-review-correct workflow before emitting the final URL.

[Unreleased]: https://github.com/84emllc/claude-utm-builder-skill/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/84emllc/claude-utm-builder-skill/releases/tag/v0.1.0
