# gofficient911

**gofficient911** is a UCI chess engine that combines a neural network with Monte Carlo tree search (MCTS, PUCT).
The network runs on an NVIDIA GPU through TensorRT; the search runs on the CPU.

| | |
|:---|:---|
| Author | Andreas Gotter, Aachen, Germany |
| Protocol | UCI |
| Platform | Windows 10/11 64-bit, NVIDIA GPU |
| Current version | [Version 1](Version1/) (in preparation, no download yet) |
| License | Freeware binaries, all rights reserved. Source code is not public yet; an open-source release is planned. |

## Versions

| Version | Status | Folder |
|:---|:---|:---|
| 1 | in preparation (engine build and tests running) | [Version1/](Version1/) |

Each version has its own folder with a README (network, requirements, options, how to use).
Downloads will be published as GitHub releases of this repository, together with SHA-256 checksums.

## Network (Version 1)

- About 10.7 million parameters
- 320 channels; 2 Inception blocks followed by 9 attention layers with 8 heads each
- Output heads: policy, value and two auxiliary heads

## Training data

The training data comes from several sources:

- publicly available Stockfish evaluations (the publicly downloadable Lichess evaluation file), with quality filters
- self-generated positions, evaluated with Stockfish 16
- publicly available games (CCRL)
- games and positions together with evaluations by the engine itself

Further details (data proportions, filter criteria, training and search) will follow with a paper.

## AI assistance

This engine was developed with the help of AI coding assistants. The design decisions, the experiments
and the responsibility for the engine lie with the author.

## Credits

- [NVIDIA TensorRT](https://developer.nvidia.com/tensorrt) for GPU inference (runtime DLLs redistributed under the NVIDIA license)
- The general approach of a neural network with MCTS follows AlphaZero and Leela Chess Zero.
- [Stockfish](https://stockfishchess.org/) for evaluations used in training data
- [Lichess](https://database.lichess.org/) for the public evaluation database
- [CCRL](https://computerchess.org.uk/ccrl/) for publicly available engine games

## Contact

Questions and bug reports: GitHub issues of this repository.
