# Hello world

Supply console.ill with an export console.println taking str and returning void. Its implementation depends on the selected hardware/output environment.

The .link auto-imports println into main.n, and statically includes the library. Proposed build command:

```sh
nsc build main.n --target x86_64-none --abi nsharp64-v0 --entry Main.main --base 0x100000 --output hello.bin
```

Run it through a matching native environment that provides a valid stack and the console hardware or services required by the library. The compiler and console package are not included.
