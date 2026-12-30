# Changelog

All notable changes to `avro` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **Flat-Arena Schema Parser & Validator (`schema.blood`):**
  - `SchemaSet` flat-arena representation (`nodes: Vec<SchemaNode>`, `root: u32`, HashDoS-safe
    `names: std.SecureMap<str, u32>`) supporting direct `u32` self-recursive and mutually
    recursive references without tree cloning or `Ref` indirection.
  - Full Avro 1.11 schema parsing (`SchemaSet.parse`, `parse_bytes`, `parse_with_depth`,
    `parse_list` for cross-referencing schemas in any order), namespace inheritance, explicit
    `""` / leading-dot null namespaces, aliases, field `order`, and default value validation.
  - All Avro 1.11 primitive, complex, and logical types (`decimal`, `uuid`, `date`, `time-millis`,
    `time-micros`, `timestamp-millis`, `timestamp-micros`, `local-timestamp-millis`,
    `local-timestamp-micros`, `duration`) with spec-compliant fallback to underlying types for
    invalid/unknown logical types.
  - Exact Parsing Canonical Form (`canonical_form`) and full JSON schema serializer
    (`to_json_schema`).
- **Dynamic Value Model & Validator (`value.blood`):**
  - `Value` enum covering all 14 Avro data types, strict `validate_value`, bitwise `value_bit_eq`,
    and logical type helpers (`Duration`, `decimal_max_precision_for_fixed`,
    `decimal_to_fixed_bytes`, `is_valid_uuid_str`).
- **Binary Datum Codec (`binary.blood`):**
  - ZigZag + LEB128 varint codecs (`i32` max 5 bytes, `i64` max 10 bytes), single-buffer
    pre-allocated `encode` / `encode_into`, bounded `decode` / `decode_with_options` /
    `decode_prefix` with configurable `max_depth` and cumulative `max_allocation_bytes`.
  - Multi-block arrays and maps supporting both positive counts and negative block counts with
    byte-size prefixes, plus zero-allocation wire-level `skip_datum` (O(1) jump on negative blocks).
- **JSON Datum Codec (`json_codec.blood`):**
  - `to_json` and `from_json` implementing Avro 1.11 JSON encoding (union `{"type": val}`
    wrappers, bare `null`, and ISO-8859-1 `U+0000..=U+00FF` codepoint mapping for `bytes`/`fixed`).
- **64-bit Rabin Fingerprint & Single-Object Encoding (`rabin.blood`):**
  - Precomputed 256-entry `const` LUT for polynomial `0xc15d213aa4d7a795`, verified against
    official Apache Avro test vectors, plus `0xC3 0x01` Single-Object Encoding & resolution.
- **Schema Resolution & Compatibility (`resolve.blood`):**
  - Wire-level `decode_with_resolution` and co-inductive cycle-safe `check_compatibility` /
    `can_read` / `mutual_read` implementing Avro 1.11 promotions, record projection/reordering,
    defaults, field & type aliases, enum defaults, and union resolution.
- **Object Container File (`ocf.blood`):**
  - `OcfWriter` and `OcfReader` for `Obj\x01` multi-block files with explicit deterministic
    16-byte sync markers, custom user metadata, schema evolution on read, zero-width count DoS
    protection, built-in `"null"` codec, and pluggable `service CompressionCodec` (`NullCodec`
    layer included).
- **Test Suite:** 28 test declarations (including official Avro Rabin/ZigZag/schema/resolution
  vectors, `@budget(max_heap_allocs: 0)` proofs, and `std.Tape` property/fuzz tests).
