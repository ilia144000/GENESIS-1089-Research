# GENESIS 1089 — Public research record

**RANNTA | Founder and developer: ilia144000 | Updated 2026-12-14**

This record preserves public-facing findings from the internal research program. It contains benchmark summaries and research status only. Proprietary source, algorithms, mathematical derivations, detailed architecture, raw traces and private archives are not published. Results are internal and configuration-specific; no independent commercial certification is claimed.

## RandomX CUDA — full-workload screening

NVIDIA Tesla T4 (SM 7.5, CUDA 13.0), fixed synthetic offline inputs. The comparator in the table below is the bundled SChernykh RandomX CUDA stock revision `c23e97d188982ae757c98d6a1725e0627b56c52e`, not XMRig CUDA. Rates are H/s. Each row is compared against its own matched session; absolute rates from separate sessions should not be ranked directly. Source: retained internal result archives, re-read for this publication.

| Phase | Stock H/s | Candidate H/s | Gain vs stock | Status |
|---|---:|---:|---:|---|
| R21 | 516.922 | 515.007 | -0.370% | Screening failed |
| R22 | 548.918 | 544.834 | -0.744% | Screening failed |
| R23 | 565.484 | 494.212 | -12.604% | Not selected |
| R24 | 589.597 | 605.776 | +2.744% | Historical |
| R25 | 589.737 | 608.138 | +3.120% | Historical |
| R26 | 589.730 | 589.747 | +0.003% | Near neutral |
| R27 | 589.273 | 604.703 | +2.618% | Historical |
| R28 | 588.424 | 381.127 | -35.229% | Not selected |
| R29 | 590.493 | 608.205 | +3.000% | Historical |
| R30 | 589.474 | 608.521 | +3.231% | Historical |
| R31 | 589.820 | 608.452 | +3.159% | Historical |
| R32 | 585.910 | 606.775 | +3.561% | Historical selected baseline |
| R33 | 574.110 | 593.864 | +3.441% | No new record |
| R40 | 569.496 | 529.848 | -6.962% | Rejected |
| R41 | 579.984 | 601.701 | +3.744% | Preliminary record at that stage |
| R42 | 578.321 | 600.904 | **+3.905%** | Best recorded preliminary gain |
| R42 (repeat, R44 session) | 564.316 | 586.200 | +3.878% | Repeat measurement |
| R44P | 564.316 | 585.054 | +3.675% | No improvement over R42 |
| R44E | 564.316 | 585.212 | +3.703% | No improvement over R42 |

Earlier R18–R20 screening archives were recovered; R20 reports +2.571% versus its preceding research candidate, not a directly comparable stock gain. No stock-relative record is inferred from those sessions.

### R42 four-arm matched comparison

| Configuration | H/s | Gain vs stock |
|---|---:|---:|
| Stock | 578.321 | — |
| R32 | 599.031 | +3.581% |
| R41 | 599.802 | +3.714% |
| R42 | 600.904 | +3.905% |

The R42 report records 20,480 GPU hash checks and 3,072 CPU-reference hashes, with no observed mismatches. Two mirrored timing blocks favored R42 against all arms. Direct R42 throughput gain was +0.313% vs R32 and +0.184% vs R41. The R44 session independently repeated the R42 comparison at +3.878% in a separate session; both new R44 arms were slower than R42. These are preliminary screening measurements, not commercial promotion. A matched XMRig CUDA comparison and wider independent validation remain outstanding.

## Research continuity

| Phase | Public status |
|---|---|
| R34 | Offline model and retrospective review; not a cycle-accurate GPU simulator. |
| R35 | Dependency and architecture audit; retrospective performance prediction gate failed. |
| R36 | Host representation and structural correctness study; no GPU benchmark. |
| R37 | Host semantic correctness study; 11 full hashes matched the official reference in the reported tests. |
| R38 | Offline resource model; no measured GPU throughput. |
| R39 | Source-level research and host checks; no separate GPU throughput measurement. |
| R40 | Hardware screening rejected the combined candidate. |
| R41 | Positive matched GPU screening; subsequently superseded by R42. |
| R42 | Four-arm GPU screening; preliminary record. Initial compilation failure was corrected before the successful run. |
| R43 | Hardware profiling and architecture audit; profiling elapsed time at different clocks is not a new H/s record. |
| R44 | Two candidates screened; neither surpassed R42. |
| R45 | Evidence-led model review; no new GPU candidate or throughput result. |
| R46 | Offline dynamic execution study; no new GPU throughput result. Eight host hashes matched retained reference results. |
| R47 | Host-only experimental execution study; eight full hashes matched freshly executed reference checks. Resource cost disqualified direct deployment in the existing GPU layout. No GPU speedup measured. |

R42 remains the best preliminary RandomX CUDA baseline. Research continues under an offline-first, evidence-led validation process. Failed and neutral experiments are retained in this summary to avoid overstating progress.

## Equihash (200,9) GPU

The recovered dual-GPU benchmark archive records **38.518 to 44.601 Sol/s (+15.793%)**, with matching proof sets over eight measured nonce inputs (20 solutions per arm). This was an internal matched stock/candidate screening and not commercial promotion. The previously published +4.99% SILENTARMY comparison remains in [BENCHMARKS.md](BENCHMARKS.md).

A project-owner-reported historical Zcash GPU gain of +45.24% is recorded here for recovery tracking only. The underlying matched benchmark archive for that figure has not been identified in the recovered evidence reviewed for this update; it is **not a verified benchmark or commercial claim**.

## CPU results

Previously published internal highlights are preserved without alteration: Zcash AVX2 +50.97%, Zcash AVX-512 +77.32%, RandomX Full +32.16%, RandomX Light AVX-512 +62.96%, RandomX Light AVX2 +40.68%. Refer to [BENCHMARKS.md](BENCHMARKS.md) for platforms, comparators and scope caveats.

Copyright RANNTA. All rights reserved for original project materials.
