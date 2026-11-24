# gofficient911 Version 1

**Status:** in preparation. The engine and the network are fixed; the standalone Windows executable is being built and tested.
This page describes Version 1 as it will be released. Details marked *planned* can still change.

Back to the [overview](../README.md).

## Network

| | |
|:---|:---|
| Parameters | about 10.7 million |
| Body | 320 channels, 2 Inception blocks, then 9 attention layers |
| Attention heads | 8 per layer |
| Output heads | policy, value, two auxiliary heads |
| Inference | TensorRT, FP16 |

## Requirements

- Windows 10 or 11, 64-bit
- NVIDIA GPU, Turing (RTX 20xx) or newer. Tested so far on an RTX 4070 Ti (12 GB).
- Current NVIDIA driver with CUDA 12 support (driver 528 or newer)
- RAM: the search tree uses up to 12 GB, but never more than half of the free RAM at start-up (see `TreeMB`)
- No Python, no CUDA toolkit and no TensorRT installation needed; all required DLLs are in the package (*planned*)

## How to use

1. Download the release archive and check its SHA-256 checksum.
2. Unpack it into a folder of its own, for example `C:\Engines\gofficient911_v1\`.
3. Optional: run `selftest.bat` once (*planned*). It checks GPU and driver and builds the TensorRT engine in advance.
4. Add `gofficient911.exe` to your UCI GUI or match runner (Cute Chess, fastchess, Arena, Banksia, ...).

**First start:** TensorRT engines are tied to the GPU and the driver. On the first start the engine builds one for your
GPU from the embedded network and stores it in a cache next to the exe. This takes a few minutes once; later starts take
seconds. If you change the GPU or the driver, the engine is built again.

## UCI options (*planned*)

| Option | Default | Effect |
|:---|:---|:---|
| `TreeMB` | 12288 | Upper limit of the search tree in MB. Memory is only taken as the tree grows, and never more than half of the free RAM. |
| `Hash` | 256 | Accepted for compatibility, no effect (the search tree replaces the hash table). |
| `Threads` | 1 | Accepted for compatibility, no effect (the network runs on the GPU). |
| `MoveOverhead` | 50 | Time reserve per move in ms for GUI and communication delays. |
| `UCI_Chess960` | false | Chess960 support. |

Pondering is not supported; please test with ponder off.

## Notes for testers

- One engine instance per GPU gives the most reliable results. Several instances on one GPU work but share its speed.
- `Hash` and `Threads` have no effect; there is no need to change them.
- Tablebases are not used.
- Time management uses the clock, the increment and `movestogo` (for example 40/15).

## Development tests

On the author's machine (i7-13700K, RTX 4070 Ti, about 25,000 nodes per second):

- 40 moves in 15 minutes, 8 games against Stockfish 16 (1 thread): 0 wins, 7 draws, 1 loss.
- Blitz reference games under CCRL-equivalent conditions are running; a rating estimate will follow.

## Files

Checksums of the release files will be listed here.
