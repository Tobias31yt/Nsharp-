# 11 — Pointers

Pointers represent native-width addresses.

```text
fn sample[] -> u32 (
    var number: u32 = 7
    unsafe (
        let pointer: *u32 = &number
        *pointer = 11
        return *pointer
    )
)
```

`&value` obtains the address of an addressable mutable value. `*pointer` accesses the pointed-to value. A null literal may be assigned to any pointer type. Dereferencing null, dangling, invalid or misaligned pointers is outside defined execution.

In Alpha, raw pointer operations (address-of, dereference, pointer indexing, integer/pointer casts) require an explicit `unsafe (...)` block. This marks responsibility but does not insert runtime checks. Pointer indexing scales the index by the size of its element. Arithmetic on pointers uses indexing or casts, not implicit pointer addition. Pointer-to-pointer conversions require explicit casts and valid alignment/use.

```text
unsafe (
    let buffer: *u8 = 0x100000 as *u8
    buffer[0] = 0x2A
)
```

The address is illustrative; it may be invalid on actual hardware. Do not write to arbitrary memory without a known memory map. Normal pointer loads/stores are not sufficient for MMIO or atomic synchronization; use selected driver intrinsics described in [hardware](17-hardware.md).
