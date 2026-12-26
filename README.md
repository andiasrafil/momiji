# momiji (紅葉)

> **Written in Blood.**

**The Japanese Red Maple edition of [`bonsai`](https://github.com/andiasrafil/bonsai)** — a Git worktree, slim simulator, and UI snapshot CLI written in the **[Blood programming language](https://github.com/anomalyco/blood)** (`0.0.22`).

- **`442 KB`** single native binary (unstripped `--release`, smaller than stripped Rust `557.5 KB`!).
- **Explicit typed effects (`needs { std.sys.Process, std.sys.Fs, std.sys.Stdio }`)** — zero hidden side effects, zero GC, zero lifetime annotations.
- **18.7x–23.1x faster** than Bash+Python and **1.18x–1.43x faster** than Rust on Android UI XML parsing (`3.02 ms` for 500 nodes, `4.14 ms` for 2,000 nodes).

## Measured 3-Way Benchmarks (Apple Silicon Mac)

Median of 10–25 consecutive runs on the same machine:

| Metric / Command | `bonsai` (Bash+Python) | `matsu` (Rust) | **`momiji` (Blood)** | Speedup (`momiji`) |
|---|---:|---:|---:|---:|
| **Binary Size (`--release`)** | Script (`29.3 KB`) | `557.5 KB` (stripped) | **`442.0 KB`** (unstripped) | **21% smaller** vs Rust |
| **`version`** (cold startup) | `7.05 ms` | `2.24 ms` | **`2.11 ms`** | **3.3x** vs Bash+Py |
| **`worktree list`**\* | `94.66 ms` | `61.29 ms` | **`10.54 ms`** | **9.0x** vs Bash+Py |
| **`ui snapshot`** (500-node XML) | `69.69 ms` | `3.56 ms` | **`3.02 ms`** | **23.1x** vs Py · **1.18x** vs Rust |
| **`ui snapshot`** (2,000-node XML) | `77.26 ms` | `5.94 ms` | **`4.14 ms`** | **18.7x** vs Py · **1.43x** vs Rust |
| **`doctor`** (env probe) | `27.79 ms` | `18.99 ms` | **`6.99 ms`** | **4.0x** vs Bash+Py · **2.7x** vs Rust |

<sub>\* Note: `momiji worktree list` parses `git worktree list --porcelain` and computes deterministic ports; `bonsai` and `matsu` additionally run `git status --porcelain` per worktree for dirty-state indicators. For live iOS/Android UI touch benchmarks in Blood, see [`akayubi`](https://github.com/andiasrafil/akayubi).</sub>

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
