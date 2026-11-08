# Benchmarks & Validation

Telys is an external, persistent KV/prefix cache for vLLM. Its results only make sense with the cache baseline and process lifecycle attached: a hot native GPU cache, recomputation with native caching disabled, and a fresh process with persisted KV are different comparisons.

## What the measurements show

### Hot native GPU cache

The early same-process/hot-cache measurements found vLLM's native GPU prefix caching faster than loading KV through Telys. When the prefix fits in the native KV budget and the engine stays alive, native caching is the appropriate baseline. An external-cache result must not be described as a native-hot win unless that exact comparison was run.

### Recompute with native caching disabled

The older **v5–v7** tables disabled native prefix caching so Telys was the only prefix cache. Their warm Telys improvements are against **no-native-cache recomputation**, not against a hot native GPU cache.

- **v5** measured the 4K-prefix workload with the fast path and BlobStore.
- **v6** measured 8K and 16K prefixes against recompute with native caching disabled.
- **v7** used separate engine processes; it is persistence evidence as well as a recompute comparison.

The cold population and warm measured phases do not always have the same request counts. Do not compare their total times as if the workloads were identical.

### Native reset, fresh process, or replica

This is where persistence wins. A reset or fresh vLLM process has an empty native cache, while the external store can still hold the prefix.

In v7, engine A populated Telys and exited; fresh engine B then hit the persisted prefix with an empty native cache. The Runpod serverless lifecycle evidence also covers a cold worker, a fresh worker, and a fresh engine after scale-to-zero, with matching outputs and repeated prefix hits. These results validate reuse across process and worker lifecycles, not superiority to a native cache that remained hot.

## Runpod A40 profiles

The final independent 16K and 4K profiles used `Qwen/Qwen2.5-7B-Instruct`, vLLM `0.32.0`, Telys `0.1.14`, 64 output tokens, temperature 0, seed 42, and separate cold/warm engines. The table reports **total time / mean TTFT** from each same-run set of controls.

| Prefix | No-cache warm | Stock filesystem warm | Telys warm, native + external | Interpretation |
|---|---:|---:|---:|---|
| 16,384 tokens | 72.390 s / 35.659 s | 26.378 s / 17.936 s | 42.247 s / 28.955 s | Telys beat no-cache; stock filesystem KV was faster. |
| 4,096 tokens | 20.541 s / 10.333 s | 13.028 s / 7.612 s | 21.779 s / 14.401 s | Telys did not beat no-cache; stock filesystem KV was faster. |

The Telys rows include native + external caching; they are not external-only native-hot comparisons. Run-to-run changes in the controls also mean these single-profile measurements are not universal rankings.

Both profiles passed ordinary correctness and output-equality checks. Independent persistence checks verified **25,414/25,414** cold and warm blocks at 16K and **2,949/2,949** total-store blocks at 4K. The full profiles ran at source revision `6cbfe82`; later focused native checks passed at `1a100ac`, but no full profiles ran at that later revision.

Asynchronous Telys loading was disabled. The lifecycle evidence's concurrent responses shared one worker, so it is not a multi-replica concurrency benchmark. Neither concurrent multi-writer performance nor end-to-end async-loading improvement follows from these results.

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

A fresh process does not by itself clear the host OS page cache. Filesystem-offload timings therefore should not be presented as pure physical-disk cold reads without additional controls.

## Evidence and reproduction

- [Benchmark history and the v5–v7 tables](https://github.com/thyn-ai/telys-vllm/blob/main/bench/RESULTS.md) — workload shapes, native-cache settings, timings, telemetry, and caveats.
- [Runpod validation results](https://github.com/thyn-ai/telys-vllm/blob/main/integrations/runpod-worker-vllm/RESULTS.md) — the 16K/4K controls, correctness and persistence checks, and serverless lifecycle evidence.
- [Runpod configuration and benchmark harness](https://github.com/thyn-ai/telys-vllm/blob/main/integrations/runpod-worker-vllm/README.md) — matched-arm configuration, isolated cache roots, dry-run commands, and topology limitations.
- [16K profile evidence](https://github.com/thyn-ai/telys-vllm/tree/main/integrations/runpod-worker-vllm/evidence/final-correctness-16384-20261108) and [4K profile evidence](https://github.com/thyn-ai/telys-vllm/tree/main/integrations/runpod-worker-vllm/evidence/final-correctness-4096-20261108) — environment records, raw results, and independent verification.
