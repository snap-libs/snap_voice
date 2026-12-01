# CPU Benchmark for SNAP TN (Text Normalization & Phonology Engine)

> **[Notice: Pure CPU Benchmark (Zero-GPU)]**  
> All benchmark results in this document were measured on pure CPU (0.00% GPU engagement) using the ONNX Runtime CPU Execution Provider.

[English](CPU_BENCHMARK_SNAP_TN.md) | [한국어](CPU_BENCHMARK_SNAP_TN_KO.md) | [Main Page](../README.md)

- **Document Version**: v2.0.0
- **Benchmark Date**: 2026-12-01
- **Engine**: SNAP C++ Native Engine v3.0.0
- **Runtime Environment**: C++17 Native, Linux x86_64 (Ubuntu 24.04 LTS), ONNX Runtime 1.18.1 CPU Execution Provider

---

## 1. Executive Summary

This document provides empirical CPU hardware benchmark data for the SNAP (Semantic Normalization via Attached Probes) v3.0 C++ native Text Normalization (TN) and Phonology (G2P) engine.

Five desktop and server CPUs across distinct generations, clock frequencies, L3 cache topologies, and SIMD vector extensions were evaluated using an identical C++ native binary (`bench_cpu_v3`) and conversational sentence stream to measure performance across hardware architectures.

---

## 2. Test Hardware Specifications

*(Note: GPUs were unused across all test environments; all workloads ran on CPU threads)*

| CPU Model | Microarchitecture | Cores / Threads | Boost Clock | L3 Cache Structure | CPU SIMD Vector Unit |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Intel Core i7-13700KF** | Raptor Lake (10nm) | 16C / 24T (8P+8E) | 5.4 GHz | 30 MB (Unified shared) | AVX2 + AVX-VNNI (256-bit) |
| **Intel Core Ultra 7 265KF** | Arrow Lake (3nm) | 20C / 20T (8P+12E) | 5.5 GHz | 30 MB (Unified shared) | AVX2 + AVX-VNNI (256-bit) |
| **AMD Dual EPYC 9354** | Zen 4 Server (5nm, 2-Socket) | 64C / 128T (32C×2) | 3.8 GHz | 512 MB (32MB × 16 CCD Slices) | AVX-512 VNNI (256-bit double-pumped) |
| **AMD Ryzen 7 7800X3D** | Zen 4 Desktop (5nm) | 8C / 16T | 5.0 GHz | 96 MB (Single CCD 3D Stacked) | AVX-512 VNNI (256-bit double-pumped) |
| **AMD Ryzen 9 9900X** | Zen 5 Desktop (4nm) | 12C / 24T (6C×2) | 5.6 GHz | 64 MB (32MB × 2 CCDs) | AVX-512 VNNI (512-bit Native) |

---

## 3. Empirical Benchmark Results (Pure CPU)

Measured at the C++ native level with high-resolution timers on conversational sentence streams after 10 warmup iterations (300 sequential iterations; 20 iterations per batch size across `16 / 32 / 64 / 128`). Steady-state resident memory (`VmRSS`) measured `95.3 – 98.5 MB` across all tested platforms.

### 3.1. Default Engine Configuration (`4 Intra-Op Threads`, Unpinned)

Results measured with the SNAP v3.0 default configuration (`num_threads = 4`) without OS CPU affinity binding.

| CPU Model | Mean Latency | Median Latency (P50) | 99th Percentile Latency (P99) | Sequential Throughput (Single FPS) | Max Batch Throughput (Batch FPS) | Per-Sentence Latency at Optimal Batch |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Intel Core i7-13700KF** | `0.850 ms` | `0.819 ms` | `1.186 ms` | `1,176.7 FPS` | `1,681.4 FPS` (B128) | `0.595 ms` |
| **Intel Core Ultra 7 265KF** | `0.872 ms` | `0.827 ms` | `1.184 ms` | `1,147.3 FPS` | `1,738.8 FPS` (B128) | `0.575 ms` |
| **AMD Dual EPYC 9354** | `3.003 ms` | `2.937 ms` | `3.563 ms` | `333.0 FPS` | `552.6 FPS` (B128) | `1.810 ms` |
| **AMD Ryzen 7 7800X3D** | `0.735 ms` | `0.715 ms` | `0.930 ms` | `1,360.4 FPS` | `2,135.3 FPS` (B128) | `0.468 ms` |
| **AMD Ryzen 9 9900X** | `0.762 ms` | `0.767 ms` | `1.140 ms` | `1,312.3 FPS` | `3,422.1 FPS` (B32) | `0.292 ms` |

### 3.2. Multi-Core (`8T`) & Multi-Socket Server CCD Pinning (`taskset`) Results

Results measured with 8 intra-op threads on desktop CPUs and physical CCD affinity binding (`taskset`) on the dual-socket server platform (`Dual EPYC 9354`).

| CPU Model | Thread / Affinity Config | Mean Latency | Median Latency (P50) | 99th Percentile Latency (P99) | Sequential Throughput (Single FPS) | Max Batch Throughput (Batch FPS) | Per-Sentence Latency at Optimal Batch |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Intel Core i7-13700KF** | `8T` (Unpinned) | `0.846 ms` | `0.813 ms` | `1.074 ms` | `1,182.4 FPS` | `1,922.3 FPS` (B64) | `0.520 ms` |
| **Intel Core Ultra 7 265KF** | `8T` (Unpinned) | `0.739 ms` | `0.704 ms` | `0.919 ms` | `1,353.9 FPS` | `2,224.1 FPS` (B128) | `0.450 ms` |
| **AMD Dual EPYC 9354** | `8T` (Unpinned, 128T Pool) | `2.926 ms` | `2.860 ms` | `3.429 ms` | `341.8 FPS` | `633.7 FPS` (B128) | `1.578 ms` |
| **AMD Dual EPYC 9354** | `4T` (`taskset -c 0-3`, Single CCD) | `0.985 ms` | `0.965 ms` | `1.161 ms` | `1,015.0 FPS` | `1,528.2 FPS` (B128) | `0.654 ms` |
| **AMD Ryzen 7 7800X3D** | `8T` (Single CCD 8-Core) | `0.613 ms` | `0.594 ms` | `0.713 ms` | `1,631.2 FPS` | `2,864.5 FPS` (B128) | `0.349 ms` |
| **AMD Ryzen 9 9900X** | `8T` (Spans 2 CCDs) | `0.697 ms` | `0.675 ms` | `0.825 ms` | `1,434.2 FPS` | `2,650.8 FPS` (B128) | `0.377 ms` |

*(Note: Because `Ryzen 9 9900X` is organized as `6 cores × 2 CCDs`, single-sentence latency was lower at `8T` (`0.697 ms`), whereas batch throughput was higher at `4T` (`3,422.1 FPS`) where worker threads remained within a single 6-core CCD.)*

---

## 4. Benchmark Observations

Empirical results showed that all tested CPU environments delivered sufficient throughput for real-time text normalization and phonology processing. Specific observations based on hardware characteristics were as follows:

* **L3 Cache**: Process resident memory (`VmRSS`) of the SNAP v3.0 engine is approximately `95 – 98 MB`. As the L3 cache directly accessible by a core accommodates more of this working set, DRAM accesses decrease; `Ryzen 7 7800X3D`, equipped with a unified `96 MB` 3D V-Cache, recorded a mean single-sentence latency of `0.613 ms` (`0.713 ms` P99 at `8T`).
* **Vector Execution Units**: In batch workloads with high INT8 matrix multiplication density, `Ryzen 9 9900X` (Zen 5), featuring a native `512-bit` AVX-512 VNNI pipeline, recorded `3,422.1 FPS` (`0.292 ms` per sentence) at `4T`. Among `256-bit AVX-VNNI` Intel processors, `Core Ultra 7 265KF` (Arrow Lake, `2,224.1 FPS` at `8T`) recorded higher throughput than `i7-13700KF` (Raptor Lake, `1,922.3 FPS` at `8T`).
* **Multi-Socket Server CCD Topology**: On `Dual EPYC 9354`, where `64 cores / 128 threads` are partitioned across `16 CCDs (4 cores + 32 MB L3 per CCD)`, unpinned execution scheduled threads across multiple CCDs and sockets, resulting in `3.003 ms` mean single-sentence latency (`333.0 FPS`). Binding execution to a single physical CCD (`taskset -c 0-3`, `4T`) reduced cross-CCD and inter-socket overhead, recording `0.985 ms` mean single-sentence latency (`1,015.0 FPS`) and `1,528.2 FPS` batch throughput. On multi-socket EPYC servers, binding independent worker processes per physical CCD (`taskset` / `sched_setaffinity`) is more effective than allocating many threads to a single unpinned instance.
* **Comparison with v2.3**: Under the same sentence stream and hardware, compared to v2.3 (see archive below), `i7-13700KF` measured `1.609 ms → 0.846 ms` in mean single latency and `661.9 → 1,922.3 FPS` in batch throughput, while `Ryzen 7 7800X3D` measured `1.078 ms → 0.613 ms` in mean single latency and `977.5 → 2,864.5 FPS` in batch throughput.

---

## 5. Previous Version Benchmark Archive (SNAP Engine v2.3.0)

Below is the archived benchmark record (Document Version v1.3.0) measured on **SNAP C++ Native Engine v2.3.0** prior to the v3.0 architecture update.

- **Benchmark Date**: 2026-09-30
- **Engine**: SNAP C++ Native Engine v2.3.0
- **Runtime Environment**: C++17 Native, Linux x86_64, ONNX Runtime 1.18.1 CPU Execution Provider

### 5.1. Test Hardware Specifications (v2.3.0)

*(Note: GPUs were unused across all test environments; all workloads ran on CPU threads)*

| CPU Model | Microarchitecture | Cores / Threads | Boost Clock | L3 Cache Structure | CPU SIMD Vector Unit |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Intel Core i7-13700KF** | Raptor Lake (10nm) | 16C / 24T | 5.4 GHz | 30 MB (Unified shared) | AVX2 (256-bit) |
| **AMD Dual EPYC 9334** | Zen 4 Server (5nm) | 64C / 128T | 3.5 GHz | 256 MB (32MB × 8 Slices) | AVX-512 (256-bit double-pumped) |
| **AMD Ryzen 7 7800X3D** | Zen 4 Desktop (5nm) | 8C / 16T | 5.0 GHz | 96 MB (Single CCD 3D Stacked) | AVX-512 (256-bit double-pumped) |
| **AMD Ryzen 9 9950X** | Zen 5 Desktop (4nm) | 16C / 32T | 5.7 GHz | 64 MB (32MB × 2 CCDs) | 512-bit Native Pipeline |

### 5.2. Empirical Benchmark Results (v2.3.0, Pure CPU)

Measured at the C++ native level with high-resolution timers on real-world complex conversational sentence streams after 10 warmup iterations.

| CPU Model | Mean Latency | Median Latency (P50) | 99th Percentile Latency (P99) | Sequential Throughput (Single FPS) | Max Batch Throughput (Batch FPS) | Per-Sentence Latency at Optimal Batch |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Intel Core i7-13700KF** | `1.609 ms` | `1.488 ms` | `3.761 ms` | `621.3 FPS` | `661.9 FPS` (B64) | `1.510 ms` |
| **AMD Dual EPYC 9334** | `3.470 ms` | `3.268 ms` | `8.138 ms` | `288.1 FPS` | `746.5 FPS` (B128) | `1.339 ms` |
| **AMD Ryzen 7 7800X3D** | `1.078 ms` | `1.017 ms` | `1.351 ms` | `927.7 FPS` | `977.5 FPS` (B64) | `1.023 ms` |
| **AMD Ryzen 9 9950X** | `0.954 ms` | `0.898 ms` | `1.276 ms` | `1,047.5 FPS` | `1,447.8 FPS` (B32) | `0.690 ms` |

### 5.3. Benchmark Observations (v2.3.0)

* **L3 Cache**: The runtime memory footprint of the SNAP v2.3 engine is approximately `100 – 130 MB`. When the L3 cache accessible by a core accommodates this working set, DRAM accesses are minimized, contributing to a stabilized P99 tail latency.
* **Vector Execution Units**: Neural network matrix multiplications account for a significant portion of execution time; processors supporting 512-bit vector instructions (AVX-512) and 8-bit integer operations (VNNI) exhibited higher batch throughput.
* **Clock Frequency**: Single-sentence sequential latency was directly influenced by single-core boost clock frequencies rather than the total core count.
