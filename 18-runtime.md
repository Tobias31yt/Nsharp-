# 18 — Optional runtime

An N# runtime is a library selected by the user. There is no language-wide mandatory runtime.

```text
runtime.ill
memory.ill
strings.ill

#autoimport main.n [import runtime.initialize]
```

This hypothetical .link embeds the libraries under ordinary static linking rules. A runtime may provide allocators, initialization, collections, synchronization, scheduling, exception handling or other facilities. These are library-level features, not automatically available core syntax.

Runtime initialization is explicit: either the entry calls an imported initializer or the selected startup code does it. Link order does not imply execution order. Cleanup is similarly explicit.

## Native calls versus a VM

A statically linked runtime is native code in the image. It is not an interpreter. It cannot remove the target's ISA or hardware requirements.

## Trade-offs

- Static runtime: fewer deployment dependencies, reproducible selected code, larger binaries and rebuilds to apply library updates.
- Excluded runtime: potentially shared code, but requires matching provider, ABI, version, initialization and lifetime.
- No runtime: maximal control, but every required service must be deliberately provided.

Runtime exclusion is allowed only as the same explicit exception mechanism used for other .ill packages; it is never the default. Compiler-generated code may not silently rely on allocator, print, exception or startup symbols.
