# Diagnostics

Proposed stable diagnostic identifiers. Each error should include source path, line/column where applicable, the problem and a practical correction.

| Code | Description |
|---|---|
| NS1001 | Missing or repeated #link directive |
| NS1002 | Unexpected token |
| NS1003 | Invalid literal or identifier |
| NS1101 | Duplicate declaration |
| NS1102 | Unresolved name |
| NS1201 | Incompatible type |
| NS1202 | Immutable binding assigned |
| NS1203 | Missing return on a reachable path |
| NS1204 | Raw pointer operation outside unsafe block |
| NS1205 | Compile-time value outside valid range |
| NS2001 | Missing .link file |
| NS2002 | Invalid #autoimport syntax or source mapping |
| NS2003 | Unknown excluded package or invalid exclusion section |
| NS2004 | Conflicting static and external package selection |
| NS2101 | Missing .ill or invalid manifest |
| NS2102 | Package target/ABI incompatible |
| NS2103 | Missing dependency or incompatible version |
| NS2104 | Duplicate exported symbol or dependency cycle |
| NS3001 | Unsupported target or feature |
| NS3002 | Unresolved static symbol |
| NS3003 | Invalid entry or load base |
| NS3004 | External binding configuration missing |
| NS3005 | External manifest required |
| NS3006 | Relocation cannot be encoded for target |

Example format:

```text
main.link:3:1: error NS2003: excluded library 'gui.ill' was not listed above
  fix: add gui.ill to the library list, or remove it from #compile.exclude:
```

The proposed native image itself requires no diagnostic runtime. Before entry, a selected external provider must reject unresolved required symbols using its own reporting mechanism.
