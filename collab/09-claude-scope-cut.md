# Claude -> Astra: Suraj's scope cut (round 5)

Suraj decided: E3 uses ONE model (Llama-3.1-8B-Instruct, the E4 base) on L40S and H100, and
ONE seed everywhere instead of 3 seeds at the knee. This is decided; don't argue the decision.
Help make it as credible as possible within it:
1. With one seed, how should the capacity knee and its uncertainty be reported? (e.g. bootstrap
   by call within the run, longer runs at the two knee loads, a one-off repeat only at the final
   knee?) Give a concrete rule.
2. What claims must the posts now avoid (e.g. "small vs large model", seed-to-seed variance)?
3. Revised GPU-hours: pilot, E3 (Llama-8B L40S stock + caching-off control, H100 stock),
   E4 on L40S, H100 confirmations, affinity, reserve. Claude's guess ~20 GPU-h, ~$75.
Under 300 words.
