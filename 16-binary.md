# 16 — Native binary format

A .bin is a flat byte image containing native instructions and initialized data. It has no mandatory VM bytecode, interpreter, OS executable header, or embedded universal architecture container.

## Layout and loading

The Alpha linker lays out startup/entry code first when practical, then remaining code, read-only data, writable initialized data if applicable, and reserved external binding slots. It resolves all static relocations at the specified base. Zero-filled storage, if emitted, is represented explicitly as bytes in the image. No hidden BSS initialization routine is added.

The selected entry may not be byte zero; the optional map/manifest records its offset, load base, length, target, ABI and required CPU features. The image alone does not carry this metadata. The provider must load it at the matching address and call the recorded symbol/offset in the specified CPU mode.

## Proposed initial ABI: nsharp64-v0

For x86_64-none in 64-bit mode, scalar integer/pointer arguments and results follow the usual System V AMD64 integer register order: RDI, RSI, RDX, RCX, R8, R9; scalar return in RAX. Remaining scalar arguments use 8-byte stack slots. Callee-preserved registers: RBX, RBP, R12–R15, RSP. The caller aligns RSP to 16 bytes before CALL. No red zone. A str expands to pointer and length as two scalar slots; scalar slots are assigned left-to-right, then spill to the stack in right-to-left order. No floating-point, vector or aggregate ABI is standardized in the first compiler milestone.

This is a custom draft scalar subset, not a claim of full SysV interoperability. Foreign functions require ABI verification or explicit adapters. Native symbol names match qualified export paths, escaped according to a future object backend's deterministic symbol mapping.

## External libraries

An external import cannot resolve itself after the compiler has exited. The proposed Alpha model uses linker-allocated function-address slots with indirect calls. Explicit provider configuration identifies each excluded package and the compatible provider contract. A native loader/kernel, supplied by the developer, obtains compatible addresses and fills the slots before entering the program.

The compiler emits binding requirements (symbol, package/version, ABI, slot offset) in a sidecar manifest when external calls are used; a manifest is mandatory for this provider mode. All required slots must be resolved to valid callable addresses before invoking the entry point. A provider must refuse launch if resolution fails. No default dynamic loader, filesystem lookup, or PhobOS API is implicit.

An integrated driver package, by contrast, has its code linked directly and needs no external slot for its statically resolved functions. It may still require appropriate hardware.

## Bootability

A raw image is not inherently a boot sector, UEFI application, Linux ELF or Windows PE. A platform-specific loader or startup image is a separate choice. Optional packaging tools can build those containers while retaining the language's freestanding compilation model.
