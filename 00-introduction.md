# 00 — Introduction

N# is a proposed language for native system software, embedded firmware, kernels, drivers and applications whose execution environment is chosen by their authors.

Its defining goal is **no compulsory execution environment**. The language does not provide an operating system, VM, preinstalled runtime or fixed standard library. Programs may run directly on hardware or use an intentionally imported kernel interface. One program could link its own graphics driver and allocator, while another uses equivalent interfaces provided by PhobOS.

```text
#link main.link

class Main (
    fn main[] (
        println["Hello, World!"]
    )
)
```

This example needs a library that exports `println`. Printing is not an intrinsic language feature. See [getting started](02-getting-started.md).

## Compile once, run anywhere

This phrase expresses the design goal of self-contained native programs and independence from mandatory software layers. A flat image is still produced for a particular CPU instruction set, ABI and hardware contract. It is not universal machine code. Recompile the same source for another compatible target.

## Alpha status

The syntax concepts and dependency rules described in the original project discussion are the basis of this document. Detailed semantics, ABI, CLI and packaging are draft conventions selected to make the specification implementable. They are not claims about an existing compiler.
