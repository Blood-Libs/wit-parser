# Changelog

All notable changes to `wit_parser` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **Diagnostics & SemVer (`error.blood`, `semver.blood`):**
  - Structured `WitError { kind, message, line, col, byte_start, byte_end, file }` with 1-based line/column computation across virtual `SourceMap` buffers and `MAX_DEPTH = 64` guard.
  - Full SemVer 2.0.0 parser, formatter, §11 precedence comparator, and Component Model `compat_track()` helper.
- **WIT Lexer (`lexer.blood`):**
  - Complete WIT IDL tokenizer: UTF-8 BOM skipping, CRLF folding, line comments (`//`), nestable block comments (`/* ... */`, guarded by `MAX_DEPTH = 64`), doc comments (`///`, `/** ... */`), strict kebab-case identifier validation, `%keyword` explicit escapes, string literals (`\"`, `\n`, `\t`, `\u{...}`, `\XX`), integers, and all 44 WIT keywords.
  - Rejects all Unicode bidirectional override/isolate codepoints (CVE-2021-42574), deprecated Unicode codepoints, and non-whitespace C0/C1 control characters.
- **WIT AST & Recursive-Descent Parser (`ast.blood`, `parser.blood`):**
  - Parses standalone `package ns:name[@semver];`, top-level nested `package ns:name[@ver] { ... }`, `interface`, `world`, top-level and scoped `use`, `include ... with { ... }`, `type`, `record`, `variant`, `enum`, `flags`, `resource` (`constructor`, `static`, methods, `get`/`set` accessors), `async func`, single and named/multi-return `-> (a: T, b: U)`, all generic types (`list<T>`, `list<T, N>`, `map<K, V>`, `option<T>`, `result<T, E>` / `result<T>` / `result<_, E>` / `result`, `tuple<...>`, `own<R>`, `borrow<R>`, `future<T?>`, `stream<T?>`, `error-context`), and `@since` / `@unstable` / `@deprecated` / `@external-id` gates.
- **Resolved IR & Semantic Validator (`ir.blood`, `resolve.blood`):**
  - Flat arena `Resolve` (`types`, `interfaces`, `worlds`, `packages`) with HashDoS-resistant `std.SecureMap` (`caps: []`) O(1) lookups.
  - Multi-file (`parse_package` / `Resolve.push_files`) and multi-package (`Resolve.push_str` / `Resolve.push_group` / `parse_str`) resolution in pure memory.
  - Full validation: topological sorting & cycle detection across types/interfaces/worlds/packages, cross-interface & cross-package `use`, world `include` expansion with `with { old as new }` renaming and shadowing detection, implicit `own<R>` wrapping, return-borrow rejection, strong kebab-case uniqueness, accessor `get`/`set` pairing, `<= 32` flags, non-empty aggregates, valid map keys, `@unstable` feature gating, and resolved type depth `<= 64`.
- **Canonical ABI Size/Align & Core Wasm Flattening (`abi.blood`):**
  - Architecture-parametric `SizeAlign`, `Alignment`, `ArchitectureSize`, `align_to_arch`, `field_offsets`, `record_field_offsets`, `payload_offset`, `discriminant_size`, `borrow_is_rep` handling, and fixed-length list overflow protection (`AbiOverflow`).
  - Core WebAssembly `WasmSignature` flattening (`Resolve.wasm_signature`) covering direct/indirect params, `retptr`, async variants, and variant type unification (`join_wasm_type`).
- **Canonical WIT Pretty-Printer & JSON Summary (`printer.blood`):**
  - Lossless, idempotent canonical WIT pretty-printing (`print_package`, `print_resolve`) with automatic `%keyword` escaping and multi-package nested printing.
  - Compact RFC 8259 JSON summary serialization (`to_json`) built directly over `std.json.Writer`.
- **Verification Suite:** 33 Blood tests covering lexer security, SemVer, real WASI (`wasi:clocks`, `wasi:io`, `wasi:http`, `wasi:filesystem`), upstream `wit-parser` positive & `parse-fail` fixtures, exact `sizealign.rs` layout vectors, Canonical ABI flattening, JSON cursor checks, and `std.Tape` round-trip & trap-free fuzzing.
