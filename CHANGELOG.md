# Changelog

All notable changes to this plugin will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-05-08

### Added
- Initial public release.
- `build-dispatch` skill: pure-dispatcher orchestrator for beads epics.
- Four sub-agents: `beads-tester`, `beads-builder`, `beads-validator`, `beads-merger`.
- Per-bead TDD pipeline (red -> green -> audit -> incremental merge).
- One epic build branch per epic; one PR per epic.
- CLI flags: `--tdd`, `--abort-threshold`, `--builders`, `--timeout`.
