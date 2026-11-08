# telys-vllm Wiki

An open-source external KV/prefix-cache connector for vLLM, backed by Telys. The repository contains the Apache-2.0 connector, tests, benchmarks, and telemetry; the Telys runtime is distributed separately.

**Repository:** [thyn-ai/telys-vllm](https://github.com/thyn-ai/telys-vllm)

## Pick your path

| I want to… | Start here |
| --- | --- |
| **Understand measured performance and its limits** | [Benchmarks & Validation](Benchmarks-and-Validation) |
| **Install and configure the connector** | [Repository README](https://github.com/thyn-ai/telys-vllm/blob/main/README.md) |
| **Understand the connector architecture** | [Design document](https://github.com/thyn-ai/telys-vllm/blob/main/DESIGN.md) |
| **Run or inspect the Runpod worker validation** | [Runpod worker guide](https://github.com/thyn-ai/telys-vllm/blob/main/integrations/runpod-worker-vllm/README.md) |
| **Inspect detailed measurements and evidence** | [Benchmark results](https://github.com/thyn-ai/telys-vllm/blob/main/bench/RESULTS.md) · [Runpod results](https://github.com/thyn-ai/telys-vllm/blob/main/integrations/runpod-worker-vllm/RESULTS.md) |

## Read benchmarks by cache state

Native-hot, no-native-cache recompute, and fresh-process persistence are different comparisons. The measured hot tests favor native GPU caching when the prefix fits and the engine stays alive; Telys persistence applies when native state is reset or a fresh process or replica starts. See [Benchmarks & Validation](Benchmarks-and-Validation) for the comparison rules and the mixed 4K/16K results.
