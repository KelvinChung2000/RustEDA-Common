<p align="center">
  <img src="docs/assets/rusteda-common-wordmark.svg" alt="RustEDA Common — Typed arenas, formats &amp; compute" width="360">
</p>

<p align="center">
  <strong>Shared libraries for chip design tools implemented in Rust.</strong><br>
  <a href="https://lab-emi.github.io/RustEDA/modules/rusteda-common/">Documentation</a> ·
  <a href="https://github.com/lab-emi/RustEDA">RustEDA Suite</a> ·
  <a href="https://lab-emi.github.io/RustEDA/shared-foundation/">Shared Workflow</a> ·
  <a href="https://lab-emi.github.io/RustEDA/benchmarks/">Benchmarks</a> ·
  <a href="docs/development-status.md">Development Status</a> ·
  <a href="LICENSE">Apache-2.0</a>
</p>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/rusteda-common-banner.svg">
  <img src="docs/assets/rusteda-common-banner.gif" alt="RustEDA Common architecture: standard EDA formats parsed into generational arenas, mmap workspace revisions, and contiguous SoA/CSR compute views" width="1200">
</picture>

## Working with the shared crates

The tools share typed handles, parsers and workspace revisions. Check the
format specifications before importing a design. A successful parse does
not establish full language or library support.

| Crate | Responsibility | Key Contracts & Supported Formats |
| --- | --- | --- |
| **`rusteda-core`** | Generational arena IRs (`InstId`, `NetId`, `PinId`, `CellId`) & per-DB `SymbolInterner` | Zero global mutable state; strict separation of mutable IR from read-only compute views |
| **`rusteda-formats`** | Parsers for documented format subsets | Verilog, SystemVerilog, Liberty (`.lib` NLDM 1D–3D), SDC, SPEF (`.spef.gz`), BLIF, AIGER across `SKY130A`, `IHP SG13G2`, and `GF180MCU D` |
| **`rusteda-workspace`** | Daemonless revisioned disk workspaces (`workspace.lock`, `memmap2` `.rbin` side-tables) | `--base-rev` optimistic concurrency (`REVISION_CONFLICT`); shared zero-copy concurrent reads for CLI, agents & Studio |
| **`rusteda-compute`** | Contiguous SoA/CSR compute kernels (`cpu` Rayon baseline, optional Metal and CUDA), shared sparse/EDA kernels & 6D `--device auto` scheduler | `DeviceChoice` (`auto` default, `$RUSTEDA_DEVICE`), `HardwareProfile` × `WorkloadProfile` roofline/occupancy/VRAM/cold-start model, guaranteed CPU fallback under `auto` |
| **`rusteda-cli-common`** | Shared `rusteda.v1` JSON envelope, `--device`/`--threads`/`--format`/`--progress` CLI contract, shell-safe handles (`rev1`, `path1`, `sel1`) & coded errors | Structured machine-readable CLI contracts with explicit scope & device-selection telemetry for participating commands |

## Choosing a device

For commands that expose `--device`, use `--device cpu` to establish a
reference. An automatic selection can use the CPU even on a host with a
GPU. Check the reported backend on the actual workload before attributing
timings to a device. A command that requests a specific GPU backend can
fail if the corresponding feature or driver is missing.

## Quick Start

```sh
# Test all five foundation crates (or via superproject: ./dev test RustEDA-Common)
cargo test --workspace

# Verify CPU-only, Metal, and CUDA feature matrices (including safe CPU fallback under auto)
cargo test -p rusteda-compute --no-default-features
cargo test -p rusteda-compute --features metal
cargo test -p rusteda-compute --features cuda

```

## Specifications & Contracts

- [Core Models & Netlist IR](docs/specs/core/README.md) · [Workspace & Binary Tables](docs/specs/workspace/README.md) · [Compute Kernels & Device Scheduler](docs/specs/compute/README.md)
- [Verilog](docs/specs/verilog/verilog.md) · [Liberty](docs/specs/liberty/liberty.md) · [SDC](docs/specs/sdc/sdc.md) · [SPEF & Connectivity CLI](docs/specs/rusteda-cli/README.md)

## Scope and limits

From the suite root, run `python3 ./dev shared` to compare the pinned
Git revision, manifest and specification mirrors. This checkout owns
the canonical specifications. Each consumer chooses which CLI options
and format subsets to expose.

## License

See the [Apache license](LICENSE), [project notice](NOTICE) and
[third-party notices](THIRD_PARTY_NOTICES.md).
