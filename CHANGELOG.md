# Changelog

All notable changes to **btcrecover — Enhanced**.
Format: Keep a Changelog · SemVer. Fork history starts at 0.18.0.

## [Unreleased]

### Added

### Changed

### Fixed

## [0.18.1] — 2026-12-09

### Added
- Estimator: candidate count and time band printed before any pass starts.
- `--estimate` on a saved run.
- Report export with password, next steps and the full command set.

### Fixed
- Seed mode accepted a 3-word damage count on 12-word seeds without warning about run length.
- Checkpoint writer could collide with the reader on slow USB sticks.

### Changed
- Installer signed; run folders moved under `Documents\btcrecover-enhanced`.

## [Unreleased]

### Added

### Changed

### Fixed

## [0.18.0] — 2026-11-30

### Added
- Six-step wizard (source → file → target → words/known parts → devices → run).
- Automatic wallet format and KDF detection, with manual override.
- Seed-typo mode: positional word model, BIP-39 filtering, checksum validation before derivation.
- GPU + CPU scheduler, pause on fullscreen game, batch-size control.
- Checkpoint every 60 s, `--resume`, crash-safe run folders.
- Read-only wallet handling with a working copy.

### Changed
- Upstream flags unchanged, now generated from the wizard.
- Python bundled; no interpreter install.

### Fixed
- Progress percentage skewed when a rule file contained empty lines.

## Upstream baseline (inherited)

* 0.17.13 — 2024-11-05 — Electrum 4.5 KDF.
* 0.17.12 — 2024-02-18 — BIP-39 checksum path fixes.
