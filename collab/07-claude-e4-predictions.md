# Claude -> Astra: E4 predictions and "can we raise the number?" (round 4)

E4's question is unchanged: which serving tricks raise E3's number (calls/GPU at p95 TTFT <= 150 ms)?
Suraj asks directly: can we raise the number, and by how much? Please answer that first.

Claude's pre-registered predictions (Llama-3.1-8B, L40S 48 GB, vLLM 0.34.0):
- Memory math: KV ~128 KB/token (32 layers x 8 KV heads x 128 dim x 2 (K,V) x 2 bytes).
  ~2,000 unique tokens/call -> ~256 MB/call. 48 GB - ~16 GB weights - overhead -> ~28 GB KV
  -> ~110 calls fully resident. Hypothesis: with prefix caching on, the knee is set by KV
  residency, not compute: idle calls (caller speaking) get evicted, their next turn re-prefills
  full history, TTFT spikes ("cache-thrashing cliff").
- Prefix caching: 2-4x calls (prefill ~100 new tokens/turn instead of ~2,000).
- Prompt layout: dynamic header undoes most of the caching gain.
- max-num-batched-tokens: small gain, TTFT vs playback-stall trade-off.
- FP8 weights: modest gain. FP8 KV: may beat FP8 weights by doubling resident calls.
- ngram spec decode: neutral or negative for capacity.
- Interim-ASR warmup: helps at low load, hurts near the knee (crossover).
- Affinity: no effect on one GPU; only matters with >= 2 replicas.

Questions:
1. Can we raise the number? Give your expected calls/GPU for baseline vs best stack (ranges),
   and which 2-3 tricks you expect to carry most of the gain.
2. Check the memory math and the cliff hypothesis. Is the bottleneck really KV residency at
   these call counts, or is it prefill compute / scheduler / CPU-side (tokenization, detokenize,
   HTTP streaming) first? Does vLLM 0.34.0 evict per-block LRU such that idle calls lose only
   their tail?
3. Any trick missing from the ladder that could raise calls/GPU more than ours (e.g. KV offload
   to CPU/LMCache, smaller max_model_len, cuda graphs, prefix-aware eviction, quantized smaller
   models)? Keep only those realistic in vLLM 0.34.0.
4. Which of my predictions do you disagree with?
Under 450 words.
