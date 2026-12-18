# 13 — The .link system

Each source file must refer to exactly one .link file. Many source files may share that file. A project may also use several different .link files.

```text
#link main.link
```

## Complete example

```text
phobos.kernel.ill
gui.ill
net.ill

#autoimport main.n [import phobos.kernel.println]
#autoimport main.n [import phobos.kernel.mem]

#compile.exclude:
gui.ill
```

The example uses hypothetical library packages. Nothing in this configuration makes PhobOS mandatory for N#.

## Library list

Each non-comment line before the exclusion section is either a library path or an auto-import directive. Paths are relative to the .link file; spaces are allowed inside a quoted path. Absolute paths are permitted but discouraged for reproducible builds.

## Automatic imports

The spelling is **#autoimport**, followed by a space, source path, space and bracketed import.

```text
#autoimport main.n [import phobos.kernel.println]
#autoimport driver.n [import core.mem.copy]
```

The source path is resolved relative to the .link file and must identify a participating source that references this same .link. Auto-imports are scoped to that source only. The compiler merges them with explicit imports before name resolution.

## Compile exclusion

`#compile.exclude:` begins the final section. Every subsequent non-comment line names a library already listed above. No other directives may follow. Repeating the section or excluding an unlisted library is an error.

A package is external only if every active .link context that selects it agrees that it is external. A package cannot be simultaneously embedded and external in the same image.

Exclusion retains interface metadata for build-time verification, not the implementation. The compiler must not implicitly add a dynamic loader. See [binary format](16-binary.md) for the proposed external binding contract.

## Comments and empty files

Blank lines and full-line // comments are supported. An empty .link is valid for a project that needs no libraries. A missing .link is a build error, not shorthand for no dependencies.
