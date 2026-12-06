<!-- SPDX-License-Identifier: GPL-2.0-or-later -->

# Decisions and Open Questions

## Purpose

Record durable design choices for the Rust port and distinguish established project constraints from recommendations that still require implementation-time validation. Update this log when a decision changes; include rationale, consequences and affected documents.

## Accepted project constraints

### D-001 — Native Rust port, not a Python wrapper

**Status:** Accepted by project plan.  
**Decision:** Implement the production path in Rust rather than embedding Python or using an FFI bridge as the primary ROM implementation.  
**Rationale:** The port's purpose is a native Rust implementation with a reusable library and CLI.  
**Consequences:** Behavior must be reproduced and tested in Rust; Python remains a reference for differential tests.

### D-002 — Compatibility and correctness precede optimization

**Status:** Accepted.  
**Decision:** Preserve protocol behavior and safety before optimizing hot paths.  
**Consequences:** Require source-derived fixtures and benchmarks before performance claims; do not trade validation for speed.

### D-003 — Hardware tests are opt-in

**Status:** Accepted.  
**Decision:** Ordinary tests and CI must not access physical devices or perform destructive flash/eFuse operations. Hardware testing requires an explicitly designated development board.  
**Consequences:** Mock and emulator coverage is the default; hardware evidence is reported separately.

### D-004 — Safe binary parsing and no casual unsafe code

**Status:** Accepted.  
**Decision:** Validate untrusted lengths and use checked arithmetic; avoid `unsafe` unless isolated, justified and reviewed. Production user-controlled paths must not panic through `unwrap`/`expect`.  
**Consequences:** Parser boundary tests and fuzzing are release-relevant.

### D-005 — GPL-2.0-or-later compatibility

**Status:** Accepted from the source project's licensing plan.  
**Decision:** Port files and dependencies must be reviewed for license compatibility and provenance.  
**Consequences:** Record third-party binary/stub provenance and review dependency licenses before adoption.

## Proposed choices — validate when implementation begins

### P-001 — Workspace crate boundaries

**Status:** Proposed.  `esptool-core`, public `esptool`, CLI, `espsecure`, `espefuse` and optional `rfc2217` are target boundaries. Start smaller if APIs are not stable; split when responsibilities are clear.

### P-002 — Transport model

**Status:** Proposed.  Use a transport abstraction with bounded operations/deadlines and deterministic mock; choose sync versus async based on actual serial and RFC2217 needs. Avoid introducing an async runtime into the core solely by default.

### P-003 — Dependency selection

**Status:** Proposed.  Candidate crates in `RUST_STACK.md` are not approved merely by appearing there. Verify MSRV, platform support, license, maintenance and security before adding each dependency.

### P-004 — Chip support order

**Status:** Open.  Prioritize using source/test coverage, user needs and available designated hardware. Do not infer this order from the inventory table.

## Open questions

| ID | Question | Resolution criteria |
| --- | --- | --- |
| O-001 | What is the workspace's declared MSRV? | Validate selected dependencies and supported build platforms. |
| O-002 | Which serial implementation and sync/async boundary are appropriate? | Confirm DTR/RTS, custom baud, deadline and platform behavior with tests. |
| O-003 | Which Python features are required for first usable release? | Define a release compatibility matrix and prioritize actual CLI usage. |
| O-004 | How are embedded stub payloads generated and provenance tracked? | Reproducible extraction/build path, source mapping, license and hash records. |
| O-005 | What is the exact supported host/platform matrix? | CI runners and serial API support for each target platform. |
| O-006 | What update-check, telemetry or network behavior is permissible? | Default-off or explicit user action, privacy review and documented behavior. |
| O-007 | Which output/exit-code compatibility must be exact? | Compare Python CLI tests and define stable contract before implementation. |

## Change log

- Initial decision log created alongside the Rust port planning documents. No proposed choice above should be treated as an implemented or dependency-approved decision.
