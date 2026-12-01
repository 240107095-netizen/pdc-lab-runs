# Stage 2 raw data: NEO serving on two lab PCs

Raw records behind the stage 2 results of `pdc_research` (`docs/stage2-report.md`, tables under `docs/results/serving-*` and `docs/results/stage2/`). Measured 19–20 November 2026.

| | PC1 | PC2 |
|---|---|---|
| GPUs | two RTX 5090, 32 GB each; **GPU 0 measured**, which also drove the KDE desktop (324 MiB in use at start) | two RTX 4080, 16 GB each; **GPU 1 measured**, idle otherwise; the desktop ran on GPU 0 |
| CPU | Core Ultra 9 285K | Core i9-13900K |
| RAM | 128 GB DDR5, 4 × 32 GB, 2 channels (speed setting not recorded) | same |
| System | CachyOS live system booted from USB; the whole environment ran from RAM | same |
| Driver | 590.48.01 | 590.48.01 |
| Models | Llama-2-7B, Llama-3-8B (fp16) | Llama-2-7B (fp16) |

## Which runs to use

**Valid (use these):**

| Run | Machine, model | Cells | Note |
|---|---|---:|---|
| `pc1/runs/serving-llama2-pc1-v3` | PC1, Llama-2-7B | 132 | 2 rounds, seed 42 |
| `pc1/runs/serving-llama3-pc1-v1` | PC1, Llama-3-8B | 132 | 2 rounds, seed 42 |
| `pc1/runs/serving-llama3-pc1-v1-r3` | PC1, Llama-3-8B | 8 | third round, seed 3042 |
| `pc2/runs/serving-llama2-pc2-v3` | PC2, Llama-2-7B | 96 | 2 rounds, seed 42; includes vLLM |
| `pc2/runs/serving-llama2-pc2-v3-r3` | PC2, Llama-2-7B | 8 | third round, seed 3042 |

All 376 cells have `status: ok`; all 168,960 measured requests have exactly 128 output tokens, and every cell is a fresh server start. No cell was interrupted and resumed mid-measurement.

**Invalid (do not analyse):**

| Directory | Why |
|---|---|
| `pc1/runs/serving-llama2-pc1-v2`, `pc2/runs/serving-llama2-pc2-v2` | thread-placement error (see below). These are copies kept by the sync; same as the `aborted-pinned-core0-*` directories |
| `pc1/runs/aborted-pinned-core0-2026-11-19-serving-llama2-pc1-v2`, `pc2/runs/aborted-pinned-core0-2026-11-19-serving-llama2-pc2-v2` | same pinning error, stopped |
| `pc2/runs/aborted-2026-11-19-serving-llama2-pc2-v2` | started before the runner recorded per-language UTC bounds; stopped and restarted |
| `pc*/neo-profile/serving-llama2-v2`, `pc*/calibration-pinned-v2` | profile and calibration made under the same pinning error |

The pinned series are useful only as evidence for the pinning finding (see `probe/` below).

### Third rounds

The runner cannot start at round 3, so the third round of the cells next to the crossover was measured as a separate run with a new seed (3042), which also draws a new passage order and language order. Treat its `round-1-*` cells as **round 3** of the main run with the same machine and model. Coverage: `neo_base` and `neo_tuned`, 64 and 96 blocks, loads 8 and 16 (PC2) or 16 and 32 (PC1/Llama-3).

## Run directory layout

```
<run>/metadata.json        fingerprint: engine and NEO versions, SHA-256 of model files, NEO library,
                           every profile file and the workload manifest; full machine and experiment config
<run>/status.json          phase (complete) and counters
<run>/conditions.jsonl     CPU governor, load, memory, GPU state at start
<run>/cells/round-R-SYSTEM-BLOCKS-cLOAD.json   one cell = one server start
<run>/logs/                server log of every cell
```

Systems: `neo_base` = NEO with `--always-use-gpu` (GPU-only baseline at the same KV budget); `neo_tuned` = NEO with the CPU launch time calibrated on that machine; `neo` = NEO with the shipped 0.8 ms launch time (64 blocks only); `vllm` = vLLM 0.34.0 reference (PC2 only). Blocks: `b0064` … `b0192` = KV cache capped at that many 16-token blocks; `free` = no cap.

Each cell JSON holds:

- `server_cpu_affinity`: CPU mask of the main server process and of each of its threads (`threads_by_cpu_list`). In every valid cell all of them may run on every CPU (PC1 `0-23`, PC2 `0-31`). Child processes (Ray workers) were not recorded individually; the setting that caused the binding is absent in all valid runs (`omp_cpu_affinity: null` in `metadata.json`), and `telemetry.process` sums CPU time over the whole process tree.
- `kv_reported.gpu_blocks`: GPU KV blocks the engine actually allocated (for `neo_tuned` and `neo`, `⌊32·B/33⌋` because NEO reserves one layer's worth for CPU prefill).
- `languages.<language>`: one block per language, in the order given by `position`, with
  - `warmup_started_utc`, `measured_started_utc`, `measured_finished_utc` (align the journals with these);
  - throughput, latency, TTFT, time per output token aggregates;
  - `work`: NEO's own counters (CPU and GPU decode tokens, `cpu_decode_share`, swap-outs, pipelined iterations, launch time used);
  - `telemetry`: GPU samples every 100 ms (power, energy, utilisation), server process CPU time;
  - `requests_detail`: **every measured request** with `group_id` (source passage), `input_tokens`, `started_s`, `ttft_s`, `elapsed_s`, `output_tokens`, `output_sha256`. Pooled latency percentiles and per-passage token lengths come from here.

`output_sha256` hashes token IDs for NEO and the response text for vLLM, so they are not comparable across engines.

## Journals (`pc*/logs/`)

All timestamps in UTC; they cover the whole night, including the third rounds.

| File | Interval | Columns |
|---|---|---|
| `gpu-dmon.log` | 1 s | `nvidia-smi dmon -s pucvt` for **both** GPUs (column `gpu`): use index 0 on PC1 and 1 on PC2 (`gpu_index` in `metadata.json`). Power, temperatures, SM and memory clocks, power and thermal violation, PCIe rx/tx |
| `cpu-mem.log` | 1 s | memory-controller reads and writes (Intel uncore IMC free-running counters, MB = 10⁶ bytes) and CPU package power (RAPL) |
| `cpu-mon.log` | 5 s | CPU clock mean/min/max, temperature, load |
| `serving-*.log` | | runner output for each run |

The memory counters were checked against a numpy copy of known size on PC1: 49.2 GB/s by numpy, 50.2 GB/s by the counters (single thread, reads plus writes). That copy is a counter check, **not** a measurement of peak bandwidth; peak bandwidth was not measured on either machine. `pdc_research/scripts/align_journals.py` cuts these journals into the language blocks.

## The thread-placement error (excluded series)

The first series set `GOMP_CPU_AFFINITY=0-7` for NEO's CPU attention. libgomp binds the initial thread of each process to the first CPU of that list, so every thread that is not part of the OpenMP team (API server, scheduler, Ray, gRPC) inherited CPU 0, observed on the running server; the 8 OpenMP threads were bound to CPUs 0–7. The process tree still used about 8 cores during CPU decode. The valid series set no binding, as NEO's authors run it.

Control cell, generated tokens/s, pinned (`diag-pinned-v2`) → unpinned (`diag`):

| Mode | PC1 (Llama-2) | PC2 (Llama-2) |
|---|---|---|
| GPU-only (`neo_base`) | 221.6 → 218.8 (−1.3%) | 100.1 → 100.9 (+0.8%) |
| NEO, launch time 0.8 ms (no CPU decode) | 213.0 → 211.7 (−0.6%) | 95.4 → 96.5 (+1.2%) |
| NEO, launch time 0 (CPU decode share 0.71–0.85) | 168.4 → 154.7 (−8.1%) | 216.2 → 191.4 (−11.5%) |
| NEO, calibrated launch time (share 0.43 PC1, 0.80–0.81 PC2) | 128.7 → 130.5 (+1.4%; 0.1816 → 0.1778 ms) | 204.8 → 185.1 (−9.6%; 0.1749 → 0.1696 ms) |

GPU-only is unaffected; NEO's CPU path moves by up to ~12% with thread placement, and the pinned layout was the faster one. The calibrated rows also differ in launch time and profile, so the launch-0 rows are the clean comparison. The valid (unpinned) series is therefore not favourable to NEO.

## Calibration, profiles, checks

| Path | Content |
|---|---|
| `pc1/calibration/calibration.json` | CPU launch time per layer for Llama-2 on PC1: 0.1778 ms (NEO ships 0.8) |
| `pc1/calibration-llama3/calibration.json` | Llama-3 on PC1: 0.1842 ms |
| `pc2/calibration/calibration.json` | Llama-2 on PC2: 0.1696 ms |
| `pc*/neo-profile/serving-llama2-v3`, `pc1/neo-profile/serving-llama3-v1` | NEO's profiling tables (`pref`, `gdec`, `cdec`, `lnch`, `linr`) used by the valid runs; their SHA-256 are in each run's `metadata.json` |
| `pc1/llama3-check/` | Llama-3 is not on NEO's model list: greedy tokens of NEO's GPU path, NEO's CPU path and vLLM were compared before the run; all 17 generated tokens agreed (`verdict.json`) |
| `pc*/probe/diag`, `pc*/probe/diag-pinned-v2` | control cell (64 blocks, Kazakh, 32 clients), GPU-only and NEO at several launch times, with and without the placement error (table below). `diag/neo-lnch0.1749.json` on PC2 is a leftover copy of the pinned file; ignore it |

## Workloads (`workloads/`)

| File | Content |
|---|---|
| `pilot-v3.jsonl`, `pilot-v3.jsonl.meta.json` | the 20 FLORES-200 dev passages (four consecutive sentences) in English, Russian, Kazakh, Simplified Chinese |
| `pilot-v3-llama2.json` | token IDs per passage and language for Llama-2 (tokenizer pinned by revision and SHA-256), including `kaz_Cyrl@eng_len`: Kazakh cut to the English token count of the same passage. SHA-256 `95ba78d6…` = `cases_sha256` of the Llama-2 runs |
| `pilot-v3-llama3.json` | the same for Llama-3. SHA-256 `676b4883…` = `cases_sha256` of the Llama-3 runs |

## Software

NEO at the authors' code with six local patches; the patches are in `pdc_research-context/tools/neo-patches/0001–0006`. Both PCs ran the identical source tree (git tree `a51ea61`; the commit hashes differ, `125308c` and `80149c9`, because the patches were applied separately on each machine). The last patch makes the scheduler's CPU launch time a setting. vLLM 0.34.0, torch 2.14.0. 8 OpenMP threads for CPU attention, no thread binding.
