# 09 — Classes and objects

The class syntax is retained from the original N# design. In Alpha 0.1, a class is a named scope, not a managed heap object.

```text
class Math (
    const ZERO: i32 = 0

    fn add[a: i32, b: i32] -> i32 (
        return a + b
    )
)

class Main (
    fn main[] -> i32 (
        return Math.add[Math.ZERO, 7]
    )
)
```

Member functions behave like static functions. No implicit construction, this pointer, inheritance, allocation, reflection or dispatch table is generated.

## Explicit value objects

A struct groups fields into an inline value.

```text
struct Point (
    x: i32
    y: i32
)

fn origin[] -> Point (
    return Point[0, 0]
)
```

Struct construction uses positional arguments in field declaration order; every field must be initialized. A field is accessed via a dot; writing a field of an inline value requires a mutable containing binding. Field names are unique. Structs cannot recursively contain themselves by value, but may contain raw pointers to themselves.

Alpha 0.1 reserves struct syntax but defers target lowering of aggregate parameters/returns beyond the initial scalar compiler milestone. It rejects unsupported ABI cases rather than silently selecting a runtime.
