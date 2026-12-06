<!-- SPDX-License-Identifier: GPL-2.0-or-later -->

# CLI Design

## Goals

Provide a native Rust command-line interface that preserves the meaningful command behavior of esptool 5.7.0 while offering stable diagnostics, safe defaults and a reusable library API. Exact option/alias parity should be driven by the Python CLI and tests, not guessed from command names.

## Command groups

The CLI is expected to cover the source project's major areas:

- `esptool`: connection, chip information, flash read/write/erase/verify, RAM operations, image and related commands;
- `espsecure`: digest, signing and encryption operations;
- `espefuse`: eFuse summary/read, field operations, emulator and explicitly guarded burn operations;
- `esp_rfc2217_server`: optional remote serial bridge.

These are planning boundaries; final executable names and subcommands must be checked against the source CLI.

## Parsing and execution boundaries

1. Parse arguments into typed command/options structures.
2. Load configuration and apply documented precedence.
3. Validate incompatible options, paths, numeric ranges and destructive-operation policy before opening the device.
4. Discover/validate transport only for commands that need it.
5. Execute through library APIs; keep protocol logic out of CLI handlers.
6. Map structured errors to stable, actionable diagnostics and exit codes.

The CLI must not connect to a device merely to print help or validate unrelated local image metadata.

## Configuration and precedence

Define and test precedence among built-in defaults, config file, environment (if supported) and explicit CLI flags. Explicit arguments should take precedence over less explicit configuration. Config parsing errors must identify the file/key and must not silently fall back to unsafe values. Do not introduce environment variables without documenting names, secret exposure considerations and precedence.

## Compatibility requirements

- Preserve supported command names, option meanings, defaults, aliases, output semantics and exit status where practical.
- Provide explicit deprecation notes for unsupported legacy options; do not silently reinterpret them.
- Keep machine-readable output, if provided, separate from human-formatted output and stable across terminal color settings.
- Port discovery and update checks are opt-in/command-relevant; never make normal invocations depend on network availability.
- Respect stdout/stderr conventions and avoid dumping firmware or secret material to logs.

## Safety and destructive commands

Flash erase/write and eFuse burn commands must expose their target, address/range and action before execution when confirmation is required. Noninteractive use must have a deliberate policy; absence of a terminal must not accidentally imply confirmation. Force flags should be narrowly scoped, documented and tested. Validate all values before opening a transport where possible, and never retry an ambiguous destructive request automatically unless idempotence is established.

## Output and errors

Use concise human diagnostics by default, with optional verbosity for transport/protocol details. Errors should distinguish usage/configuration, port/transport, timeout, protocol, unsupported target, image, crypto and destructive-policy failures. Avoid exposing keys, passwords, private material or full secret-bearing config values. Define exit-code categories after comparing Python behavior; test them as part of CLI parity.

## Testing

Use golden help/output tests, option parsing and precedence tests, invalid-input tests, exit-code assertions, and mock transport integration tests. Compare representative command invocations against Python. Snapshot only stable output and normalize platform-specific paths/terminal formatting. Hardware commands must remain behind the explicit hardware-test policy in `TEST_STRATEGY.md`.
