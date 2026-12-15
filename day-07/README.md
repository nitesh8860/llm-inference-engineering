# Day 7 — Autoscaling and cold starts

Pinned versions for this day: KServe v0.21.0, KEDA v2.21.1, vLLM v0.35.0,
Kubernetes v1.32.
Primary source: KServe generative-inference autoscaling docs (version 0.21):
https://kserve.github.io/website/docs/model-serving/generative-inference/autoscaling

## Summary

LLM pods are expensive and slow to start (model weights download + load into
GPU memory), so autoscaling them is riskier than autoscaling stateless web
pods. KServe can drive **KEDA** instead of the stock HPA, scaling an
`InferenceService` on LLM metrics from Prometheus — e.g. the number of running
requests or KV-cache usage. You scale on *queue/load*, not on CPU, and you set a
floor (`minReplicas`) so a cold pod is always warm.

## Verified facts

1. **KEDA is opt-in via annotation.** KServe uses KEDA when you set
   `serving.kserve.io/autoscalerClass: "keda"` on the `InferenceService`.
   — KServe docs (0.21), "Autoscaler".
2. **Scale on LLM metrics.** The documented example autoscales on the vLLM
   metric `vllm:num_requests_running` with a target of 2 concurrent requests
   per pod: "if our LLM receives 6 concurrent requests with our target of 2
   requests per pod, the system will scale to 3 replicas." — KServe docs (0.21).
3. **Prometheus is the metric backend.** The scale trigger is an External metric
   with `backend: "prometheus"`, a `serverAddress`, and a PromQL `query`.
   — KServe docs (0.21), example YAML.
4. **KServe emits a KEDA ScaledObject.** After creating the service, the
   generated resource is `huggingface-qwen-predictor` (a `ScaledObject`), with
   min 1 / max 5 replicas. — KServe docs (0.21), expected output.
5. **Bound the replica range.** The example sets `minReplicas: 1` and
   `maxReplicas: 5`. — KServe docs (0.21).

My take: the model-load time is the hidden SLO killer. A scale-up from 0 means
the first request pays for weight download + GPU load — seconds to minutes.
Keeping `minReplicas: 1` (or a cache like KServe's model cache) is usually
cheaper than the latency you'd otherwise ship.

## Hands-on exercise: read the scale-up trigger (no cluster needed)

Goal: understand the scale decision before running it in a cluster.

1. Open the example manifest at `/manifests/kserve-keda-autoscaling.yaml`.
2. Find `serving.kserve.io/autoscalerClass: "keda"` and the `autoScaling.metrics`
   block. Answer: what PromQL query is used, and what target value?
3. Trace the arithmetic from the docs: 6 concurrent requests ÷ target 2 =
   3 replicas. With `maxReplicas: 5`, how many replicas does a burst of 14
   concurrent requests produce? (Answer: 7 desired → capped at 5.)

Expected answers (from the docs example):

```
query:   vllm:num_requests_running
target:  2 (type Value)
6 requests  -> 3 replicas
14 requests -> min(14/2, 5) = 5 replicas (capped by maxReplicas)
```

Then, with a cluster (KServe + KEDA + Prometheus installed):

```bash
kubectl apply -f manifests/kserve-keda-autoscaling.yaml
kubectl get scaledobjects           # expect: <name>-predictor
kubectl get inferenceservice        # READY=True after model load
```

## Common mistakes

- Scaling to 0 and accepting cold-start latency on the next request.
- Scaling on CPU/memory utilization — LLM pods look "idle" in CPU while the
  queue is the real bottleneck.
- Forgetting `maxReplicas` and letting a bad metric or a burst scale you into a
  GPU quota/bill surprise.
- Using a metric name from a different vLLM release than the one serving.

## Resources

- KServe autoscaling with LLM metrics (0.21): https://kserve.github.io/website/docs/model-serving/generative-inference/autoscaling
- KEDA install: https://keda.sh/docs/latest/deploy/#install
- Manifest: /manifests/kserve-keda-autoscaling.yaml
