# gofficient911

**gofficient911** is a UCI chess engine that combines a neural network with Monte Carlo Tree Search (MCTS / PUCT).
The neural network runs on an NVIDIA GPU via TensorRT 10; the search tree runs on the CPU.

| | |
|:---|:---|
| **Author** | Andreas Gotter, Aachen, Germany |
| **Protocol** | UCI (incl. Chess960 / FRC and Pondering) |
| **Platform** | Windows 10 / 11 64-bit (AVX2), NVIDIA GPU (Turing or newer) |
| **Current version** | [V0.5](V0.5/) |
| **License** | Freeware binaries, all rights reserved (see [LICENSE.txt](LICENSE.txt)). Source code is not public yet; an open-source release is planned. |

## Versions

| Version | Status | Release Notes & Checksums |
|:---|:---|:---|
| **V0.5** | Current release | [V0.5/README.md](V0.5/README.md) |
| V0.4 / V0.4b | Internal development milestones (not publicly released) | — |
| Version 1 | Archived prototype | [Version1/README.md](Version1/README.md) |

Downloads are published under **[GitHub Releases](https://github.com/Andy1977D/gofficient911/releases)** together with `SHA256SUMS.txt`.

## Highlights (V0.5)

- **Self-contained Windows binary:** Neural network embedded in the `.exe` (no separate weights file, no Python, no CUDA toolkit or cuDNN installation required).
- **Neural network:**
  - about 12.8 million parameters
  - 320 channels: 2 Inception-style convolution blocks followed by 11 self-attention (transformer) layers with 20 attention heads each
  - output heads: policy, value (scalar and distribution), and action value
- **Search & UCI features:**
  - MCTS / PUCT with AVX2-vectorized selection and tree reuse across moves
  - Built-in NN transposition cache controlled via UCI `Hash` (default `256 MB`)
  - Full UCI time management (`wtime`/`btime`/`winc`/`binc`, `movestogo` for classical time controls like 40/15, `movetime`, `nodes`, `infinite`)
  - Pondering supported (`Ponder` default `false` for tournament compliance)
  - Chess960 / FRC supported (`UCI_Chess960`)

## Quick Start

1. Download the release archive (`gofficient911_V0.5_win64.zip`) from GitHub Releases and verify its SHA-256 checksum.
2. Unpack it into its own folder (e.g. `C:\Engines\gofficient911_V0.5\`). Keep all included DLLs in the same folder as the `.exe`.
3. **Important before the first game:** Run `selftest.bat` once. It verifies your GPU/driver and builds the TensorRT engine for your specific GPU (1–5 minutes, cached automatically).
4. Register `gofficient911_V0.5.exe` in your UCI GUI or match runner (Cute Chess, fastchess, Arena, BanksiaGUI, Nibbler, ...).

## System Requirements

- Windows 10 or 11 (64-bit), CPU with **AVX2**
- **NVIDIA GPU**, Turing architecture or newer (`sm_75`+: GTX 16xx, RTX 20xx, 30xx, 40xx, 50xx; ~2 GB free VRAM)
- **NVIDIA Driver ≥ 555.85** (CUDA 12.5 / TensorRT 10.16; RTX 50xx requires ≥ 572.xx)
- System RAM: search tree uses up to `TreeMB` (default 16 GB virtual reservation, committed on demand and automatically capped at 50 % of free physical RAM at startup)

## Training Data

The training data comes from several sources:

- publicly available Stockfish evaluations (the publicly downloadable Lichess evaluation database), with quality filters
- self-generated positions evaluated with Stockfish 16
- publicly available engine games (CCRL)
- games and positions together with evaluations by the engine itself

Further technical details (data proportions, filter criteria, training and search) are planned for a later publication.

## AI Assistance

The engine design, strategy, and all design decisions, all experiments, training variations and search algorithm advances are defined by the author. AI was used for code optimization, automated test runs, automated evaluation and generation and execution of many helping scripts.

## Credits

- [NVIDIA TensorRT](https://developer.nvidia.com/tensorrt) for GPU inference (runtime DLLs redistributed under the NVIDIA license; see [NOTICE.txt](NOTICE.txt))
- [chess-library](https://github.com/Disservin/chess-library) (MIT License) for board representation and move generation
- The general approach of combining a neural network with MCTS follows AlphaZero and [Leela Chess Zero](https://lczero.org/).
- [Stockfish](https://stockfishchess.org/) for evaluations used in training data
- [Lichess](https://database.lichess.org/) for the public evaluation database
- [CCRL](https://computerchess.org.uk/ccrl/) for publicly available engine games

## Contact & Bug Reports

Please open an issue in this repository.
