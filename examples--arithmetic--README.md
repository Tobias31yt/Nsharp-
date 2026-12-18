# Arithmetic

This project has no library dependencies. Its entry returns 42 when called by a native harness following the proposed ABI.

```sh
nsc build main.n --target x86_64-none --abi nsharp64-v0 --entry Main.main --base 0x100000 --output arithmetic.bin
```

No compiler or test harness is included. This is the first proposed native code generation acceptance fixture.
