# LML_Kit — Coding Guide for Claude Code

## Project overview
Python library (`lml_kit`) of LAS and LML detectors for large wireless systems
(CDMA, MIMO, delay-Doppler/OTFS). Theory follows References [1], [2] in README.md.
Simulation scripts for papers and proposals live OUTSIDE this folder, in each
paper's or proposal's own folder, and import `lml_kit`.

## Core design rule
Detectors take `(y, H, sigma2)` and return hard ±1 decisions. They must not depend
on any application. Applications only build `H` (in `lml_kit/channels/`).

## System-model conventions
- Real-valued model `y = H b + n`; `b ∈ {±1}^K`; `H` has shape `(N, K)`.
- Load `alpha = K / N` (bits/dimension).
- Symbol energies are folded into the columns of `H` (unequal energy = unequal
  column norms). Default: unit-norm columns, so `Eb = 1`.
- Noise variance `sigma2` per real dimension; `Eb/N0 = Eb / (2 sigma2)`.
- Complex systems (QPSK, OTFS) are converted to the real equivalent with
  `modulation.complex_to_real`; then `Eb` is the mean squared column norm of the
  real `H`.
- Indexing starts at 0. Delay-Doppler grid: Doppler index k in [0, N),
  delay index l in [0, M); vector index n = k*M + l.
- Random numbers: always pass a `numpy.random.Generator` (`rng`); no global seeds.

## Coding conventions
- Python 3.10+, PEP 8, type hints and NumPy-style docstrings on public functions.
- NumPy + SciPy (sparse) + Numba. PyTorch is planned for a future `lml_kit/deep/`
  subpackage (unfolded / deep LAS) and must stay optional.
- Inner sequential loops (LAS) go in Numba `@njit` kernels.
- Export public functions in `lml_kit/__init__.py`.

## Testing
Every new public function needs a pytest test in `tests/`. Key invariants:
- SLAS output is a local ML point (no single flip lowers ||y - Hb||^2).
- Exhaustive ML has the lowest cost of all detectors on small systems.
- Dense and sparse SLAS give identical results from the same start.

## Ask before doing
- Changing detector algorithms or their stopping rules (scientific impact).
- Changing SNR / energy normalization conventions.
- Adding new dependencies.
