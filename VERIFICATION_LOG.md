# Verification Log

Every claim and link in this repo is checked against a primary source before it ships.
Status values: **VERIFIED** (opened the source, claim matches), **UNVERIFIED** (could not confirm
after two attempts, or not applicable in this environment), **WRONG** (source contradicts the claim).

Pinned versions used across the repo (verified against upstream release pages / registries):

| Component | Pinned version | Source |
| --- | --- | --- |
| vLLM | v0.35.0 | https://github.com/vllm-project/vllm/releases |
| vLLM Docker image | vllm/vllm-openai:v0.35.0 | https://hub.docker.com/r/vllm/vllm-openai |
| KServe | v0.21.0 | https://github.com/kserve/kserve/releases |
| KEDA | v2.21.1 | https://github.com/kedacore/keda/releases |
| Kubernetes (target) | v1.32 | used for the manifests in /manifests |

## README.md audit

| # | Claim / link | Source checked | Status | Date |
| --- | --- | --- | --- | --- |
| 1 | https://github.com/vllm-project/vllm resolves | HTTP 200 | VERIFIED | 2026-12-15 |
| 2 | https://docs.vllm.ai/en/latest/usage/metrics/ resolves; page title "Production Metrics - vLLM" | HTTP 200, HTML title | VERIFIED | 2026-12-15 |
| 3 | https://arxiv.org/abs/2309.06180 resolves; "PagedAttention paper (Kwon et al., 2023)" | HTTP 200; title "Efficient Memory Management for Large Language Model Serving with PagedAttention"; first author Woosuk Kwon, published 2023-09-12 | VERIFIED | 2026-12-15 |
| 4 | "PagedAttention paper, Fig. 1" supports "GPU memory math: weights vs KV cache" | Fig. 1 (paper PDF): 13B model on NVIDIA A100 40GB -> parameters 26 GB (65%), KV cache >30%, small ephemeral activation memory | VERIFIED | 2026-12-15 |
| 5 | https://kserve.github.io/website/docs/model-serving/generative-inference/autoscaling resolves; "autoscale InferenceService with LLM metrics" | HTTP 200; page "Autoscaler" (KServe 0.21) documents KEDA-based autoscaling on vLLM metrics | VERIFIED | 2026-12-15 |
| 6 | https://keda.sh/docs/latest/deploy/#install resolves | HTTP 200 | VERIFIED | 2026-12-15 |
| 7 | https://github.com/llm-d/llm-d resolves; "llm-d (Kubernetes-native distributed inference)" | HTTP 200; repo README: "high-performance distributed inference serving stack optimized for production deployments on Kubernetes", CNCF sandbox | VERIFIED | 2026-12-15 |
| 8 | "Series posts: [LinkedIn link]" | Placeholder link, no target URL | UNVERIFIED | 2026-12-15 |
| 9 | Day 9 "Key resource: TBD" | No resource listed | UNVERIFIED (gap, filled below) | 2026-12-15 |

## Day 9 gap-fill resources

| # | Resource | Source checked | Status | Date |
| --- | --- | --- | --- | --- |
| 10 | SGLang docs: https://docs.sglang.ai/ | HTTP 200; title "Welcome to SGLang - SGLang Documentation"; repo description "SGLang is a high-performance serving framework for large language models and multimodal models" | VERIFIED | 2026-12-15 |
| 11 | NVIDIA GPU Operator: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html | HTTP 200 | VERIFIED | 2026-12-15 |
| 12 | NVIDIA device plugin: https://github.com/NVIDIA/k8s-device-plugin | HTTP 200; description "NVIDIA device plugin for Kubernetes" | VERIFIED | 2026-12-15 |
| 13 | DCGM exporter: https://github.com/NVIDIA/dcgm-exporter | HTTP 200; description "NVIDIA hardware telemetry for Prometheus" | VERIFIED | 2026-12-15 |
| 14 | MIG docs: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-operator-mig.html and https://docs.nvidia.com/datacenter/tesla/mig-user-guide/ | HTTP 200 both | VERIFIED | 2026-12-15 |
| 15 | Continuous batching: "Orca: A Distributed Serving System for Transformer-Based Generative Models", USENIX OSDI '22 | https://www.usenix.org/conference/osdi22/presentation/yu HTTP 200; title matches | VERIFIED | 2026-12-15 |
| 16 | FlashAttention: https://arxiv.org/abs/2205.14135 | HTTP 200; title "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness" | VERIFIED | 2026-12-15 |
| 17 | AWQ quantization: https://arxiv.org/abs/2306.00978 | HTTP 200; title "AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration" | VERIFIED | 2026-12-15 |
| 18 | GPTQ quantization: https://arxiv.org/abs/2210.17323 | HTTP 200; title "GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers" | VERIFIED | 2026-12-15 |
| 19 | vLLM quantization docs: https://docs.vllm.ai/en/latest/features/quantization/ | HTTP 200 | VERIFIED | 2026-12-15 |
| 20 | GCP Spot VMs: https://cloud.google.com/compute/docs/instances/spot | HTTP 200 | VERIFIED | 2026-12-15 |
| 21 | AWS EC2 Spot Instances: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-instances.html | HTTP 200 | VERIFIED | 2026-12-15 |

## vLLM metrics used in /dashboards and Day 6 (pinned v0.35.0)

All metric names below were read directly from https://docs.vllm.ai/en/latest/usage/metrics/
("Production Metrics"), which documents the v0.35.x release line.

| # | Metric name | Type | Doc description (verbatim) | Status | Date |
| --- | --- | --- | --- | --- | --- |
| 22 | vllm:time_to_first_token_seconds | Histogram | "Histogram of time to first token in seconds." | VERIFIED | 2026-12-15 |
| 23 | vllm:request_queue_time_seconds | Histogram | "Histogram of time spent in WAITING phase for request." | VERIFIED | 2026-12-15 |
| 24 | vllm:e2e_request_latency_seconds | Histogram | "Histogram of e2e request latency in seconds." | VERIFIED | 2026-12-15 |
| 25 | vllm:inter_token_latency_seconds | Histogram | "Histogram of inter-token latency in seconds." | VERIFIED | 2026-12-15 |
| 26 | vllm:num_requests_running | Gauge | "Number of requests in model execution batches." | VERIFIED | 2026-12-15 |
| 27 | vllm:num_requests_waiting | Gauge | "Number of requests waiting to be processed." | VERIFIED | 2026-12-15 |
| 28 | vllm:kv_cache_usage_perc | Gauge | "KV-cache usage. 1 means 100 percent usage." | VERIFIED | 2026-12-15 |
| 29 | vllm:prompt_tokens | Counter | "Number of prefill tokens processed." | VERIFIED | 2026-12-15 |
| 30 | vllm:generation_tokens | Counter | "Number of generation tokens processed." | VERIFIED | 2026-12-15 |
| 31 | vllm:num_requests_waiting_by_reason | Gauge | "Number of waiting requests by reason." | VERIFIED | 2026-12-15 |

## KServe autoscaling facts used in Day 7 and /manifests (pinned v0.21.0)

Read directly from https://kserve.github.io/website/docs/model-serving/generative-inference/autoscaling
(version selector 0.21).

| # | Claim | Status | Date |
| --- | --- | --- | --- |
| 32 | KEDA autoscaling is enabled with the annotation `serving.kserve.io/autoscalerClass: "keda"` | VERIFIED | 2026-12-15 |
| 33 | Autoscaling on Prometheus metrics uses `autoScaling.metrics` with `type: External`, `external.metric.backend: "prometheus"`, a `query`, and `target` | VERIFIED | 2026-12-15 |
| 34 | KServe's documented example scales on the `vllm:num_requests_running` metric with target value 2 | VERIFIED | 2026-12-15 |
| 35 | KServe generates a KEDA `ScaledObject` named `<inferenceservice-name>-predictor` | VERIFIED | 2026-12-15 |
| 36 | The example model is `Qwen/Qwen2.5-0.5B-Instruct` served via `hf://` storageUri | VERIFIED | 2026-12-15 |

## Environment-limited items (not runnable here)

| # | Item | Status | Note |
| --- | --- | --- | --- |
| 37 | `kubectl apply --dry-run=client` of /manifests | UNVERIFIED | No cluster / CRDs (KServe, KEDA) installed in this environment; YAML syntax checked locally instead. |
| 38 | Grafana dashboard import (JSON schema validity) | UNVERIFIED | No Grafana instance; JSON is hand-written to Grafana schemaVersion 39. |
| 39 | vLLM Docker image `vllm/vllm-openai:v0.35.0` tag exists | VERIFIED | Docker Hub API returned name `v0.35.0`, last_updated 2026-12-09. |
