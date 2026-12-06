<!-- SPDX-License-Identifier: GPL-2.0-or-later -->

# Rust Stack

## 1. Toolchain

- Rust stable toolchain
- Cargo workspace
- `rustfmt` for formatting
- `clippy` for linting
- `cargo test` and `cargo nextest` as optional/CI test runners
- `cargo bench` or a Criterion-based suite for benchmarks

The minimum Rust version should be declared in each crate and the workspace. Avoid a nightly-only implementation unless a measured feature cannot be obtained without it.

## 2. Workspace Crates

```toml
[workspace]
members = [
    "crates/esptool-core",
    "crates/esptool",
    "crates/esptool-cli",
    "crates/espsecure",
    "crates/espefuse",
    "crates/rfc2217",
]
resolver = "2"
```

A dependency can move between crate boundaries only after its API responsibility is stable.

## 3. Core Dependencies

### CLI

- `clap` — static, derived command-line parsing
- `anstyle` or an equivalent terminal formatting library, if rich help is required

### Serial I/O

- `tokio-serial` — asynchronous serial transport
- `serialport` — optional synchronous fallback
- `tokio` — async runtime for RFC2217 and concurrent I/O

The selected serial approach must support read deadlines, DTR/RTS control, custom baud/rate handling, and platform-specific reset sequences.

### Binary Parsing

- `byteorder` or standard library cursor primitives — fixed-endian reads
- `object` or `goblin` — ELF parsing, subject to license and maintenance review
- `memmap2` — optional read-only memory mapping for large images
- `zerocopy` — only for representations with strict layout and endian guarantees

The initial parser can use `byte` slices and a custom cursor to keep behavior explicit before selecting heavier ELF crates.

### Error Handling

- `thiserror` — library error enums
- `miette` or `color-eyre` — optional rich CLI diagnostics
- `anyhow` — only at application/binary boundaries, not as the core public API

### Logging

- `tracing` + `tracing-subscriber` — structured leveled diagnostics
- `log` compatibility can be added if an existing ecosystem requirement appears

## 4. Crypto and Security Dependencies

Candidate dependencies must meet license, maintenance, audit, and Rust MSRV requirements.

- `rsa` — RSA operations
- `ecdsa` + `p256`/`p384` — ECDSA curves
- `sha2` — SHA-2 digests
- `aes` — AES primitives
- `aes-gcm` or `cmac`, as separately required
- `pem` / `pkcs8` / `pkcs1` — key and DER/PEM parsing
- `zeroize` — clearing secret memory
- `secrecy` — secret wrapper types

AES-XTS, RSA padding, digest, and signature decisions must be differential-tested. A dependency choice is not sufficient proof of protocol parity.

## 5. eFuse and Data Formats

- `serde` + `serde_yaml` — source definitions and fixture/config parsing
- `csv` — CSV table parsing
- `hex` — binary/text conversion
- `bitvec` — optional typed bit fields

A build script may convert YAML definitions into Rust tables. Runtime YAML parsing can remain an opt-in fallback when build-time generation is impractical.

## 6. Networking and RFC2217

- `tokio` — event loop
- `tokio-util` — codec and bounded framing support
- `bytes` — network and serial buffers
- `socket2` — optional platform socket configuration

The RFC2217 parser must remain allocation-bounded and independent of protocol hot-path Python behavior.

## 7. Testing and Benchmarking

- `criterion` — benchmarks
- `proptest` — property tests
- `quickcheck` — optional alternative property testing
- `pretty_assertions` — readable fixture failures
- `insta` — snapshot tests for CLI/help/image output, if snapshots are manageable
- `rstest` — parameterized cases
- `serial_test` — serialized hardware-only tests

Hardware test feature gates must remain opt-in. They must not run from ordinary `cargo test` or CI.

## 8. Performance-Oriented Dependencies

- `bytes` — owned/buffered I/O when slices are insufficient
- `smallvec` — bounded small collections
- `arrayvec` — stack-backed fixed-size structures
- `memchr` — fast byte scanning
- `crc` or `crc32fast` — checksums after correctness validation
- `sha2` — streaming hash support

Allocation-heavy crates and frameworks should not be added merely for convenience in core hot paths.

## 9. Forbidden or Deferred Defaults

- No Python runtime embedding in the production path.
- No FFI bridge used as the primary ROM implementation.
- No blanket `unsafe` conversions from untrusted binary data.
- No `unwrap`/`expect` in user-controlled production paths.
- No early micro-optimization of unknown hot paths.
- No hardware flash/eFuse access in ordinary test and benchmark suites.
- No dependency with unclear GPL compatibility before explicit review.

## 10. Dependency Selection Criteria

Each dependency should be reviewed for:

1. GPL-2.0-or-later compatibility.
2. Active maintenance and available release history.
3. Rust MSRV and target-platform support.
4. Security-sensitive implementation maturity.
5. Allocation and zero-copy behavior.
6. API stability for public exports.
7. License metadata and source provenance.

## 11. Recommended Initial Dependencies

For the first implementation, prefer a small stack:

```text
clap / thiserror / tracing
serialport or tokio-serial
byteorder or standard library cursor helpers
serde + serde_yaml
sha2
hex
criterion + proptest
```

Crypto and ELF crates should be introduced only when the corresponding milestone begins. The dependency graph should remain small until protocol behavior is measured and stable.

## 12. Benchmark Matrix

Every core milestone should expose benchmarks for:

- SLIP encode/decode throughput
- sync and mock connect latency
- stub loading
- flash block read/write
- ELF and ESP image parsing
- SHA/MD5 verification
- eFuse table lookup
- CLI cold start
- allocation count and peak memory

Results must include p50/p95/p99 latency where repeated I/O is involved. Numerical targets should not be presented as final service levels until baseline measurements exist.
