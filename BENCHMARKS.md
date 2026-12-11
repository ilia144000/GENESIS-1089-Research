# GENESIS 1089 — Performance highlights

RANNTA conducts internal, controlled computational benchmarks against established reference implementations.

## Equihash (200,9) — CPU and GPU

| Platform | Reference | Recorded throughput improvement |
| --- | --- | ---: |
| AMD EPYC CPU, AVX2 | Tromp AVX2 | +50.97% |
| Intel Xeon CPU, AVX-512, four-worker configuration | Tromp AVX-512 | +77.32% |
| NVIDIA Tesla T4 GPU | SILENTARMY | +4.99% |

The CPU figures are previously reported internal matched-hardware benchmark results for selected GENESIS configurations. The GPU figure is an internal matched-device benchmark: 55.289 to 58.050 solutions per second. These are configuration-specific research measurements, not universal performance claims.

## RandomX — CPU

### Light-mode research, virtual AMD EPYC 9V74

Four pinned workers, RandomX v1.2.3; internal V54 holdout comparison.

| Configuration | Hashes/s | Throughput vs stock Light |
| --- | ---: | ---: |
| Stock Light batch reference | 144.60 | Baseline |
| GENESIS AVX2 research candidate | 203.42 | +40.68% |
| GENESIS AVX-512 research candidate (V53) | 235.65 | +62.96% |

The AVX2 candidate also recorded +5.66% against its matched preceding GENESIS AVX2 reference. Compared output digests matched. Results varied across cohorts; these are experimental Light-mode results, not a Full-mode or XMRig executable comparison.

### Full-mode research, virtual Intel Xeon Platinum 8573C

Four pinned workers, RandomX v1.2.3; internal V30 experiment.

| Metric | Reference | Research candidate | Recorded change |
| --- | ---: | ---: | ---: |
| Throughput (H/s) | 434.59 | 574.35 | +32.16% |
| CPU time per hash (ms) | 6.62559 | 4.80379 | -27.50% |

The Full-mode experiment compared selected configurations with different memory-page policies and showed host variability. It is a combined configuration result, not an isolated algorithmic speedup or an XMRig executable comparison.

## RandomX — GPU

Offline CUDA performance research is in progress. A comparative GPU throughput improvement has not yet been established.

## Benchmark scope

These selected internal results describe the tested configurations only. Different prototypes, workloads, hardware, memory modes, and software settings are not directly interchangeable. No industrial ASIC performance or measured energy-efficiency claim is made here.

Proprietary implementation details, source code, mathematical methods, and internal research archives are not distributed through this public repository.

Copyright RANNTA. All rights reserved for original project materials.
