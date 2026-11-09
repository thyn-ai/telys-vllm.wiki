# Benchmarks & Validation

Telys is an external, persistent KV/prefix cache for vLLM. Its results only make sense with the cache baseline and process lifecycle attached: a hot native GPU cache, recomputation with native caching disabled, and a fresh process with persisted KV are different comparisons.

## Concurrent apples-to-apples matrix

Run `ca40-20261108T181727Z` on one Runpod NVIDIA A40 is the current batching/parallelism comparison. It covers 8K at concurrency 1, 4, and 8 and 16K at concurrency 8, with three repetitions and three arms per cell (36 measured engines). No 4K cell or 16K concurrency-1/4 cell was run.

Every arm within a cell used the same prompts, `Qwen/Qwen2.5-7B-Instruct`, vLLM `0.32.0`, explicit BF16, greedy 64-token decoding with EOS ignored, `max_num_seqs=32`, `gpu_memory_utilization=0.95`, and `max_model_len=32768`. Prompts were direct token IDs with an exact 8,192- or 16,384-token shared prefix and a distinct 16-token suffix. Each measured batch was one `llm.generate([...])` call.

The exact timing source was `d5c8c81cb7ae3d359be48895f9a33784a6b85c53`, with clean public source and runtime-only `TELYS_HOTPATH_SMALL_SAVE_SYNC_THRESHOLD_BYTES=0` for every Telys process. The matrix was **not** rerun at later commits. Correctness ran at `c42b0495413a09c603157657f598b1be1e35264b`; final local/real-runtime validation ran at `ecbb88e25579bdd1fc93d32c34abc34ee808690f`, two commits after the timing source. The linked benchmark document identifies the connector/store/client/test delta so these source revisions cannot be conflated.

TTFT p50 pools every request from all three repetitions using linear-interpolated percentiles. Wall and output throughput are means of the three batch-level values. Throughput is `request_count * 64 / end-to-end generate wall`; engine initialization, writer time, and final drain are excluded. Wall speedup is mean recompute wall divided by the named arm's mean wall.

| Prefix | C | Arm | Pooled TTFT p50 (s) | Mean wall (s) | Mean output tok/s | Wall speedup vs recompute |
|---:|---:|---|---:|---:|---:|---:|
| 8K | 1 | Forced recompute | 1.165793 | 2.985708 | 21.435457 | 1.0000x |
| 8K | 1 | Fresh-process Telys external hit | 1.104727 | 2.913860 | 21.974601 | **1.0247x** |
| 8K | 1 | Native-hot, same process | 0.060614 | 1.878551 | 34.068840 | **1.5894x** |
| 8K | 4 | Forced recompute | 3.969180 | 6.572369 | 38.950953 | 1.0000x |
| 8K | 4 | Fresh-process Telys external hit | 1.302441 | 3.343736 | 76.573539 | **1.9656x** |
| 8K | 4 | Native-hot, same process | 0.117142 | 2.029236 | 126.156782 | **3.2388x** |
| 8K | 8 | Forced recompute | 6.250244 | 11.383825 | 44.976216 | 1.0000x |
| 8K | 8 | Fresh-process Telys external hit | 1.548653 | 3.716415 | 138.050123 | **3.0631x** |
| 8K | 8 | Native-hot, same process | 0.158475 | 2.146576 | 238.521740 | **5.3032x** |
| 16K | 8 | Forced recompute | 12.908762 | 23.655112 | 21.644457 | 1.0000x |
| 16K | 8 | Fresh-process Telys external hit | 2.706828 | 5.396244 | 94.979480 | **4.3836x** |
| 16K | 8 | Native-hot, same process | 0.252128 | 2.418234 | 211.732989 | **9.7820x** |

The 8K/c1 external result is approximately neutral: its wall ratios were 1.0552x, 0.9992x, and 1.0210x, with a 1.0247x ratio of mean walls. Three repetitions do not support a statistical-significance claim. External caching reduced mean wall in the measured 8K/c4, 8K/c8, and 16K/c8 cells.

Recompute and fresh-process external arms disable native prefix caching. The external arm uses a separate, drained writer and a fresh reader process with initially empty process-local caches and a warm persistent store. **Native-hot is a separate same-process arm** that reuses GPU-resident native prefix KV after an excluded prefix-only writer. It has lower mean wall and pooled TTFT p50 and higher output throughput than both other arms in every measured cell. External persistent-cache speedups exclude native-hot ratios. The older sequential/no-cache results use recompute as their baseline.

### Correctness and current validation

The performance matrix ran with `VLLM_BATCH_INVARIANT` unset and does not validate bitwise equivalence. A separate 8K/c1 investigation at `c42b049` validated scoped bitwise equality with `VLLM_BATCH_INVARIANT=1` and greedy decoding: zero mismatches occurred in every compared K/V layer/block across writer GPU KV, persistent KV, and restored GPU KV. Fresh external-hit and native-hot outputs both matched recompute for all 64 token IDs. Restored GPU KV also remained bit-identical to persistent KV in the non-invariant investigation. **Without batch invariance, bitwise output equality is not guaranteed** because floating-point execution and reduction order can differ.

At `ecbb88e`, the CI-equivalent local suite passed **370 tests with 2 skips**, and Ruff passed. Real Telys `0.1.14` / vLLM `0.32.0` A40 validation completed 42 passing stages plus four expected nonzero diagnostic stages, including persistence, reopen, old-schema, overlap, and cross-process race coverage. Two opt-in real output-correctness tests passed with batch invariance set only in the verifier child. No connector real-runtime blocker remained. Telys `0.1.15` adds durable BlobStore deletion tombstones, fixing the raw SDK delete/reopen defect; use Telys `0.1.15` or newer. The connector also rejects orphaned blob-only records on affected older stores instead of injecting deleted KV data. [PR #4](https://github.com/thyn-ai/telys-vllm/pull/4) merged after these checks. The validation covers connector source and runtime behavior; stable artifact publication is outside its scope.

Scope remains one A40, one model/runtime/source tuple, fixed short suffixes, and 64-token greedy decoding. Fresh process does not mean cold storage because OS, network-volume, and storage caches were not flushed. Initialization and writer costs are excluded, so these are warm-engine steady-state measurements rather than cold-start latency. TTFT includes queueing/scheduling within each offline batch; concurrency-1 pooled percentiles contain only three requests.

The [concurrent benchmark methodology, reproduction, and full provenance](https://github.com/thyn-ai/telys-vllm/blob/5b346779924604be89742a9aa5749e2c6f95e49c/bench/CONCURRENT.md) and [updated README](https://github.com/thyn-ai/telys-vllm/blob/5b346779924604be89742a9aa5749e2c6f95e49c/README.md) are preserved at immutable documentation commit `5b346779924604be89742a9aa5749e2c6f95e49c` from merged [documentation PR #5](https://github.com/thyn-ai/telys-vllm/pull/5). These links pin the exact documentation revision used for this page.

## What the measurements show

### Hot native GPU cache

The concurrent matrix shows that vLLM's native-hot GPU prefix cache has lower mean wall and pooled TTFT p50 and higher output throughput in every measured cell. When the prefix fits in the native KV budget and the engine stays alive, native caching is the appropriate baseline. Comparing external-cache performance with native-hot requires a direct measurement of that arm.

### Recompute with native caching disabled

The older **v5–v7** tables disabled native prefix caching so Telys was the only prefix cache. Their warm Telys improvements use **no-native-cache recomputation** as the baseline rather than a hot native GPU cache.

- **v5** measured the 4K-prefix workload with the fast path and BlobStore.
- **v6** measured 8K and 16K prefixes against recompute with native caching disabled.
- **v7** used separate engine processes; it is persistence evidence as well as a recompute comparison.

The cold population and warm measured phases do not always have the same request counts, so their total times are not directly comparable.

### Native reset, fresh process, or replica

A reset or fresh vLLM process has an empty native cache, while the external store can still hold the prefix.

In v7, engine A populated Telys and exited; fresh engine B then hit the persisted prefix with an empty native cache. The Runpod serverless lifecycle evidence also covers a cold worker, a fresh worker, and a fresh engine after scale-to-zero, with matching outputs and repeated prefix hits. These results validate reuse across process and worker lifecycles; the comparison baseline is an empty native cache, not one that remained hot.

## Runpod A40 profiles

The final independent 16K and 4K profiles used `Qwen/Qwen2.5-7B-Instruct`, vLLM `0.32.0`, Telys `0.1.14`, 64 output tokens, temperature 0, seed 42, and separate cold/warm engines. The table reports **total time / mean TTFT** from each same-run set of controls.

| Prefix | No-cache warm | Stock filesystem warm | Telys warm, native + external | Interpretation |
|---|---:|---:|---:|---|
| 16,384 tokens | 72.390 s / 35.659 s | 26.378 s / 17.936 s | 42.247 s / 28.955 s | Telys was faster than no-cache; stock filesystem KV was faster than Telys. |
| 4,096 tokens | 20.541 s / 10.333 s | 13.028 s / 7.612 s | 21.779 s / 14.401 s | Telys was slower than no-cache and stock filesystem KV. |

The Telys rows combine native and external caching, so they do not isolate external-cache performance against native-hot. These single-profile measurements describe the reported runs; run-to-run changes in the controls prevent a universal ranking.

Both profiles passed ordinary correctness and output-equality checks. Independent persistence checks verified **25,414/25,414** cold and warm blocks at 16K and **2,949/2,949** total-store blocks at 4K. The full profiles ran at source revision `6cbfe82`; later focused native checks passed at `1a100ac`, but no full profiles ran at that later revision.

Asynchronous Telys loading was disabled. The lifecycle evidence's concurrent responses shared one worker, so it is not a multi-replica concurrency benchmark. The results do not measure concurrent multi-writer performance or end-to-end async-loading improvement.

## Required dimensions for a fair comparison

Record and match every dimension that can change the workload or cache path. If an arm differs, label the difference instead of folding it into a speedup.

| Dimension | What to keep the same and report |
|---|---|
| Model | Model ID and immutable revision, dtype, quantization, KV dtype, block size, and parallelism. |
| Runtime | vLLM, Telys, and connector versions; connector source revision; worker image identity; relevant feature flags. |
| Prompts | Exact prompt IDs and content, ordering, shared-prefix length, unique suffixes, tokenizer behavior, and random seed. |
| Generation | Output token count per request, temperature and sampling settings, and stop conditions. |
| Scheduling | Request count, batch size, `max_num_seqs`, maximum model length, and arrival/concurrency pattern. |
| GPU memory | GPU type and memory, `gpu_memory_utilization`, resulting KV-cache budget, and any CPU offload capacity. |
| Repetitions | Warmup count, measured repetition count, requests per repetition, and per-run results behind any median or range. |
| Native-cache state | Enabled or disabled per arm; empty, warm, or evicted; cache capacity; and the reset method. |
| Process state | Same process, native reset, fresh process, fresh worker, replica, or scale-to-zero restart; record engine/worker IDs. |
| External-cache state | Empty or pre-populated, storage backend and location, population phase, cache/page-cache state, and whether save/drain time is included. |
| Metrics | TTFT mean/p50/p95, total time, throughput, output text/token equality, and hit blocks/tokens. |

A fresh process does not by itself clear the host OS page cache. Filesystem-offload timings require additional controls before they can represent pure physical-disk cold reads.

## Evidence and reproduction

- [Benchmark history and the v5–v7 tables](https://github.com/thyn-ai/telys-vllm/blob/main/bench/RESULTS.md) — workload shapes, native-cache settings, timings, telemetry, and caveats.
- [Runpod validation results](https://github.com/thyn-ai/telys-vllm/blob/main/integrations/runpod-worker-vllm/RESULTS.md) — the 16K/4K controls, correctness and persistence checks, and serverless lifecycle evidence.
- [Runpod configuration and benchmark harness](https://github.com/thyn-ai/telys-vllm/blob/main/integrations/runpod-worker-vllm/README.md) — matched-arm configuration, isolated cache roots, dry-run commands, and topology limitations.
- [16K profile evidence](https://github.com/thyn-ai/telys-vllm/tree/main/integrations/runpod-worker-vllm/evidence/final-correctness-16384-20261108) and [4K profile evidence](https://github.com/thyn-ai/telys-vllm/tree/main/integrations/runpod-worker-vllm/evidence/final-correctness-4096-20261108) — environment records, raw results, and independent verification.
