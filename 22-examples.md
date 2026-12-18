# 22 — Examples

Every example is a specification fixture, not verified machine-code output. No compiler is included in this archive. Example libraries documented in README files are deliberately not shipped as fake binaries.

- [Hello world](examples--hello--README.md): auto-importing console output.
- [Arithmetic](examples--arithmetic--README.md): library-free scalar function.
- [External driver](examples--external-driver--README.md): excludes an installed driver implementation but retains its interface and requires binding.
- [Multi-file](examples--multifile--README.md): two sources produce one native image.
- [Kernel entry](examples--kernel--README.md): freestanding kernel interface sketch.

An initial compiler's acceptance tests should compile the arithmetic and multi-file examples without any runtime. The other fixtures require real packages and an appropriate native execution environment before they can run.
