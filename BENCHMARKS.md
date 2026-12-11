# Public benchmark summary

GENESIS 1089 evaluates computational performance through controlled comparisons against reference implementations.

## Preliminary hardware measurements

| Workload | Measurement | Research status |
| --- | --- | --- |
| Equihash (200,9), NVIDIA Tesla T4 | Approximately 4.99% higher throughput than the SILENTARMY reference in a short internal comparison | Preliminary hardware measurement; independent replication and extended testing pending |
| RandomX, NVIDIA GPU | Comparative performance and correctness evaluation | In progress; no GPU speedup claim at this time |

The Equihash observation is an internal research result, not an independently certified result or a performance guarantee. No cross-device or industrial hardware performance claim is made.

## Evaluation criteria

- Matched hardware, workload, and numerical accuracy requirements
- Reference-compatible outputs and full-workload correctness
- Sustained throughput, execution latency, and memory consumption
- Repeated measurements with documented software and device settings
- Energy efficiency where reliable instrumentation is available

Only approved aggregate results are intended for public release. Internal logs, test inputs, implementation details, and proprietary optimization methods are not distributed through this repository.

Copyright RANNTA. All rights reserved for original project materials.
