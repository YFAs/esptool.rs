<!-- SPDX-License-Identifier: GPL-2.0-or-later -->

# Security Plan

## Scope

The Rust port can communicate with devices and perform irreversible flash and eFuse operations, process untrusted binary inputs, and handle cryptographic keys. Security is a correctness requirement, not an optional feature. This document establishes design and review requirements; it does not assert that a security audit has been completed.

## Threats and trust boundaries

Treat as untrusted: serial/network input, firmware and ELF files, config files, chip IDs/revisions, eFuse definitions supplied externally, CLI arguments and RFC2217 peers. Protect: device flash/eFuses, private keys, signing/encryption secrets, build/release artifacts and user data.

Primary risks include malformed lengths causing memory errors or excessive allocation; wrong-target commands; accidental erase or irreversible eFuse burn; secret leakage through logs/errors/debug output; cryptographic format/padding mismatch; dependency compromise; and unauthenticated remote serial exposure.

## Safe parsing and resource limits

- Validate every external length, offset, count and arithmetic operation before indexing or allocation.
- Enforce documented maximum frame, image, segment, configuration and queue sizes.
- Prefer slice-based parsing and checked arithmetic; avoid `unsafe` in parsers.
- Handle malformed input as an error without panic, unbounded loops or unbounded memory growth.
- Fuzz protocol, image, config and RFC2217 parsers and preserve regressions.

## Destructive operations

- Separate planning/validation from execution for flash and eFuse changes.
- Print or otherwise clearly expose target identity, ranges and operation before confirmation where applicable.
- Require explicit user intent for irreversible eFuse writes; do not make real hardware burn the default test path.
- Revalidate target capabilities and all addresses immediately before execution.
- Do not retry an operation with uncertain completion unless its idempotence is established.
- Make emulator/dry-run behavior explicit and ensure it cannot silently target hardware.

## Secret handling and cryptography

- Never put private key bytes or secret configuration values in logs, errors, snapshots or debug formatting.
- Keep secret data in dedicated types; use zeroization where supported and reasonable, while recognizing that zeroization cannot guarantee removal of all copies.
- Prefer reviewed, maintained cryptographic libraries and standard APIs; do not implement novel cryptographic primitives.
- Verify exact algorithms, key sizes, padding, digest, encoding and image layout against Python behavior and known-answer vectors.
- Avoid custom fallback algorithms or weakened validation when parsing keys/signatures.
- HSM/SDC integrations must isolate credentials and fail closed on authentication/verification errors.

## Transport and RFC2217

Serial connections and remote bridges must use deadlines and bounded buffers. RFC2217 is a device-control surface: document bind address and exposure, do not imply that it provides encryption or authentication unless explicitly implemented and verified, and avoid listening on public interfaces by default. Validate Telnet negotiation and reject malformed sequences safely. Network access must not be introduced into unrelated CLI workflows.

## Dependencies, licensing and supply chain

Review dependency maintenance, security advisories, platform support, MSRV, transitive graph and GPL compatibility before adoption. Pin/review lockfile changes for applications; record provenance and hashes for embedded stub binaries; generate SBOM or equivalent release inventory when packaging is established. Do not vendor opaque binaries without source/license provenance.

## Security review gates

Before enabling a new crypto, eFuse, flash-destructive or network-facing feature: review threat model and failure modes; test negative cases; verify diagnostics do not leak secrets; review dependencies; ensure safe defaults; document recovery/limitations; and obtain human review for any irreversible path. Report vulnerabilities through the repository's published security reporting channel rather than embedding exploit details in public issues.
