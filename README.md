# `wat` — WebAssembly Text Format (`.wat`) Parser & `.wasm` Assembler for Blood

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

## License & Attribution

Licensed under **Apache-2.0** (see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md)).
Independent clean-room Blood implementation referencing `bytecodealliance/wasm-tools` (`484760a6912a8f8c3c76e36f2ef3dc3373abcfbe`).
