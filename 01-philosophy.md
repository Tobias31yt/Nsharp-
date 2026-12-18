# 01 — Language philosophy

**N# provides the language. The developer provides the environment.**

## Hardware first

A program needs only the target processor and the hardware or software services it explicitly relies on. The source language has no implicit OS, kernel, garbage collector, heap, system calls, driver stack or shared runtime. This does not mean every binary is automatically bootable: loading, starting and satisfying its hardware contract remain the responsibility of the chosen environment.

## Dependencies are deliberate

A .link file lists the intended libraries. Libraries are statically included by default; their selected native implementation becomes part of the final image. An external library is an explicit exception, configured with `#compile.exclude:`. External linking requires an implementation of the chosen binding contract.

A runtime is a library, not the foundation of the language. If selected, its implementation is normally included in the resulting image. If no runtime is selected, the compiler may not silently add one.

## Responsibilities

| Language and compiler | Developer and selected libraries |
|---|---|
| Syntax, types, control flow, native code generation | Boot sequence, stack and initial hardware state |
| Symbol checking and static linking | Console output, device I/O, memory allocation |
| ABI and target diagnostics | Kernel, drivers, runtime and external library loading |
| Explicit low-level operations | Privilege management, safety checks and isolation |

## Non-goals of Alpha

No compulsory VM, universal machine code, automatic hardware discovery, automatic online package downloads, or promise that an arbitrary .bin can be booted on any device. Community packages can expand capabilities without changing the core language.
