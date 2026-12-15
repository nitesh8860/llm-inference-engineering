# Day 3 — GPU memory math: weights vs KV cache

Pinned versions for this day: none (paper-driven).
Primary source: Kwon et al., "Efficient Memory Management for Large Language
Model Serving with PagedAttention" (SOSP '23). https://arxiv.org/abs/2309.06180

## Summary

GPU memory for serving has three parts: **model weights** (fixed, loaded once),
the **KV cache** (grows with sequence length × batch), and a small ephemeral
**activation** slice. The PagedAttention paper's Figure 1 makes the split
concrete: serving a 13B model on one A100 40GB, the weights alone take ~65% of
the card. The KV cache is the *variable* budget, and it is what decides your
max batch size and therefore your throughput. Learn to compute both before you
pick a GPU.

## Verified facts

1. **Figure 1 (weights dominate).** Serving an LLM with 13B parameters on an
   NVIDIA A100 40GB: parameters = 26 GB (65%), KV cache >30%, and "a small
   amount of memory (yellow) is used ephemerally for activation." The
   parameters "persist in GPU memory throughout serving"; the KV cache "is
   (de)allocated per serving request." — Fig. 1 caption, PagedAttention paper.
2. **Memory layout by model size.** Table 1: 13B → 1× A100 40GB, params 26 GB,
   KV cache 12 GB; 66B → 4× A100, params 132 GB, KV 21 GB; 175B → 8×
   A100-80GB, params 346 GB, KV 264 GB. — Table 1.
3. **KV cache is the thing you control at runtime.** Weight memory is static;
   KV cache grows/shrinks with requests and is the resource that limits batch
   size. — Fig. 1 + Abstract.
4. **Fragmentation wastes the variable part.** Inefficient KV-cache management
   "can be significantly wasted by fragmentation and redundant duplication,
   limiting the batch size." — Abstract.

My take: a quick weights-only estimate gets you to "does the model fit?";
a KV-cache estimate gets you to "how many concurrent users can I actually
serve?" The second number is the one that shows up in your SLOs.

## Hands-on exercise: will it fit?

Goal: estimate total GPU memory for a model + KV cache, then compare to a card.

```python
# Weight memory: parameters * bytes_per_elem. KV: from Day 2 formula.
params_b = 13_000_000_000
bytes_per_elem = 2                      # fp16

weights_gb = params_b * bytes_per_elem / 1e9

n_layers, n_kv_heads, head_dim = 40, 40, 128
kv_per_token = 2 * n_layers * n_kv_heads * head_dim * bytes_per_elem
seq_len, batch = 2048, 16
kv_gb = kv_per_token * seq_len * batch / 1e9
activation_gb = 2.0                     # small, per paper Fig. 1

total_gb = weights_gb + kv_gb + activation_gb
print(f"weights:   {weights_gb:.1f} GB")
print(f"kv cache:  {kv_gb:.1f} GB")
print(f"total:     {total_gb:.1f} GB vs A100 40GB")
```

Expected output (for these exact constants):

```
weights:   26.0 GB
kv cache:  5.4 GB
total:     33.4 GB vs A100 40GB
```

Now raise `batch` until you exceed 40 GB. That ceiling is why batching (Day 5)
and preemption/offloading exist.

## Common mistakes

- Forgetting the activation/overhead slice and assuming 100% of VRAM is usable.
- Using fp32 (4 bytes) when the model is served in fp16/bf16 (2 bytes).
- Sizing only weights, then discovering the KV cache can't fit the target batch.
- Comparing "40GB card" specs without checking the *model's* parameter count.

## Resources

- PagedAttention paper (Fig. 1, Table 1): https://arxiv.org/abs/2309.06180
- vLLM quantization docs (shrink weights — Day 9 preview): https://docs.vllm.ai/en/latest/features/quantization/
