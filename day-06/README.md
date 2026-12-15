# Day 6 — SLIs in Prometheus: TTFT, queue time, KV-cache usage

Pinned versions for this day: **vLLM v0.35.0** (metric names below are verified
against https://docs.vllm.ai/en/latest/usage/metrics/).

## Summary

Your inference SLOs should track the *user-visible* latency (time to first
token, TTFT, and time per output token) and the *system* signals that predict it
(queue length, running requests, KV-cache usage). vLLM exposes all of these as
Prometheus metrics under the `vllm:` prefix. The important part: **metric names
change between vLLM releases**, so pin the version and verify names before you
alert on them.

## Verified facts (metric names + doc descriptions, v0.35.0)

1. **TTFT** — `vllm:time_to_first_token_seconds` (Histogram). Doc: "Histogram of
   time to first token in seconds."
2. **Queue time** — `vllm:request_queue_time_seconds` (Histogram). Doc:
   "Histogram of time spent in WAITING phase for request."
3. **Running requests** — `vllm:num_requests_running` (Gauge). Doc: "Number of
   requests in model execution batches."
4. **Waiting requests** — `vllm:num_requests_waiting` (Gauge). Doc: "Number of
   requests waiting to be processed."
5. **KV-cache usage** — `vllm:kv_cache_usage_perc` (Gauge). Doc: "KV-cache
   usage. 1 means 100 percent usage."
6. **Token counters** — `vllm:prompt_tokens` and `vllm:generation_tokens`
   (Counters). Doc: "Number of prefill tokens processed." / "Number of
   generation tokens processed."
7. **End-to-end latency** — `vllm:e2e_request_latency_seconds` (Histogram).
8. **Inter-token latency** — `vllm:inter_token_latency_seconds` (Histogram).

All names above are read directly from the vLLM "Production Metrics" page, and
each is listed in `VERIFICATION_LOG.md`.

## PromQL queries (ready for /dashboards/inference-slis.json)

TTFT (p50 / p95 / p99):

```promql
histogram_quantile(0.50, sum(rate(vllm:time_to_first_token_seconds_bucket[5m])) by (le))
histogram_quantile(0.95, sum(rate(vllm:time_to_first_token_seconds_bucket[5m])) by (le))
histogram_quantile(0.99, sum(rate(vllm:time_to_first_token_seconds_bucket[5m])) by (le))
```

Queue time (p95):

```promql
histogram_quantile(0.95, sum(rate(vllm:request_queue_time_seconds_bucket[5m])) by (le))
```

Running and waiting requests:

```promql
sum(vllm:num_requests_running)
sum(vllm:num_requests_waiting)
```

KV-cache usage (percent, 1.0 = full):

```promql
max(vllm:kv_cache_usage_perc) * 100
```

Throughput (tokens/s, prefill + generation):

```promql
sum(rate(vllm:prompt_tokens[5m])) + sum(rate(vllm:generation_tokens[5m]))
```

## Hands-on exercise: scrape and graph the SLIs

Goal: produce the six signals above from a real vLLM. Needs Docker (see Day 4).

```bash
# 1. Start vLLM (CPU ok for smoke test):
docker run --rm -p 8000:8000 vllm/vllm-openai:v0.35.0 --model facebook/opt-125m

# 2. Send a few requests so histograms have data:
for i in 1 2 3; do
  curl -s http://localhost:8000/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{"model":"facebook/opt-125m","messages":[{"role":"user","content":"hi"}]}' >/dev/null
done

# 3. Confirm the exact metric names exist:
curl -s http://localhost:8000/metrics | grep -E '^vllm:(time_to_first_token_seconds|request_queue_time_seconds|num_requests_running|num_requests_waiting|kv_cache_usage_perc|prompt_tokens|generation_tokens)'
```

Expected output (metric name + a sample; values vary):

```
vllm:time_to_first_token_seconds_bucket{...}
vllm:time_to_first_token_seconds_sum{...}
vllm:time_to_first_token_seconds_count{...}
vllm:request_queue_time_seconds_bucket{...}
vllm:num_requests_running{...} 0.0
vllm:num_requests_waiting{...} 0.0
vllm:kv_cache_usage_perc{...} 0.0
vllm:prompt_tokens{...}
vllm:generation_tokens{...}
```

If a name is missing, check the engine version — that mismatch is the #1
"metric changed between releases" failure.

## Common mistakes

- Copying PromQL written for a different vLLM release (names like
  `vllm:time_to_first_token` or `_total`-suffixed counters changed over time).
- Reading `vllm:kv_cache_usage_perc` and treating 0.5 as 50% is correct, but
  forgetting it's a ratio (multiply by 100 for a percent axis).
- Summing a histogram's `_sum` without its `_count` when you want an average.
- Alerting on instantaneous gauges without a rate/quantile window.

## Resources

- vLLM production metrics (pinned v0.35.0): https://docs.vllm.ai/en/latest/usage/metrics/
- Grafana dashboard for these queries: /dashboards/inference-slis.json
