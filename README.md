# N# Alpha

**Native by Design.**

N# (N-Sharp) is a proposed native, hardware-oriented programming language. It gives the developer control over libraries, drivers, startup code, kernel interfaces and runtime components. PhobOS is an optional environment, not a dependency.

**Documentation revision:** Alpha Draft 0.1 · 2026-12-18

This repository is a language design and implementation blueprint, not a released compiler or library distribution. All examples describe the proposed Alpha syntax. Do not expect to compile them using an existing toolchain.

## Start here

- [Introduction](00-introduction.md)
- [Design philosophy](01-philosophy.md)
- [Getting started](02-getting-started.md)
- [Language specification](23-language-specification.md)
- [Design decisions and implementation status](decisions.md)
- [Compiler implementation roadmap](roadmap.md)
- [Diagnostics](diagnostics.md)
- [Examples](examples--README.md)

## Documentation

| Chapter | Topic |
|---|---|
| 00 | [Introduction](00-introduction.md) |
| 01 | [Language philosophy](01-philosophy.md) |
| 02 | [Getting started](02-getting-started.md) |
| 03 | [Language syntax](03-syntax.md) |
| 04 | [Data types](04-data-types.md) |
| 05 | [Variables and constants](05-variables.md) |
| 06 | [Operators](06-operators.md) |
| 07 | [Control flow](07-control-flow.md) |
| 08 | [Functions](08-functions.md) |
| 09 | [Classes and objects](09-classes.md) |
| 10 | [Memory management](10-memory.md) |
| 11 | [Pointers](11-pointers.md) |
| 12 | [Imports and dependencies](12-imports.md) |
| 13 | [The .link system](13-link.md) |
| 14 | [The .ill library format](14-ill.md) |
| 15 | [The .nsc compiler](15-compiler.md) |
| 16 | [Native binary format](16-binary.md) |
| 17 | [Hardware and drivers](17-hardware.md) |
| 18 | [Optional runtime](18-runtime.md) |
| 19 | [Multi-file projects](19-multifile.md) |
| 20 | [Architecture support](20-architecture.md) |
| 21 | [Kernel development](21-kernel.md) |
| 22 | [Examples](22-examples.md) |
| 23 | [Language specification](23-language-specification.md) |

## File extensions

| Extension / name | Purpose |
|---|---|
| `.n` | N# source code |
| `.ill` | N# library |
| `.link` | Linking and automatic import configuration |
| `.bin` | Flat native machine-code image |
| `.nsc` | Compiler designation (proposed command: `nsc`) |

The distinction between established project principles and new proposed Alpha rules is recorded in [the decision log](decisions.md).

## Offline documentation

Open `index.html` in a browser to read and search every chapter locally without a server or internet connection. The HTML viewer is self-contained. Markdown sources and example files are included in this flat archive; example filenames carry their original project name as a prefix. To run examples later, restore their original filenames in separate project directories.
