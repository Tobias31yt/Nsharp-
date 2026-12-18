# 21 — Kernel development

A kernel is an application of the language, not part of N# itself.

## Example project organization

```text
kernel/
    entry.n
    scheduler.n
    kernel.link
    boot.ill
    platform.ill
    memory.ill
```

The .ill packages are illustrative and must be implemented independently.

A real freestanding kernel needs a defined boot protocol, early CPU setup, stack, memory map, interrupt handling, device discovery and chosen memory services. Many systems need firmware-specific handoff and low-level initialization implemented in assembly/native objects. N# is intended to let the developer supply those components rather than prescribing them.

```text
#link kernel.link

class Kernel (
    fn main[] (
        initializePlatform[]
        initializeMemory[]
        while true (
            idle[]
        )
    )
)
```

`kernel.link`:

```text
platform.ill
memory.ill

#autoimport entry.n [import platform.initializePlatform]
#autoimport entry.n [import memory.initializeMemory]
#autoimport entry.n [import platform.idle]
```

In this example an external native bootloader must already establish a suitable CPU state and stack before calling Kernel.main. The example is an interface sketch, not a bootable kernel. The idle function imposes no particular interrupt behavior without its implementation.

## PhobOS and N#

PhobOS can become an early integration environment by defining an explicit kernel ABI, implementing matching .ill interfaces and supplying a native loader. It must not be required for independent N# targets.

A standalone N# kernel can choose an entirely different memory manager, filesystem, scheduler or driver model.
