# Compiler implementation roadmap

The documentation defines a design, not an already completed compiler. Implement the smallest self-contained subset first, and expand without quietly introducing dependencies.

| Milestone | Work | Exit criterion |
|---|---|---|
| 0 — Front end | Lexer, source directives, parser, AST, spans | Parse all supported example syntax; deterministic errors |
| 1 — Semantic analysis | Scope, fixed-width integers, functions, types, return flow | Reject invalid types and missing returns |
| 2 — Scalar backend | x86_64 instructions, stack frames, ABI calls, branch lowering | Arithmetic fixture returns 42 in a native test harness |
| 3 — Flat linker | Relocations, symbol resolution, load base, entry, map | Multi-file fixture links and returns 42 |
| 4 — Static packages | .ill manifest validator, source/native variants, .link autoimport | Real console library embeds without an undeclared runtime |
| 5 — Memory and hardware | Pointers, layout, arrays/structs, target operations | Native memory fixture and documented device interface tests |
| 6 — External binding | Exclusion analysis, slots, manifest, provider test harness | Missing library rejects launch; compatible provider works |
| 7 — Runtime & kernels | Optional explicit allocator/startup/driver libraries, PhobOS integration | Independent bare-metal target and optional kernel target |
| 8 — Target expansion | Additional ISAs, target ABI definitions, broader type lowering | Equivalent source builds and passes tests on each supported target |

## Suggested repository structure for the future compiler

```text
nsharp/
  compiler/
    lexer/
    parser/
    ast/
    sema/
    ir/
    backends/
      x86_64/
    linker/
    packages/
    cli/
  tests/
    syntax/
    diagnostics/
    codegen/
    integration/
  docs/
  examples/
```

Compiler implementation language, IR technology and object emitter remain implementation choices rather than rules imposed on N# programs.

## Verification strategy

- Golden lexer/AST tests for source and linking directives.
- Negative cases for malformed input, bad types, missing imports and unsupported features.
- Disassemble emitted images and check declared architecture and relocations.
- Native-call harness tests using a matching ABI and protected test environment.
- Test static and external builds separately; inspect maps to verify excluded code is absent.
- Verify that core arithmetic builds with no linked library or runtime.
- Exercise library archive parser against invalid paths, malformed manifests and incompatible objects.
- Run device tests only with a documented hardware map or a controlled test fixture.

A test harness can validate code generation without becoming a dependency of distributed N# programs.
