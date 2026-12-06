<!-- SPDX-License-Identifier: GPL-2.0-or-later -->

# Wire Protocol Notes

## Scope and authority

This document defines implementation and validation rules for the esptool ROM bootloader and flasher-stub wire path. The Python source (`esptool/loader.py`, target modules and tests) is the compatibility reference for the pinned 5.7.0 baseline. This is not a substitute for source review or a complete field-by-field protocol specification; do not infer unspecified values from this summary.

## Layering

```text
Command / loader
    -> typed ROM or stub request/response
    -> packet header, payload and checksum handling
    -> SLIP frame codec
    -> bounded transport I/O with deadline
    -> serial / RFC2217 / mock
```

Keep framing independent from command semantics. Target-specific command IDs, payload fields, checksum rules and limits belong in typed protocol/target metadata rather than CLI code.

## SLIP framing

Implement the framing used by the source: delimiter bytes mark packet boundaries, and reserved delimiter/escape bytes in packet data are represented by the corresponding escape sequences. Verify exact escape values and boundary behavior against the Python implementation and fixtures before release.

Decoder requirements:

- operate incrementally across arbitrary transport chunk boundaries;
- handle leading/trailing noise and consecutive delimiters according to source behavior;
- reject invalid or truncated escape sequences deterministically;
- enforce a configured maximum frame and payload size before allocation/growth;
- distinguish incomplete input from malformed input and timeout;
- never treat a partial frame as a complete response.

Encoding should use a bounded, reusable buffer where practical. The codec must not silently truncate oversized frames.

## Packet and response handling

The protocol layer owns command/request fields, direction, payload length, checksum policy, status/ACK interpretation and response matching. Parsing rules:

- read fixed-width fields with explicit endianness;
- validate minimum and declared lengths before slicing;
- use checked arithmetic for header plus payload calculations;
- validate checksums only where the source protocol requires them;
- reject unexpected command/response types and malformed status fields with structured errors;
- preserve distinctions among transport timeout, framing error, checksum failure and target-reported failure.

ROM and stub modes may differ. Model mode/capabilities explicitly; do not assume every ROM command exists in stub mode or vice versa.

## Transport, deadlines and retries

All reads/writes must be bounded by a deadline and configured size limits. A response read may involve partial serial reads; assemble it incrementally without restarting the overall deadline on every byte. Retry only operations for which the Python source defines retry behavior or an explicit design decision documents the policy. Never automatically repeat a potentially destructive command after an ambiguous timeout without proving that repetition is safe.

Reset and synchronization sequences are target/transport-aware. Preserve order and timing semantics from the source; keep sleeps and deadlines injectable for deterministic tests.

## Data transfer and checksums

Flash and RAM data transfers use protocol-sized batches and preserve command ordering. Derive block sizes and checksum rules from the source implementation and target capabilities. Validate all addresses, offsets, lengths and alignment before issuing commands. Verify readback or digest behavior exactly as required by the selected operation; a successful transport ACK alone is not proof of correct flash contents.

## Compatibility corpus

Maintain tests for:

- golden encoded packets and SLIP frames from Python fixtures;
- round-trip escaping and frames split at every possible byte boundary;
- invalid escape, empty, truncated, oversized and concatenated frames;
- command-specific request/response parsing and status values;
- timeout, retry, noise and disconnect transcripts;
- flash transfer boundaries, checksums and verify mismatches.

Every protocol constant should be traceable to a source file/test or an authoritative reference. Changes to packet bytes or retry semantics require differential-test evidence and an entry in `DECISIONS.md` if they alter the established plan.
