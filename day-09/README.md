# Day 9 — Cost levers: quantization, GPU choice, spot capacity

Pinned versions for this day: vLLM v0.35.0 (quantization docs referenced).
Primary sources: vLLM quantization docs, AWQ/GPTQ papers, NVIDIA GPU Operator
docs, GCP Spot VMs docs, AWS Spot Instances docs.

## Summary

Three levers move your inference bill: **quantization** (shrink the weights so
you fit on smaller/cheaper GPUs), **GPU choice** (pick the card that matches
your memory math from Day 3), and **spot/preemptible capacity** (pay less for
interruptible GPUs and design for preemption). Quantization trades a little
accuracy for a lot of memory; spot trades reliability for price. Both are
operator decisions, not model decisions.

## Verified facts

1. **Quantization is supported in vLLM.** The engine documents a set of
   supported quantization methods (e.g. AWQ, GPTQ) and how to serve quantized
   models. https://docs.vllm.ai/en/latest/features/quantization/
2. **AWQ quantizes weights by activation awareness.** "AWQ: Activation-aware
   Weight Quantization for LLM Compression and Acceleration" — Lin et al.
   https://arxiv.org/abs/2306.00978
3. **GPTQ is post-training quantization.** "GPTQ: Accurate Post-Training
   Quantization for Generative Pre-trained Transformers" — Frantar et al.
   https://arxiv.org/abs/2210.17323
4. **GPU choice is memory-driven.** From Day 3 (PagedAttention paper, Fig. 1):
   a 13B model needs 26 GB for weights alone, so an A100 40GB is the entry
   point; smaller GPUs cannot hold the weights. https://arxiv.org/abs/2309.06180
5. **Spot capacity is interruptible by design.** Google Cloud Spot VMs "are
   compute instances that can be preempted at any time" — suited to
   fault-tolerant workloads. https://cloud.google.com/compute/docs/instances/spot
6. **AWS Spot Instances are spare capacity at a discount**, with the same
   preemption caveat. https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-instances.html

My take: quantize first (biggest, cheapest win), then right-size the GPU, and
only then reach for spot — and only for *stateless or checkpointed* inference
where a preemption doesn't strand a user's request mid-decode.

## Hands-on exercise: compute the cost of a quantized model

Goal: see the memory (and therefore cost) change from fp16 → 4-bit.

```python
params_b = 13_000_000_000
def weights_gb(bits_per_param):
    return params_b * bits_per_param / 8 / 1e9

fp16 = weights_gb(16)
int4 = weights_gb(4)
print(f"fp16 weights: {fp16:.1f} GB")
print(f"4-bit weights: {int4:.1f} GB")
print(f"memory saved:  {(1 - int4/fp16)*100:.0f}%")
```

Expected output:

```
fp16 weights: 26.0 GB
4-bit weights: 6.5 GB
memory saved:  75%
```

A 26 GB fp16 model that becomes 6.5 GB fits in a much smaller (and cheaper) GPU
class — that is the whole point of quantization for cost. (Exact accuracy
impact is model-specific and must be benchmarked; quantization papers report it
per model, not universally.)

## Common mistakes

- Quantizing without re-benchmarking accuracy on *your* workload.
- Picking a GPU from marketing specs instead of the Day 3 memory math.
- Running spot GPUs for long, stateful decodes with no preemption handling.
- Forgetting that KV cache still needs memory after you shrink the weights —
  quantization only shrinks the static part.

## Resources

- vLLM quantization docs: https://docs.vllm.ai/en/latest/features/quantization/
- AWQ: https://arxiv.org/abs/2306.00978
- GPTQ: https://arxiv.org/abs/2210.17323
- GCP Spot VMs: https://cloud.google.com/compute/docs/instances/spot
- AWS Spot Instances: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-instances.html
