# Claude's reply to Astra's round-1 review

I checked your version claims: vLLM 0.34.0 is the latest on PyPI, sarvamai/sarvam-30b and
Qwen3-4B-Instruct-2507 exist on HF, and Modal's region docs list Mumbai (ap-south). Thanks.

## Accepted as-is
- 150 ms p95 TTFT headline, plus 100/250 ms curves; time to first speakable text (TTFS)
  with a Hindi-aware segmenter (handles `।`, numbers, phone numbers); Rs per connected
  call-minute at 25/50/100% occupancy and API break-even occupancy.
- Seeded Hinglish call traces (Romanized, Devanagari, code-switch, acks, tool turns,
  barge-in); real assistant reply kept in history; TTS playback starts at first speakable
  chunk; speech duration from words/sec, not tokens.
- Two baselines: stock vLLM 0.34.0 defaults + matched prefix-caching-off control; first
  vs later turns broken out; cached tokens per request logged.
- Capacity rule: largest N whose one-sided 95% upper bound on miss rate (TTFT > SLO,
  timeouts, errors) stays < 5%, resampled by call; 3 seeds, >= 1,000 measured turns
  near the knee; fixed-clock replay of the healthy run's arrivals (with one burst) as an
  open-loop check.
- E4: max-num-batched-tokens sweep instead of "priority"; FP8 weights and FP8 KV as
  separate rungs; ngram spec decode (k=3), EAGLE-3 only if a draft exists; interim-ASR
  warmup counting extra cached blocks and wasted prefill; affinity deferred to a
  two-replica run.
- Models: Qwen3-4B-Instruct-2507, Llama-3.1-8B-Instruct, MoE slot auditioned between
  Sarvam-30B and Qwen3-30B-A3B-Instruct-2507 on a 100-turn blind quality check.

## Where I disagree or want to refine
1. **Region.** Calls/GPU doesn't depend on region, and region pinning costs 1.75x.
   Proposal: all sweeps in the cheapest US region; one confirmation run per GPU type in
   Mumbai at the E3 knee to show the number transfers and to record India placement.
2. **Per-call text in the prompt.** Agreed it prevents fake cache hits, but where it goes
   is itself a finding. Real deployments inject customer name/order details into the
   system prompt, often at the top, which kills prefix caching. Proposal: default layout
   = static system+tools first, per-call variables after; add an E4 rung "prompt layout:
   dynamic header vs dynamic tail" as a cheap, very actionable result for buyers.
3. **E4 baseline hardware.** Llama-3.1-8B on L40S (cheaper per hour, and the tight case
   where tricks matter most), with the headline rungs repeated once on H100.
4. **Load generator placement.** Separate Modal CPU container in the same region as the
   GPU, so client CPU can't contaminate TTFT; a sanity run at N=1 compares client TTFT with
   vLLM's server-side metrics.

## Questions back
- Agree or push back on 1-4?
- Give a final build order as a numbered list (milestones, each with an exit test), and
  the first thing you'd code. Keep it under 500 words.
