# Changelog

All notable changes to `proxy_protocol` (`Blood-Libs/proxy-protocol`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Slice Helpers (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `ProxyError` with clean `is_incomplete()` /
    `is_terminal()` classification for streaming network buffers and checked slice store/copy
    utilities.
- **PROXY Protocol v1 — Text (`v1.blood`):**
  - Strict parser (`parse_v1`) supporting `TCP4`, `TCP6` (full RFC 4291 / RFC 5952 including `::`
    compression and IPv4-mapped `::ffff:a.b.c.d`), and `UNKNOWN` (UTF-8 tail validation), enforcing
    strict `<= 107` byte total length, single-space separators, no leading zeros in IPv4 octets or
    ports, and strict `\r\n` termination.
  - Zero-allocation `encode_v1_into` (canonical RFC 5952 IPv6 formatting) and owned `encode_v1`.
- **PROXY Protocol v2 — Binary & Complete TLVs (`v2.blood`, `tlv.blood`):**
  - Zero-allocation binary parser (`parse_v2`, `parse_v2_verified`) supporting all `Command`,
    `AddressFamily`, `TransportProtocol`, and address layouts (`Unspec`, `Ipv4`, `Ipv6`, `Unix`).
  - Zero-allocation `TlvIter`, `ParsedTlv`, `SslTlvView`, and `SslSubTlvIter` covering all official
    HAProxy TLV types (`ALPN`, `AUTHORITY`, `CRC32C`, `NOOP`, `UNIQUE_ID`, `SSL` + all 7 nested
    sub-TLVs `0x21`..`0x27`, `NETNS`) plus AWS PrivateLink (`0xEA`/`0x01`), Azure Private Link
    (`0xEE`/`0x01` LE `u32`), and GCP Private Service Connect (`0xE0` BE `u64`).
  - Zero-allocation Castagnoli CRC-32C verification (`compute_v2_crc32c`, `V2HeaderView.verify_crc32c`)
    powered by `std.hash.crc32c_from`.
- **Auto-Detection & Unified Streaming (`header.blood`):**
  - O(1) auto-detecting `parse_header`, `parse_header_verified`, `parse_header_result`,
    `ProxyHeaderView` (`V1` | `V2`), and zero-allocation `ProxyHeaderIter`.
- **Canonical Writers (`writer.blood`):**
  - Zero-allocation `@derive(Copy)` `SliceProxyV2Writer` and owned `ProxyV2Builder` with automatic
    16-bit payload length backpatching, streaming SSL sub-TLV framing, and automatic `PP2_TYPE_CRC32C`
    calculation.
- **Verification Suite (`v1_tests.blood`, `v2_tlv_tests.blood`, `property_tests.blood`):**
  - 32 BIR VM tests covering `ppp 2.3.0` wire vectors, all v1/v2 valid & invalid edge cases, every
    prefix cut for `Incomplete`, single-bit corruption detection across every byte for CRC-32C,
    `@budget(max_heap_allocs: 0)` proofs, `std.Tape` randomized property tests, and zero-trap fuzzing.
