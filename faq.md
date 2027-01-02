# Frequently Asked Questions

### What changed in 1.17.8?

**Should I update?** Yes, above all if you serve a folder with GlowWeb on Windows: version 1.17.7 could send
hidden files such as `.env` under their short Windows name. The [release notes](https://github.com/anshumali19/GlowLang-core/blob/main/docs/release_notes_1.17.8.md)
list the other security fixes.

**Why does my program now raise an error?** Some mistakes used to pass: an unknown escape such as `\q` in
a regular expression, TOML that TOML 1.0 does not allow, XML or TOML that is not UTF-8, `0 ** -1` (it gave `inf`), and a
column that does not exist in an ORM query.

**Does `app.use_before` protect WebSocket routes?** No, it does not run for them. Check the login in the handler; see the
[WebSocket guide](https://github.com/anshumali19/GlowLang-core/blob/main/docs/websocket.md).

### What changed in 1.17.7?

**Can a program go on when memory runs out?** Yes, in most cases. A list, dict, set or text that is too
big for the memory left raises `out of memory`, which `catch` handles. Some requests still end the
program; the [language reference](https://github.com/anshumali19/GlowLang-core/blob/main/docs/language_reference.md#out-of-memory)
names them.

**How do I add many items to a set?** `s.add_all(items)` takes a list, a set, a text or a dict.
`s.update(items)` does the same.

### What changed in 1.17.6?

**Do I need Excel or an extra package?** `excel.write` and `gzip` are built in. Load the
bundled mail library with `use "mail"`. See the [three examples](examples.md).

**Why does an old script now raise an error?** Slicing a dict, a number or `none` now
raises an error. Paths, commands, SQL text and PostgreSQL connection options reject zero
bytes. File contents, process output and bound SQL values can still contain them.
In a PostgreSQL URL, write `%2500` for the literal text `%00`.

**Why did PostgreSQL refuse a password?** In the default `prefer` mode, GlowLang
refuses to send a plain password to a remote server without TLS. Enable TLS on the server and use
`verify-full` with a trusted certificate to check its identity.

### Is GlowLang interpreted or compiled?
Both. Source code is compiled to bytecode, which a register-based virtual machine runs. Functions
that run often, and loops that run long, are compiled at runtime into native x86-64 or ARM64
machine code by a JIT compiler; on other CPUs everything runs in the interpreter. Anything the
compiled code cannot handle continues in the interpreter with the same result. Memory is managed
by a generational garbage collector.

### How fast is it?
On the benchmark set in the core repository, GlowLang 1.17.8 finishes 1.9× to 14.0× faster than
CPython 3.14 (whole-program time including startup, identical output required). On the same seven
programs it was also faster than Node.js, Ruby and PyPy on all of them, and than PHP on five;
against Lua 5.4 it was faster on six and close on one. LuaJIT, Go, Rust and C were faster on nearly every program. The table is in the
[core README](https://github.com/anshumali19/GlowLang-core#-performance) and the full report in
[RESULTS-linux.md](https://github.com/anshumali19/GlowLang-core/blob/main/benchmarks/RESULTS-linux.md); `benchmarks/run-benchmarks.sh` (Linux, macOS) and
`run-benchmarks.ps1` (Windows) produce them.

### How much energy does it use?
On a Windows laptop (Intel Core i7-14650HX), GlowLang 1.17.8 used less CPU energy than Python 3.13
on all seven programs: Python used 3.4× to 18.7× as much per pass of the work on six of them, and about 160× on
a plain loop. Node.js 24 used less energy than GlowLang on six (0.39× to 0.74× as much) and more on the
lists and dict program (1.31×). The figures come from the CPU's RAPL energy counter, less the idle draw, in
[RESULTS-energy-windows.md](https://github.com/anshumali19/GlowLang-core/blob/main/benchmarks/RESULTS-energy-windows.md) (`run-benchmarks.ps1`). Repeated runs agree within
about 27%, so read the ratios as rough.

### How do I install GlowLang?
On Windows, from the [Microsoft Store](https://apps.microsoft.com/detail/9P2D8F466LBX) or with
`winget install --id 9P2D8F466LBX --source msstore`. On Linux and macOS, download and unpack the
release with one `curl` command: see [Installing GlowLang](README.md#installing-glowlang).

### How do I run a program?
`glowlang run app.glow`, or just `glowlang app.glow`. With no file, `glowlang` opens a REPL, and
`glowlang check app.glow` reports syntax errors and undefined names without running anything.

### How do I start a project?

`glowlang new myapi` makes a working web API (sign-up, login, a SQLite database and tests), and
`glowlang new mytool --cli` a command-line tool ready to ship as one file. Inside the folder,
`glowlang test` runs the tests, `glowlang watch app.glow` runs the program again each time you
save, `glowlang fmt` tidies the indentation, and `glowlang package` makes one executable to copy
anywhere (`--target linux-x64`, `macos-arm64`, `macos-x64` or `windows-x64` for another system).

### Can it read CSV, YAML, TOML or INI files?
Yes. `import "csv"`, `import "yaml"`, `import "toml"` or `import "ini"` and call `parse` or
`read`; YAML, TOML and INI can be written back with `stringify` or `write`, and `dotenv` loads a
`.env` file. Other standard modules: `template` and `markdown` for HTML, `schema` to check JSON,
`url`, `log`, `lru` (a cache), `collections`, `semver`, `diff`, `cron` (when a schedule next
runs), `retry`, `textwrap` and `humanize`. They are written in
GlowLang and described in the
[language reference](https://github.com/anshumali19/GlowLang-core/blob/main/docs/language_reference.md#18-standard-library);
[benchmarks/libs](https://github.com/anshumali19/GlowLang-core/blob/main/benchmarks/libs/README.md)
times each against Python.

### Is GlowLang like Python?
Close. Blocks end with `end` instead of depending on indentation, and keywords such as `show`,
`when`, `every`, `blueprint`, `give back`, `loop when` and `choose` read like English. The words
known from Python (`if`, `else`, `class`, `print`, `return`, `while`, `match` and others) work too. `//`, `%`, slices, f-strings, comprehensions and named arguments follow
Python's rules, and `...rest` does what `*args` does.

### How do I write a comment?
With `#` to the end of the line, or `/* ... */` across lines. `//` is floor division
(`7 // 2` is `3`), as in Python; it stopped being a comment in 1.8.0.

### Why does GlowLang not use semicolons?
Statements end at the end of the line. Inside open brackets `( [ {` a statement can continue onto
the next lines.

### How do I print something?
Use `show`:
```glow
show "Hello World"
show "x is", x
```
`print` is accepted as another name for `show`.

### Can I do machine learning in GlowLang?
Yes, at a small scale. The `tensor` module has SIMD-accelerated element-wise operations, dot
products and matrix multiplication. Five libraries written in GlowLang cover the usual Python
stack: `glownum` (like NumPy), `glowframe` (like pandas), `glowlearn` (like scikit-learn),
`glowgrad` (autograd and neural networks, like PyTorch) and `glowtext` (text for machine
learning); see [ai_libraries.md](https://github.com/anshumali19/GlowLang-core/blob/main/docs/ai_libraries.md).
The older bundled libraries (`ai`, `glowtorch`, `dataframe`) provide layers, training loops and
CSV loading. CUDA kernels are compiled in only when GlowLang is
built on a machine with NVIDIA's `nvcc`.

### Can threads use several CPU cores?
Threads made with `spawn` share a global interpreter lock, so they overlap waiting (network,
sleep), not computation. For computation, `parallel.map` runs a function over a list on worker
threads, one per core, each with its own interpreter, heap and lock, so they compute at the same
time (since 1.16.0; before, the workers were processes): `import "parallel"`, then
`parallel.map("work.glow", "count_words", files)`. A program that calls it many times can keep its
workers with `parallel.Pool`. See
[Using every core](https://github.com/anshumali19/GlowLang-core/blob/main/docs/process_guide.md#using-every-core-import-parallel)
and [Concurrency](concurrency_and_simd.md).

### Why can't other computers reach my server?
Since 1.16.2 a server started without a host (`Server(8080)`, `http.listen(8080)`) accepts
connections only from the same computer, so a program does not open itself to the network by
accident. Give a host to let others in, as a server in a container or one reached directly must:
`Server(8080, "0.0.0.0")`. A server behind a reverse proxy on the same machine needs no host. See
the [GlowWeb tutorial](https://github.com/anshumali19/GlowLang-core/blob/main/docs/glowweb_tutorial.md).

### Can GlowLang programs be compiled?
`glowlang package` makes a one-file executable that holds the runtime and the program.
`glowlang build --c` (1.16.0) makes the same file with the program's typed `int`, `float` and
`bool` functions compiled to C, and lists which functions went to C and why the others did not.
It works on Linux, macOS (since 1.16.3) and Windows; the Microsoft Store install does not
include the library it links with. See
[compiling typed functions to C](https://github.com/anshumali19/GlowLang-core/blob/main/docs/language_reference.md#compiling-typed-functions-to-c).

### How do I contribute?
All repositories are public and accept pull requests:
* the language, VM, JIT and standard library: [GlowLang-core](https://github.com/anshumali19/GlowLang-core)
  (see its CONTRIBUTING.md);
* packages: [GlowLang-packages](https://github.com/anshumali19/GlowLang-packages);
* examples and documentation: GlowLang-examples and GlowLang-docs.

### Can I use GlowLang commercially?
Yes. Since 1.15.0 GlowLang is licensed under the Apache License 2.0: you may use, change and
redistribute it, including commercially, and sell the programs you write with it. The name
"GlowLang" and its logos stay the marks of its authors. See the
[LICENSE](https://github.com/anshumali19/GlowLang-core/blob/main/LICENSE) and
[NOTICE](https://github.com/anshumali19/GlowLang-core/blob/main/NOTICE).
