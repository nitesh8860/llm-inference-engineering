# Day 4 — Serving engines: vLLM and SGLang

Pinned versions for this day: vLLM v0.35.0; SGLang (docs current at time of
writing). Primary sources: the vLLM repo, the vLLM docs, and the SGLang repo/docs.

## Summary

You rarely hand-roll an inference server. **Serving engines** sit between your
model and your clients, handling the OpenAI-compatible API, scheduling,
continuous batching, paging for the KV cache, and CUDA kernels. The two most
common open-source engines are **vLLM** (PagedAttention-based, focused on
throughput and memory efficiency) and **SGLang** (a fast serving framework with
its own runtime features such as RadixAttention for prefix reuse). For the
operator, the engine is where your metrics, memory knobs, and version pins live.

## Verified facts

1. **vLLM's identity.** The repo describes itself as "A high-throughput and
   memory-efficient inference and serving engine for LLMs."
   https://github.com/vllm-project/vllm
2. **SGLang's identity.** The repo describes itself as "SGLang is a
   high-performance serving framework for large language models and multimodal
   models." https://github.com/sgl-project/sglang
3. **vLLM descends from PagedAttention.** The PagedAttention paper (Kwon et al.,
   2023) introduces vLLM as the system built on top of the PagedAttention
   algorithm. https://arxiv.org/abs/2309.06180
4. **You operate the engine through flags, not code.** vLLM is configured via
   CLI flags and served through an OpenAI-compatible HTTP API; its production
   metrics (used all week) are documented at
   https://docs.vllm.ai/en/latest/usage/metrics/
5. **SGLang is documented separately.** Its docs live at https://docs.sglang.ai/
   and its repo at https://github.com/sgl-project/sglang.

My take: choose one engine and pin it hard. The engine version is a *runtime*
dependency — metric names (vLLM `vllm:*`), CLI flags, and defaults all change
between releases, so your dashboards and alerts must be tied to a version.

## Hands-on exercise: run vLLM locally and read its own metrics

Goal: start a tiny model, hit the health endpoint, and see the `/metrics` names
you'll build SLIs on in Day 6. Needs Docker (no GPU required if you use the CPU
image; on a GPU machine use the CUDA image).

```bash
# CPU, small model — works on a laptop.
docker run --rm -p 8000:8000 \
  vllm/vllm-openai:v0.35.0 \
  --model facebook/opt-125m

# In a second terminal:
curl -s http://localhost:8000/health
curl -s http://localhost:8000/metrics | grep -E '^vllm:(num_requests_running|num_requests_waiting|kv_cache_usage_perc|time_to_first_token_seconds)'
```

Expected output (metric names only — values vary):

```
vllm:num_requests_running{...} 0.0
vllm:num_requests_waiting{...} 0.0
vllm:kv_cache_usage_perc{...} 0.0
vllm:time_to_first_token_seconds_bucket{...}
```

Note: `time_to_first_token_seconds` is a histogram, so Prometheus exposes it as
`_bucket`, `_sum`, and `_count`. These exact names are what Day 6 and
`/dashboards/inference-slis.json` query.

If the model is too large to download, any small model tag works; the metric
names are engine-level, not model-level.

## Common mistakes

- Pinning the *model* but not the *engine* — then your metric queries break on
  upgrade.
- Assuming both engines expose identical metrics; they do not.
- Confusing the OpenAI-compatible API (client-facing) with the engine's internal
  `/metrics` (ops-facing).
- Running the CUDA image on a machine with no GPU and being surprised it fails
  — use the CPU image for smoke tests.

## Resources

- vLLM: https://github.com/vllm-project/vllm
- vLLM production metrics (pinned v0.35.0): https://docs.vllm.ai/en/latest/usage/metrics/
- SGLang: https://github.com/sgl-project/sglang and https://docs.sglang.ai/
- PagedAttention paper: https://arxiv.org/abs/2309.06180
