# GENESIS 1089 Research

**RANNTA | Independent High-Performance Computing Research**

GENESIS 1089 is an independent research and development initiative focused on computational efficiency, mathematical algorithm design, and architecture-aware optimization across CPU, GPU and ASIC platforms.

## Latest milestone — Bitcoin ASIC B26

**Research phase completed · December 2026**

| Competitive result vs Makomk | GENESIS B26 |
|---|---:|
| Estimated equal-lane throughput | **+79.57%** |
| Estimated throughput per synthesized cell area | **+102.25%** |
| Modeled energy per hash | **20.03% lower** |
| Synthesized cell area per lane | **11.21% lower** |
| Estimated aggregate throughput | **1.533 GH/s** |

Matched 45 nm post-synthesis, pre-placement estimates; not measured silicon or a comparison against a modern commercial ASIC. Energy estimated at 100 MHz.

**[Read the complete public Bitcoin ASIC B26 results](GENESIS_ASIC_B26_FINAL_REPORT.md)** — performance comparisons and validation status only. Proprietary implementation remains confidential. Open for paid technical evaluation, licensing and industrial partnerships.

## Research areas

- CUDA kernel design and parallel computing
- Integer arithmetic and IEEE 754 floating-point accuracy
- Instruction scheduling, register utilization, and memory efficiency
- SIMD optimization for CPU architectures
- Cryptographic computation and offline algorithm benchmarking, including RandomX and Equihash

## Research program

| Track | Focus |
| --- | --- |
| CPU | SIMD acceleration and computational efficiency |
| GPU | CUDA kernels, numerical precision, and parallel execution |
| ASIC | Bitcoin SHA-256d performance and hardware efficiency |
| Mathematical methods | Exact arithmetic, algorithmic transformations, and reference validation |
| Performance engineering | Throughput, memory consumption, and energy efficiency |

Experimental prototypes and host-side correctness models have been developed. Native GPU prototypes have been measured in preliminary matched offline benchmarks; broader competitive validation remains an active research track.

## GPU research infrastructure

The project seeks access to NVIDIA compute hardware for offline CUDA development and controlled algorithm benchmarks. The proposed research allocation is intended for compilation, correctness tests, profiling, and reproducible performance comparisons, not live mining or pool-connected workloads.

Planned benchmark measurements include:

- Bit-exact agreement with reference implementations
- Throughput and execution latency
- Register usage, occupancy, and memory bandwidth
- Peak memory footprint and energy efficiency where instrumentation is available

Comparisons will use matched hardware, inputs, software settings, and numerical accuracy requirements. Experimental results will be distinguished from hardware-validated measurements.

## Public documentation

- [Bitcoin ASIC B26 final results](GENESIS_ASIC_B26_FINAL_REPORT.md)
- [Benchmark summary](BENCHMARKS.md)
- [Research history through R47](RESEARCH_HISTORY.md)
- [Research overview](RESEARCH.md)
- [Research roadmap](ROADMAP.md)
- [GPU infrastructure requirements](GPU_REQUIREMENTS.md)

## Collaboration

RANNTA welcomes research infrastructure support, technical evaluation, and collaboration with high-performance computing providers. Supporting organizations may be acknowledged in public research reports.

## Repository scope

This repository is a public project overview only. Proprietary implementations, internal research data, and private development repositories are not included. No source code or executable mining software is distributed here.

**Project founder and developer:** ilia144000 (RANNTA)

Copyright RANNTA. All rights reserved for original project materials.
