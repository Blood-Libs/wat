# `wat` — WebAssembly Text Format (`.wat`) Parser & `.wasm` Assembler for Blood

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/wat/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/wat/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/wat@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/wat/](https://blood-libs.github.io/wat/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.658 ms | 1.504 ms | **Blood 2.29× faster** |
| WASM32 `Oz` gz | 85.7 KiB | 139.3 KiB | -39% |
| Native ELF / RSS | 435.1 KiB / 2184 KiB | 1022.9 KiB / 2720 KiB | -57% ELF |
| LLVM Tests | 25/25 passed (1.19s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure-Blood (`v0.0.26`) WebAssembly 1.0/2.0 Text Format (`.wat`) lexer, parser, iterative folded S-expression desugarer, lexical/module name resolver, and canonical `.wasm` binary assembler.

- **Zero capabilities (`caps: []`)**, **0 `unsafe`**, **0 external dependencies** (only Blood `std`)
- Compatible with **native LLVM**, the **Blood BIR VM**, and **freestanding `wasm32-unknown-unknown`**
- **HashDoS-hardened** identifier and signature tables (`std.SecureMap` + SipHash-1-3)
- **Iterative heap-stack expression desugaring** with configurable `max_depth` (default `128`) to prevent stack overflow on deeply nested S-expressions
- **Single-buffer section & function-body encoding** without wasted intermediate allocations

## Installation

```sh
blood pkg add github:Blood-Libs/wat@v0.1.0
```

## Quick Start

```blood
namespace demo

pub fn build_add_wasm() -> Vec<u8> fails { wat.WatError } {
    let src: str = r#"
        (module
            (func (export "add") (param $a i32) (param $b i32) (result i32)
                (i32.add (local.get $a) (local.get $b))
            )
        )
    "#
    wat.parse_str(src)?
}

pub fn load_wat_or_wasm(input: [u8]) -> Vec<u8> fails { wat.WatError } {
    // Transparently passes through binary modules starting with `\0asm`,
    // otherwise validates UTF-8 and assembles WAT into `.wasm` bytes.
    wat.parse_bytes(input)?
}

pub fn inspect_ast(src: str) -> wat.Module fails { wat.WatError } {
    let m: wat.Module = wat.parse_module(src)?
    wat.resolve_module(mut m)?
    m
}
```

## Public API

| Function / Type | Description |
|---|---|
| `wat.parse_str(wat_src: str) -> Vec<u8> fails { WatError }` | Parse WAT text and emit canonical WebAssembly `.wasm` bytes. |
| `wat.parse_str_with_max_depth(wat_src: str, max_depth: u64) -> Vec<u8> fails { WatError }` | Same as `parse_str` with an explicit nesting-depth limit. |
| `wat.parse_bytes(wat_or_wasm: [u8]) -> Vec<u8> fails { WatError }` | Passthrough verbatim if input begins with `\0asm`, else UTF-8 validate & assemble WAT. |
| `wat.detect(bytes: [u8]) -> Detect` | Classify raw bytes as `Detect.WasmBinary`, `Detect.WasmText`, or `Detect.Unknown`. |
| `wat.parse_module(wat_src: str) -> Module fails { WatError }` | Parse WAT text into an inspectable unresolved `Module` AST. |
| `wat.resolve_module(mut module: Module) fails { WatError }` | De-inline imports/exports/data/elem, synthesize & deduplicate types, and resolve all `$id` names and lexical labels. |
| `wat.encode_module(module: Module) -> Vec<u8> fails { WatError }` | Resolve and assemble a `Module` AST into `.wasm` binary bytes. |
| `wat.encode_resolved(module: Module) -> Vec<u8> fails { WatError }` | Encode an already-resolved `Module` into `.wasm` binary bytes. |
| `wat.WatError` | Structured diagnostic with 1-based `line`, `col`, `byte_offset`, `kind: WatErrorKind`, and `message`. |

## Architecture Pipeline

1. **Lexer (`lexer.blood`):** Full byte-level WAT tokenizer over `[u8]` (`IDCHAR_LUT`, `;;` line comments, nested `(; ... ;)` block comments, Trojan-Source bidi character rejection, raw byte `\xx` & Unicode `\u{...}` string escapes, dec/hex integers with `_`, decimal floats, bit-exact IEEE-754 hexfloats `0x1.8p+2`, `inf`/`-inf`/`nan`/`nan:canonical`/`nan:arithmetic`/`nan:0x...`).
2. **Parser & Folded Desugarer (`parser.blood`, `ast.blood`, `instr.blood`):** Full `(module [$id] ...)` + abbreviated module fields + `(module binary "...")`, plus iterative non-recursive folded S-expression desugaring for `(op args...)`, `(block ...)`, `(loop ...)`, and `(if ... (cond)* (then ...) (else ...)?)`.
3. **Name & Type Resolver (`resolve.blood`):** De-inlines `(export ...)`, `(import ...)`, `(memory (data ...))`, and `(table <reftype> (elem ...))`, enforces WebAssembly's import-before-definition rule, synthesizes and deduplicates inline function/multi-value block signatures into the `type` section, validates explicit `(type idx)` + inline signature matches, and resolves all module/local/lexical-label namespaces.
4. **Binary Wasm Assembler (`encode.blood`):** Emits `\0asm\x01\x00\x00\x00`, canonical ULEB128/SLEB128 (`u32`/`u64`/`i32`/`i64`/`s33`), IEEE-754 LE `f32`/`f64`, RLE-compressed locals, conditional `DataCount` section (ID `12`) before `Code` (ID `10`), and omits empty sections in strict WebAssembly 1.0/2.0 canonical order (`1..9, 12, 10, 11`).

## Parity & Coverage vs Upstream (`bytecodealliance/wasm-tools`)

| Feature Area | Status | Notes |
|---|---|---|
| WAT Lexer (`idchar`, comments, strings, `\xx`, `\u{...}`, bidi check) | Complete | Nested `(; (; ;) ;)`, quoted identifiers `$"..."`, Trojan-Source checks |
| Integers & IEEE-754 Floats (dec, hexfloat, `inf`, `nan`, `nan:0x...`) | Complete | Exact ties-to-even hexfloat encoder + `nan:canonical`/`nan:arithmetic` + payload bounds |
| Module forms (`(module ...)`, abbreviated fields, `(module binary ...)`) | Complete | Includes `parse_bytes` `\0asm` passthrough and `detect()` |
| WebAssembly 1.0/2.0 Sections (`type`, `import`, `func`, `table`, `memory`, `global`, `export`, `start`, `elem`, `data`, `datacount`) | Complete | Inline imports/exports/data/elem, passive/declarative segments, multi-memory, `i64` limits |
| Folded S-expression Desugaring & Lexical Labels | Complete | Iterative stack (`max_depth` bounded), `(if (cond) (then ...) (else ...))`, label shadowing, `br_table` |
| WebAssembly 1.0 + 2.0 Instruction Set | Complete | Control, parametric (`select` + typed `select`), locals/globals, table & bulk memory, all `i32`/`i64`/`f32`/`f64` numeric/conversion/sign-ext/trunc-sat, `ref.null`/`is_null`/`func` |
| Name Resolution & Type Synthesis/Deduplication | Complete | Imports-first ordering, `TypeMismatch` check, `DuplicateIdentifier` / `UnknownIdentifier` / `LabelMismatch` |
| Post-2.0 Proposals (Component Model, SIMD128, GC structs/arrays, Exception Handling, Atomics, DWARF, Custom `@annotations`) | Out of Scope (v0.1) | Focused on core WebAssembly 1.0 + 2.0 modules; planned for future minor releases |
| File I/O (`parse_file`) | Out of Scope (Core) | Core package is strictly `caps: []`; callers read files via `std.sys.Fs` and pass bytes to `wat.parse_bytes` |

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`4337086701099516107`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 63-wat Benchmark Workload (WebAssembly 1.0/2.0 Text Format `.wat` -> Canonical `.wasm` Binary)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.658 ms/call | 1.504 ms/call | **Blood 2.29× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2184 KiB | 2720 KiB | -20% |
| **Native ELF binary** (stripped release) | 435.1 KiB | 1022.9 KiB | -57% |
| **Release build time** (cold) | 3.7s | 10.8s | 2.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.355 ms/call | 2.006 ms/call | **Blood 1.48× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 367.2 KiB / **113.5 KiB** | 623.5 KiB / 169.4 KiB | -33% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 220.5 KiB / **85.7 KiB** | 369.3 KiB / 139.3 KiB | -39% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=25 executed=25 passed=25 failed=0 skipped=0 refused=0` (1.19s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.29× faster natively** (`0.658 ms` vs `1.504 ms`) and **Blood is 1.48× faster in WASM32** (-39% `Oz` gz), with `0 unsafe`, `caps: []`, -57% native ELF, and -20% Peak RSS.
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

## License & Attribution

Licensed under **Apache-2.0** (see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md)).
Independent clean-room Blood implementation referencing `bytecodealliance/wasm-tools` (`484760a6912a8f8c3c76e36f2ef3dc3373abcfbe`).
