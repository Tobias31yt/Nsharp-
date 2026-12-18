# 06 — Operators

Operators below are ordered from highest to lowest precedence. Binary operators at each level associate left-to-right, except assignment which is a statement rather than an expression.

| Level | Operators |
|---|---|
| Postfix | call/index `[]`, member `.` |
| Unary | `!`, `~`, unary `-`, address-of `&`, dereference `*` |
| Conversion | `as` |
| Multiplicative | `* / %` |
| Additive | `+ -` |
| Shift | `<< >>` |
| Relational | `< <= > >=` |
| Equality | `== !=` |
| Bitwise AND | `&` |
| Bitwise XOR | `^` |
| Bitwise OR | `\|` |
| Logical AND | `&&` |
| Logical OR | `\|\|` |

```text
let masked: u32 = value & 0xFF
let valid: bool = masked != 0 && enabled
```

Fixed-width integer arithmetic wraps modulo 2^width, including signed addition, subtraction and multiplication. Integer division truncates toward zero; remainder follows the dividend. Division by zero and the signed minimum divided by -1 are outside defined execution; callers must guard them. Shift counts need to be nonnegative and smaller than the operand width. Signed right shift is arithmetic; unsigned right shift is logical.

Logical operators require bool operands and short-circuit. Other binary integer operations require matching types except that shift counts may be any integer type. Evaluation order is left-to-right. There is no implicit string concatenation or general operator overloading.

Assignments use `=`. Compound assignment and increment/decrement are deferred.
