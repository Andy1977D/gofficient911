# Changelog – gofficient911

Public release history of **gofficient911** (Windows x64, NVIDIA TensorRT 10).

## V0.6 – 2026-12-30
- New network (same architecture and size, retrained).
- Improved search and time management.
- Syzygy tablebase support (UCI option `SyzygyPath`).
- Optional search log (UCI option `MoveLog`).
- Engine now exits with an error if the GPU cannot be initialised.
- Various bug fixes.

## V0.5 – 2026-12-16 *(First Public Release)*
- Upgraded embedded neural network (~12.8M parameters, 320 channels, 2 Inception blocks + 11 self-attention layers with 20 heads).
- Added built-in NN transposition cache controlled via UCI option `Hash` (default `256 MB`, `0` = off).
- Activated AVX2-vectorized MCTS selection (with automatic SSE2 fallback) and improved tactical search evaluation.
- Added UCI Pondering (`Ponder`, off by default, with `TreePonder` root-level pondering), Chess960 / FRC (`UCI_Chess960`), and optional automatic P-core pinning (`PinCore`, default `-1`, set to `-2` to disable).
- Default search tree reservation increased to `16384 MB` (`TreeMB`, lazy commit, automatically capped at 50 % of free physical RAM at startup), PV display limit raised to 64 plies.
- Full TensorRT 10.16.1 self-contained Windows x64 package (`selftest.bat`, `SHA256SUMS.txt`).

## V0.4 / V0.4b – December 2026 *(Internal Development Milestones)*
- Upgraded network architecture to 12.8M parameters and introduced AVX2 MCTS selection kernels, dynamic time management, root-level tree pondering, and P-core pinning. Not publicly released.

## Version 1 – November 2026 *(Archived Prototype)*
- Initial standalone Windows x64 TensorRT prototype (10.7M-parameter network).
