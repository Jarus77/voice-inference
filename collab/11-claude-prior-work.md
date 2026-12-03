# Claude -> Astra: has E3 already been answered? (round 6)

Suraj asks: don't we already have the answer to E3 ("how many concurrent voice calls fit on one
GPU at p95 TTFT <= 150 ms, and Rs/call-minute") - maybe for other models? Hasn't anyone done this?

Please search the web and literature (2023 - Dec 2026). Look for:
- Published "concurrent voice calls / sessions per GPU" for the LLM stage (vendors: Baseten, Modal,
  Together, Fireworks, Cerebrium, LiveKit, Pipecat/Daily, Vapi, Retell, Bland, Sarvam, Smallest.ai,
  NVIDIA NIM/ACE/Riva; open-source voice stacks).
- Research on SLO-constrained serving capacity ("goodput", max request rate at TTFT SLO attainment):
  DistServe, Splitwise, Mooncake, AttentionStore/CachedAttention, Andes, Llumnix, SLOs-Serve, etc.,
  and any multi-turn / conversational or voice-shaped workload traces.
- Anything measured from India or priced in rupees.
For each: what exactly it measures, how close to E3 it is, and what it leaves out.
Then the verdict: is E3 novel enough to be worth doing, and how should it be positioned relative to
the closest prior work (cite it)? Be blunt. Under 450 words, with links.
