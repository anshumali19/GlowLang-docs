# GlowLang Documentation

Guides for [GlowLang](https://github.com/anshumali19/GlowLang-core), a free programming
language that reads close to English: a bytecode VM with x86-64 and ARM64 JITs, a
generational garbage collector, and built-in HTTP, WebSockets, PostgreSQL, SQLite, JSON and SIMD
tensors. On its benchmark set (measured with 1.17.8) it runs 1.9× to 14.0× faster than CPython,
and on a Windows laptop Python 3.13 used 3.4× to 18.7× as much CPU energy as GlowLang 1.17.8 on six
programs and about 160× on a plain loop
([energy results](https://github.com/anshumali19/GlowLang-core/blob/main/benchmarks/RESULTS-energy-windows.md)).

The current release is **1.17.8** ([release notes](https://github.com/anshumali19/GlowLang-core/blob/main/docs/release_notes_1.17.8.md)).
It fixes security problems in the web server and in libraries, crashes and wrong results, and makes dicts in
loops and big numbers faster. Update if you serve a folder with GlowWeb on Windows.
See the [examples](examples.md), [what changed](faq.md#what-changed-in-1178) and [roadmap](roadmap.md).

## Contents

* **[Syntax Guide](syntax.md)**: variables, `when`, `every`, blueprints, named arguments, `choose`, sets, `??`, `attempt` / `always`, generators, `using`, decorators, declared types, `time()`
* **[Tutorial: Building a Counter](tutorials.md)**: your first program
* **[Concurrency, SIMD and Blueprints](concurrency_and_simd.md)**
* **[Native Modules](tutorials/flagship_hardware_acceleration.md)**: BLAKE3, JSON, INT4 weights, sockets, PNG headers
* **[Package Manager Guide](package_guide.md)**: installing and publishing packages with `gdu`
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
git clone https://github.com/anshumali19/GlowLang-core.git
cd GlowLang-core
make bin/gdu
```
