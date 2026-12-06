<!-- SPDX-License-Identifier: GPL-2.0-or-later -->

# Progress

## Overall status

**Planning/documentation stage.** The Rust port's target architecture and source mapping are documented under `RustESP/`. This file records planning status only; it does not claim that Rust implementation, test suites, hardware validation or release artifacts exist.

**Baseline:** Python esptool 5.7.0, as recorded in `README.md` and `SOURCE_MAP.md`.

## Work status

| Area | Status | Evidence / next step |
| --- | --- | --- |
| Scope and source mapping | Documented | `README.md`, `SOURCE_MAP.md`; reconcile against source on baseline changes |
| Architecture and Rust stack | Documented | `ARCHITECTURE.md`, `RUST_STACK.md`; validate choices when workspace is created |
| Module decomposition | Planned | `MODULE_PLAN.md`; implement workspace foundation first |
| Chip inventory | Planned | `CHIP_SUPPORT.md`; status labels are not implementation claims |
| Wire protocol | Design notes | `WIRE_PROTOCOL.md`; derive constants and golden transcripts from Python source |
| CLI behavior | Planned | `CLI_DESIGN.md`; extract exact commands/options from source CLI and tests |
| Security controls | Requirements documented | `SECURITY.md`; no audit or security feature completion implied |
| Test strategy | Planned | `TEST_STRATEGY.md`; establish fixtures and mock transport with protocol core |
| Roadmap | Planned | `ROADMAP.md`; no milestones marked complete |
| Rust implementation | Not started / not evidenced here | Confirm repository state before updating; add links to code and CI evidence |
| Hardware validation | Not performed / not evidenced here | Requires explicitly named dedicated development board and opt-in run |

## Progress update policy

For each meaningful change, update the relevant row with one of: **Not started**, **In progress**, **Blocked**, or **Complete**. A completion entry must include concrete evidence such as tests/CI, source parity, supported targets and known limitations. Never use “complete” to mean only that code compiles. Keep hardware test results distinct from mock/fixture results and record board/firmware/test conditions without exposing sensitive device data.

## Immediate next steps

1. Confirm whether any Rust implementation or workspace has been added outside this planning folder.
2. Extract protocol constants, CLI options and test fixtures from the pinned Python source.
3. Implement the workspace foundation and mock transport, then SLIP/ROM protocol tests.
4. Keep this table synchronized with actual repository state and CI evidence.
