<!-- SPDX-License-Identifier: GPL-2.0-or-later -->

# Roadmap

## Status and planning assumptions

This roadmap describes an intended sequence for the native Rust port of esptool 5.7.0. It is a planning document, not a release commitment. No milestone should be marked complete without evidence in `PROGRESS.md`. Hardware-dependent work is opt-in and requires a specifically designated development board.

## Phase 0 — Scope and foundation

- Confirm source baseline, license obligations and module/source map.
- Establish workspace layout, MSRV, CI and dependency review process.
- Define shared errors, configuration boundaries and transport trait.

**Exit:** clean host build and documented implementation conventions.

## Phase 1 — Protocol core

- Implement bounded transport interfaces and deterministic mock.
- Implement SLIP framing and ROM packet primitives.
- Add sync, response parsing, timeout and retry behavior.

**Exit:** framing fuzz/property coverage and Python-derived protocol fixtures pass.

## Phase 2 — Loader and initial target set

- Add reset strategies, chip identification and target registry.
- Port target metadata incrementally, with traceable source.
- Implement stub selection and upload for validated targets.

**Exit:** declared target detection and ROM/stub transcripts pass; unsupported chips fail clearly.

## Phase 3 — Core flash workflow

- Add flash read, write, erase and verify with bounded transfers.
- Add safe command policy and interruption/error handling.
- Validate against fixtures and designated development hardware when available.

**Exit:** supported workflows meet differential test and safety gates.

## Phase 4 — Image and command breadth

- Port ESP image and ELF handling, checksum, merge and relevant output formats.
- Extend chip coverage and target-specific commands.
- Add NAND or other source features based on validated scope.

**Exit:** fixture parity and documented per-target support matrix.

## Phase 5 — Security and eFuse

- Implement eFuse definitions/emulator/read operations before physical burn support.
- Add digest, signing and encryption operations with known-answer vectors.
- Add HSM/SDC integrations as separately reviewed optional work.

**Exit:** security review, negative-case tests and explicit destructive-operation controls.

## Phase 6 — CLI and ecosystem parity

- Complete command parsing, option/config precedence and diagnostics.
- Add RFC2217 if in-scope, with bounded parser and safe network defaults.
- Complete documentation, packaging, benchmarks and release checks.

**Exit:** declared CLI compatibility matrix, platform checks and release checklist.

## Prioritization principles

1. Correct protocol behavior and safe failure before command breadth.
2. Work from hardware-free tests toward explicitly authorized hardware validation.
3. Ship a narrow, honestly documented supported subset rather than implying full parity.
4. Defer performance micro-optimization until representative baselines exist.
5. Review license, provenance and security implications as features are introduced, not at release time.

Update phase status and evidence in `PROGRESS.md`; record material changes in `DECISIONS.md`.
