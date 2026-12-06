<!-- SPDX-License-Identifier: GPL-2.0-or-later -->

# Chip Support Plan

## Purpose and status

This document defines how chip support is represented, implemented and reported in the Rust port. It does **not** claim that any chip is already supported by Rust. The Python source contains target modules for ESP8266 and multiple ESP32-family variants; each Rust target must be validated independently against source behavior and fixtures.

## Support levels

Use these labels in future status tables and release notes:

- **Not started** — no Rust target metadata or tests.
- **Metadata** — identity and static capabilities are represented, but end-to-end loader support is not demonstrated.
- **ROM tested** — sync, identification and selected ROM operations pass deterministic tests; hardware validation may still be absent.
- **Flash tested** — supported flash operations pass mock/fixture tests and designated-board checks where available.
- **Feature complete** — declared commands and edge cases are validated for the target, including stub behavior and security/eFuse capabilities in scope.
- **Unsupported** — intentionally not supported; reason and nearest alternative are documented.

Do not equate metadata presence with working flash, stub, security or eFuse support.

## Target inventory

The following inventory mirrors families present in the Python source map. It is a tracking set, not a promise of implementation order or feature parity.

| Family / source target | Rust status | Target-specific validation required |
| --- | --- | --- |
| ESP8266 | Not started | Legacy ROM behavior, image format and reset path |
| ESP32 | Not started | ROM revisions, stub selection, flash and security capabilities |
| ESP32-C2 | Not started | ROM commands, memory map and supported stub variants |
| ESP32-C3 | Not started | USB/UART connection differences, ROM revisions and stub |
| ESP32-C5 | Not started | Source-defined capabilities and revision distinctions |
| ESP32-C6 | Not started | ROM, transport/reset variants and stub metadata |
| ESP32-C61 | Not started | Identity/revision distinction and source parity |
| ESP32-E22 | Not started | Source-defined identity and command capabilities |
| ESP32-H2 | Not started | ROM and target-specific flash/security behavior |
| ESP32-H21 | Not started | Identity/revision distinction and source parity |
| ESP32-H4 | Not started | Source-defined capabilities and revision distinctions |
| ESP32-P4 | Not started | Memory map, boot mode and supported operations |
| ESP32-S2 | Not started | USB/serial reset behavior, ROM and stub |
| ESP32-S3 | Not started | USB/serial reset behavior, ROM revisions and stub |
| ESP32-S31 | Not started | Identity/revision distinction and source parity |

The authoritative list and exact source module names should be reconciled with `esptool/targets/` before each release; source support may change.

## Target model

Represent shared behavior through common types and target-specific data rather than scattered chip-ID conditionals. Target metadata should include, where applicable:

- chip name, IDs, revision/variant matching rules and aliases;
- memory map and ROM/register addresses;
- supported ROM commands and protocol limits;
- reset strategy and transport/USB notes;
- flash geometry and supported flash operations;
- stub generation, version, segment addresses and provenance;
- image format and checksum requirements;
- security/eFuse capabilities and restrictions;
- explicit unsupported operations.

Keep raw hardware constants sourced and traceable to the Python target definition or authoritative vendor documentation. Avoid silently applying a neighboring chip's constants.

## Adding a target

1. Identify the source Python target module, tests, stub JSON and relevant documentation.
2. Record source version and provenance for every imported binary or constant set.
3. Add identity/revision matching and static metadata with duplicate/ambiguous-ID checks.
4. Add fixtures for chip detection, memory map, reset, protocol limits and capabilities.
5. Add mock transcript tests for ROM sync and supported command sequences.
6. Add stub loading tests only when the target's stub is available and its format is understood.
7. Validate flash/image/eFuse/security features independently; mark only demonstrated levels.
8. Run hardware validation only on a user-designated development board, never an unknown or production device.
9. Update this matrix and `PROGRESS.md` with test evidence and known limitations.

## Compatibility and failure behavior

- Unknown chip IDs must produce a clear unsupported/unknown-target error; do not guess.
- Ambiguous revisions must be reported or conservatively handled according to the Python behavior.
- Capability checks must happen before issuing target-specific or destructive commands.
- Chip support claims must name tested operations and tested environment, not merely the family name.
