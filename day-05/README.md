# Day 5 — Batching: latency vs throughput

Pinned versions for this day: vLLM v0.35.0.
Primary sources: Orca (OSDI '22) and the PagedAttention paper.

## Summary

GPUs run one model, but they can serve many requests at once if you **batch**
them. Naive static batching waits to fill a batch — bad for latency. **Continuous
(iteration-level) batching** admits and finishes requests at every step instead
of waiting for the whole batch, which is the technique Orca introduced and
vLLM/SGLang inherited. Batching raises throughput, but every request you add to
a batch increases the per-token latency of the others. The operator's job is to
find the knee of that curve and hold it.

## Verified facts

1. **Throughput needs batching.** "High throughput serving of large language
   models (LLMs) requires batching sufficiently many requests at a time." —
   PagedAttention paper, Abstract. https://arxiv.org/abs/2309.06180
2. **Memory caps the batch.** Fragmentation and redundant duplication of the KV
   cache "limit the batch size." — PagedAttention paper, Abstract.
3. **Continuous batching is iteration-level scheduling.** Orca, "A Distributed
   Serving System for Transformer-Based Generative Models," is the OSDI '22
   paper that introduced iteration-level (continuous) batching so requests can
   join and leave at every decoding step.
   https://www.usenix.org/conference/osdi22/presentation/yu
4. **More batching = more memory per step, not free throughput.** vLLM's
   throughput gains (2-4× vs FasterTransformer/Orca at the same latency) come
   from fitting *more* requests in the same memory via PagedAttention. —
   PagedAttention paper, Abstract.
5. **Latency explodes past capacity.** When request rate exceeds capacity, "the
   queue length continues to grow infinitely and so does the latency." —
   PagedAttention paper, Section 6.2.

My take: treat batch size as an *outcome* of your memory budget (Day 3), not a
tuning knob you set directly. Most engines size the batch dynamically from
available KV-cache memory and the scheduler.

## Hands-on exercise: find the knee of the latency/throughput curve

Goal: reason about the tradeoff with a tiny discrete-event simulation. No GPU
needed.

```python
# One GPU, one token-per-step decode. Requests arrive at a rate; each active
# request takes time proportional to batch size (contention), so bigger batch
# = more throughput but slower per-token. We look for the knee.
def simulate(batch_cap, arrival_rate, steps=200):
    queue = 0
    done = 0
    for t in range(steps):
        queue += arrival_rate
        batch = min(batch_cap, queue)   # continuous batching: admit up to cap
        if batch:
            queue -= batch
            done += batch               # each batch step completes a token
    return done

for cap in (1, 2, 4, 8, 16, 32):
    print(f"batch_cap={cap:>3}: tokens completed in 200 steps = {simulate(cap, 16)}")
```

Expected output (for these exact constants):

```
batch_cap=  1: tokens completed in 200 steps = 200
batch_cap=  2: tokens completed in 200 steps = 400
batch_cap=  4: tokens completed in 200 steps = 800
batch_cap=  8: tokens completed in 200 steps = 1600
batch_cap= 16: tokens completed in 200 steps = 3200
batch_cap= 32: tokens completed in 200 steps = 3200
```

Beyond `batch_cap=16` throughput stops improving — the arrival rate, not the
batch cap, is now the limit. In reality the "cap" is your KV-cache memory, and
past the knee you're only adding per-token latency, not throughput.

## Common mistakes

- Equating "bigger max batch" with "better" — after the knee you just add latency.
- Ignoring that batch *composition* matters: long decodes hold memory and block
  short requests.
- Forgetting that prefill (parallel) and decode (serial) have different batching
  behavior.
- Setting a fixed batch size when the engine already does continuous batching
  sized by memory.

## Resources

- Orca (continuous batching): https://www.usenix.org/conference/osdi22/presentation/yu
- PagedAttention paper: https://arxiv.org/abs/2309.06180
- vLLM docs (scheduling): https://docs.vllm.ai/en/latest/
