# 07 — Control flow

## Conditions

```text
fn max[a: i32, b: i32] -> i32 (
    if a > b (
        return a
    ) else (
        return b
    )
)
```

Conditions must be bool. Integers and pointers do not convert implicitly to bool; compare them explicitly.

## Loops

```text
fn sumTo[n: u32] -> u32 (
    var index: u32 = 0
    var total: u32 = 0
    while index < n (
        index = index + 1
        total = total + index
    )
    return total
)
```

`break` exits the nearest loop. `continue` restarts its condition evaluation. Both are invalid outside a loop.

## Return

A non-void function must return its declared type on every reachable path that exits the function. A void function may use a bare `return` or reach the end of its block. An infinite loop need not return.

Alpha has no exceptions, asynchronous tasks, coroutines or implicit unwinding. These may be designed later without introducing compulsory runtime dependencies.
