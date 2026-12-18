# 23 — Language specification

Revision: Alpha Draft 0.1. This is a proposed formalization of N# for the first implementation. In conflicts, the [design decision log](decisions.md) records which principles were established by the creator; this chapter summarizes proposed normative behavior for the implementation.

## Grammar overview (EBNF)

The following grammar operates on lexer tokens. NL is a statement-ending newline (not one inside an expression's parentheses, square-bracket argument list or type brackets). Whitespace rules, operator precedence and newline continuation are described in chapters 03 and 06. Quoted punctuation is literal.

```ebnf
source      = link_directive, { import_stmt }, { declaration };
declaration = class_decl | struct_decl | function | constant ;
link_directive = "#link", path, terminator ;
import_stmt = "import", qualified, terminator ;
qualified   = IDENT, { ".", IDENT } ;
class_decl  = "class", IDENT, "(", { function | constant }, ")" ;
struct_decl = "struct", IDENT, "(", { IDENT, ":", type, terminator }, ")" ;
function    = "fn", IDENT, "[", [ parameters ], "]", [ "->", type ], block ;
parameters  = parameter, { ",", parameter } ;
parameter   = IDENT, ":", type ;
constant    = "const", IDENT, [ ":", type ], "=", expression, terminator ;
type        = PRIMITIVE | qualified | "*", type | "[", type, ";", INT, "]" ;
block       = "(", { statement }, ")" ;
statement   = binding | assignment | expression_stmt | return_stmt
            | if_stmt | while_stmt | loop_control | unsafe_block | constant ;
binding     = ("let" | "var"), IDENT, [ ":", type ], "=", expression, terminator ;
assignment  = lvalue, "=", expression, terminator ;
expression_stmt = call_expression, terminator ;
return_stmt = "return", [ expression ], terminator ;
if_stmt     = "if", expression, block, [ "else", block ] ;
while_stmt  = "while", expression, block ;
loop_control = ("break" | "continue"), terminator ;
unsafe_block = "unsafe", block ;
expression  = precedence_expression ;
primary     = INT | STRING | "true" | "false" | "null" | IDENT
            | "(", expression, ")"
            | ("sizeof" | "alignof"), "[", type, "]" ;
postfix     = primary, { ".", IDENT | "[", [ arguments ], "]" } ;
arguments   = expression, { ",", expression } ;
terminator  = NL | ";" | implicit_end_before_block_close ;
```

The precedence parser implements prefix unary operations, `as Type` conversion and binary operators according to chapter 06. A syntactic postfix bracket sequence is classified as a call, struct construction or indexing after name/type resolution. Indexing requires exactly one integer index. Fixed array lengths are positive integer constants in the first subset. Paths support bare or quoted strings; the lexer reads #link line context separately. Blank lines and newlines between declarations/blocks are ignored; a simple statement may terminate immediately before the enclosing block's closing parenthesis.

## Static semantics

1. Each source refers to one existing .link.
2. All project declarations are collected before bodies are analyzed.
3. Names resolve to local bindings, imports or project-wide declarations; collisions are rejected.
4. Arguments and returns match declared types; explicit conversions are required except contextual literals.
5. Immutable bindings cannot be assigned; all locals initialize.
6. Non-void functions return a value on every reachable exit.
7. Pointer operations require unsafe blocks.
8. External libraries must have compatible interface metadata and an explicit binding contract.
9. Unsupported backend features cause compile-time diagnostics.

## Execution

Expressions evaluate left-to-right; boolean short-circuiting skips the second operand when appropriate. Calls are native ABI calls. Function locals have lexical lifetime. Defined arithmetic and invalid-operation rules are specified in chapter 06. Dynamic invalid memory use, out-of-bounds indexing and invalid shifts/division have no defined behavior. No compiler-injected runtime checking, panic service or unwinding is guaranteed.

## Link directives

```ebnf
link_file   = { library_line | autoimport_line }, [ exclude_section ] ;
library_line = path, NL ;
autoimport_line = "#autoimport", WS, path, WS, "[", "import", WS, qualified, "]", NL ;
exclude_section = "#compile.exclude:", NL, { library_line } ;
```

Full-line comments, trailing EOF instead of a final newline, empty lines and path quoting follow chapter 13. A library_line names an .ill file. Excluded packages must appear in the earlier list.

## Conformance

A compiler claiming Alpha Draft 0.1 subset conformance must document which backend features it supports; report unsupported features; accept valid supported programs without undeclared runtime dependencies; reject malformed directives and type errors; and produce target-specific raw .bin images following its documented ABI and layout. The [roadmap](roadmap.md) distinguishes first implementation milestones from deferred functionality.
