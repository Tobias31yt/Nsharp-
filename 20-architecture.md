# 20 — Architecture support

N# source is intended to be portable where target-specific contracts can be replaced. The emitted machine code is not architecture-independent.

| Target identifier | Status in design | Address-width model |
|---|---|---|
| x86_64-none | First proposed backend | 64-bit pointers |
| i686-none | Later candidate | 32-bit pointers |
| aarch64-none | Later candidate | 64-bit pointers |
| riscv64-none | Later candidate | 64-bit pointers |
| axiom-a1-none | Future experimental target | Depends on final Vantekk Axiom A1 ISA |

No target listed is implemented by this documentation package. The custom Axiom target is a candidate, not an assertion that the ISA or hardware is finished.

## Target contract

A complete backend defines ISA, pointer width, endianness, integer alignment, calling convention, object format, relocations and available machine operations. The linker validates that every native library matches the selected target and ABI.

Portable packages should prefer fixed-width integers for persistent formats and usize for addresses or lengths. Do not assume that sizeof[usize] equals eight on all targets.

## Compile once, run anywhere

A particular .bin can be reused on devices that satisfy the same instruction set requirements, ABI, address map, privilege requirements and hardware/provider contracts. Different architectures require recompilation or separately packaged binaries. A multi-architecture bundle with a selecting loader is a possible future distribution format, not a change to the meaning of .bin.
