# Day 1 — Why LLM inference is an ops problem

Pinned versions for this day: vLLM v0.35.0 (metrics verified against
https://docs.vllm.ai/en/latest/usage/metrics/).

## Summary

Serving LLMs is unlike serving a typical web service. Each request can cost
orders of magnitude more than a keyword query, GPUs are expensive and scarce,
and the workload is *memory-bound*: the key-value (KV) cache grows and shrinks
with every request, so bad memory management directly caps how many requests
you can run per GPU. That turns "throughput vs latency vs cost" into a daily
operational problem, not a model problem. Your job as the ops owner is to keep
GPUs busy without blowing out tail latency.

## Verified facts

1. **LLM requests are expensive.** "According to recent estimates, processing
   an LLM request can be 10× more expensive than a traditional keyword query."
   — PagedAttention paper (Kwon et al., 2023), Introduction.
   https://arxiv.org/abs/2309.06180
2. **The KV cache is the operational hotspot.** "The key-value cache (KV cache)
   memory for each request is huge and grows and shrinks dynamically. When
   managed inefficiently, this memory can be significantly wasted by
   fragmentation and redundant duplication, limiting the batch size."
   — same paper, Abstract.
3. **Better memory management = more throughput.** vLLM "improves the
   throughput of popular LLMs by 2-4× with the same level of latency compared
   to the state-of-the-art systems, such as FasterTransformer and Orca."
   — same paper, Abstract.
4. **Autoregressive generation is sequential.** The model "generates words
   (tokens), one at a time, based on the input (prompt) and the previous
   sequence of the output's tokens." — same paper, Section 1.

My take: the single most useful mental model for this series is *"GPU memory is
the budget, and the KV cache is the variable part of the budget."* Almost every
later topic (batching, autoscaling, cost) follows from that.

## Hands-on exercise: put a cost on a request

Goal: build intuition for why "10×" matters, using the paper's own numbers.

Run this Python snippet (no GPU needed):

```python
# Cost intuition: tokens/sec a GPU can produce vs what you bill the user.
# Numbers are per the PagedAttention paper's abstract claim (10x vs keyword).
keyword_query_cost_s = 0.0002        # seconds of compute for a keyword query
llm_request_cost_s = keyword_query_cost_s * 10  # paper: "10x more expensive"

requests_per_second = 1000           # a modest production QPS

keyword_cost_per_hour = keyword_query_cost_s * requests_per_second * 3600
llm_cost_per_hour     = llm_request_cost_s     * requests_per_second * 3600

print(f"keyword: {keyword_cost_per_hour:.0f} compute-seconds per hour")
print(f"llm:     {llm_cost_per_hour:.0f} compute-seconds per hour")
print(f"ratio:   {llm_cost_per_hour / keyword_cost_per_hour:.0f}x")
```

Expected output:

```
keyword: 720 compute-seconds per hour
llm:     7200 compute-seconds per hour
ratio:   10x
```

Then answer: if one A100 can only sustain a fixed number of concurrent requests,
what happens to your queue (and your p99 latency) as the cost per request grows?
That queue is the subject of Days 5–7.

## Common mistakes

- Treating LLM serving like stateless web serving. State (the KV cache) is what
  makes it hard.
- Ignoring the *variable* memory (KV cache) and sizing only for model weights.
- Assuming latency stays flat under load — autoregressive decoding means each
  request holds GPU memory and compute for many sequential steps.
- Believing any throughput benchmark without checking model, hardware, and
  sequence lengths (the paper's 2-4× is for specific OPT/LLaMA models on A100s).

## Resources

- PagedAttention paper: https://arxiv.org/abs/2309.06180
- vLLM repo: https://github.com/vllm-project/vllm
- vLLM production metrics (pinned v0.35.0): https://docs.vllm.ai/en/latest/usage/metrics/
