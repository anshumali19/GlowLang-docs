# GlowLang Documentation

Guides for [GlowLang](https://github.com/anshumali19/GlowLang-core), a fast, free programming
language with Python-like, natural-language syntax: a bytecode VM with x86-64 and ARM64 JITs, a
generational garbage collector, and built-in HTTP, WebSockets, PostgreSQL, SQLite, JSON and SIMD
tensors. On its benchmark set (measured with 1.16.9) it runs 1.6× to 7.3× faster than CPython,
and on a Windows laptop Python 3.13 used 2.9× to 24.9× as much CPU energy as GlowLang 1.16.5
([energy results](https://github.com/anshumali19/GlowLang-core/blob/main/benchmarks/RESULTS-energy-windows.md)).

The current release is **1.16.9** ([what's new](https://github.com/anshumali19/GlowLang-core/blob/main/docs/release_notes_1.16.9.md): files of numbers open as buffers without being read first, buffers can be saved, and starting many threads at once no longer crashes). 1.16.8 ([what's new](https://github.com/anshumali19/GlowLang-core/blob/main/docs/release_notes_1.16.8.md)) let C functions read and write a buffer without a copy, and endless method recursion raises an error instead of crashing. 1.16.7 ([what's new](https://github.com/anshumali19/GlowLang-core/blob/main/docs/release_notes_1.16.7.md)) brought a fix for conditions such as `when name:`, which gave wrong answers in compiled code, and typed number buffers. 1.16.6 ([what's new](https://github.com/anshumali19/GlowLang-core/blob/main/docs/release_notes_1.16.6.md)) brought dict keys hashed with seeded SipHash, faster dicts that use less memory, a seccomp filter for `glowlang run --allow` on Linux, and nested functions with their own scope. 1.16.5 ([what's new](https://github.com/anshumali19/GlowLang-core/blob/main/docs/release_notes_1.16.5.md)) held `glowlang run --allow` by the kernel on Linux, made GlowWeb wait for all connections in one loop, and fixed what fuzzing found in the file-format readers. 1.16.4 ([what's new](https://github.com/anshumali19/GlowLang-core/blob/main/docs/release_notes_1.16.4.md)) brought signed downloads checked by `gdu`, `fs.read` and `fs.write` keep every byte, `tcp.connect`, and security fixes. 1.16.3 ([what's new](https://github.com/anshumali19/GlowLang-core/blob/main/docs/release_notes_1.16.3.md)) brought `glowlang build --c` on macOS and freed idle `parallel` workers. 1.16.2 ([what's new](https://github.com/anshumali19/GlowLang-core/blob/main/docs/release_notes_1.16.2.md)) made servers accept connections only from the same computer unless given a host. 1.16.0 ([what's new](https://github.com/anshumali19/GlowLang-core/blob/main/docs/release_notes_1.16.0.md)) brought declared types, `glowlang build --c` to compile typed functions to C, module permissions, `threads.lock()`, `parallel` workers as threads, `fs.watch`, and the playground running in the browser.

## Contents

* **[Syntax Guide](syntax.md)** — variables, `when`, `every`, blueprints, named arguments, `match`, sets, `??`, `finally`, generators, `with`, decorators, declared types, `time()`
* **[Tutorial: Building a Counter](tutorials.md)** — your first program
* **[Concurrency, SIMD and Blueprints](concurrency_and_simd.md)**
* **[Native Modules](tutorials/flagship_hardware_acceleration.md)** — BLAKE3, JSON, INT4 weights, sockets, PNG headers
* **[Package Manager Guide](package_guide.md)** — installing and publishing packages with `gdu`
* **[Examples](examples.md)**
* **[Roadmap](roadmap.md)**
* **[FAQ](faq.md)**

In the core repository:

* **[GlowLang in 10 minutes](https://github.com/anshumali19/GlowLang-core/blob/main/docs/glowlang_in_10_minutes.md)**: the whole language by example
* **[Language reference](https://github.com/anshumali19/GlowLang-core/blob/main/docs/language_reference.md)**: everything else
* **[Getting started](https://github.com/anshumali19/GlowLang-core/blob/main/docs/getting_started.md)**, the [web guide](https://github.com/anshumali19/GlowLang-core/blob/main/docs/web_guide.md), [PostgreSQL](https://github.com/anshumali19/GlowLang-core/blob/main/docs/postgres.md), [WebSockets](https://github.com/anshumali19/GlowLang-core/blob/main/docs/websocket.md), [JWT and OAuth](https://github.com/anshumali19/GlowLang-core/blob/main/docs/jwt_oauth.md) and [AI libraries](https://github.com/anshumali19/GlowLang-core/blob/main/docs/ai_libraries.md)

---

## Installing GlowLang

### Windows

Install from the **[Microsoft Store](https://apps.microsoft.com/detail/9P2D8F466LBX)**, or from a
terminal:

```powershell
winget install --id 9P2D8F466LBX --source msstore
```

The Store version is signed by Microsoft and updates itself; `glowlang` and `gdu` work in every
terminal afterwards.

### Linux (x64)

```bash
mkdir -p ~/glowlang
curl -fsSL https://github.com/anshumali19/GlowLang-packages/releases/latest/download/glowlang-linux-x64.tar.gz | tar -xz -C ~/glowlang
echo 'export PATH="$HOME/glowlang:$PATH"' >> ~/.bashrc && export PATH="$HOME/glowlang:$PATH"
glowlang --version
```

Needs glibc 2.35 or newer (Ubuntu 22.04+, Debian 12+, Fedora 36+) and SQLite. `gui.open` also
needs libX11, which is loaded only when a program opens a window.

### macOS (Apple silicon and Intel)

```bash
arch=$([ "$(uname -m)" = arm64 ] && echo arm64 || echo x64)
mkdir -p ~/glowlang
curl -fsSL https://github.com/anshumali19/GlowLang-packages/releases/latest/download/glowlang-macos-$arch.tar.gz | tar -xz -C ~/glowlang
echo 'export PATH="$HOME/glowlang:$PATH"' >> ~/.zshrc && export PATH="$HOME/glowlang:$PATH"
glowlang --version
```

All downloads, with SHA-256 checksums, are on the
**[Releases page](https://github.com/anshumali19/GlowLang-packages/releases/latest)**. Keep the
`lib/` folder next to `glowlang`.

To update later on Linux or macOS, run `gdu install glowlang`: it installs the latest release in
`~/.glowlang/bin` and adds that folder to your PATH in `~/.bashrc` and `~/.zshrc`.

### From source

```bash
git clone https://github.com/anshumali19/GlowLang-core.git
cd GlowLang-core
make                # Linux/macOS (gcc, flex, bison, libsqlite3-dev, libssl-dev)
.\build.bat         # Windows (Visual Studio Build Tools, win_flex/win_bison, vcpkg)
```

Run a program with:

```bash
glowlang run app.glow
```

### Building only `gdu`

```bash
git clone https://github.com/anshumali19/GlowLang-packages.git
cd GlowLang-packages/gdu
gcc gdu.c -o gdu -O2 -lsqlite3 -lcrypto      # or: make
```
