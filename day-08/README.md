# Day 8 — GPUs on Kubernetes: routing and scheduling

Pinned versions for this day: Kubernetes v1.32; NVIDIA device plugin and
DCGM exporter at their current releases (see links).
Primary sources: NVIDIA k8s-device-plugin, NVIDIA dcgm-exporter, NVIDIA GPU
Operator docs, llm-d repo.

## Summary

Getting a GPU into a pod is the easy part — the NVIDIA **device plugin**
advertises GPUs to kubelet and you request `nvidia.com/gpu`. The hard parts are
*which* GPU a pod lands on (scheduling, MIG slices, topology) and *observing*
it (DCGM exporter feeds GPU telemetry to Prometheus). Above the model server
sits an orchestration layer: llm-d adds routing, prefix-cache-aware load
balancing, and KV-cache management on top of vLLM/SGLang. The GPU Operator
bundles the plugin + driver + DCGM so you don't assemble it by hand.

## Verified facts

1. **Device plugin.** The NVIDIA device plugin is "NVIDIA device plugin for
   Kubernetes" — it advertises allocatable GPUs so pods can request
   `nvidia.com/gpu`. https://github.com/NVIDIA/k8s-device-plugin
2. **GPU telemetry.** The DCGM exporter is "NVIDIA hardware telemetry for
   Prometheus." https://github.com/NVIDIA/dcgm-exporter
3. **GPU Operator bundles the stack.** The NVIDIA GPU Operator manages the
   driver, the device plugin, and DCGM as one install.
   https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html
4. **MIG splits one GPU.** The GPU Operator documents MIG (Multi-Instance GPU),
   which partitions a single physical GPU into isolated slices with their own
   memory and compute.
   https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-operator-mig.html
   and https://docs.nvidia.com/datacenter/tesla/mig-user-guide/
5. **Routing above the server.** llm-d is a "high-performance distributed
   inference serving stack optimized for production deployments on Kubernetes"
   (CNCF sandbox) that adds routing, KV-cache tiering, and multi-tenant QoS on
   top of model servers. https://github.com/llm-d/llm-d

My take: think of the GPU like a storage volume — you want the *same* pod to
reuse a warm model in GPU memory across restarts (node affinity / topology) and
you want per-GPU metrics before you trust autoscaling on them.

## Hands-on exercise: schedule a GPU request

Goal: write a pod spec that requests a GPU, then inspect what Kubernetes sees.

```yaml
# gpu-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-smoke
spec:
  restartPolicy: Never
  containers:
    - name: check
      image: nvidia/cuda:12.6.2-base-ubuntu22.04
      command: ["nvidia-smi"]
      resources:
        limits:
          nvidia.com/gpu: "1"
```

On a cluster with the device plugin installed:

```bash
kubectl apply -f gpu-pod.yaml
kubectl logs gpu-smoke          # expect the nvidia-smi table
kubectl get nodes -o custom-columns=NAME:.metadata.name,GPU:.status.allocatable.nvidia\.com/gpu
```

Expected output (log): the standard `nvidia-smi` table (driver version, GPU
name, memory). Expected output (node): `GPU  1` (or your node's count). If the
pod stays `Pending`, the device plugin or driver isn't installed — the GPU
Operator is the usual fix.

## Common mistakes

- Requesting `nvidia.com/gpu` when the device plugin isn't deployed — pods
  stay `Pending` forever.
- Assuming every node's GPUs are identical; mixed GPU types need node
  selectors/affinity.
- Ignoring MIG: a full-GPU request on a MIG-partitioned node wastes the slices.
- Collecting no GPU telemetry, then being unable to explain GPU-memory pressure
  (Day 3) in production.

## Resources

- NVIDIA device plugin: https://github.com/NVIDIA/k8s-device-plugin
- DCGM exporter: https://github.com/NVIDIA/dcgm-exporter
- NVIDIA GPU Operator: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html
- MIG: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-operator-mig.html
- llm-d: https://github.com/llm-d/llm-d
