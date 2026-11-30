# LML_Kit

LML_Kit (`lml_kit`) is a Python library of likelihood ascent search (LAS) and local
maximum-likelihood (LML) detectors for large wireless systems, developed at the
Applied and Embodied AI (AEAI) Lab, Electrical Engineering Department, The City
College of New York.

It supports modeling, simulation, and large-system performance analysis of symbol
detection in channels of the form

    y = H b + n,

where `b` is a vector of ±1 symbols (BPSK, or the real equivalent of QPSK),
`H` is the effective channel matrix, and `n` is white Gaussian noise. Applications
include random-spreading CDMA, large MIMO, and delay-Doppler (OTFS) channels for
high-mobility Next-G links.

## Design principle

Detectors see only `(y, H, sigma2)`. They know nothing about the application.
A new application (CDMA, MIMO, OTFS, future waveforms) only supplies its own `H`
through a channel module; the detectors are reused unchanged.

## Package layout

| Module | Contents |
|---|---|
| `lml_kit.config` | `SystemConfig`, Eb/N0 ↔ noise-variance conversion |
| `lml_kit.modulation` | BPSK/QPSK generation, complex → real-equivalent model |
| `lml_kit.channels` | random spreading / i.i.d. Gaussian channels; MC-OTFS delay-Doppler channel |
| `lml_kit.detectors` | MF, ZF, MMSE; SLAS (dense and sparse, Numba); exhaustive ML for small K |
| `lml_kit.theory` | single-user bound, large-system MMSE BER |
| `lml_kit.analysis` | column cross-correlation statistics of `H` |
| `lml_kit.metrics` | BER |
| `lml_kit.sim` | Monte Carlo BER engine |

## Install

From the `LML_Kit` folder:

    pip install -e .            # library
    pip install -e .[dev]       # plus pytest and matplotlib

## Quick example

```python
import numpy as np
import lml_kit as lk

rng = np.random.default_rng(0)
K, N = 512, 512                              # load alpha = K/N = 1
H = lk.random_spreading(N, K, rng)
b = lk.bpsk_symbols(K, rng)
sigma2 = lk.ebn0_to_sigma2(8.0)              # Eb/N0 = 8 dB, unit Eb
y = H @ b + np.sqrt(sigma2) * rng.standard_normal(N)

b_mmse = lk.mmse(y, H, sigma2)
b_slas = lk.slas(y, H, sigma2, init=b_mmse)
print(lk.ber(b_mmse, b), lk.ber(b_slas, b))
```

## Testing

    pytest

## References
[1] Y. Sun, "A family of likelihood ascent search multiuser detectors: approaching
optimum performance via random multicodes with linear complexity," IEEE Trans.
Commun., 57(8), 2215–2220 (2009).

[2] Y. Sun, L. Zheng, P. Zhu, and X. Wang, "On optimality of local maximum-likelihood
detectors in large-scale MIMO channels," IEEE Trans. Wireless Commun., 15(10),
7074–7088 (2016).

## Contact
Yi Sun, Electrical Engineering Department, The City College of New York, New York,
NY 10031, USA.
