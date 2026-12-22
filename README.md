<p align="center">
  <img src="docs/assets/rusteda-common-wordmark.svg" alt="RustEDA Common — Typed arenas, formats &amp; compute" width="360">
</p>

# RustEDA-Common

Shared libraries for chip design tools implemented in Rust.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/rusteda-common-banner.svg">
  <img src="docs/assets/rusteda-common-banner.gif" alt="RustEDA Common architecture: standard EDA formats parsed into generational arenas, mmap workspace revisions, and contiguous SoA/CSR compute views" width="1200">
</picture>

## What it does

RustEDA-Common gives the suite a common representation of cells, nets and
pins. A parser interns names in a design database. An analysis can then read
dense arrays of integer handles without copying names into every edge.
When a user saves a design, the workspace records a revision that other tools
can open and inspect.

Start with the [crate map](docs/index.md) to find the owner of a type or
format. This repository maintains the canonical [specifications](docs/specs).
Changes to those contracts can affect several engines at once.

## Try it

From this checkout, use Python and the pinned Rust toolchain to verify
the shared manifest and exercise the core data structures. These commands
run without a process design kit.

```console
$ python3 scripts/shared_manifest.py --check
$ cargo test --locked -p rusteda-core
```

Read any manifest difference before changing a consumer's dependency.
A passing core test covers the in-memory representation. A consumer still
needs to test its own import and export path.

## Use it with other tools

Choose a parser for the input you have. For example, read a structural
[Verilog netlist](docs/specs/verilog/netlist.md), associate its cells with a
[Liberty](docs/specs/liberty/liberty.md) library and apply the supported
[SDC](docs/specs/sdc/sdc.md) constraints. Check the units at each boundary.
The [workspace contract](docs/specs/workspace/README.md) explains how to
bind an edit to the revision that produced a report.

## How it is checked

Tests exercise arena lifetimes, connectivity and name lookup. The manifest
records the shared files for review. In the [suite](https://github.com/lab-emi/RustEDA),
run `python3 ./dev shared` from the repository root to compare the checked-out
revision with dependency pins and specification mirrors. Resolve any
difference before comparing results across engines.

## Results

A matching manifest tells you which contracts the tools share. It cannot
establish equal coverage across consumers. Check each engine's diagnostics
for unsupported constructs and missing data.

## Limits

Handles belong to a particular database. Resolve names again after importing
another design. Parsers implement documented subsets, and a valid parse can
still leave a cell unbound. Automatic device selection may run on the CPU.
Check the recorded backend before attributing a result to an accelerator.

## Acknowledgements

The contracts draw on published format descriptions and the work of the
Rust community. See the [bibliography](docs/references.bib) and
[third-party notices](THIRD_PARTY_NOTICES.md) for sources and terms.

## Contribute and license

Include a minimal input, expected diagnostic and regression test with a
format change. Update the canonical specification here before refreshing
dependent repositories. Sign off contributions with `git commit -s`.
See the [Apache license](LICENSE) and [project notice](NOTICE).
