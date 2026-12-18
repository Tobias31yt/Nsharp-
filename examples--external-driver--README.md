# External driver

This project selects console.ill but excludes its implementation from the output. The package's manifest must export console.println(str) -> void. The provider needs a matching callable function and must resolve its binding slot before entry.

```sh
nsc build main.n --target x86_64-none --abi nsharp64-v0 --entry Main.main --base 0x100000 --external-bindings provider.json --manifest main.bindings.json --output main.bin
```

The binding configuration format is not yet standardized, so provider.json is not included. The command illustrates the intended interface, not a runnable build. Unlike the Hello World fixture, this image relies on an explicit external provider.
