# Changelog

All notable changes to `Blood-Libs/wat` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- Pure Blood (`v0.0.26`) implementation of `wat` with `caps: []`, `0 unsafe`, `0` external dependencies, compatible with native LLVM, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **WAT Lexer & Literal Decoders (`lexer.blood`, `error.blood`):**
  - Full WebAssembly `idchar` lookup table, `;;` line comments, nested `(; ... ;)` block comments with depth guard, Trojan-Source bidi character checks, quoted identifiers `$"..."`, string escapes (`\t`, `\n`, `\r`, `\"`, `\'`, `\\`, `\xx` raw bytes, `\u{hex}` UTF-8 scalars), dec/hex integers with `_` separators and signed/unsigned Wasm bounds, decimal floats, bit-exact IEEE-754 hexfloats (`0x1.8p+2`), `inf`/`-inf`, `nan`/`nan:canonical`/`nan:arithmetic`, and validated `nan:0x...` payloads.
  - Structured `WatError { line, col, byte_offset, kind, message }` diagnostics.
- **Parser, AST & Folded Desugarer (`ast.blood`, `instr.blood`, `parser.blood`):**
  - Full `(module [$id] ...)`, abbreviated top-level module fields, and `(module binary "...")`.
  - Complete WebAssembly 1.0/2.0 sections (`type`, `import`, `func`, `table`, `memory`, `global`, `export`, `start`, `elem` active/passive/declarative, `data` active/passive) including inline imports, inline exports, inline `(memory (data ...))`, and inline `(table <reftype> (elem ...))`.
  - Iterative heap-stack folded S-expression desugaring bounded by `max_depth = 128` for `(op ...)`, `(block ...)`, `(loop ...)`, and `(if ... (cond)* (then ...) (else ...)?)`.
  - Complete WebAssembly 1.0 + 2.0 instruction set (control, parametric, variable, table, memory loads/stores with `offset=`/`align=` defaults and multi-memory, bulk memory/table ops, all `i32`/`i64`/`f32`/`f64` numeric/comparison/conversion/sign-extension/saturating-truncation ops, and reference ops).
- **Name Resolver & Type Synthesizer (`resolve.blood`):**
  - HashDoS-hardened (`std.SecureMap` + SipHash-1-3) module/local namespaces, imports-before-definitions enforcement, automatic type synthesis with deduplication (for functions, imports, `call_indirect`, and multi-value blocks), explicit-vs-inline signature verification, and lexical label stack resolution with shadowing support.
- **Canonical Binary Wasm Assembler & Public Facade (`encode.blood`, `wat.blood`):**
  - Emits `\0asm\x01\x00\x00\x00`, canonical ULEB128/SLEB128 (`u32`/`u64`/`i32`/`i64`/`s33`), IEEE-754 LE floats, RLE-compressed locals, conditional `DataCount` section (`12`) before `Code` (`10`), reusing single scratch buffers across sections and function bodies.
  - Ergonomic facade: `parse_str`, `parse_str_with_max_depth`, `parse_bytes` (transparent `\0asm` passthrough), `detect`, `parse_module`, `resolve_module`, `encode_module`, and `encode_resolved`.
- **Verification (`lexer_tests.blood`, `wat_tests.blood`, `property_tests.blood`):**
  - 25 unit, upstream `wasm-tools`/`wast` vector, `@budget(max_heap_allocs: 0)` zero-alloc hot-path, and `std.Tape` property & fuzz tests.
