# Third-Party Notices and Attribution

This package (`wat`) is an independent, clean-room implementation in pure Blood `v0.0.26`
(`caps: []`, zero `unsafe`, zero I/O, zero external dependencies, compatible with native LLVM,
the Blood BIR VM, and freestanding `wasm32-unknown-unknown`) of a WebAssembly Text Format (`.wat`)
lexer, parser, folded S-expression desugarer, name resolver, and WebAssembly 1.0/2.0 `.wasm`
binary assembler.

## Upstream Reference Studied

### `bytecodealliance/wasm-tools` (`crates/wat`, `crates/wast`, `crates/wasm-encoder`)
- **Repository:** <https://github.com/bytecodealliance/wasm-tools>
- **Commit studied:** `484760a6912a8f8c3c76e36f2ef3dc3373abcfbe`
- **Original License:** `Apache-2.0 WITH LLVM-exception` (and `Apache-2.0 OR MIT`)
- **Original Authors / Copyright:** Bytecode Alliance contributors, Alex Crichton

The WebAssembly Text Format lexical rules (`idchar`, nested block comments, Trojan-Source bidi
checks, string/Unicode escapes, hexfloat bit-exact rounding, NaN payload bounds), iterative
folded S-expression desugaring (`(op ...)`, `(block ...)`, `(loop ...)`, `(if ... (then ...) (else ...))`),
four-phase de-inlining / type-deduplication / name-resolution pipeline, `parse_bytes` binary
passthrough & `Detect` API, canonical WebAssembly 1.0/2.0 binary section/instruction encodings,
and negative parse-fail vectors were studied from `bytecodealliance/wasm-tools` and implemented
idiomatically from scratch in pure Blood.

## Standards Implemented

- **WebAssembly Core Specification 1.0 (MVP) & 2.0** (Text Format & Binary Format)
- **IEEE 754-2008** binary32 (`f32`) and binary64 (`f64`) hexfloat & special-value encodings
- **LEB128** canonical unsigned (`u32`/`u64`) and signed (`i32`/`i64`/`s33`) encodings
