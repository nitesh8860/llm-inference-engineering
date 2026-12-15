# Day 2 — Anatomy of a request: prefill, decode, KV cache

Pinned versions for this day: none (this day is paper-driven).
Primary source: Kwon et al., "Efficient Memory Management for Large Language
Model Serving with PagedAttention" (SOSP '23). https://arxiv.org/abs/2309.06180

## Summary

An LLM "request" is two phases. In **prefill**, the model reads the whole prompt
at once and produces the first token — compute-heavy and parallel. In **decode**,
the model generates one token at a time, each step attending to every previous
token. To avoid recomputing attention from scratch on every step, the model
caches the key/value tensors for past tokens — the **KV cache**. That cache is
the dominant piece of *variable* GPU memory, and it is allocated per request,
which is exactly why memory management (Day 3) and batching (Day 5) matter.

## Verified facts

1. **Two-phase structure.** "For each request, this expensive process is
   repeated until the model outputs a termination token." Generation is
   autoregressive: one token at a time, conditioned on the prompt and the
   tokens generated so far. — PagedAttention paper, Section 1.
2. **KV cache is per-request and dynamic.** "The key-value cache (KV cache)
   memory for each request is huge and grows and shrinks dynamically." —
   Abstract.
3. **Waste limits batch size.** "When managed inefficiently, this memory can be
   significantly wasted by fragmentation and redundant duplication, limiting
   the batch size." — Abstract.
4. **Prefill is prompt-parallel; decode is sequential.** In prefill the prompt
   tokens are processed in parallel; in decode, each new token requires
   attention over all prior tokens, so past KV must be kept. — Section 1 and
   the paper's scheduling model.
5. **vLLM's answer is paging.** PagedAttention is "inspired by the classical
   virtual memory and paging techniques in operating systems," giving
   near-zero KV-cache waste and flexible sharing. — Abstract.

My take: if you remember only two things, remember "prefill = parallel, memory
spike" and "decode = serial, the part that hurts latency."

## Hands-on exercise: watch KV cache bytes grow

Goal: see how KV cache size scales with sequence length and batch — the reason
Day 3 exists. Run this Python snippet (no GPU needed):

```python
# KV cache size for one model config, per token and per request.
# Formula: 2 (K and V) * n_layers * n_kv_heads * head_dim * bytes_per_elem.
n_layers   = 32
n_kv_heads = 8
head_dim   = 128
bytes_per_elem = 2            # fp16

kv_bytes_per_token = 2 * n_layers * n_kv_heads * head_dim * bytes_per_elem

seq_len = 2048
batch   = 64
print(f"KV bytes per token: {kv_bytes_per_token:,}")
print(f"one request @ {seq_len} tokens: {kv_bytes_per_token * seq_len / 1e6:.1f} MB")
print(f"batch of {batch}: {kv_bytes_per_token * seq_len * batch / 1e9:.2f} GB")
```

Expected output (for these exact constants):

```
KV bytes per token: 131,072
one request @ 2048 tokens: 268.4 MB
batch of 64: 17.18 GB
```

Notice the KV cache scales linearly in *both* sequence length and batch size —
while model weights are fixed. That is the "weights vs KV cache" split you'll
size in Day 3.

## Common mistakes

- Confusing prefill (parallel, prompt-heavy) with decode (serial, token-at-a-time).
- Forgetting the ×2 for K and V when estimating KV cache size.
- Assuming output length is known ahead of time — it isn't, so memory is
  allocated as the request grows (the paper's core problem).
- Sizing a cluster from weights only and running out of room for the KV cache.

## Resources

- PagedAttention paper: https://arxiv.org/abs/2309.06180
- Continuous batching (Orca, OSDI '22): https://www.usenix.org/conference/osdi22/presentation/yu
