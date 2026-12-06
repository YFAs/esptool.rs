<!-- SPDX-License-Identifier: GPL-2.0-or-later -->

# Module Plan

## Purpose

This document breaks the Rust port of esptool 5.7.0 into deliverable modules, defines their responsibilities and dependencies, and records completion gates. It complements `ARCHITECTURE.md` and `SOURCE_MAP.md`; it is a plan, not evidence that implementation already exists.

## Workspace targets

The long-term workspace is expected to contain these crates. Initial milestones may keep modules together until their APIs stabilize.

| Crate | Responsibility |
| --- | --- |
| `esptool-core` | Transport abstractions, SLIP, ROM/stub protocol, loader, chip targets, flash and image operations |
| `esptool` | Stable public library facade and shared configuration/errors |
| `esptool-cli` | `esptool` command-line interface |
| `espsecure` | Signing, digest, encryption and related CLI functionality |
| `espefuse` | eFuse definitions, planning, emulation, read and guarded burn operations |
| `rfc2217` | Optional RFC2217 serial bridge/server |

## Module sequence and gates

### 0. Workspace foundation

**Modules:** workspace manifests, shared error types, configuration, logging, feature policy.

**Deliverables:** documented MSRV; GPL-compatible dependency inventory; CI for formatting, linting and tests; no production `unwrap`/`expect` on user-controlled paths.

**Gate:** clean build on supported host platforms and a documented crate/API boundary.

### 1. Transport and framing

**Modules:** `transport::{serial,mock}`, deadlines, bounded reads/writes, SLIP encoder/streaming decoder.

**Deliverables:** deterministic mock transport, malformed-frame handling, size limits, timeout behavior, DTR/RTS abstractions where supported.

**Gate:** unit, property and fuzz coverage of framing; no hardware required.

### 2. ROM protocol and loader

**Modules:** typed requests/responses, checksums, ACK parsing, synchronization, register access, chip identification, reset strategies.

**Deliverables:** explicit ROM/stub state; retry and timeout policy; actionable structured errors.

**Gate:** command-by-command mock transcript tests and differential checks against Python fixtures.

### 3. Chip metadata and stub loading

**Modules:** target registry, chip capabilities, memory maps, reset metadata, stub index and segment loading.

**Deliverables:** chip IDs/revisions mapped to metadata; stub payload provenance and licensing recorded; unsupported variants fail explicitly.

**Gate:** target metadata fixtures and mock tests for selection and ordered segment upload.

### 4. Flash and RAM commands

**Modules:** connect, read, write, erase, verify, RAM read/write, dump and NAND extensions where applicable.

**Deliverables:** bounded transfer batches, checked offsets/lengths, explicit destructive-operation policy, streaming verification.

**Gate:** mock command-sequence tests, file fixtures and boundary tests. Hardware checks are opt-in and use an explicitly designated development board only.

### 5. Image formats

**Modules:** ELF input, ESP image parse/generation, segment validation, checksum, merge and UF2 as applicable.

**Deliverables:** borrow-first parsers, checked arithmetic, stable diagnostics and Python-produced fixtures.

**Gate:** golden fixtures, malformed/truncated-input tests and differential output comparisons.

### 6. eFuse

**Modules:** typed fields/definitions, CSV/YAML ingestion or generated tables, burn planning, emulator, read and burn execution.

**Deliverables:** complete preflight validation before any irreversible action; explicit confirmation/policy checks; emulator usable without hardware.

**Gate:** emulator and fixture coverage. Real burn tests are never part of ordinary tests or CI.

### 7. espsecure

**Modules:** image digests, signing, AES-XTS, supported key formats, HSM/SDC integrations as separately scoped adapters.

**Deliverables:** reviewed crypto dependencies, secret-handling policy, exact padding/format compatibility tests.

**Gate:** published test vectors and differential tests. HSM-dependent tests require explicit opt-in and configured hardware/service.

### 8. RFC2217

**Modules:** Telnet/RFC2217 framing, bounded network queues, serial forwarding, modem/reset control.

**Deliverables:** independent parser and server lifecycle; clear bind/authentication configuration; no blocking serial work on the event loop.

**Gate:** parser fuzz/property tests and local loopback integration tests.

### 9. CLI, compatibility and packaging

**Modules:** command tree, options/config precedence, help/version, output, exit codes, port discovery and release packaging.

**Deliverables:** documented compatibility matrix and migration notes; predictable noninteractive behavior; binaries/packages for declared platforms.

**Gate:** CLI snapshots and parity tests for supported commands; release checklist complete.

## Dependency and sequencing rules

- Protocol framing and typed errors precede command implementations.
- Chip metadata is added incrementally and never inferred from an unknown chip as a supported target.
- Flash commands depend on transport, protocol, loader and target capabilities.
- Security and eFuse burn commands do not block progress on basic ROM/flash milestones, but must retain explicit security gates when introduced.
- Avoid public API commitments until types and error semantics have stabilized.

## Definition of done

A module is complete only when its scope and unsupported cases are documented; tests cover normal, boundary, malformed and error paths; binary arithmetic is checked; relevant Python behavior is compared; dependencies and licenses are reviewed; and `PROGRESS.md` records evidence and remaining limitations.
