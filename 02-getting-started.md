# 02 — Getting started

The following walkthrough specifies the intended user experience. It does not install an existing toolchain.

## 1. Create a project

```text
hello/
    main.n
    main.link
    console.ill
```

`console.ill` must be supplied by the developer or a community package. The example uses a hypothetical library API, not a built-in package.

## 2. Add linking instructions

```text
console.ill

#autoimport main.n [import console.println]
```

## 3. Write the program

```text
#link main.link

class Main (
    fn main[] (
        println["Hello, World!"]
    )
)
```

There is no required import inside the source because the .link file injects one for main.n. The library function must accept the core string value defined in [data types](04-data-types.md).

## 4. Select a native target

The proposed command line is:

```sh
nsc build main.n --target x86_64-none --abi nsharp64-v0 --entry Main.main --base 0x100000 --output hello.bin
```

The base address is illustrative and must match the memory map of the actual loader. The proposed ABI is described in the [binary chapter](16-binary.md). The flat image is not an executable that Windows or Linux can launch directly. A compatible native caller must initialize the processor and stack, map the image at its specified base, and call the entry point.

To make it truly bootable, the project must explicitly supply boot/startup code for its platform. See [kernel development](21-kernel.md).

## 5. Try a library-free function

The arithmetic sample in [examples](examples--arithmetic--main.n) requires no .ill packages and is intended to be called by a native test harness. It demonstrates that useful code can exist without a standard library.
