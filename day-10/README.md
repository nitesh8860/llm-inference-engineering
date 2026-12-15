# Day 10 — Capstone: reference architecture

Pinned versions for this day: vLLM v0.35.0, KServe v0.21.0, KEDA v2.21.1,
Kubernetes v1.32.

## Summary

Tie the week together. A production inference stack has three layers: the
**model server** (vLLM, pinned, exposing `vllm:*` metrics), the **platform
layer** (Kubernetes + device plugin/DCGM + KServe/KEDA for autoscaling), and
the **operational layer** (Prometheus SLIs from Day 6, the Grafana dashboard,
and cost levers from Day 9). Every component is pinned, every alert queries a
verified metric name, and scale-out is driven by queue depth rather than CPU.

## The reference architecture

```
clients ──▶ [ Gateway / router ] ──▶ [ vLLM pods (InferenceService, KServe) ]
              (llm-d optional)             │ nvidia.com/gpu, /metrics
                                           ▼
                                  Prometheus (scrapes :8000/metrics)
                                           │
                          ┌────────────────┼────────────────┐
                          ▼                ▼                ▼
                   Grafana SLI        KEDA (ScaledObject)  Alertmanager
                   dashboard          scale on queue       SLO alerts
```

- **Model server**: `vllm/vllm-openai:v0.35.0`, one pod per GPU, OpenAI API +
  `/metrics`.
- **Platform**: NVIDIA device plugin + DCGM exporter (or GPU Operator) for
  GPUs; KServe `InferenceService` with `autoscalerClass: keda`.
- **Ops**: `/dashboards/inference-slis.json` for TTFT, queue time, running/
  waiting requests, KV-cache usage; KEDA scales on `vllm:num_requests_running`.

## Verified facts (recap, all pinned)

1. **Metrics**: TTFT = `vllm:time_to_first_token_seconds`; queue =
   `vllm:request_queue_time_seconds`; load = `vllm:num_requests_running` /
   `vllm:num_requests_waiting`; memory = `vllm:kv_cache_usage_perc`.
   https://docs.vllm.ai/en/latest/usage/metrics/
2. **Autoscaling**: KServe + KEDA scale on Prometheus metrics via
   `serving.kserve.io/autoscalerClass: "keda"`.
   https://kserve.github.io/website/docs/model-serving/generative-inference/autoscaling
3. **GPU plumbing**: device plugin advertises `nvidia.com/gpu`; DCGM exporter
   exports GPU telemetry. https://github.com/NVIDIA/k8s-device-plugin and
   https://github.com/NVIDIA/dcgm-exporter
4. **Memory budget**: weights are static, KV cache scales with
   sequence × batch — size the GPU from both (Day 3, PagedAttention Fig. 1).
   https://arxiv.org/abs/2309.06180
5. **Cost**: quantize weights (AWQ/GPTQ) before buying bigger GPUs or spot
   capacity (Day 9).

My take: the mark of a mature inference platform is that *none* of the
operational decisions depend on reading code — they depend on the pinned
metrics, the dashboard, and the autoscaler's queue signal. Ship those three and
the rest is tuning.

## Hands-on exercise: assemble the stack end-to-end

Goal: apply the pieces from the repo to one cluster. (Requires a GPU cluster.)

```bash
# 1. GPU plumbing (Day 8)
kubectl apply -f https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/main/deployments/static/device-plugin.yml

# 2. vLLM (Day 4/6) — minimal deployment
kubectl apply -f manifests/vllm-deployment.yaml

# 3. Autoscaling (Day 7)
kubectl apply -f manifests/kserve-keda-autoscaling.yaml

# 4. Verify the SLIs (Day 6)
kubectl port-forward -n inference svc/vllm-opt-125m 8000:8000 &
curl -s localhost:8000/metrics | grep -E '^vllm:(num_requests_running|kv_cache_usage_perc)'

# 5. Import /dashboards/inference-slis.json into Grafana and confirm panels render.
```

Expected result: running/waiting request gauges respond to load, the dashboard
shows TTFT and queue time, and KEDA scales the `InferenceService` when
concurrent requests exceed the target.

## Common mistakes

- Mixing versions: a dashboard written for v0.35.0 queries metrics a v0.6.x
  engine never emits.
- Alerting on CPU instead of queue depth for autoscaling.
- No `minReplicas`, so the first request pays a full cold start.
- No GPU telemetry, so memory pressure (the real capacity limit) is invisible.

## Resources

- All day folders: /day-01 … /day-09
- Dashboard: /dashboards/inference-slis.json
- Manifests: /manifests/
