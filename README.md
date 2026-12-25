# momiji (紅葉)

> **Written in Blood.**

**The Japanese Red Maple edition of [`bonsai`](https://github.com/andiasrafil/bonsai)** — a Git worktree, slim simulator, and UI snapshot CLI written in the **[Blood programming language](https://github.com/anomalyco/blood)** (`0.0.22`).

- **`442 KB`** single native binary (unstripped `--release`, smaller than stripped Rust!).
- **Explicit typed effects (`needs { std.sys.Process, std.sys.Fs, std.sys.Stdio }`)** — zero hidden side effects, zero GC, zero lifetime annotations.
- **23.97x faster** than Bash+Python and **1.34x faster** than Rust on 500-node Android UI XML parsing (`2.88 ms` vs `3.86 ms` vs `69.03 ms`).

## Measured 3-Way Benchmarks (Apple Silicon Mac)

| Metric / Command | `bonsai` (Bash+Python) | `matsu` (Rust) | **`momiji` (Blood)** |
|---|---:|---:|---:|
| **Binary Size (`--release`)** | Script | `477.5 KB` (stripped) | **`442.0 KB`** (unstripped) |
| **`version`** (cold startup) | `7.15 ms` | `2.21 ms` | **`2.17 ms`** |
| **`ui snapshot`** (500-node XML) | `69.03 ms` | `3.86 ms` | **`2.88 ms`** (**24x** vs Py, **1.34x** vs Rust) |

## Build & Test

Requires the [Blood toolchain](https://github.com/anomalyco/blood) (`0.0.22+`):

```bash
blood check
blood test
blood build --release -o ./momiji
./momiji version
```

## Bonsai Ecosystem

- [`bonsai`](https://github.com/andiasrafil/bonsai) — Zero-install Bash+Python edition
- [`matsu`](https://github.com/andiasrafil/matsu) — Rust single-binary edition
- **`momiji`** — **Written in Blood** (this repo)
- [`yubi`](https://github.com/andiasrafil/yubi) — Unified iOS & Android UI automation + Maestro YAML + MCP (Rust)
- [`akayubi`](https://github.com/andiasrafil/akayubi) — `yubi` **Written in Blood**

## License

MIT
