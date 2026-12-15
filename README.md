# Inference Engineering for Platform, DevOps and SRE

A 10-day learning-in-public series. One topic a day, one resource list, one hands-on exercise.
Series posts: [LinkedIn link]

## Series index

| Day | Topic                                                | Key resource                 |
| --- | ---------------------------------------------------- | ---------------------------- |
| 1   | Why inference is an ops problem                      | this repo                    |
| 2   | Anatomy of a request: prefill, decode, KV cache      | PagedAttention paper         |
| 3   | GPU memory math: weights vs KV cache                 | PagedAttention paper, Fig. 1 |
| 4   | Serving engines: vLLM and SGLang                     | vLLM repo                    |
| 5   | Batching: latency vs throughput                      | vLLM docs                    |
| 6   | SLIs in Prometheus: TTFT, queue time, KV cache usage | vLLM metrics docs            |
| 7   | Autoscaling and cold starts                          | KServe + KEDA guide          |
| 8   | GPUs on Kubernetes: routing and scheduling           | llm-d                        |
| 9   | Cost levers                                          | TBD                          |
| 10  | Capstone: reference architecture                     | this repo                    |

## Core resources

- vLLM: https://github.com/vllm-project/vllm
- vLLM production metrics: https://docs.vllm.ai/en/latest/usage/metrics/
- PagedAttention paper (Kwon et al., 2023): https://arxiv.org/abs/2309.06180
- KServe, autoscale InferenceService with LLM metrics: https://kserve.github.io/website/docs/model-serving/generative-inference/autoscaling
- KEDA install: https://keda.sh/docs/latest/deploy/#install
- llm-d (Kubernetes-native distributed inference): https://github.com/llm-d/llm-d

## Repo layout

- /day-01 ... /day-10: notes, configs, dashboards per day
- /dashboards: Grafana JSON for the inference SLIs
- /manifests: Kubernetes manifests (vLLM, KServe, KEDA)
- CONTRIBUTING.md: corrections welcome, open an issue

## Version pins

Metric names change between vLLM releases. Pin the vLLM version used in each day's folder.
