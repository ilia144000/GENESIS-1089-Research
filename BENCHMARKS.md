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

Offline CUDA arithmetic research on NVIDIA Tesla T4 recorded the following internal hardware measurements (CUDA 13.0, December 2026).

| Workload | Recorded throughput vs reference |
| --- | ---: |
| Isolated FP64 multiplication | +14.02% |
| Synthetic mixed FP64 arithmetic | -2.33% |
| Mixed arithmetic vs alternate native-multiply variant | +99.53% |

The isolated operation improved in all nine paired timing comparisons. Both experiments returned zero observed output mismatches. The mixed workload used three synthetic seeds and 128-round chains. These are arithmetic microbenchmarks, not full RandomX engine or hash-rate results. At that earlier stage, full-engine comparative GPU performance remained under development. A subsequent matched three-seed T4 experiment improved the previous GENESIS mixed-arithmetic candidate by an average of 1.35%, winning all 27 paired comparisons against that candidate, while reducing its compiler-reported register count from 28 to 25. The updated candidate remained 1.19% below the FMA reference (mean seed-relative throughput); all 1,572,864 final-output comparisons matched. This is a synthetic arithmetic result, not a full-engine speedup.

## Full-workload RandomX CUDA — preliminary matched screening (2026-12-14)

NVIDIA Tesla T4, CUDA 13.0, bundled SChernykh RandomX CUDA stock (not XMRig CUDA), synthetic offline workload. R42 recorded 600.904 H/s versus 578.321 H/s stock (**+3.905%**). The four-arm comparison checked 20,480 GPU hashes and 3,072 CPU-reference hashes with zero observed mismatches. A separate session repeated the R42 gain at +3.878% (586.200 versus 564.316 H/s). This is a preliminary configuration-specific screening result, not independent commercial validation. The R42 gain directly over R32 in the four-arm comparison was +0.313%.

## Additional Equihash GPU screening

A recovered internal dual-GPU benchmark recorded 38.518 to 44.601 Sol/s (**+15.793%**) with matching proof sets on eight measured inputs. This is a separate configuration-specific stock/candidate comparison, not cumulative with the previously published +4.99% result. The owner-reported +45.24% historical figure remains pending source verification and is not a validated benchmark.

The [public research history](RESEARCH_HISTORY.md) records the recovered experimental sequence through R47, including unsuccessful and offline-only phases. R43–R47 do not establish a new throughput record above R42.

## Bitcoin SHA-256d — ASIC physical-design research (B27, 2026-12-15)

Matched Nangate45 post-global-routing evaluation against the historical Makomk reference.

| Metric | Makomk (two-lane equivalent) | GENESIS | Change |
|---|---:|---:|---:|
| Estimated throughput | 871.716 MH/s | 953.124 MH/s | +9.34% |
| Estimated throughput per layout area | 255.23 MH/s/mm² | 314.54 MH/s/mm² | +23.24% |
| Layout area per lane | 1.707730 mm² | 1.515105 mm² | −11.28% |

Both completed placement, CTS and global routing with zero setup and hold violations at the test clock. The reference is normalized from a single-lane result. These are estimated physical-design-stage metrics, not detailed-routing signoff or measured hardware. Energy comparison at matched activity has not been completed.

[Latest B27 results](GENESIS_ASIC_B27_GRT_REPORT.md) · [Historical B26 pre-placement results](GENESIS_ASIC_B26_FINAL_REPORT.md)

## Benchmark scope

These selected internal results describe the tested configurations only. Different prototypes, workloads, hardware, memory modes, and software settings are not directly interchangeable. No industrial ASIC performance or measured energy-efficiency claim is made here.

Proprietary implementation details, source code, mathematical methods, and internal research archives are not distributed through this public repository.

Copyright RANNTA. All rights reserved for original project materials.
