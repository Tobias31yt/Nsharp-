# 04 — Data types

Alpha has explicit static types. It never boxes primitives or allocates objects implicitly.

| Type | Meaning |
|---|---|
| `i8 i16 i32 i64` | Signed two's-complement integers |
| `u8 u16 u32 u64` | Unsigned integers |
| `isize usize` | Signed / unsigned pointer-width integer |
| `bool` | Boolean (false = 0, true = 1; one byte in memory) |
| `void` | No returned value; not a storage type |
| `str` | Immutable UTF-8 byte view, consisting of a pointer and a byte length |
| `*T` | Raw pointer to T |
| `[T; N]` | Fixed-size array of N elements, stored inline |
| User-defined struct | Value with declared fields |

Floating-point types and SIMD are deferred until the target ABI defines their calling conventions. There are deliberately no built-in managed strings or dynamic arrays. A library may supply them.

## Literals and conversions

```text
let count: u32 = 100
let address: usize = 0x100000
let flags: u8 = 0b00001111
let enabled: bool = true
let message: str = "Hello"
let widened: u64 = count as u64
```

Decimal, hexadecimal (0x), binary (0b) and escaped string literals are supported. Integer literals must fit their inferred or declared type. Without an expected type, an integer literal defaults to i32; otherwise it is contextual. No implicit narrowing or mixing signed/unsigned operands. Explicit integer casts truncate on narrowing, sign-extend signed sources on widening and zero-extend unsigned sources.

A string literal is static immutable data. Its byte length excludes any optional sentinel; a NUL terminator is not guaranteed. Escape sequences: backslash, double quote, newline, carriage return, tab and zero (written in standard escaped form).

Arrays and structures have deterministic, target-specific layout. See [memory](10-memory.md).
