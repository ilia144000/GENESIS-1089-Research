# GENESIS 1089 — Bitcoin ASIC B27 | Post-Global-Routing Research Results

**RANNTA · Founder & Developer: ilia144000 · 15 December 2026**

**Physical-design research milestone | Commercial IP evaluation and licensing**

## Executive summary

GENESIS 1089 has advanced beyond logical synthesis through placement, clock tree synthesis (CTS) and global routing. In the matched Nangate45 (45 nm) evaluation against the historical open-source Makomk reference, GENESIS retained a **9.34% estimated equal-lane throughput advantage, 23.24% higher estimated computational density, and 11.28% lower layout area per computational lane**. Both designs recorded zero setup and hold violations at the applied test clock.

## Competitive scorecard

| Metric | Makomk (two-lane equivalent) | GENESIS B26, evaluated in B27 | Change |
|---|---:|---:|---:|
| ORFS-reported estimated maximum clock | 435.858 MHz | 476.562 MHz | +9.34% |
| Estimated equal-lane throughput | 871.716 MH/s | 953.124 MH/s | +9.34% |
| Layout area | 3.415460 mm² | 3.030210 mm² | −11.28% |
| Layout area per lane | 1.707730 mm² | 1.515105 mm² | −11.28% |
| Standard-cell area | 1.390206 mm² | 1.233390 mm² | −11.28% |
| Estimated throughput per layout area | 255.23 MH/s/mm² | 314.54 MH/s/mm² | +23.24% |
| Estimated throughput per cell area | 627.04 MH/s/mm² | 772.77 MH/s/mm² | +23.24% |
| Matched-activity energy per hash | Not evaluated | Not evaluated | No claim |

The two-lane Makomk equivalent is an arithmetic normalization of its single-lane result, not a separately placed dual-lane reference. Actual evaluated Makomk area: 1.707730 mm²; actual estimated single-lane throughput: 435.858 MH/s. GENESIS was evaluated as a two-lane block, with aggregate estimated throughput of 0.953124 GH/s (0.000953124 TH/s). Neither design represents a complete commercial mining device.

## Validation milestones

| Stage | Makomk | GENESIS |
|---|---|---|
| Floorplan | PASS | PASS |
| Placement | PASS | PASS |
| Clock tree synthesis | PASS | PASS |
| Global routing | Complete | Complete |
| Setup worst slack (ns, test clock) | +7.70568 | +7.90164 |
| Hold worst slack (ns, test clock) | +0.0441615 | +0.0342983 |
| Setup / hold total negative slack | 0 / 0 | 0 / 0 |
| Global-route flow errors | 0 | 0 |
| Reported flow warnings | 79,654 | 135,407 |
| Detailed routing and extracted-RC signoff | Not complete | Not complete |

Global routing reported congestion warnings; these must not be interpreted as a clean detailed-routing or signoff result. Detailed routing of the reference stopped before completion under local resource constraints. B27 deliberately concludes at the matched global-routing stage. Estimated maximum frequency is the ORFS-reported metric, not an achieved silicon clock or timing closure at that frequency.

## From B26 to B27

| Competitive metric | B26: pre-placement | B27: post-global-routing |
|---|---:|---:|
| Estimated equal-lane throughput improvement | +79.57% | +9.34% |
| Estimated throughput per cell area improvement | +102.25% | +23.24% |
| Synthesized / placed cell area reduction per lane | 11.21% | 11.28% |
| Estimated aggregate throughput | 1,533.02 MH/s | 953.124 MH/s |
| Modeled energy reduction at 100 MHz | Up to 20.03% | Not evaluated with matched activity |

The earlier B26 report remains a historical pre-placement research result. The B27 figures are the latest physical-design-stage estimates and should be preferred when discussing current ASIC competitiveness. Timing methodology and implementation stage differ, so the change between estimates is not a controlled measurement of interconnect delay alone. No B26 energy advantage is carried forward as a B27 result.

## Industrial opportunity

At the level of the evaluated computational block, the recorded density ratio suggests a theoretical 23.24% throughput increase at fixed computational area, or approximately 18.86% less computational area at fixed throughput. These are conditional scaling scenarios, not measured commercial-device gains. Preservation of the advantage in modern process technologies, system-level integration, power delivery, cooling, timing closure and actual manufacturing requires further evaluation.

RANNTA welcomes ASIC manufacturers, semiconductor design teams and strategic technology partners for paid technical evaluation, licensing or joint industrial development under NDA.

## Scope and confidentiality

Owner-reported OpenROAD Flow Scripts results from 15 December 2026, using a matched Nangate45 evaluation. This is a comparison with a historical FPGA-origin reference adapted for ASIC standard-cell design, not a modern commercial ASIC. The default ORFS power values are not a matched-activity energy comparison and are not used to make an energy-efficiency claim. Independent reproduction, detailed routing, extracted-RC signoff, transfer to advanced process nodes and fabricated-silicon measurements remain outstanding. No proprietary source, formulas, netlists, private engineering artifacts or implementation mechanisms are included.

- [Historical B26 pre-placement results](GENESIS_ASIC_B26_FINAL_REPORT.md)
- [External Makomk reference, pinned revision](https://github.com/progranism/Open-Source-FPGA-Bitcoin-Miner/tree/fd76bc932ae04be2b27be769871105c4678af9dc/projects/LX150_makomk_speed_Test)

**GENESIS 1089 | RANNTA — Engineering computational efficiency for industrial opportunity.**
