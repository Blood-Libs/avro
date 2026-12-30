# `avro` — Pure Blood Apache Avro 1.11 Library

[![BloodPkg](https://bloodpkg.org/badge/blood-libs/avro.svg)](https://bloodpkg.org/pkg/blood-libs/avro/)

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

## License & Credits

Licensed under the **Apache License, Version 2.0** (`LICENSE`).
See [`NOTICE.md`](NOTICE.md) for upstream attribution to `apache/avro-rs` (Apache-2.0) and the
Apache Software Foundation.
