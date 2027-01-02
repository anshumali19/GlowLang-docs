# GlowLang Roadmap

The current release is **1.17.8** ([release notes](https://github.com/anshumali19/GlowLang-core/blob/main/docs/release_notes_1.17.8.md)).

## Done

* ✅ Register-based bytecode VM with JIT compilers for x86-64 (Windows x64 and System V ABIs) and
  ARM64 (Apple silicon, ARM Linux), including compilation of hot loops.
* ✅ Generational garbage collector: most collections look only at new objects.
* ✅ Natural-language syntax: `show`, `when`/`eif`/`otherwise`, `every`, `is in`, `blueprint`,
  `action`, `ask`.
* ✅ `match` / `case`, `enum`, sets, `try` / `catch` / `finally`, unpacking, named arguments,
  `...rest` / `...spread`, `??` and `?.`, slice steps, bitwise operators, Python-style `//`.
* ✅ Exact integers of any size, closures, f-strings with expressions, list/dict/set/string methods.
* ✅ SIMD tensors (AVX2/FMA chosen at run time), SQLite, PostgreSQL, HTTP server and client,
  WebSockets, JSON, regular expressions, BLAKE3 and SHA-256, JWT and OAuth / OpenID Connect.
* ✅ AI libraries written in GlowLang: `glownum`, `glowframe`, `glowlearn`, `glowgrad`, `glowtext`.
* ✅ `gdu` package manager and the GlowLang-packages registry.
* ✅ Language Server Protocol support and editor integrations (VS Code, Neovim, Sublime, Helix,
  JetBrains).
* ✅ Continuous integration on Windows, Linux (with AddressSanitizer, interpreter-only and GC
  stress runs) and macOS; more than 400 test programs with checked output, also run under
  ThreadSanitizer.
* ✅ Releases built and tested by CI for Windows x64, Linux x64 and macOS (Apple silicon and
  Intel), and a Microsoft Store version signed by Microsoft.
* ✅ Generators (`yield`, `yield from`, `next`) and `with` blocks for resources (1.9.0).
* ✅ Decorators on functions and methods (`@cache`), `**opts` / `**dict`, multi-line input in
  the REPL, and named-argument calls matched when the program is compiled (1.10.0).
* ✅ `parallel.map` over worker processes for every core, `close()` for generators, decorators
  on trait methods, named arguments matched when compiling for methods and constructors, and
  functions using `show` or `throw` compiled (1.11.0).
* ✅ Tools: `glowlang new` (a web API or, with `--cli`, a command-line tool), `glowlang watch`
  (restart on save), `glowlang test`, `glowlang fmt`, and `glowlang package --target` to build a
  one-file program for another system; error messages with "did you mean" and the block that is
  missing its `end`; line editing and history in the REPL; spawned threads reused and a GIL
  switch interval, which made concurrent web servers up to 22× faster (1.12.0).
* ✅ Standard modules written in GlowLang: `csv`, `toml`, `yaml`, `dotenv`, `template`, `markdown`,
  `schema`, `url`, `log`, `lru`, `collections`, `semver` and `diff`, each timed against Python;
  GlowWeb keep-alive, cookies and `PATCH` routes; regular expressions compiled once (1.13.0).
* ✅ `cron`, `ini`, `retry`, `textwrap` and `humanize`; writing TOML and YAML; YAML anchors; JSON
  Schema `format` checks; shortest diffs in linear space; faster `toml`, `csv`, `url` and
  `semver` (1.14.0).
* ✅ Apache License 2.0; `parallel.Pool` keeps worker processes between calls; time per function
  in `glowlang profile`; a C/C++ embedding API; `libX11` loaded only for windows; faster text
  comparisons (1.15.0).
* ✅ Declared types for parameters, return values and variables; `glowlang build --c` to
  compile typed functions to C; module permissions; `threads.lock()`; `parallel` workers as
  threads with their own interpreter, heap and lock; `fs.watch`; the playground in the browser
  (1.16.0).
* ✅ Servers listen on the same computer only unless given a host; `time()`; response headers
  with line breaks and hidden files in static folders refused; faster float printing and
  `parallel` transfers (1.16.2).
* ✅ `glowlang build --c` on macOS; `parallel` workers idle for 10 seconds are freed (1.16.3).
* ✅ Releases and registry packages signed and checked by `gdu`; `fs.read` and `fs.write` keep
  every byte; `tcp.connect`; limits for slow web clients; fixes in `http.request` and the Redis
  client; hardened builds (1.16.4).
* ✅ `glowlang run --allow` limits a whole program, through the kernel on Linux; GlowWeb waits
  for all connections in one loop; fuzzing fixes in the TOML, YAML, CSV and INI readers; fewer
  page faults with `parallel` workers (1.16.5).
* ✅ Dict keys hashed with seeded SipHash; faster dicts that use less memory; 2 MB pages on
  Linux; a seccomp filter for `glowlang run --allow`; build provenance for releases; nested
  functions with their own scope (1.16.6).
* ✅ Typed number buffers; conditions on text, lists and numbers right in compiled code; idle
  WebSockets on Windows no longer wake once a second (1.16.7).
* ✅ C functions take buffers without a copy; endless method recursion raises an error in
  compiled code too; two fixes in `glowlang build --c` (1.16.8).
* ✅ Files of numbers open as buffers with `fs.mmap_buffer`; `fs.write` and `fs.append` save
  buffers; fixes for many threads at once, `fs` paths on Windows, and `fs.copy` onto the same
  file (1.16.9).
* ✅ Buffer reads and writes in compiled code; faster sorting, start-up and, on Linux, busy web
  servers; `glowlang build --c` reads buffers and compiles simple loops that write them;
  `glowlang profile --energy`; several ways around module permissions closed (1.16.10).
* ✅ Workers read shared buffers without a copy, and write one together with `parallel.fill`;
  `fill` and `copy_from` for buffers; list comprehensions, `//`, and lambdas and nested functions
  that use outer variables run as compiled code; seven bugs fixed (1.17.0).
* ✅ GlowLang's own words for statements that only had names known from other languages (`give back`,
  `loop when`, `hand out`, `using`, `choose` / `option`, `attempt` / `always`), with the old ones still
  working; new methods such as `find_last`, `cut_at`, `get_or_add` and `in_order`; faster `throw`,
  `join` and big-number division; fixes for bugs that gave wrong results (1.17.1).
* ✅ Loops over numbers, lists, texts and object fields keep their variables in CPU registers, and small
  functions are written into them; `glowlang check` finds undefined names; `gdu` on Windows no longer
  runs a `curl.exe` or `tar.exe` found in the current folder (1.17.2).
* ✅ More loops stay in the fast code: `for each i in range(n)` without building a list, rounding,
  `math.sqrt`, `math.pi`, `l[-1]`, shifts by a variable and comparing with `none` (1.17.3).
* ✅ Faster function calls, lists of 5 to 16 items, `split`, sorting numbers and `replace` (1.17.4).
* ✅ `xml`, `decimal`, `stats`, `msgpack` and `one_time`; `tcp.tls`; more names from Python; faster texts,
  dicts, sets, function values and default arguments (1.17.5).
* ✅ Excel export, SMTP mail, gzip, and `uint8` buffers for `conn.send`, HTTP request bodies and
  `crypto.base64`. The checker warns about missing modules (1.17.6).
* ✅ Running out of memory as an error that `catch` handles; faster `math` functions in loops, loops over
  texts, sets, list slices and big numbers (1.17.7).
* ✅ Fixes for what deliberately harsh testing found: security problems in the web server and in libraries,
  crashes with very large programs, and wrong results; faster dicts in loops and big numbers (1.17.8).
* ✅ Faster than CPython 3.14 on every program in the benchmark set (1.9×–14.0×,
  measured with 1.17.8), and compared with nine more languages on the same programs.
* ✅ Energy measured on Windows with the CPU's RAPL counter: Python 3.13 used 3.5×–17.0× as
  much energy as GlowLang on six programs and about 170× on a plain loop, and Node.js 24 less than
  GlowLang on six of the seven (1.17.7).

## Next

* ⏳ **`spawn` threads on several cores**: `parallel` workers already compute on every core,
  each with its own heap, but threads made with `spawn` still share one interpreter lock.
* ⏳ **A code signature on the Windows zip**, so that it runs without SmartScreen warnings. (All
  downloads already come with a signed checksum file, which `gdu` checks.)

## Later

* 🚀 Testing the service clients against the live services (payment, messaging and cloud APIs);
  today they are tested against mock servers that check every request.
* 🚀 More standard-library modules and community packages.
* 🚀 GPU tensor operations beyond the optional CUDA kernels.
* 🚀 Better debugging and profiling tools.
