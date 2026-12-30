# `wit_parser`

Pure Blood `v0.0.26` implementation of the WebAssembly Component Model **WIT IDL** parser, multi-package semantic resolver, Canonical ABI size/alignment & signature engine, canonical WIT pretty-printer, and JSON serializer.

- **100% Pure (`caps: []`):** Zero host capabilities, zero `unsafe`, zero `extern service`, zero OS/filesystem I/O (everything operates in memory over `str` and virtual file lists `Vec<(str, str)>`).
- **Zero External Dependencies:** Built strictly on Blood `std` (including HashDoS-resistant `std.SecureMap` and streaming `std.json.Writer`).
- **Portable:** Compatible with native LLVM targets, the Blood BIR VM (`--engine vm`), and freestanding `wasm32-unknown-unknown`.

## Installation

Add `wit_parser` to your `package.blood`:

```blood
Package {
    name: "my_app"
    deps: [
        Dep {
            name: "wit_parser"
            source: .Git { url: "https://github.com/Blood-Libs/wit-parser.git", tag: "v0.1.0" }
            caps: []
        }
    ]
}
```

## Quick Start

### Parse, Resolve, Compute Canonical ABI Layout, Print, and Export JSON

```blood
namespace my_app

pub fn inspect_wit() -> str fails { wit_parser.WitError } {
    let src: str = """
package demo:math@0.1.0;

interface calc {
    record point {
        x: f64,
        y: f64,
        label: string,
    }
    distance: func(a: point, b: point) -> f64;
}

world service {
    export calc;
}
"""
    // 1. Parse and semantically resolve into flat arenas
    let r: wit_parser.Resolve = wit_parser.parse_str(src)?

    // 2. Compute Canonical ABI size, alignment, and field offsets (wasm32 & wasm64)
    let sa: wit_parser.SizeAlign = wit_parser.SizeAlign.from_resolve(r, .Some(wit_parser.WorldId { index: 0u64 }))?
    let pkg_id: wit_parser.PackageId = wit_parser.PackageId { index: 0u64 }
    let iid: wit_parser.InterfaceId = r.find_interface(pkg_id, "calc") ?? wit_parser.InterfaceId { index: 0u64 }
    let point_id: wit_parser.TypeId = r.interfaces[iid.index].types.get_cloned_str("point") ?? wit_parser.TypeId { index: 0u64 }
    let size32: u64 = sa.size_wasm32(.Id(point_id))   // 24 bytes on wasm32
    let align32: u64 = sa.align_wasm32(.Id(point_id)) // 8-byte aligned

    // 3. Round-trip canonical WIT output and RFC 8259 JSON summary
    let _canonical_wit: str = wit_parser.print_package(r, pkg_id)
    let _ = size32 + align32
    wit_parser.to_json(r)
}
```

### Multi-Package & Multi-File Resolution with Feature Gates

```blood
let r: wit_parser.Resolve = wit_parser.Resolve.new()
r.enable_feature("experimental-http")
let _io_pkg: wit_parser.PackageId = r.push_str("io.wit", io_src)?
let _app_pkg: wit_parser.PackageId = r.push_files([("types.wit", types_src), ("world.wit", world_src)])?
```

## Architecture

| File | Responsibility |
|---|---|
| `error.blood` | `Span`, `ErrorKind`, `WitError` (`line`/`col`/byte offsets/file), `MAX_DEPTH = 64`, deterministic `SecureMap` key helpers |
| `semver.blood` | Strict SemVer 2.0.0 parser, formatter, §11 precedence comparison, Component Model `compat_track()` |
| `lexer.blood` | WIT tokenizer: BOM, CRLF folding, `//`, nestable `/* ... */`, `///`, `/** ... */`, bidi/control/deprecated rejection, kebab-case & `%keyword` validation, string escapes |
| `ast.blood` | Full AST representation (`AstDocument`, `AstInterface`, `AstWorld`, `AstType`, `AstFunc`, `AstAttribute`, `Docs` normalization) |
| `parser.blood` | Recursive-descent parser for packages, nested packages, interfaces, worlds, resources, accessors, multi/named returns, and `MAX_DEPTH = 64` guards |
| `ir.blood` | Flat arena IR (`Resolve`, `Package`, `World`, `Interface`, `TypeDef`, `Function`, `SourceMap`, `UnresolvedPackage`, `UnresolvedPackageGroup`) |
| `resolve.blood` | Kahn's toposort with cycle detection, cross-interface/cross-package `use`, world `include ... with` renaming, implicit `own<R>`, return-borrow checks, strong kebab uniqueness, `@unstable` gating |
| `abi.blood` | Canonical ABI `SizeAlign`, `Alignment`, `ArchitectureSize`, `align_to_arch`, `field_offsets`, `payload_offset`, `discriminant_size`, and core Wasm `WasmSignature` lowering |
| `printer.blood` | Idempotent canonical WIT pretty-printer (`print_package`, `print_resolve`) and `std.json.Writer` JSON serializer (`to_json`) |

## Parity vs Upstream (`bytecodealliance/wasm-tools` `wit-parser`)

Reference commit: `484760a6912a8f8c3c76e36f2ef3dc3373abcfbe`.

| Feature Area | Status | Notes |
|---|---|---|
| WIT Lexer & Unicode Bidi/Control/Deprecated Guards | Complete | Rejects CVE-2021-42574 bidi overrides/isolates, deprecated & control codepoints; `MAX_DEPTH = 64` on nested block comments |
| Kebab-case & `%keyword` Identifiers + Strong Uniqueness | Complete | Exact case-folding collision detection across fields, cases, flags, params, interfaces, and worlds |
| SemVer 2.0.0 & Gate Attributes (`@since`, `@unstable`, `@deprecated`, `@external-id`) | Complete | Full validation & `Resolve.features` / `all_features` gating |
| Full WIT Type System (`record`, `variant`, `enum`, `flags`, `tuple`, `list`, `list<T,N>`, `map`, `option`, `result`, `future`, `stream`, `own`, `borrow`, `resource`, `error-context`) | Complete | Includes out-of-order type definitions, `<= 32` flags, non-empty checks, valid map keys, implicit `own<R>` wrapping |
| Functions (`func`, `async func`, `constructor`, `static`, methods, `get`/`set` accessors, named/multi-returns) | Complete | Validates implicit `self: borrow<R>`, constructor `result<R, E?>`, setter-has-getter, and forbids returning `borrow<R>` |
| Multi-File, Multi-Package, Nested `package { ... }`, `use`, `include ... with { ... }` | Complete | Topological sorting with cycle detection at type, interface, world, and package levels |
| Canonical ABI `SizeAlign` & `WasmSignature` Flattening | Complete | Exact wasm32/wasm64 `ArchitectureSize` & `align_to_arch` parity, `borrow_is_rep`, overflow checks, core Wasm lowering |
| Canonical WIT Pretty-Printer & JSON Output | Complete | Idempotent `parse -> resolve -> print -> parse -> resolve` round-trip and RFC 8259 `to_json` |
| Binary Component Model `.wasm` Decoding (`decoding.rs`) | Out of Scope (Phase 2) | Textual WIT IDL only; binary WebAssembly component decoding requires a binary Wasm decoder |
| Filesystem Directory Loader (`fs.rs` / `push_dir`) | Intentionally Omitted | Core package is strictly `caps: []` with zero OS/disk I/O; callers supply in-memory `Vec<(str, str)>` virtual files |
| `Resolve.merge_worlds` / `importize` / `exportize` / `generate_nominal_type_ids` | Phase 2 | World graph transformation passes not yet ported |

## Verification

Run the standard Blood `v0.0.26` gates:

```sh
blood check
blood test --engine vm
blood lint
```

## License & Credits

Licensed under the **Apache License, Version 2.0** (`LICENSE`).
See [`NOTICE.md`](NOTICE.md) for upstream `bytecodealliance/wasm-tools` (`crates/wit-parser`, commit `484760a6912a8f8c3c76e36f2ef3dc3373abcfbe`) attribution and specification references.
