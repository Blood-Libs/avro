# Third-Party Notices and Attribution

This package (`avro`) is an independent, clean-room implementation of the **Apache Avro 1.11
Specification** written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero I/O, zero
external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding
`wasm32-unknown-unknown`).

## Upstream Reference Studied

### `apache/avro-rs`
- **Repository:** <https://github.com/apache/avro-rs>
- **Commit studied:** `e3260e9bc45974e2470f0980a6d79af7c8f8348e`
- **Original License:** Apache-2.0
- **Original Copyright & NOTICE:**
  - Apache Avro — Copyright 2010-2025 The Apache Software Foundation (<https://www.apache.org/>)
  - The initial implementation of the Apache Avro Rust SDK was developed by Flavien Raynaud
    (<https://github.com/flavray/avro-rs>) and donated to the Apache Avro project in 2020.

Schema validation rules, Parsing Canonical Form (PCF) normalization, 64-bit Rabin fingerprint
test vectors, Single-Object Encoding headers, ZigZag/LEB128 datum framing, schema evolution and
compatibility semantics, Object Container File (OCF) block framing and zero-width count DoS
guards, and conformance test cases were studied from `apache/avro-rs` and re-implemented
idiomatically in pure Blood using a flat-arena `SchemaSet` architecture.

## Specifications Implemented Clean-Room

- **Apache Avro 1.11.x Specification** (<https://avro.apache.org/docs/1.11.1/specification/>):
  - Primitive, complex, and named schemas (`record`, `enum`, `array`, `map`, `union`, `fixed`)
  - Names, namespaces, enclosing namespace inheritance, leading-dot null namespaces, and aliases
  - Logical Types (`decimal`, `uuid`, `date`, `time-millis`, `time-micros`, `timestamp-millis`,
    `timestamp-micros`, `local-timestamp-millis`, `local-timestamp-micros`, `duration`)
  - Parsing Canonical Form (PCF) and 64-bit Rabin fingerprint (`CRC-64-AVRO`, `0xc15d213aa4d7a795`)
  - Single-Object Encoding (`0xC3 0x01` + 8-byte LE Rabin fingerprint + binary datum)
  - Binary Encoding (ZigZag + LEB128 varints, IEEE-754 LE floats, multi-block arrays/maps with
    positive and negative block counts + byte-size prefixes)
  - JSON Encoding (unions with `{"type": val}` wrappers, ISO-8859-1 `U+0000..=U+00FF` bytes/fixed)
  - Schema Resolution (promotions, field reordering/projection/defaults, aliases, enum defaults,
    union resolution, recursive schemas)
  - Object Container Files (`Obj\x01`, metadata map, 16-byte sync markers, multi-block framing,
    built-in `"null"` codec + pluggable `service CompressionCodec`)
