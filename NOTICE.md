# NOTICE

`proxy_protocol` (`Blood-Libs/proxy-protocol`) is an independent, clean-room pure Blood
implementation of a zero-allocation HAProxy PROXY Protocol v1 (text) & v2 (binary) codec,
TLV / nested SSL sub-TLV / cloud vendor extension parser, Castagnoli CRC-32C verifier, and
canonical binary/text writers.

## Upstream Reference Studied

- **Project:** `misalcedo/ppp` (crate `ppp 2.3.0`)
  - **Repository:** <https://github.com/misalcedo/ppp>
  - **Commit SHA studied:** `4564452474b1f080adb71c813f7c81aae81976d9` (matches crates.io `ppp 2.3.0`)
  - **Original Author:** Miguel D. Salcedo (`<miguel@salcedo.cc>`) and `misalcedo/ppp` contributors
  - **Original License:** `Apache-2.0`

## Specifications Implemented

- **HAProxy PROXY Protocol Specification (Versions 1 and 2):**
  - Version 1 (human-readable text): `"PROXY "` prefix, `TCP4`/`TCP6`/`UNKNOWN`, strict IPv4 &
    RFC 4291 / RFC 5952 IPv6 (including `::` zero compression and IPv4-mapped `::ffff:a.b.c.d`),
    strict decimal TCP ports (`0..=65535`, no leading zeros), strict 107-byte maximum length,
    strict single-space delimiters and `\r\n` termination, and clean `Incomplete` vs terminal
    error classification for incremental network reads.
  - Version 2 (binary): 12-byte signature `\x0D\x0A\x0D\x0A\x00\x0D\x0AQUIT\x0A`, version 2,
    `LOCAL`/`PROXY` commands, `AF_UNSPEC`/`AF_INET`/`AF_INET6`/`AF_UNIX` × `UNSPEC`/`STREAM`/`DGRAM`,
    16-bit big-endian payload length, and all address layouts (0B, 12B, 36B, 216B).
  - Official v2 TLVs: `PP2_TYPE_ALPN (0x01)`, `PP2_TYPE_AUTHORITY (0x02)`, `PP2_TYPE_CRC32C (0x03)`
    with real Castagnoli CRC-32C verification (RFC 3720 / RFC 4960), `PP2_TYPE_NOOP (0x04)`,
    `PP2_TYPE_UNIQUE_ID (0x05)`, `PP2_TYPE_SSL (0x20)` with client flags + `verify` + all 7 nested
    sub-TLVs (`0x21`..`0x27`), and `PP2_TYPE_NETNS (0x30)`.
  - Cloud vendor v2 TLV extensions: AWS NLB/PrivateLink VPC Endpoint ID (`0xEA`, subtype `0x01`),
    Azure Private Link Service LinkID (`0xEE`, subtype `0x01`, 4-byte LE `u32`), and Google Cloud
    Private Service Connect Connection ID (`0xE0`, 8-byte BE `u64`).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the Apache
License, Version 2.0 (see `LICENSE`).
