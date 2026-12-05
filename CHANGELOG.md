# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### `Added` for new features

### `Changed` for changes in existing functionality

### `Deprecated` for soon-to-be removed features

### `Removed` for now removed features

### `Fixed` for any bugfixes

### `Security` in case of vulnerabilities

## [0.1.5] - 2026-12-05

chore: remove blast.sh in favour of blast.php (v0.2.21)

## [0.1.4] - 2026-10-17

chore: add PHP/8.6-8.7 support

## [0.1.3] - 2026-06-28

chore: Add `AGENTS.md` with machine-maintainer guidance

### Added

- Add `AGENTS.md` with machine-maintainer guidance for this interface-only library.

### Changed

- Clarify the readme example, polished `IdentityManagerInterface` PHPDoc, and ignored the local Composer cache directory.
- Document unauthenticated identity recommendations and narrow package wording to the current interface contract.

### Removed

- Remove `Options -Indexes` from .htaccess as preventing the directory listing is the responsibility of the app

## [0.1.2] - 2024-10-04

chore: add PHP/8.5 support

## [0.1.1] - 2024-08-03

chore: package limited to the tested PHP versions

### Changed

- all GitHub Actions moved to polish-the-code.yml sequence
- package limited to the tested PHP versions, i.e. "php": ">=7.2 <8.5"

## [0.1] - 2024-05-19

### Added

- The minimal interface for an IdentityManager.

[Unreleased]: https://github.com/WorkOfStan/seablast-interfaces/compare/v0.1.5...HEAD
[0.1.5]: https://github.com/WorkOfStan/seablast-interfaces/compare/v0.1.4...0.1.5
[0.1.4]: https://github.com/WorkOfStan/seablast-interfaces/compare/v0.1.3...0.1.4
[0.1.3]: https://github.com/WorkOfStan/seablast-interfaces/compare/v0.1.2...0.1.3
[0.1.2]: https://github.com/WorkOfStan/seablast-interfaces/compare/v0.1.1...0.1.2
[0.1.1]: https://github.com/WorkOfStan/seablast-interfaces/compare/v0.1...0.1.1
[0.1]: https://github.com/WorkOfStan/seablast-interfaces/releases/tag/v0.1
