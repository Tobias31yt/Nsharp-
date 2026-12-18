# 12 — Imports and dependencies

An import makes a named exported symbol available in one source file. It does not install a package or implicitly select a system dependency.

```text
#link main.link

import math.add

class Main (
    fn main[] -> i32 (
        return add[2, 3]
    )
)
```

`main.link` must list a library exporting math.add, or the symbol must be exported by a source module in that link context. (Alpha examples use libraries.) The imported name is the final path component, here add. Duplicate identical imports coalesce; two different imports binding the same local name are errors.

## Static by default

Every listed .ill is a selected build dependency. The compiler compiles source-based packages and links native packages into the .bin, unless explicitly excluded. Imports are checked even if the corresponding function is not called. Dead-code elimination is permitted only as a documented build option; it cannot change the behavior of reachable code.

## External exception

Excluded libraries must still be available as build-time interfaces for type checking. Their implementation is not incorporated. Their symbols are obtained through a binding mechanism selected by the developer. If no such mechanism is configured, a build that references excluded symbols fails.

Dependencies of a selected library must be satisfied by the effective library graph. Alpha requires all transitive libraries to appear explicitly in at least one participating .link file; there is no invisible installation or automatic download.

Package paths are resolved relative to the referring .link file. Identical canonical files are deduplicated. Incompatible target variants, duplicate exports and unsatisfied required versions are errors. Cyclic package dependency graphs are rejected in the Alpha subset.
