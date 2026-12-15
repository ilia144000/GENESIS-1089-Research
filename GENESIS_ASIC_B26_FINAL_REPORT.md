# GENESIS 1089 — Bitcoin ASIC B26 | Public Research Results

**RANNTA · Founder & Developer: ilia144000 · 14 December 2026**

**Research phase completed | Commercial evaluation and IP licensing**

> **Historical result — updated 15 December 2026:** This report records B26 pre-placement estimates. The same GENESIS architecture has since completed placement, CTS and global routing in B27. For the latest competitive figures (+9.34% estimated throughput, +23.24% density, −11.28% layout area per lane), see the [B27 report](GENESIS_ASIC_B27_GRT_REPORT.md). Matched-activity energy at B27 has not been evaluated.

## Competitive performance

GENESIS 1089 B26 delivers **79.57% higher estimated equal-lane throughput, 102.25% higher estimated computational density, and up to 20.03% lower modeled energy per hash** against the historical open-source Makomk Bitcoin mining core under matched Nangate45 synthesis and timing conditions.

| Metric | Makomk reference (two-lane equivalent) | GENESIS B26 | Improvement |
|---|---:|---:|---:|
| Interface-inclusive estimated clock | 426.85 MHz | 766.51 MHz | +79.57% |
| Internal estimated clock | 618.59 MHz | 766.51 MHz | +23.91% |
| Estimated aggregate throughput | 853.70 MH/s | 1,533.02 MH/s | +79.57% |
| Synthesized cell area | 1.362002 mm² | 1.209300 mm² | 11.21% less |
| Estimated throughput per cell area | 626.80 MH/s/mm² | 1,267.69 MH/s/mm² | +102.25% |
| Modeled energy at 100 MHz (activity 0.10) | 760.125 J/TH | 607.964 J/TH | 20.02% less |
| Modeled energy at 100 MHz (activity 0.50) | 766.2417 J/TH | 612.788 J/TH | 20.03% less |

The two-lane reference is an arithmetic normalization of the single-lane Makomk result, not a separately synthesized dual-lane design. The single reference lane achieved 426.85 MH/s at 0.681001 mm²; the two-lane B26 estimate is 3.5915 times that throughput at 1.7758 times the synthesized cell area. Equal-lane and area-normalized comparisons are the appropriate headline metrics.

## Research progression

| Version | Estimated clock (MHz) | Estimated rate (MH/s) | Cell area (mm²) | Rate density (MH/s/mm²) | Modeled energy (J/TH) |
|---|---:|---:|---:|---:|---:|
| Makomk (single lane) | 426.85 | 426.85 | 0.681001 | 626.80 | 766.24 |
| B21 | 185.14 | 185.14 | 0.362455 | 510.79 | 695.53 |
| B22 | 307.63 | 307.63 | 0.487287 | 631.31 | 807.90 |
| B23 | 473.67 | 473.67 | 0.682857 | 693.66 | 747.46 |
| B24 | 473.67 | 473.67 | 0.673035 | 703.78 | 741.16 |
| B25 | 473.67 | 947.34 | 1.210370 | 782.69 | 613.50 |
| **B26** | **766.51** | **1,533.02** | **1.209300** | **1,267.69** | **612.79** |

Energy values in this table use the assumed 0.50 activity scenario at 100 MHz. Area is synthesized standard-cell area, not die area.

| Version | Clock vs Makomk | Area per lane vs Makomk | Density vs Makomk | Energy change (0.10 / 0.50) |
|---|---:|---:|---:|---:|
| B21 | −56.63% | −46.78% | −18.51% | −8.85% / −9.23% |
| B22 | −27.93% | −28.45% | +0.72% | +5.82% / +5.44% |
| B23 | +10.97% | +0.27% | +10.67% | −2.53% / −2.45% |
| B24 | +10.97% | −1.17% | +12.28% | −3.39% / −3.27% |
| B25 | +10.97% | −11.13% | +24.87% | −19.92% / −19.93% |
| **B26** | **+79.57%** | **−11.21%** | **+102.25%** | **−20.02% / −20.03%** |

### Final milestone
- B21 to B26: +314.02% interface-inclusive estimated clock.
- B25 to B26: +61.82% interface-inclusive clock and throughput, +61.97% rate density, −0.09% synthesized cell area, −0.12% modeled energy (approximately).
- Earlier compact-core B20 research (separate benchmark against an internal control): +47.81% estimated throughput, +45.52% die-area density, −8.50% modeled energy.
- Separate Bitcoin GPU compiler comparison against ccminer: −15.12% static instructions per hash and −40.19% registers per thread. These are compiler metrics, not measured GPU hashrate.

## Validation status

| Validation stage | B26 result |
|---|---|
| Interface correctness model (384,000 cycles) | PASS |
| RTL compilation | PASS |
| RTL simulation | PASS |
| Hardware synthesis | PASS |
| Pre-placement static timing analysis | PASS |
| Original research qualification gates | 8 of 9 passed |

B26 is the preferred interface-performance research candidate. B25 remains the fallback and the automated selection under the original internal-frequency preservation gate: B26 internal estimated frequency is 3.27% below B25 while its interface-inclusive estimated throughput is 61.82% higher.

## Benchmark scope

Results are owner-reported, post-synthesis pre-placement estimates in the same 45 nm standard-cell technology, under the same timing constraints. Ideal clocks and no extracted post-route interconnect parasitics were used. Power is modeled at 100 MHz under assumed activity, not measured at the estimated maximum clock. The workload is a matched constrained SHA-256d full-digest benchmark; unrestricted job workloads and complete mining-system performance are not established. The reference is a historical FPGA-origin design adapted for standard-cell synthesis, not a contemporary commercial ASIC. At this historical B26 stage, physical design was outstanding; B27 now covers placement, CTS and global routing. Independent reproduction, detailed routing, signoff, fabrication and measured silicon performance remain future milestones.

Reference: [Makomk upstream benchmark, pinned revision](https://github.com/progranism/Open-Source-FPGA-Bitcoin-Miner/tree/fd76bc932ae04be2b27be769871105c4678af9dc/projects/LX150_makomk_speed_Test). GPU reference: [ccminer](https://github.com/tpruvot/ccminer).

## Commercial opportunity

RANNTA welcomes semiconductor companies, ASIC manufacturers, mining technology companies and strategic investors for paid technical evaluation, IP licensing and industrial development partnerships. Detailed evidence and implementation materials may be reviewed under an appropriate NDA and agreed evaluation scope.

## Confidentiality

This public release contains performance results and evaluation context only. Proprietary algorithms, equations, transformations, implementation logic, RTL, source code, netlists, architectural mechanisms and private engineering artifacts are not included in this revision. No source code license is granted by this report. Original RANNTA materials remain reserved.

**GENESIS 1089 — Computational efficiency for industrial opportunity.**
