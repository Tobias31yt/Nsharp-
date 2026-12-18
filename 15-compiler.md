# 15 — The .nsc compiler

The project uses the designation .nsc for its compiler; the proposed terminal command is nsc (nsc.exe on Windows). This is a draft interface, not an available executable. .nsc is not a source extension required by the build.

## Commands

```sh
nsc build main.n --target x86_64-none --abi nsharp64-v0 --entry Main.main --base 0x100000 --output main.bin
nsc check main.n --target x86_64-none --abi nsharp64-v0
nsc inspect math.ill
nsc pack package/ --output math.ill
```

`build` processes the given source files plus declared libraries. `check` validates syntax, names, types and package interfaces without producing an image. `inspect` describes .ill metadata without executing it. `pack` validates and creates a library archive. Multiple sources are positional arguments.

## Pipeline

1. Read source and resolve #link directives.
2. Parse .link directives, canonicalize dependency graph, and verify manifests.
3. Lex and parse N# files into an AST.
4. Inject effective imports; resolve declarations and names.
5. Type-check expressions, flow, unsafe contexts and ABI compatibility.
6. Lower to an intermediate representation and target machine instructions.
7. Emit relocatable objects, then resolve symbols and relocations.
8. Build raw .bin at the requested load base; emit optional map and metadata.

No mandatory library may be injected by code generation. If a target lacks a required machine operation, the compiler must either lower it without hidden dependencies or report that a developer-provided helper is necessary.

## Required build options

| Option | Meaning |
|---|---|
| --target | Named native target |
| --abi | Calling convention/ABI revision |
| --entry | Fully qualified entry symbol |
| --base | Fixed image load address |
| --output | Output path |
| --map | Optional symbol map file path |
| --manifest | Optional sidecar metadata path |
| --external-bindings | Optional path to explicit provider binding configuration |

The build must fail rather than assume a target's CPU mode, load address or entry call contract. Paths are resolved deterministically; the build does not reach into system library directories unless explicitly configured. Compiler backends may use an existing host-side assembler/linker without imposing a dependency on generated software.
