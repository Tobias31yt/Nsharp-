# 14 — The .ill library format

**Proposed package format, revision 0.1.** The .ill extension is established; its binary structure is a new Alpha proposal.

An .ill file is a ZIP-compatible build package containing a UTF-8 manifest and implementations. It is not necessarily a runtime-loadable image. An external loader may use the target-native implementation with its own supported image contract.

```text
math.ill
    manifest.json
    interface.n
    src/
        math.n
        math.link
    native/
        x86_64-none/
            math.o
```

A package needs one usable implementation: N# source or an explicitly compatible relocatable native object. It need not contain both. Only one variant is selected for each build. Object containers are intermediate build artifacts; the final .bin remains raw native machine code.

## Manifest example

```json
{
  "format": "nsharp-ill-0.1",
  "name": "math",
  "version": "0.1.0",
  "exports": [
    {"name": "math.add", "parameters": ["i32", "i32"], "return": "i32"}
  ],
  "requires": [],
  "implementations": [
    {"kind": "source", "entry": "src/math.n"},
    {
      "kind": "object",
      "target": "x86_64-none",
      "abi": "nsharp64-v0",
      "path": "native/x86_64-none/math.o"
    }
  ]
}
```

Manifest is authoritative for Alpha function signatures; interface.n is optional human-readable metadata. Compiled definitions must match exports exactly. Native objects must match target, ABI and symbol naming rules. Source variants may be recompiled for compatible architectures. The resolver prefers an exact compatible object variant, otherwise source. A conflicting or unknown variant is rejected.

`requires` lists package names and exact versions as objects with name/version fields; a project must provide them explicitly. Version strings identify releases; Alpha uses exact matching, not an automatic semver resolver.

## External use

An excluded package supplies its manifest and signatures during builds. The external provider can expose compatible function addresses from installed native code, kernel exports or a driver loader. N# does not mandate a global installed library directory.

## Integrity

Reject invalid JSON, duplicate archive entries, path traversal, absolute internal paths and unsupported archive methods. Do not execute package scripts on load. The eventual compiler should enforce extraction limits and reproducible validation. Optional signatures, metadata hashes and registries are future package ecosystem work rather than required runtime services.
