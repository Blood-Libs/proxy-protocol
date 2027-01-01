# `proxy_protocol` — Pure Blood Zero-Alloc HAProxy PROXY Protocol v1 & v2 Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/proxy-protocol/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/proxy-protocol/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/proxy-protocol@v0.1.0 --name proxy_protocol`
> **Docs & Benchmarks:** [blood-libs.github.io/proxy-protocol/](https://blood-libs.github.io/proxy-protocol/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Security & Crypto

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.205 ms | 0.240 ms | **Blood 1.17× faster** |
| WASM32 `Oz` gz | 7.8 KiB | 12.3 KiB | -37% |
| Native ELF / RSS | 155.6 KiB / 1868 KiB | 310.7 KiB / 2212 KiB | -50% ELF |
| LLVM Tests | 32/32 passed (1.04s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation codec for **HAProxy PROXY Protocol v1 (text) & v2 (binary)** in pure
**Blood `v0.0.26`**, inspired by `misalcedo/ppp` (`ppp 2.3.0`, Apache-2.0) and the official
HAProxy PROXY Protocol specification.

Core capabilities:

- **Auto-Detection & Unified Framing (`header.blood`):**
  - O(1) first-byte auto-detection (`parse_header`, `parse_header_verified`, `parse_header_result`)
    returning `ProxyHeaderView` (`V1(V1HeaderView)` | `V2(V2HeaderView)`) with exact `consumed: u64`
    to split the PROXY header from the trailing TCP/TLS payload (`buf[hdr.consumed()..]`).
  - Zero-allocation `@derive(Copy)` `ProxyHeaderIter` over concatenated mixed v1/v2 streams.
  - Strict separation between retryable `ProxyError.Incomplete` (`err.is_incomplete()`) and
    terminal errors (`err.is_terminal()`) across every single prefix cut.
- **PROXY Protocol v1 — Text (`v1.blood`):**
  - Strict `"PROXY "` prefix, `TCP4` (strict IPv4 rejecting leading zeros + strict TCP ports
    `0..=65535` without leading zeros), `TCP6` (full RFC 4291 / RFC 5952 IPv6 with `::` zero
    compression and IPv4-mapped `::ffff:a.b.c.d`), and `UNKNOWN` (valid UTF-8 tail up to `\r\n`).
  - Enforces strict `<= 107` byte total length, single-space separators, and strict `\r\n` CRLF
    termination (rejecting lone `\n` and double spaces).
  - Canonical zero-alloc `encode_v1_into(addr, mut out)` (with RFC 5952 IPv6 compression) and owned
    `encode_v1(addr) -> Vec<u8>`.
- **PROXY Protocol v2 — Binary & Complete TLVs (`v2.blood`, `tlv.blood`):**
  - 12-byte binary signature, version 2, `Command.{Local, Proxy}`, `AddressFamily.{Unspec, Inet,
    Inet6, Unix}`, `TransportProtocol.{Unspec, Stream, Dgram}`, and all address layouts:
    `Unspec` (0B), `Ipv4` (12B), `Ipv6` (36B), and zero-copy `Unix` (216B slices + `trim_cstr_bytes`).
  - Zero-allocation `@derive(Copy)` `TlvIter` and `ParsedTlv` covering all official HAProxy TLVs:
    `PP2_TYPE_ALPN (0x01)`, `PP2_TYPE_AUTHORITY (0x02)`, `PP2_TYPE_CRC32C (0x03)` (real Castagnoli
    CRC-32C verification via `std.hash.crc32c_from` without mutating the input buffer),
    `PP2_TYPE_NOOP (0x04)`, `PP2_TYPE_UNIQUE_ID (0x05)`, **`PP2_TYPE_SSL (0x20)`** (`SslTlvView`
    with `PP2_CLIENT_SSL`/`CERT_CONN`/`CERT_SESS`, `verify`, and zero-alloc `SslSubTlvIter` for
    `VERSION 0x21`, `CN 0x22`, `CIPHER 0x23`, `SIG_ALG 0x24`, `KEY_ALG 0x25`, `GROUP 0x26`,
    `SIG_SCHEME 0x27`), and `PP2_TYPE_NETNS (0x30)`.
  - Built-in cloud vendor TLV decoders & encoders: **AWS PrivateLink VPC Endpoint (`0xEA` subtype
    `0x01`)**, **Azure Private Link Service (`0xEE` subtype `0x01` LE `u32`)**, and **Google Cloud
    Private Service Connect (`0xE0` BE `u64`)**.
- **Canonical Writers (`writer.blood`):**
  - `@derive(Copy)` zero-allocation `SliceProxyV2Writer` over `mut [u8]` with automatic 16-bit
    `length` backpatching, streaming `begin_ssl`/`write_ssl_sub_tlv`/`end_ssl`, and automatic
    `PP2_TYPE_CRC32C` insertion & calculation (`reserve_crc32c`, `finish_with_crc32c`).
  - Owned growable `ProxyV2Builder` over `std.bytes.Bytes` with bit-for-bit identical output —
    100% wire-compatible with HAProxy and Rust `ppp 2.3.0`.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero disk/network I/O — runs identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation codec:** `parse_header`, `parse_header_verified`, `ProxyHeaderIter`,
  `TlvIter`, `SslSubTlvIter`, `verify_crc32c`, `encode_v1_into`, and `SliceProxyV2Writer` perform
  **0 heap allocations** — proven by `@budget(max_heap_allocs: 0)` unit tests and across the full
  237.50 KiB 2,200-header benchmark fixture in the Blood BIR VM.

## Installation

Add `proxy_protocol` to your `package.blood`:

```blood
Package {
    name: "my_proxy_server"
    src: "."
    deps: [
        Dep { name: "proxy_protocol", git: "https://github.com/Blood-Libs/proxy-protocol", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Auto-Detecting & Separating PROXY Headers from TCP/TLS Payload

```blood
let hdr: proxy_protocol.ProxyHeaderView = proxy_protocol.parse_header_verified(incoming_buf)?
let app_payload: [u8] = incoming_buf[hdr.consumed()..incoming_buf.len()]

match hdr {
    .V1(v1) => {
        let _ = (v1.protocol_str(), v1.addresses, app_payload.len())
    }
    .V2(v2) => {
        if v2.ssl()? is .Some(ssl) {
            let _ = (ssl.is_verified(), ssl.version()?, ssl.common_name()?)
        }
        if v2.aws()? is .Some(aws) {
            let _ = aws.vpce_id()
        }
    }
}
```

### Zero-Alloc v2 Binary Encoding with SSL Sub-TLVs & Automatic CRC-32C

```blood
let out: [u8; 256] = [0u8; 256]
let w: proxy_protocol.SliceProxyV2Writer = proxy_protocol.SliceProxyV2Writer.new()
w.begin(
    mut out,
    .Proxy,
    .Stream,
    .Ipv4 {
        src_ip: [203u8, 0u8, 113u8, 10u8],
        dst_ip: [198u8, 51u8, 100u8, 2u8],
        src_port: 54321u16,
        dst_port: 443u16,
    },
)?
w.write_alpn(mut out, std.bytes.of_str("h2").view_of())?
let mark: proxy_protocol.SslTlvMark = w.begin_ssl(mut out, proxy_protocol.PP2_CLIENT_SSL, 0u32)?
w.write_ssl_sub_tlv(mut out, proxy_protocol.PP2_TYPE_SSL_VERSION, std.bytes.of_str("TLSv1.3").view_of())?
w.end_ssl(mut out, mark)?
let written: u64 = w.finish_with_crc32c(mut out)?
let _ = out[0u64..written]
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `ProxyError`, `is_incomplete`/`is_terminal`, checked slice helpers |
| `v1.blood` | Strict PROXY v1 text parser (`TCP4`, `TCP6`, `UNKNOWN`), RFC 5952 IPv6 parser/formatter, `encode_v1_into`, `encode_v1` |
| `tlv.blood` | Official & cloud vendor TLV constants, `TlvIter`, `SslTlvView`, `SslSubTlvIter`, `AwsTlvView`, `AzureTlvView`, `GcpTlvView`, `ParsedTlv`, `compute_v2_crc32c` |
| `v2.blood` | Binary PROXY v2 parser (`parse_v2`, `parse_v2_verified`), `Command`/`AddressFamily`/`TransportProtocol`/`V2Addresses`/`V2HeaderView`, `verify_crc32c`, `validate_tlvs` |
| `header.blood` | O(1) auto-detection (`parse_header`, `parse_header_verified`, `parse_header_result`), `ProxyHeaderView`, `ProxyHeaderIter` |
| `writer.blood` | Zero-alloc `SliceProxyV2Writer` and owned `ProxyV2Builder` with automatic length & CRC-32C backpatching |
| `v1_tests.blood` | 12 unit tests covering TCP4/TCP6/UNKNOWN, RFC 5952, invalid inputs, framing, prefix `Incomplete` cuts, and encoders |
| `v2_tlv_tests.blood` | 15 unit tests covering `ppp` wire vectors, all families/commands/transports, all TLVs + 7 SSL sub-TLVs, CRC-32C bit-flip detection, AWS/Azure/GCP, writers, and unified streaming |
| `property_tests.blood` | 5 tests: `@budget(max_heap_allocs: 0)` proofs across parser/iterators/writers, `std.Tape` randomized v1/v2 round-trips, and zero-trap fuzzing |

## Feature Parity vs Upstream (`misalcedo/ppp` `2.3.0`)

| Feature | Status | Notes |
|---|---|---|
| Auto-detection (`v1` & `v2`) + exact `consumed` offset | Full | O(1) byte-0 dispatch; `ProxyHeaderView` + `ProxyHeaderIter` |
| `Incomplete` vs terminal error separation | Full | Verified across every prefix cut for both v1 and v2 |
| PROXY v1 (`TCP4`, `TCP6`, `UNKNOWN`, `<= 107B`, `\r\n`) | Full | Strict IPv4/IPv6/port validation + RFC 5952 encoder (`encode_v1_into`, `encode_v1`) |
| PROXY v2 (`LOCAL`/`PROXY`, `UNSPEC`/`INET`/`INET6`/`UNIX`) | Full | Zero-copy 108B Unix path slices + `trim_cstr_bytes` |
| `AF_UNSPEC` with TLVs | Beyond upstream | `ppp 2.3.0` treats `AF_UNSPEC` payload as address bytes; `proxy_protocol` exposes TLVs starting at byte 16 per HAProxy spec |
| Official TLVs (`ALPN`, `AUTHORITY`, `NOOP`, `UNIQUE_ID`, `NETNS`) | Full | Zero-alloc `TlvIter`, `ParsedTlv`, and typed accessors |
| `PP2_TYPE_CRC32C` verification & auto-generation | Beyond upstream | Real Castagnoli CRC-32C (`std.hash.crc32c_from`); `ppp 2.3.0` only exposes raw bytes |
| `PP2_TYPE_SSL` + all 7 nested sub-TLVs (`0x21`..`0x27`) | Beyond upstream | Zero-alloc `SslTlvView`, `SslSubTlvIter`, and streaming writer `begin_ssl`/`end_ssl` |
| Cloud vendor TLVs (AWS VPCE, Azure Private Link, GCP PSC) | Beyond upstream | Typed zero-alloc parsers & writers (`0xEA`/`0x01`, `0xEE`/`0x01`, `0xE0`) |
| Zero-alloc binary writer (`SliceProxyV2Writer`) & builder | Full | Automatic length backpatch + CRC-32C calculation; 0 heap allocs on slice writer |

## Known Limitations

- `blood-lint.json` enables `large_copy_struct` because `V2HeaderView` (96 bytes) embeds `V2Addresses`
  and zero-copy slices so `parse_v2` returns an ergonomic `@derive(Copy)` value without heap allocation.
- Network socket I/O is intentionally excluded (`caps: []`, freestanding `wasm32-unknown-unknown`).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `ppp` 2.3.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`2577078181244483498`), ABBA interleaving, and `5×` liveness gates. Full harness and all 200 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 198-proxy-protocol Benchmark Workload (HAProxy PROXY Protocol v1 & v2)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.205 ms/call | 0.240 ms/call | **Blood 1.17× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1868 KiB | 2212 KiB | -16% |
| **Native ELF binary** (stripped release) | 155.6 KiB | 310.7 KiB | -50% |
| **Release build time** (cold) | 1.6s | 4.4s | 2.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.227 ms/call | 0.345 ms/call | **Blood 1.52× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 20.5 KiB / **8.2 KiB** | 32.7 KiB / 13.2 KiB | -38% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 16.8 KiB / **7.8 KiB** | 27.2 KiB / 12.3 KiB | -37% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=32 executed=32 passed=32 failed=0 skipped=0 refused=0` (1.04s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.17× faster natively** (`0.205 ms` vs `0.240 ms`) and **Blood is 1.52× faster in WASM32** (-37% `Oz` gz), with `0 unsafe`, `caps: []`, -50% native ELF, and -16% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the Apache License, Version 2.0 (`LICENSE`). See `NOTICE.md` for upstream attributions.
