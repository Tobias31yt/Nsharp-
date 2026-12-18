# 17 — Hardware and drivers

N# does not define a universal device model. Hardware access is performed through selected driver libraries or explicit target operations.

## Driver approaches

| Approach | Included in image? | Requirement at execution |
|---|---|---|
| Source .ill driver | Yes | Compatible hardware and privileges |
| Native .ill driver | Yes | Compatible target/ABI and hardware |
| Excluded .ill driver | No | Compatible external provider and hardware |
| Imported kernel API | Depends on link configuration | Kernel contract if API requires it |

A console driver may output text over a serial device, framebuffer, firmware protocol or OS interface; the core language has no println function. Applications should choose the library that matches their intended environment.

## MMIO and low-level operations

Ordinary pointer reads/writes may be optimized; they are not volatile MMIO. The compiler's target layer should expose explicit, documented operations for volatile loads/stores, barriers, interrupt controls and port I/O as the backend matures. The Alpha core does not yet standardize their syntax. Driver libraries may meanwhile use compatible native objects for architecture-specific operations.

Separate volatile access (device visibility) from atomic access (concurrency) and memory barriers (ordering). None is a substitute for the others. Privileged instructions are only valid in a compatible privilege level. Using arbitrary example addresses without the actual platform specification is unsafe.

## PhobOS

A future phobos.kernel.ill may export functions that call PhobOS services. That is one optional library. Another kernel, firmware environment or bare-metal implementation can provide the same application's desired API instead, provided exported types, effects and ABI agree.
