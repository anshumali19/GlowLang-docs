# Examples

Complete example programs live in the
**[GlowLang-examples](https://github.com/anshumali19/GlowLang-examples)** repository:

* [Excel workbook](https://github.com/anshumali19/GlowLang-examples/blob/main/reports/workbook.glow) writes a sheet of order totals.
* [Gzip round trip](https://github.com/anshumali19/GlowLang-examples/blob/main/reports/compress.glow) limits the unpacked size.
* [Mail draft](https://github.com/anshumali19/GlowLang-examples/blob/main/reports/draft.glow) prepares an attachment offline.
* **HTTP server**: routes and responses with the built-in `http` module and a blueprint.
* **JSON**: parsing, producing, path queries and pretty-printing.
* **Database**: creating, filling and querying a SQLite database with the `database` package.
* **AI**: SIMD matrix multiplication, a small neural network, and training a linear model on a
  CSV file.
* **Native modules**: JSON, BLAKE3 hashing, INT4 weights, socket polling and PNG headers in one
  pipeline.

Each example runs with the current GlowLang build; the repository README lists which ones need a
package installed with `gdu` first.
