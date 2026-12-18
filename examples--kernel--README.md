# Kernel entry sketch

Supply platform.ill exporting platform.initializePlatform() -> void and platform.idle() -> void, and memory.ill exporting memory.initializeMemory() -> void. The selected libraries' actual implementations define their initialization requirements. The native boot environment must initialize CPU state and stack first.

```sh
nsc build entry.n --target x86_64-none --abi nsharp64-v0 --entry Kernel.main --base 0x100000 --output kernel.bin
```

This is not a bootable kernel. The loader, memory map, hardware initialization and libraries are not implemented here.
