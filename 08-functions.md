# 08 — Functions

```text
fn add[a: i32, b: i32] -> i32 (
    return a + b
)

fn announce[message: str] (
    println[message]
)
```

Parameters use `name: type`, separated by commas. The result type follows `->`; omission means void. Arguments are evaluated left-to-right and passed by value unless a pointer is explicitly supplied. Class-qualified names use dots, e.g. `Math.add[2, 3]`.

Parameters are immutable local bindings. Functions in the first version have unique names in their class or top-level scope. Function overloading, anonymous functions, default arguments and generics are deferred.

## Entry point

The entry is a concrete symbol chosen by the build command, not a special runtime-initialized method. A program entry of `fn main[] (...)` is a normal void function. For a freestanding boot entry that must never return, startup code must implement the platform-specific handoff and a valid terminating strategy, such as a kernel idle loop.

A non-void entry is permitted for a native harness which knows its ABI. Direct function calls are resolved by the linker. The ABI is part of the target contract.
