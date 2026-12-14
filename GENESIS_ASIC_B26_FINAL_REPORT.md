# GENESIS 1089 | Bitcoin ASIC Research — B26
**RANNTA · ilia144000, Founder & Developer · 14 December 2026**  
**Research final candidate | Public, non-confidential technical and commercial briefing**

## A stronger computational architecture, not another miner
GENESIS 1089 B26 delivers a compelling architecture-level result for Bitcoin SHA-256d: **79.57% higher estimated interface-inclusive clock and equal-lane throughput, 102.25% higher throughput per synthesized cell area, and up to 20.03% lower modeled energy per hash** versus the independently sourced Makomk fully unrolled FPGA Bitcoin mining core, mapped into the same Nangate45 technology. Both architectures passed RTL tests. B26 is a candidate for paid engineering evaluation, IP licensing, or joint ASIC development. No proprietary GENESIS RTL is disclosed here.

These are matched **post-synthesis, pre-placement** estimates, not fabricated-chip measurements. The external baseline is a historical, specialist open-source FPGA mining design, adapted for standard-cell synthesis, not a modern commercial ASIC. Two independent Makomk lanes are an arithmetic replication of the measured single-lane baseline, not a separately synthesized dual-lane implementation.

## 1. Competitive scorecard

| Metric | Makomk (2 independent lanes, normalized) | GENESIS B26 | B26 change |
|---|---:|---:|---:|
| Interface-inclusive estimated Fmax | 426.85 MHz | 766.51 MHz | +79.57% |
| Internal register-to-register Fmax | 618.59 MHz | 766.51 MHz | +23.91% |
| Aggregate estimated rate | 853.70 MH/s | 1,533.02 MH/s | +79.57% |
| Full digests per clock | 2 | 2 | equal |
| Synthesized standard-cell area | 1.362002 mm² | 1.209300 mm² | −11.21% |
| Interface-inclusive rate / cell area | 626.80 MH/s/mm² | 1,267.69 MH/s/mm² | +102.25% |
| Internal-only rate / cell area (derived) | 908.36 MH/s/mm² | 1,267.69 MH/s/mm² | +39.56% |
| Energy at 100 MHz, assumed activity 0.10 | 760.125 J/TH | 607.964 J/TH | −20.02% |
| Energy at 100 MHz, assumed activity 0.50 | 766.2417 J/TH | 612.788 J/TH | −20.03% |
| Modeled power at 100 MHz, activity 0.50 | 153.248 mW | 122.558 mW | −20.03% |
| RTL correctness | PASS | PASS | both pass |

Compared with a single Makomk lane, B26 has 3.5915× aggregate modeled throughput (+259.15%) at 1.7758× area (+77.58%). Equal-lane and area-normalized results above are the appropriate architectural comparisons.

## 2. Development history: external-reference phase
All values below use the matched fixed-midstate, full-digest benchmark. Rate is the interface-inclusive STA estimate multiplied by the number of digests per cycle. Energy uses the 0.50 assumed activity case at 100 MHz, not power at Fmax.

| Version | Fmax MHz | Digests/cycle | Rate MH/s | Cell area mm² | Rate density MH/s/mm² | Energy J/TH |
|---|---:|---:|---:|---:|---:|---:|
| Makomk | 426.85 | 1 | 426.85 | 0.681001 | 626.80 | 766.24 |
| B21 | 185.14 | 1 | 185.14 | 0.362455 | 510.79 | 695.53 |
| B22 | 307.63 | 1 | 307.63 | 0.487287 | 631.31 | 807.90 |
| B23 | 473.67 | 1 | 473.67 | 0.682857 | 693.66 | 747.46 |
| B24 | 473.67 | 1 | 473.67 | 0.673035 | 703.78 | 741.16 |
| B25 | 473.67 | 2 | 947.34 | 1.210370 | 782.69 | 613.50 |
| B26 | 766.51 | 2 | 1,533.02 | 1.209300 | 1,267.69 | 612.79 |

| Version vs Makomk | Clock | Area per lane | Rate density | Energy (0.10) | Energy (0.50) |
|---|---:|---:|---:|---:|---:|
| B21 | −56.63% | −46.78% | −18.51% | −8.85% | −9.23% |
| B22 | −27.93% | −28.45% | +0.72% | +5.82% | +5.44% |
| B23 | +10.97% | +0.27% | +10.67% | −2.53% | −2.45% |
| B24 | +10.97% | −1.17% | +12.28% | −3.39% | −3.27% |
| B25 | +10.97% | −11.13% | +24.87% | −19.92% | −19.93% |
| B26 | +79.57% | −11.21% | +102.25% | −20.02% | −20.03% |

Milestones: B21 reduced synthesized cell count by 47.28% and area by 46.78% relative to Makomk, but was slower. B22 raised frequency by 66.16% over B21. B23 raised it by another 53.97% over B22 and overtook Makomk. B24 preserved speed while reducing area by 1.44% and modeled energy by 0.84–0.87% versus B23. B25 doubled throughput at the same clock and reduced area per lane by 10.08%, energy by 17.11–17.22%, and increased density by 11.21% versus B24. B26 improved interface-inclusive throughput by 61.82%, density by 61.97%, and reduced area by 0.09% versus B25. From B21 to B26, interface-inclusive clock improved by 314.02%. The reported changes are evidence of a development trajectory, not independent speedups to be added or multiplied.

### Earlier compact-core research (different benchmark)
Earlier iterative cores underwent RTL and Nangate45 place-and-route analysis against an internal conventional control. These die-area metrics must not be mixed with the pre-placement cell-area numbers above.

| Core | II (cycles/hash) | STA Fmax MHz | Rate MH/s | Die area µm² | Density MH/s/mm² | Energy J/TH at 100 MHz |
|---|---:|---:|---:|---:|---:|---:|
| Internal control | 33 | 151.272 | 4.584 | 71,275.7 | 64.31 | 1,735.34 |
| B9 | 33 | 202.339 | 6.131 | 67,324.7 | 91.07 | 1,658.97 |
| B19 Split | 33 | 201.549 | 6.108 | 67,101.7 | 91.02 | 1,646.29 |
| B19 Retime | 35 | 218.852 | 6.253 | 66,737 | 93.69 | 1,625.89 |
| B19 Combined | 35 | 220.694 | 6.306 | 67,425.9 | 93.52 | 1,636.78 |
| B20 | 33 | 223.593 | 6.776 | 72,396 | 93.59 | 1,587.76 |

B20 versus internal control: +47.81% modeled throughput, +45.52% die-area density, −8.50% modeled energy. B20 had zero reported route DRC, setup, hold, slew, fanout and antenna violations, but three capacitance violations; not signoff. Against the external rolled32 core at synthesis, the prepared B20 wrapper used 26,739.1 versus 38,454.3 µm² (−30.47%) and 15,492 versus 18,212 cells (−14.94%); equal-clock rate density +39.46% with II=33 versus 32.

## 3. Technical assurance and research release
- B26: two full SHA-256d digests accepted per clock in steady state, II=1, 133 pipeline stages; fixed paired midstates and common tail required.
- Independent tagged interface model: 384,000 cycles; 318,106 accepted pairs, 186,181 delivered, 131,925 cancelled on reset; 1,731 reset edges, 773 during active output; no model mismatches. Real HDL compile, RTL simulation, synthesis and STA each PASS in the owner-reported run.
- B25's earlier 1,026 full-digest model checks are historical evidence, not new B26 checks. The shared-schedule approach belongs to the known ASICBoost family; no claim of novel SHA-256, patent status or cryptographic shortcut.
- B26 removed the interface timing bottleneck with unchanged arithmetic datapath. Internal Fmax fell 3.27% from B25's 792.43 MHz, while interface-inclusive Fmax rose 61.82%. Eight of nine original qualification gates passed. The automated gate retained B25 because it required preserving internal frequency. B26 is the recommended **interface-performance research candidate** by engineering judgment; retain B25 as the higher internal-clock fallback. This is a documented selection trade-off, not an all-gates PASS.
- Tools/conditions: Yosys, OpenROAD/OpenSTA, Icarus Verilog; Nangate45 typical Liberty, same SDC, ideal clocks, 100 MHz constraint and assumed power activity 0.10/0.50. No extracted post-route wire RC, CTS, measured power or Fmax timing closure for B26. Cell area excludes routing whitespace, pads and complete mining-system area.
- Job construction, actual availability of common-tail work, controller, board and output bandwidth, and end-to-end system efficiency are outside the benchmark. Full-digest competitors are not target-only commercial mining cores.

## 4. Complementary Bitcoin GPU research (separate evidence)
An offline CUDA 12.8 SM75 compilation compared matched top-64-bit arithmetic kernels from ccminer and GENESIS. GENESIS Prepared Pair uses 2,336 versus 2,752 static SASS instructions per hash (−15.12%), 64 versus 107 registers per thread (−40.19%), two versus one hash per thread, zero spills and no shared-memory barrier in the tested wrapper. This is a compiler/resource comparison, not GPU hashrate or simulated cycles, and is not part of the ASIC scorecard.

## 5. Commercial opportunity
The compelling feature is **more modeled computational capacity per unit of logic, with lower energy per operation**, not an unsupported claim to the world's fastest miner. RANNTA invites ASIC engineering teams, semiconductor design houses and mining technology companies to evaluate GENESIS as a reusable SHA-256d IP candidate. A proposed engagement starts with a paid technical evaluation under NDA, followed by a jointly agreed equal-workload benchmark in the buyer's target process, physical design and system integration, and then licensing or acquisition discussions. The buyer can assess RTL, regression evidence, synthesis constraints, timing paths and estimated power under controlled access. No valuation, production yield, guaranteed savings or fabricated hardware claim is implied.

Research development is complete for this phase; final B26 physical implementation (placement, CTS, routing, extraction, signoff), fabrication and measured silicon performance are not yet established. Virtual physical-design analysis can precede fabrication; no chip is needed to begin that evaluation. B26 is not a drop-in firmware upgrade to existing fixed-function ASICs.

## References and provenance
- External baseline: [progranism / Open-Source-FPGA-Bitcoin-Miner, pinned revision fd76bc932ae04be2b27be769871105c4678af9dc](https://github.com/progranism/Open-Source-FPGA-Bitcoin-Miner/tree/fd76bc932ae04be2b27be769871105c4678af9dc/projects/LX150_makomk_speed_Test). GPL-3.0-or-later upstream code is used as a separately maintained benchmark, not offered as proprietary RANNTA IP.
- GPU comparator: [tpruvot/ccminer, pinned SHA-256d source](https://github.com/tpruvot/ccminer/blob/6ff4e50987e59a70056324a94ed8667cc0bf598d/sha256/cuda_sha256d.cu).
- Evidence: owner-provided B19/B20 post-route reports, B21 synthesis and STA summaries, B22–B26 STA summaries and B23 GPU compiler output, December 2026. The public report summarizes those outputs; raw proprietary netlists and local logs are not published. Results have not been independently reproduced by a third party.
- B26 synthesized database SHA-256: `291de0e48515c3152a92a37b4101e05916117016825390479237f60354f52912`. Matched SDC SHA-256: `e1122eb1a1ce852bbf6a9e887573497b237cb7a9906e9d801a898978fc0ec017`. Library SHA-256: `8d540a4d4cf6d09d27c87ad067857a9c0c2eeb023ab7a56e058cd3113db4e9b1`.

**GENESIS 1089 — RANNTA | A research platform built to turn architectural efficiency into industrial opportunity.**
