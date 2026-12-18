# Multi-file

Both sources share one link configuration and are compiled into the same flat image. Math.add is a project-wide qualified function, not an imported package.

```sh
nsc build main.n math.n --target x86_64-none --abi nsharp64-v0 --entry Main.main --base 0x100000 --output result.bin
```

Main.main should return 42 in a compatible harness.
