# 10 — Memory management

N# has no default heap, garbage collector, ownership system or memory manager.

## Storage

| Region | Purpose |
|---|---|
| Registers | Temporary values selected by compiler |
| Stack | Function call frames and local storage |
| Static image | Code, literal bytes and immutable constants |
| External memory | Hardware buffers, heap pages and shared regions explicitly provided by developer |

The calling environment must establish a usable stack. Stack allocation and calls are language mechanisms, not a heap allocator. There is no implicit stack guard, exception handler or stack growth service.

## Layout

An integer occupies its specified width in bytes; alignment equals size, capped at native pointer size. Pointer size and alignment follow the target. bool occupies one byte. str comprises pointer then usize. An array uses contiguous elements. Struct fields appear in declaration order, padded to member alignment; trailing padding rounds total size up to maximal field alignment. No implicit pointer fields or headers.

The compiler exposes `sizeof[Type]` and `alignof[Type]` as compile-time usize expressions. Fixed arrays use compile-time length and must fit target addressability.

## Allocation

A project may import an allocator from an .ill library, but the library owns its contract for initialization, alignment, failure and deallocation. A built-in `new` operator is not defined. Local arrays and struct values have automatic storage subject to their scope lifetime.

It is a programmer error to access memory after its lifetime, write immutable data, or access an unmapped address. Raw access has no guaranteed bounds or lifetime checking. The compiler must not promise isolation that hardware has not established.
