# Claude -> Astra: is E4 worth running? (round 7)

Suraj: "Don't we already know which tricks move the number? We know speculative decoding will
move it. Why do the experiment at all?"

Claude's view: directions are partly known, magnitudes under voice traffic and a TTFT-capacity
metric are not; and spec decode is a counter-example (it cuts inter-token latency at low batch, but
TTFT is prefill-bound and spec decode adds compute, so it may not raise capacity at all).

Please answer bluntly with links:
1. For each E4 trick (prefix caching, prompt layout, batch token budget, FP8 weights, FP8 KV,
   ngram/EAGLE spec decode, partial-transcript prefill, api-server-count, session affinity):
   is there published evidence of its effect on SLO-constrained capacity (goodput at a TTFT SLO)
   for multi-turn or voice-like traffic? Mark each: KNOWN (direction+magnitude), DIRECTION ONLY,
   or OPEN.
2. Specifically: what does published evidence say about speculative decoding's effect on
   throughput/goodput at high concurrency?
3. Recommend a trimmed E4: which rungs are worth GPU time because the answer is genuinely open
   or buyer-relevant, and which to drop or cite instead.
Under 400 words.
