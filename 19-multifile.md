# 19 — Multi-file projects

A project may contain multiple .n files, each with its single #link directive. They may share one .link file.

```text
project/
    main.n
    math.n
    project.link
```

`main.n`:

```text
#link project.link

class Main (
    fn main[] -> i32 (
        return Math.add[40, 2]
    )
)
```

`math.n`:

```text
#link project.link

class Math (
    fn add[a: i32, b: i32] -> i32 (
        return a + b
    )
)
```

project.link can be empty (or contain comments).

```sh
nsc build main.n math.n --target x86_64-none --abi nsharp64-v0 --entry Main.main --base 0x100000 --output result.bin
```

Source classes and top-level functions are visible project-wide by qualified name. The compiler collects declarations from every explicitly supplied file before checking bodies. Duplicate fully qualified names are errors. No file auto-discovery is implied.

Libraries remain scoped at the import stage per source .link, while the actual final static dependency graph is project-wide. Canonically identical packages are linked once. Different .link files may choose different imports and library sets, provided global exports and static/external choices are consistent.

Separate object compilation and build caching are future toolchain improvements. The first implementation can compile the full project in one invocation.
