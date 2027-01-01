# `avro` — Pure Blood Apache Avro 1.11 Library

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/avro/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/avro/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/avro@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/avro/](https://blood-libs.github.io/avro/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.066 ms | 0.187 ms | **Blood 2.83× faster** |
| WASM32 `Oz` gz | 79.7 KiB | 160.8 KiB | -50% |
| Native ELF / RSS | 404.1 KiB / 1936 KiB | 865.1 KiB / 2824 KiB | -53% ELF |
| LLVM Tests | 28/28 passed (0.99s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

A pure Blood (`v0.0.26`) implementation of the **Apache Avro 1.11** data serialization system:
flat-arena schema graph & validator, Parsing Canonical Form (PCF), 64-bit Rabin fingerprinting,
Single-Object Encoding (`0xC3 0x01`), binary and JSON datum codecs, full schema evolution /
resolution, and Object Container Files (`Obj\x01`) with a pluggable `CompressionCodec` service.

- **Zero capabilities (`caps: []`):** no filesystem, network, clock, or RNG calls in the core.
- **Zero `unsafe` & zero external dependencies:** pure Blood `std` only.
- **Portable:** compiles and passes across native LLVM, the Blood BIR VM, and freestanding
  `wasm32-unknown-unknown`.
- **Performance-first:** flat `u32`-indexed schema arena (zero `Ref` indirection or tree cloning
  for recursive types), single-buffer binary encoder, precomputed 256-entry `const` Rabin LUT,
  O(1) negative-block wire skipping during schema resolution, and HashDoS-resistant
  `std.SecureMap` lookups.

## Installation

```sh
blood pkg add github:Blood-Libs/avro@v0.1.0
```

## Quick Start

### 1. Parse a Schema, Encode & Decode Binary and JSON Datums

```blood
namespace example

pub fn demo_roundtrip() fails { avro.AvroError } {
    let schema: avro.SchemaSet = avro.SchemaSet.parse("""
    {
      "type": "record",
      "name": "User",
      "namespace": "com.example",
      "fields": [
        {"name": "id", "type": "long"},
        {"name": "name", "type": "string"},
        {"name": "tags", "type": {"type": "array", "items": "string"}},
        {"name": "note", "type": ["null", "string"], "default": null}
      ]
    }
    """)?

    let user: avro.Value = .Record([
        ("id", .Long(42i64)),
        ("name", .String("Ada")),
        ("tags", .Array([.String("blood"), .String("avro")])),
        ("note", .Union(1u32, .String("hello"))),
    ])

    // Binary encoding & decoding
    let bytes: Vec<u8> = avro.encode(schema, user)?
    let decoded: avro.Value = avro.decode(schema, bytes.view_of())?
    assert decoded == user

    // Avro 1.11 JSON datum encoding & decoding
    let json_text: str = avro.to_json(schema, user)?
    let from_js: avro.Value = avro.from_json(schema, json_text)?
    assert from_js == user
}
```

### 2. Parsing Canonical Form, 64-bit Rabin Fingerprint & Single-Object Encoding

```blood
let pcf: str = schema.canonical_form()
let fp: u64 = avro.rabin_fingerprint(schema)

// Single-Object Encoding: [0xC3, 0x01] + 8-byte LE Rabin fingerprint + binary datum
let framed: Vec<u8> = avro.encode_single_object(schema, user)?
let wire_fp: u64 = avro.parse_single_object_header(framed.view_of())?
assert wire_fp == fp
let decoded: avro.Value = avro.decode_single_object(schema, framed.view_of())?
```

### 3. Schema Evolution / Resolution

```blood
let writer_schema: avro.SchemaSet = avro.SchemaSet.parse("""
{
  "type": "record",
  "name": "v1.Order",
  "fields": [
    {"name": "order_id", "type": "int"},
    {"name": "legacy_blob", "type": "bytes"}
  ]
}
""")?

let reader_schema: avro.SchemaSet = avro.SchemaSet.parse("""
{
  "type": "record",
  "name": "v2.Order",
  "aliases": ["v1.Order"],
  "fields": [
    {"name": "id", "type": "long", "aliases": ["order_id"]},
    {"name": "currency", "type": "string", "default": "USD"}
  ]
}
""")?

assert avro.check_compatibility(writer_schema, reader_schema)? == .Full
let wire: Vec<u8> = avro.encode(writer_schema, .Record([
    ("order_id", .Int(1001i32)),
    ("legacy_blob", .Bytes([1u8, 2u8, 3u8])),
]))?
// Promotes int->long, matches aliases, skips dropped `legacy_blob` without allocating,
// and fills `currency` with default "USD":
let evolved: avro.Value = avro.decode_with_resolution(writer_schema, reader_schema, wire.view_of())?
```

### 4. Object Container Files (`Obj\x01`) & Pluggable Compression

```blood
let sync_marker: [u8; 16] = [
    0x10u8, 0x21u8, 0x32u8, 0x43u8, 0x54u8, 0x65u8, 0x76u8, 0x87u8,
    0x98u8, 0xA9u8, 0xBAu8, 0xCBu8, 0xDCu8, 0xEDu8, 0xFEu8, 0x0Fu8,
]
let writer: avro.OcfWriter = avro.OcfWriter.new(schema.clone(), sync_marker)
writer.add_metadata("app.source", std.bytes.of_str("sensor-1"))?
writer.append(user)?
let ocf_bytes: Vec<u8> = writer.finish()

let reader: avro.OcfReader = avro.OcfReader.from_bytes(ocf_bytes.view_of())?
let records: Vec<avro.Value> = reader.read_all()?
```

To plug in a custom block codec (`deflate`, `zstandard`, `snappy`, etc.), implement a `layer` for
`avro.CompressionCodec` and use `append_with_codec` / `finish_with_codec` /
`from_bytes_with_codec` / `read_all_with_codec` inside `provide { MyCodec } { ... }`.

## Module Architecture

| File | Responsibility |
|---|---|
| `error.blood` | `AvroError`, `AvroError.format`, `DecodeOptions` (`max_depth`, `max_allocation_bytes`) |
| `schema.blood` | Flat-arena `SchemaSet`, `SchemaNode`, `LogicalType`, JSON schema parser, `parse_list`, `canonical_form`, `to_json_schema` |
| `value.blood` | `Value` (14 types), `validate_value`, `value_bit_eq`, `Duration`, decimal/UUID logical helpers |
| `binary.blood` | ZigZag+LEB128 varints, single-buffer `encode`, bounded `decode` (incl. negative block counts), zero-alloc `skip_datum` |
| `json_codec.blood` | Avro 1.11 JSON datum `to_json` & `from_json` (union wrappers, ISO-8859-1 bytes/fixed) |
| `rabin.blood` | Precomputed 256-entry `const` Rabin 64-bit LUT, schema fingerprints, Single-Object Encoding (`0xC3 0x01`) |
| `resolve.blood` | Avro 1.11 `decode_with_resolution`, `check_compatibility`, `can_read`, `mutual_read` |
| `ocf.blood` | `OcfWriter`, `OcfReader`, `service CompressionCodec`, `layer NullCodec` |

## Parity & Coverage vs `apache/avro-rs`

| Capability | Status | Notes |
|---|---|---|
| Primitive & Complex Schemas (all 14 types) | Complete | Flat `u32` arena, direct recursive types, `parse_list` |
| Namespaces, Fullnames, Aliases, `order`, `doc` | Complete | Enclosing ns inheritance, `""` and `.Name` null ns |
| Logical Types (Avro 1.11: decimal, uuid, date, time, timestamp, local-timestamp, duration) | Complete | Spec-compliant fallback to underlying type when invalid/unknown |
| Parsing Canonical Form (PCF) | Complete | Exact `[PRIMITIVES]`, `[FULLNAMES]`, `[STRIP]`, `[ORDER]`, `[INTEGERS]`, `[WHITESPACE]` |
| Rabin 64-bit Fingerprint & Single-Object Encoding (`0xC3 0x01`) | Complete | Verified against official Apache Avro vectors; includes resolution support |
| Binary Datum Codec (ZigZag+LEB128, IEEE-754 LE, negative block counts) | Complete | Bounded depth + cumulative byte budget + zero-alloc `skip_datum` |
| Avro JSON Datum Codec | Complete | Union `{"type": val}` / bare `null`, ISO-8859-1 `U+0000..=U+00FF` bytes/fixed |
| Schema Resolution & Compatibility (`Full` / `Partial`) | Complete | Promotions, `string<->bytes`, projection, reordering, defaults, aliases, enums, unions, recursive types |
| Object Container File (OCF `Obj\x01`) | Complete | Multi-block, sync marker verification, metadata, schema evolution, zero-width count DoS guard |
| OCF Compression Codecs | `"null"` built-in + `service CompressionCodec` | External codecs (`deflate`/`zstd`/`snappy`) pluggable via Blood `layer` while keeping `caps: []` and zero deps |
| Serde / Proc-macro `#[derive(AvroSchema)]` & AWS Glue Header | Out of scope (Phase 2) | Blood uses dynamic `Value` API; typed derive adapters can layer cleanly on top |
| Streaming `io.Read` / `io.Write` host adapters | Out of scope (Phase 2) | Core operates purely on `[u8]` / `Vec<u8>` to remain `caps: []` and `wasm32`-ready |

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`4433604140008962326`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 38-avro Benchmark Workload (Avro 1.11 OCF Multi-Block Decode + Rabin Fingerprint + Binary Re-encode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.066 ms/call | 0.187 ms/call | **Blood 2.83× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1936 KiB | 2824 KiB | -31% |
| **Native ELF binary** (stripped release) | 404.1 KiB | 865.1 KiB | -53% |
| **Release build time** (cold) | 2.8s | 13.0s | 4.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.120 ms/call | 0.322 ms/call | **Blood 2.69× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 286.8 KiB / **103.0 KiB** | 607.4 KiB / 217.4 KiB | -53% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 178.7 KiB / **79.7 KiB** | 396.7 KiB / 160.8 KiB | -50% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=28 executed=28 passed=28 failed=0 skipped=0 refused=0` (0.99s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.83× faster natively** (`0.066 ms` vs `0.187 ms`) and **Blood is 2.69× faster in WASM32** (-50% `Oz` gz), with `0 unsafe`, `caps: []`, -53% native ELF, and -31% Peak RSS.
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

## License & Credits

Licensed under the **Apache License, Version 2.0** (`LICENSE`).
See [`NOTICE.md`](NOTICE.md) for upstream attribution to `apache/avro-rs` (Apache-2.0) and the
Apache Software Foundation.
