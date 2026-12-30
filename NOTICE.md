# Third-Party Notices and Upstream Attribution

`wit_parser` (`github:Blood-Libs/wit-parser`) is an independent port and clean implementation in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero OS/disk I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

- **Project:** `bytecodealliance/wasm-tools` — `crates/wit-parser`
- **Repository:** <https://github.com/bytecodealliance/wasm-tools>
- **Exact Commit Studied:** `484760a6912a8f8c3c76e36f2ef3dc3373abcfbe`
- **Upstream License:** `Apache-2.0 WITH LLVM-exception`
- **Original Authors / Copyright:** Bytecode Alliance and `wasm-tools` contributors
- **Modules Referenced:**
  - `crates/wit-parser/src/ast/lex.rs` (WIT lexer, Unicode bidi/deprecated/control codepoint rejection, kebab-case identifier rules, string literal escapes)
  - `crates/wit-parser/src/ast.rs` & `crates/wit-parser/src/ast/toposort.rs` (WIT recursive-descent AST grammar, SemVer parsing, Kahn's topological sort with source-order tie-breaking)
  - `crates/wit-parser/src/ast/resolve.rs` & `crates/wit-parser/src/resolve/mod.rs` (intra-package and cross-package resolution, resource handle wrapping, return-borrow rejection, world `include ... with` renaming, strong uniqueness, `@since`/`@unstable`/`@deprecated` feature gating, depth checks)
  - `crates/wit-parser/src/sizealign.rs` & `crates/wit-parser/src/abi.rs` (Canonical ABI architecture-parametric `SizeAlign`, `Alignment`, `ArchitectureSize`, `align_to_arch`, and core WebAssembly flat `WasmSignature` lowering)
  - `crates/wit-parser/src/lib.rs` & `crates/wit-parser/src/serde_.rs` (IR arena representation and JSON schema)
  - `crates/wit-parser/tests/ui/` (positive and `parse-fail` conformance test fixtures)

## Open Standards Referenced

- **WebAssembly Component Model — WIT IDL Specification:** <https://github.com/WebAssembly/component-model/blob/main/design/mvp/WIT.md>
- **WebAssembly Component Model — Canonical ABI Specification:** <https://github.com/WebAssembly/component-model/blob/main/design/mvp/CanonicalABI.md>
- **Semantic Versioning 2.0.0:** <https://semver.org/>
- **CVE-2021-42574 (Trojan Source — Unicode Bidirectional Override/Isolate Protection)**

## Notice

This Blood package is an independent implementation licensed under the Apache License, Version 2.0 (see `LICENSE`). It is not affiliated with or endorsed by the Bytecode Alliance or the W3C WebAssembly Community Group.
