# Design decisions

This document separates the creator's established concept from choices made to complete the Alpha documentation without repeated approval prompts.

## Established project principles

- The language is named **N#**, originally P#.
- .n source, .ill library, .link configuration, .bin output and .nsc compiler designation.
- Hardware-first: no mandatory kernel, OS, VM, runtime or standard library.
- Native machine code, not bytecode.
- One .link reference per source, shareable across files.
- Libraries selected by a .link file are included by default.
- Exact auto-import spelling: `#autoimport main.n [import package.symbol]`.
- Final exclusion block: `#compile.exclude:`.
- Excluded libraries are provided at the destination instead of having their implementations embedded.
- Optional libraries and runtime are selected by developers; static inclusion is the default.
- PhobOS and custom kernels are optional.
- Original syntax: `class Main ( fn main[] ( ... ) )`.
- Multi-file projects may be compiled into one .bin.

## Proposed Alpha Draft 0.1 decisions

| ID | Choice | Reason |
|---|---|---|
| A01 | UTF-8, newline/semicolon delimiters, case-sensitive identifiers | Simple parser and familiar source workflow |
| A02 | Explicit fixed-width integer types, usize/isize, bool, void, str | Predictable native layout |
| A03 | let, var, const with typed or inferable initializers | Clear mutability and no implicit uninitialized locals |
| A04 | fn name[args] -> type (body) | Extends creator's function syntax |
| A05 | Class as named scope; structs as explicit values | Avoids implicit allocation and dispatch |
| A06 | Explicit unsafe pointer operations, no implicit bounds checks | Hardware control with visibly marked risky access |
| A07 | Wrapping integer arithmetic, explicit casts | No hidden overflow runtime |
| A08 | .ill as ZIP with JSON metadata, source and/or target-native objects | Build-time portable packages and native variants |
| A09 | nsc terminal command; required target, ABI, base, entry | No hidden OS or CPU assumptions |
| A10 | First target x86_64-none, custom scalar ABI nsharp64-v0 | Small initial backend, common hardware |
| A11 | External function slots resolved by an explicit provider, metadata sidecar | Makes compile-exclusion technically viable without a default runtime |
| A12 | Explicit source and package graphs; reject cycles and conflicting linkage | Predictable builds, easier early implementation |
| A13 | No automatic boot header, allocator, package installer or runtime | Preserves core hardware-first principle |
| A14 | Explicitly deferred advanced language features and aggregate ABI | Keeps initial implementation realistic |

## Open implementation work (no decision needed now)

The exact object symbol encoding, concrete external-binding configuration format, target intrinsics, firmware packaging, optimized IR, aggregate ABI, signatures and registry protocol remain implementation work. The roadmap prioritizes them. Changes can be documented in a later revision without changing the project's established philosophy.

## Portability clarification

“Compile once, run anywhere” cannot mean one raw instruction stream runs on every ISA. It means no mandatory VM/OS/runtime and reuse on compatible target environments; source can be rebuilt for other backends.
