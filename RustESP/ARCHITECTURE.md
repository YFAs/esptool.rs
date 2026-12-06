<!-- SPDX-License-Identifier: GPL-2.0-or-later -->

# Architecture

## 1. Purpose

This document defines the target architecture for a native Rust port of `esptool` 5.7.0. The port is intended to preserve external behavior, protocol compatibility, safety guarantees, and flash/eFuse semantics while replacing Python object-heavy paths with explicit, testable Rust types.

The source-of-truth documents are:

- `RustESP/README.md` — project scope and operating rules
- `RustESP/SOURCE_MAP.md` — Python-to-Rust module mapping
- `RustESP/MODULE_PLAN.md` — implementation sequence and ownership
- `RustESP/RUST_STACK.md` — dependency decisions

## 2. Workspace Layout

```text
crates/
  esptool/                  # public library API
    src/
      lib.rs
      error.rs
      config.rs
      log.rs
  esptool-core/             # protocol, chips, flash, and image logic
    src/
      transport/
      slip/
      protocol/
      reset.rs
      loader.rs
      cmds/
      chips/
      stubs/
      image/
  esptool-cli/              # esptool-compatible CLI
    src/
      main.rs
      cli.rs
      cli_util.rs
  espsecure/                # signing and encryption library/CLI
  espefuse/                 # eFuse models and operations
  rfc2217/                  # remote serial server
```

The workspace is a planning target. Initial implementation may use one crate for a milestone, but the long-term API boundaries must remain stable.

## 3. Core Design Principles

1. **Correctness first**: protocol and binary compatibility outrank micro-optimization.
2. **Transport abstraction**: ROM operations depend on a trait, not on a concrete serial implementation.
3. **Explicit state**: connection, ROM/stub mode, reset state, chip, and protocol capabilities are visible types.
4. **Checked binary arithmetic**: lengths, offsets, sizes, and address calculations use checked operations.
5. **Borrowed binary input**: parsers accept slices or cursor views instead of copying into intermediate `bytes` types.
6. **Fail-safe destructive operations**: flash erase/write and eFuse burn require explicit policy checks.
7. **No unsafe by default**: unsafe code requires a documented, isolated, reviewed module.

## 4. Runtime Architecture

```text
CLI / Library caller
        |
        v
+---------------------+
| Command orchestration |
+----------+----------+
           |
           v
+---------------------+      +--------------------+
| Loader + chip state |----->| Reset strategy     |
+----------+----------+      +--------------------+
           |
           v
+---------------------+
| Transport trait     |-----> Serial / RFC2217 / Mock
+----------+----------+
           |
           v
+---------------------+
| SLIP codec + timeout|
+---------------------+
```

A call path should remain explicit:

1. Parse CLI options and configuration.
2. Discover or validate the selected transport.
3. Apply reset strategy.
4. Synchronize with the ROM or stub.
5. Detect the chip and select target metadata.
6. Upload/use the flasher stub when required.
7. Execute the command over bounded protocol batches.
8. Convert transport, protocol, and target failures into stable Rust errors.

## 5. Major Subsystems

### 5.1 Transport

The transport trait owns reads, writes, deadlines, and flushing. Implementations include platform serial I/O, RFC2217, and deterministic mock transport.

Transport methods must provide bounded operations rather than exposing unbounded blocking reads. The protocol layer supplies a deadline and a retry policy.

### 5.2 SLIP

SLIP encoding and decoding are isolated from target logic. The decoder is a streaming finite-state parser that accepts chunks and returns complete frames.

Required invariants:

- ESC sequences are decoded exactly once.
- Frame, payload, and read limits are enforced.
- Truncated and malformed frames produce protocol errors.
- No frame-level heap allocation is needed when an existing scratch buffer is sufficient.

### 5.3 Loader and Protocol

The loader manages ROM/stub commands, synchronization, register access, chip identification, and flasher stub activation.

Protocol packets should use typed requests and responses. Raw wire fields are parsed behind explicit bounds and checksum validation.

### 5.4 Chip Targets

A compile-time registry maps chip IDs and revisions to target metadata. Chip metadata contains memory maps, ROM offsets, reset behavior, security capabilities, and flasher-stub references.

The target trait may include default implementations for shared behavior and explicit overrides for chip-specific differences.

### 5.5 Flash and Image Operations

Flash operations are divided into erase, read, write, verify, merge, and NAND-specific behavior. Large data moves use chunked/buffered I/O and preserve protocol ordering.

Firmware image parsing separates ELF/ESP3 metadata, segment validation, checksum calculation, and output generation.

### 5.6 Security

Signing, digest generation, AES-XTS encryption, HSM, SDC, and eFuse operations use dedicated modules. Secret material is kept out of normal string/debug paths and passed through explicitly managed types.

### 5.7 eFuse

Chip-specific eFuse definitions become typed fields and memory definitions. A burn plan is first validated and then executed in a controlled operation. The emulator replaces hardware and storage for deterministic tests.

## 6. Error Model

A top-level error hierarchy distinguishes:

- configuration and CLI errors
- transport and timeout errors
- SLIP/protocol errors
- unknown or unsupported chip errors
- flash/image format errors
- cryptography/key errors
- destructive-operation policy errors
- eFuse burn/readback errors

Errors must preserve the Python-visible meaning and include enough structured context for CLI diagnostics.

## 7. Testing Architecture

Tests are organized as:

- unit tests for parsing, arithmetic, and state transitions
- mock-transport tests for protocol sequences
- fixture tests for Python binary and image outputs
- differential tests against `esptool.py`
- property/fuzz tests for SLIP, offsets, lengths, and image parsing
- benchmarks for hot paths
- hardware tests only with an explicitly named dedicated development board

## 8. Milestone Shape

1. Workspace, public API, error types, and transport traits.
2. SLIP, ROM packets, mock transport, and synchronization.
3. Chip detection and reset.
4. Stub loading and basic flash operations.
5. ELF/ESP image support.
6. Extended chip support.
7. eFuse emulator/read support.
8. espsecure operations.
9. RFC2217 server.
10. CLI parity, documentation, benchmarks, and packaging.

## 9. Completion Criteria

A subsystem is complete only when behavior is differential-tested, edge cases are covered, checked arithmetic protects binary boundaries, destructive operations remain guarded, benchmarks exist for hot paths, and relevant progress documentation is updated.
