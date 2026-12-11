**[Tess](https://tess-lang.dev/)** is a systems programming language with staged compile-time evaluation,
capability-based memory regions, orphan-free interfaces, and algebraic effects.
There is no garbage collector and no borrow checker.

The compiler is self-hosted and bootstraps from a single portable C11 seed using only `cc`, `ar`, and `xz`.

Currently, Tess supports compilation to native `x86_64` and `aarch64` (via QBE 1.3
or C11), multi-memory WebAssembly, and SPIR-V 1.6 shaders.

The toolchain also includes a Wasmtime REPL and script runner, as well as a pure-Tess build
system, binding generator, markdown documentation generator, formatter, and LSP server.

> This is a personal project built primarily for my own game development work.
>
> [I](https://github.com/rosaeorum) began this endeavor in summer of 2017, and it has finally reached a point of
> functionality I consider viable for general use thanks to [AI](https://tess-lang.dev/ai-usage/)-accelerated workflows.
>
> Tess is open source and bug reports, ideas, and contributions are welcome, but
> users should not expect a polished product with a release cadence or support
> schedule. Agent-authored contributions will not be accepted.
