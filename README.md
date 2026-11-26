<p align="center">
  <img src="https://raw.githubusercontent.com/subotac/subotac/main/assets/ocean-banner.webp" width="100%" alt="A leopard seal swimming through schools of fish" />
</p>

<h1 align="center">Hi, I'm subotac 🌊</h1>

## A few fixes that landed

- On Windows, recreating a tox environment could empty the directory a junction pointed to. Now `tox -r` removes the junction and leaves the files in that directory alone. [tox #4418](https://github.com/tox-dev/tox/pull/4418)
- A WebAssembly program could store `1` in shared memory, wait on that same value, and get a mismatch on a big-endian machine. The patch fixes the byte order for both 32-bit and 64-bit waits. [Wasmtime #14027](https://github.com/bytecodealliance/wasmtime/pull/14027)
- When a Rust project built its docs for a specific target, `cargo clean --doc` left those docs on disk. It now cleans the directory that `cargo doc` wrote to. [Cargo #17322](https://github.com/rust-lang/cargo/pull/17322)
- In the moor pager, a color code at the start of a long line could make the pager buffer the whole line. For a 5 MiB line, allocations in the Windows benchmark dropped from 26.5 MB to 16.9 KB per operation. [moor #450](https://github.com/walles/moor/pull/450)
