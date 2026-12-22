---
title: RustEDA Common
description: Shared Rust libraries for formats, design data, workspaces and computation.
---

# RustEDA Common

Use the crate map to find the canonical specifications. Check format
limitations before passing a design between tools.

## Crate Map

| Crate | Role | Specification |
| --- | --- | --- |
| `rusteda-core` | Generational arenas (`InstId`, `NetId`, `PinId`, `CellId`) & per-DB interning | [Core specs](specs/core/README.md) |
| `rusteda-formats` | Strict Verilog, Liberty (NLDM 1D–3D), SDC, SPEF, BLIF, AIGER parsers (`SKY130A`, `IHP SG13G2`, `GF180MCU D`) | [Verilog](specs/verilog/verilog.md) · [Liberty](specs/liberty/liberty.md) · [SDC](specs/sdc/sdc.md) |
| `rusteda-workspace` | Daemonless `workspace.lock`, `--base-rev` guard & `memmap2` `.rbin` tables | [Workspace specs](specs/workspace/README.md) |
| `rusteda-compute` | CPU/Metal/CUDA SoA/CSR compute kernels, shared EDA linear-algebra shaders & 6D `--device auto` scheduler | [Compute specs](specs/compute/README.md) |
| `rusteda-cli-common` | Unified `--device`/`--threads`/`--format`/`--progress` CLI options, `rusteda.v1` JSON envelope & coded diagnostics | [CLI specs](specs/rusteda-cli/README.md) |

## Checking a consumer

A shared CLI option is available only where the consuming tool exposes
it. Check the command's help and inspect the backend in its run report.
See [development status](development-status.md) for implementation details.
