# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.3.0] - 2026-04-25

Relicensed to GPL-3.0-only and switched to the crates.io API for canonical name matching.

### Changed

- License changed from MIT to GPL-3.0-only. All versions up to and including 0.2.0 remain available under MIT.
- Canonical name collision detection now uses the crates.io REST API instead of the sparse index, closing a theoretical gap for mixed-separator names and reducing lookups from up to 3 HTTP requests to 1

### Fixed

- `cargo avail` now works correctly when invoked as a cargo subcommand (previously failed on flag parsing)

## [0.2.0] - 2026-02-23

New JSON output, version flag, and clearer exit codes.

### Added

- `--json` flag for NDJSON machine-readable output
- `--version` flag
- Exit code 3 for partial failures (network errors)

### Changed

- Exit code 1 now only means "unavailable" (not "error"); network errors use exit 3

### Fixed

- Network errors no longer conflated with "name unavailable" in exit code

## [0.1.0] - 2026-02-22

Initial release.

### Added

- Validate crate names using vendored crates.io validation logic
- Check against reserved names (Rust internals, Windows device names)
- Sparse index lookup with canonical name collision detection
- Parallel checking with bounded concurrency (20 concurrent requests)
- Stdin piping support for batch checking
- `--quiet` flag for exit-code-only mode
- `--available-only` flag to filter output
- Tab-separated output format
- Library API (`cargo_avail::check`) for programmatic use

[Unreleased]: https://github.com/rocketman-code/cargo-avail/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/rocketman-code/cargo-avail/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/rocketman-code/cargo-avail/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/rocketman-code/cargo-avail/releases/tag/v0.1.0
