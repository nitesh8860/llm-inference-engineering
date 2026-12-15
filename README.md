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
| 9   | Cost levers                                          | vLLM quantization docs       |
| 10  | Capstone: reference architecture                     | this repo                    |

## Core resources

- vLLM: https://github.com/vllm-project/vllm
- vLLM production metrics: https://docs.vllm.ai/en/latest/usage/metrics/
- PagedAttention paper (Kwon et al., 2023): https://arxiv.org/abs/2309.06180
- KServe, autoscale InferenceService with LLM metrics: https://kserve.github.io/website/docs/model-serving/generative-inference/autoscaling
- KEDA install: https://keda.sh/docs/latest/deploy/#install
- llm-d (Kubernetes-native distributed inference): https://github.com/llm-d/llm-d

## Further reading

- SGLang (serving engine): https://github.com/sgl-project/sglang and https://docs.sglang.ai/
- vLLM quantization: https://docs.vllm.ai/en/latest/features/quantization/
- NVIDIA GPU Operator: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html
- NVIDIA device plugin: https://github.com/NVIDIA/k8s-device-plugin
- NVIDIA DCGM exporter (GPU metrics): https://github.com/NVIDIA/dcgm-exporter
- NVIDIA MIG: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-operator-mig.html
- Continuous batching (Orca, OSDI '22): https://www.usenix.org/conference/osdi22/presentation/yu
- FlashAttention (Dao et al., 2022): https://arxiv.org/abs/2205.14135
- AWQ quantization: https://arxiv.org/abs/2306.00978
- GPTQ quantization: https://arxiv.org/abs/2210.17323
- GCP Spot VMs: https://cloud.google.com/compute/docs/instances/spot
- AWS EC2 Spot Instances: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-instances.html

## Repo layout

- /day-01 ... /day-10: one README per day (summary, verified facts, exercise, common mistakes)
- /dashboards: Grafana JSON for the inference SLIs (inference-slis.json)
- /manifests: Kubernetes manifests (vLLM deployment, KServe + KEDA autoscaling)
- CONTRIBUTING.md: corrections welcome, open an issue
- VERIFICATION_LOG.md: every claim/link, source, status, date checked

## Version pins

Metric names change between vLLM releases. Pin the vLLM version used in each day's folder.
