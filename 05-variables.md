# 05 — Variables and constants

```text
class Counter (
    const START: u32 = 0

    fn next[current: u32] -> u32 (
        let step: u32 = 1
        var value: u32 = current
        value = value + step
        return value
    )
)
```

- `let` defines an immutable binding.
- `var` defines a mutable binding.
- `const` defines a compile-time value (Alpha: primitive scalar constants).
- A type may be omitted when it is inferred unambiguously from the initializer.
- All local declarations require an initializer. The compiler does not implicitly initialize uninitialized hardware memory.
- Assignment requires an existing mutable lvalue and a compatible value.

An immutable pointer binding can still refer to mutable memory; binding immutability is not a full aliasing or ownership model. String data is immutable and must not be written through a cast.

## Scope and lifetime

A block introduces lexical scope. A binding is visible after its declaration and dies at exit from its scope. The compiler may reuse storage once the lifetime ends. Alpha forbids duplicate names in a scope and shadowing a visible local. No automatic destructors are run.

Mutable local values normally occupy registers or stack storage. Class members are limited to named constants and functions in the initial subset; use explicit library-owned memory for shared mutable state.
