# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.5.3] - 2026-12-13

### Added

- **Tag-triggered publish workflow** (`.github/workflows/publish.yml`): strict
  `vMAJOR.MINOR.PATCH` tags, tag==`package.json` version verification, typecheck
  and test gate at the peeled tag commit, GitHub Release creation from this
  changelog, and npm publishing via OIDC trusted publishing with provenance
  (skipped when the version is already on npm).
- **Release ownership doc** (`docs/releasing.md`): maintainer-owned version,
  tag, and publication flow mirroring `pi-herdr-orchestration`.

### Fixed

- **Line reconciliation**: the 0.5.x line (`v0.5.2` tag: controlled companion
  lifecycle, explicit resume capsule, security-boundary hardening) is merged
  into the `dev`/`main` line, which had diverged at 0.4.0. Shared helpers keep
  the dev-side `ExtensionContext` typing; the pane-open lock and resume-capsule
  flow from 0.5.2 are preserved. `0.5.2` itself was published manually from the
  diverged line without provenance.

## [0.5.2] - 2026-11-09

### Added

- Controlled companion lifecycle and explicit resume capsule
  (`extensions/companion.ts`, `roles/companion.md`).

### Fixed

- Security-boundary hardening in the companion extension.
