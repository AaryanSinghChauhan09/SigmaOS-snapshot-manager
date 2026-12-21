# Changelog

## Unreleased

### Added

- Add COMPONENT.toml metadata (2026-11-19, `99d9ba4`)

### Fixed

- duration_since(UNIX_EPOCH).unwrap() -> unwrap_or_default (pre-epoch clock safety) (2026-12-08, `7e21864`)

### Changed

- satisfy clippy -D warnings gate (2026-12-07, `5247f5f`)
