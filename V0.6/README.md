# gofficient911 V0.6

Back to the [overview](../README.md).

## Network

| | |
|:---|:---|
| **Parameters** | about 12.8 million (embedded in `gofficient911_V0.6.exe`) |
| **Body** | 320 channels: 2 Inception-style convolution blocks + 11 self-attention layers |
| **Attention heads** | 20 per layer |
| **Output heads** | policy, value (scalar and distribution), action value |
| **Inference** | TensorRT 10.16 (FP16 with CUDA Graphs) |

## Requirements

- **OS & CPU:** Windows 10 or 11 (64-bit), CPU with **AVX2**
- **GPU:** NVIDIA GPU, **Turing or newer** (`sm_75`+: GTX 16xx, RTX 20xx, 30xx, 40xx, 50xx), ~2 GB free VRAM. Older architectures (Pascal GTX 10xx, Maxwell GTX 9xx) are not supported by TensorRT 10.
- **Driver:** NVIDIA Driver **≥ 555.85** (for RTX 50xx: **≥ 572.xx**)
- **RAM:** Search tree reserves up to `TreeMB` (default 16384 MB) of virtual address space, commits physical RAM lazily on demand, and automatically caps itself at **50 % of free physical RAM** at startup.
- **Dependencies:** No Python, no CUDA Toolkit, no cuDNN, and no VC++ Redistributable needed. All required TensorRT DLLs are included in the release archive and must stay in the same folder as the `.exe`.

> **Datacenter GPUs (A100 `sm_80`, H100 `sm_90`, B200 `sm_100`):** The main package includes builder resources for consumer/workstation GPUs (`sm_75`, `sm_86`, `sm_89`, `sm_120`) to stay well below GitHub's 2 GiB asset limit.

## How to Use

1. Download `gofficient911_V0.6_win64.zip` from the [Releases](https://github.com/Andy1977D/gofficient911/releases) page and verify its SHA-256 checksum.
2. Extract the archive into its own folder, e.g. `C:\Engines\gofficient911_V0.6\`.
3. **Run `selftest.bat` once before the first game.**
   TensorRT engines are hardware- and driver-specific and cannot be distributed pre-built. On the first run (and again after every GPU or driver change), `gofficient911` builds and benchmarks the optimal engine for your exact GPU from the embedded ONNX network and caches it in `%LOCALAPPDATA%\gofficient911\engines\`. This takes about **1 to 5 minutes** once; all subsequent starts take only a few seconds. Running `selftest.bat` prevents GUI timeouts on the first game. If the GPU engine cannot be started (driver, GPU, DLL, video memory), the engine reports `info string error: ...` and exits.
4. Add `gofficient911_V0.6.exe` to your UCI GUI or match runner (Cute Chess, fastchess, Arena, BanksiaGUI, ...).

## UCI Options

| Option | Type | Default | Description |
|:---|:---|:---|:---|
| `Hash` | spin | `256` | Built-in NN transposition cache size in MB (`0`–`65536`; `0` = disabled, `256 MB` ≈ 570k cached positions). |
| `Threads` | spin | `1` | Accepted for UCI/GUI compatibility; no effect (one search thread feeds the GPU). |
| `TreeMB` | spin | `16384` | Maximum search tree memory in MB (`256`–`262144`). Committed lazily and capped at 50 % of free physical RAM at start. Lower this (e.g. `2048`–`4096`) when running multiple matches concurrently on machines with ≤ 32 GB RAM. |
| `MoveOverhead` | spin | `30` | Safety margin per move in ms (`0`–`5000`) for GUI/system latency. |
| `Ponder` | check | `false` | Enables UCI pondering (off by default for CCRL/rating-list testing). |
| `TreePonder` | check | `true` | Only active when `Ponder=true`. Searches from the position immediately after our move so all likely opponent replies share GPU batches and tree reuse works even on ponder misses. |
| `OwnBook` | check | `false` | Accepted for compatibility; no built-in opening book. |
| `UCI_Chess960` | check | `false` | Enables Chess960 / FRC castling notation (`king takes rook`). |
| `SyzygyPath` | string | `<empty>` | Folder(s) with Syzygy tablebases (not included), several folders separated by `;`. Also available as `--syzygy <folder>`. |
| `MoveLog` | string | `<empty>` | Optional CSV log, one line per search (off by default). |
| `EngineBuilds` | spin | `4` | Number of TensorRT build candidates (`1`–`8`) benchmarked on first start. Lowering to `1` speeds up the initial build at a small potential NPS cost. |
| `EngineCache` | string | `<empty>` | Custom directory for cached TensorRT engine files (`<empty>` = `%LOCALAPPDATA%\gofficient911\engines`). |
| `PinCore` | spin | `-1` | CPU core pinning (`-1` = auto free P-core [default], `-2` = disabled / OS scheduler, `0..63` = fixed logical core). **Set to `-2` if other engines/tasks are being affected.** |

## Notes for Testers

- **One instance per GPU** is strongly recommended for consistent strength and timing. Multiple instances on the same GPU work safely (build mutex prevents cache races) but share GPU throughput.
- **Shared machines:** By default the engine pins itself to one CPU core and raises its priority. If other engines run on the same machine, set `PinCore` to `-2`.
- **Time controls:** Supports incremental (e.g. CCRL Blitz `2'+1"`), classical repeating (`movestogo`, e.g. CCRL `40/15`), `movetime`, `nodes`, and `infinite`.
- **Score output:** Centipawns mapped from the network's Q value via `cp = 400 * atanh(q / 0.9)` (mate range `±1500..±10000`).
- **Known limitations:** No multi-GPU search, no own opening book.

## Strength Estimate

On the author's reference machine (**RTX 4070 Ti + Intel Core i7-13700K**, ~24,000–30,000 effective NPS incl. NN cache hits):

- **Estimated CCRL Blitz (`2'+1"` scaled) strength:** about **`3700+` Elo** (depends strongly on GPU speed; benchmarked against Clover 9.1, Stockfish 16, Icarus 1.0, and Titan 1.1.0).

## Release Files & SHA-256 Checksums

- Archive: `gofficient911_V0.6_win64.zip` (`925.5 MB`)
- Executable: `gofficient911_V0.6.exe` (`49.3 MB`)

```text
9fa2bbeddfaa34fbba44b33a1532e14bbf33e6e094770d212018b11aa8bd635d *gofficient911_V0.6_win64.zip
58a27ef32152f3af0b80a9cc9435d901c79850b96f8bcea00dedf7052737cc32 *gofficient911_V0.6.exe
```
