# 03 — Language syntax

## Source format

Alpha source files use UTF-8. Identifiers are case-sensitive and use ASCII letters, digits and underscore, beginning with a letter or underscore. UTF-8 is permitted inside strings and comments. The filename extension is .n.

Whitespace separates tokens. Newlines end simple statements; a semicolon may also end a statement. A newline inside a bracketed argument list or nested expression does not end the enclosing statement. Blank lines are ignored.

```text
// A line comment.
/* A block comment. Block comments do not nest. */
#link main.link

class Main (
    fn main[] (
        let value: u32 = 42
        var next: u32 = value + 1
        next = next + 1
    )
)
```

## Delimiters

| Form | Meaning |
|---|---|
| `class Name (...)` | Class declaration / named scope |
| `fn name[...](...)` | Function |
| `name[...]` | Function call |
| `if condition (...)` | Conditional block |
| `(expression)` | Grouping in expression context |
| `array[index]` | Indexing if the receiver is an array or pointer |

To keep square brackets unambiguous, the type checker distinguishes callable functions from indexable values. Alpha does not have callable objects or overloaded indexing.

## Reserved words

`class fn let var const if else while break continue return import true false null struct unsafe sizeof alignof as`.

Primitive type names are reserved in type positions. File directives use a leading # at the start of a logical line. A source must declare exactly one `#link` directive before declarations; it can refer to an empty .link file.

## Naming

Use PascalCase for class and struct names, lowerCamelCase for functions and variables, and uppercase names for constants by convention. These conventions are not syntax requirements.
