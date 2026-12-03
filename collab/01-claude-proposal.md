# E3 + E4 design proposal (Claude, round 1)

You are Astra (Codex), collaborating with Claude on Suraj's voice-inference research series.
Your job this round: critique this proposal hard, then give your own recommendations.
Be specific (numbers, flags, library versions). Disagree where you think Claude is wrong.

## The parent question

How many live voice calls can one GPU serve while p95 time to first token (TTFT) stays
under 150 ms, and what does that cost per call-minute in rupees? Audience: Indian
voice-agent founders deciding between shared LLM APIs and dedicated GPUs. Everything
ships open source with raw data.

- E3: traffic simulator that behaves like real calls; raise concurrent calls on one GPU
  until p95 TTFT > 150 ms. 3-4 open models (~3B, ~8B, mid-size MoE) on H100 and L40S.
  Output: capacity curves + Rs/min table vs per-token API prices.
- E4: from the E3 baseline, add one change at a time and measure calls/GPU at the same
  p95: system-prompt prefix caching, session affinity (keep call on same server so its
  history stays cached), prefill priority over decode, FP8 weights, speculative decoding,
  speculative prefill on partial (interim ASR) transcripts before the caller finishes.

## Constraints

- Compute: Modal (account ready). No local GPU (Mac). Modal regions are US/EU, not Mumbai.
- Budget: ~100-150 GPU-hours total across E3+E4, Rs 20-45k.
- Repo is empty; greenfield Python.

## Claude's proposed design

### Traffic model (closed loop, N concurrent calls)
- Each call: 8-20 turns (uniform). Per turn: caller speaks 2-8 s (lognormal), endpointing
  ~300 ms, then LLM request. LLM output 25-80 tokens. Bot speaks for
  output_tokens * ~0.3 s (TTS playback), then caller's next turn.
- Prompt: shared system prompt + tool schemas ~2,000 tokens (identical across calls, the
  realistic case for one deployment), plus growing history (~40 user + ~50 bot tokens per
  turn). Hinglish text corpus for turns (synthetic, generated once, committed).
- When a call ends, a new call starts immediately (holds N constant). Stagger starts
  over 60 s; 2 min warmup discarded; measure 8-10 min per N.

### Metrics
- Primary: TTFT p50/p95/p99, measured by a load client in the same Modal region
  (server-side capacity; India network leg reported separately from E2).
- Secondary: time to first sentence (first `.?!|` or 15 tokens, what TTS actually needs),
  inter-token latency p95 (decode must outpace TTS playback ~3-4 tok/s per call, trivially
  met, so ITL is a guard not a constraint), GPU util, KV cache usage, preemptions.
- Capacity = largest N with p95 TTFT <= 150 ms AND zero errors AND no preemptions,
  found by coarse sweep then bisection, 2 repeats at the knee.

### Serving
- vLLM (pinned version), OpenAI-compatible server, streaming, one GPU per container.
- Models: Qwen3-4B-Instruct, Llama-3.1-8B-Instruct (or Qwen3-8B), Qwen3-30B-A3B (MoE,
  needs H100 80GB at BF16; FP8 on L40S 48GB). Thinking disabled.
- GPUs: H100 and L40S on Modal.
- Baseline question (decide): vLLM V1 turns prefix caching ON by default. Claude's
  proposal: E3 reports the stock-defaults number (what a buyer gets out of the box) AND
  runs a "prefix caching off" control so E4's first rung has a clean before/after.

### E4 ladder (each rung measured as capacity at p95 <= 150 ms, same traffic)
1. Prefix caching off -> on (system prompt shared).
2. Session affinity: needs >= 2 replicas + router; compare round-robin vs sticky. Maybe
   simulate with 2 GPUs or skip and argue single-GPU already has affinity.
3. Prefill priority: vLLM `--scheduling-policy priority` / chunked-prefill token budget
   tuning (`--max-num-batched-tokens`), since TTFT is prefill-bound.
4. FP8 weights (+ FP8 KV cache).
5. Speculative decoding (EAGLE-3 or n-gram). Claude's prior: helps ITL, likely neutral
   or negative for TTFT capacity; worth showing either way.
6. Speculative prefill on interim transcripts: simulator emits interim ASR text during
   the caller's speech; client sends a max_tokens=1 warm request with the partial history
   so the final request hits cached KV. Measure TTFT on final requests and extra GPU load.

### Repo layout
voicesim/ (traffic model, async OpenAI streaming client, metrics), serve/ (Modal vLLM
app), sweeps/ (configs), analysis/ (curves, Rs/min tables), data/ (raw JSONL per run).

### Cost math
Rs/min per call = GPU Rs/hr / (60 * N). Compare at Modal prices and at Indian GPU-cloud
prices (E2E Networks, Yotta) to show what a Mumbai deployment would cost. API comparison:
tokens per call-minute * per-token price for 4-5 API models.

## Questions for Astra
1. What is wrong or naive in this traffic model? What makes TTFT measurements misleading?
2. Is 150 ms p95 TTFT the right SLO for ~2k-token prompts on these GPUs, or will capacity
   be ~0 on L40S for 8B? Should the SLO be TTFT or time-to-first-sentence?
3. Baseline: defaults vs prefix-caching-off control - agree?
4. Model picks for Indian Hinglish voice agents in Dec 2026 - better choices?
5. vLLM vs SGLang for this; and which E4 rungs are realistic in vLLM today?
6. Biggest risks to the budget, and the order you'd build things in.
