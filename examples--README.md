# Example projects

These are source fixtures for N# Alpha Draft 0.1. No compiler, native binary or .ill implementation is provided. They are intended as starting points and future compiler acceptance tests.

| Project | Expected behavior | Dependencies |
|---|---|---|
| [hello](examples--hello--README.md) | Prints Hello, World! | Developer-supplied console.ill |
| [arithmetic](examples--arithmetic--README.md) | Returns 42 | None |
| [external-driver](examples--external-driver--README.md) | Calls provider's console function | Interface plus native provider |
| [multifile](examples--multifile--README.md) | Returns 42 from linked function | None |
| [kernel](examples--kernel--README.md) | Initializes selected platform then idles | Platform and memory libraries, loader |
