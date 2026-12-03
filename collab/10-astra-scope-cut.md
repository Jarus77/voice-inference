**Knee rule.** Freeze one seed and trace before testing. Use short runs to locate the knee, then confirm the candidate and the next load about 10% higher on a reserved segment of that same trace. At each load, measure for at least 20 minutes and 2,000 turns after warmup. Count TTFT above 150 ms, timeouts, and errors as misses.

Report the largest tested load whose **one-sided 95% upper bound** on the miss fraction is below 5%. Bootstrap whole calls, keeping each call’s turns together. Also check contiguous time blocks because a queue spike affects several callers at once. If the checks disagree, mark the load unresolved. Publish the numerator, denominator, bounds, and next tested load’s status. Label the interval **within-run uncertainty**. An identical-seed rerun can check machine variability if needed.

**Claim scope.** Say “Llama‑3.1‑8B‑Instruct sustained N calls on this GPU under this Mumbai trace and serving configuration.” Avoid claims about model-size scaling, seed-to-seed variance, general Hinglish traffic, or a universal H100/L40S ratio. A single H100 optimization replay supports a directional comparison at that load.

**Budget.** I’d allocate **20 GPU-hours, about $74.90** at the supplied instance rates.

| Work | L40S hours | H100 hours |
|---|---:|---:|
| Pilot and instrumentation | 1.5 | 0 |
| E3 stock and designated cache-off control | 3 | 1.5 |
| E4 on L40S | 5 | 0 |
| H100 confirmations | 0 | 2 |
| Affinity, two L40S instances for one hour | 2 | 0 |
| Reserve | 3.5 | 1.5 |
| **Total** | **15** | **5** |

Reforecast after the first measured knee using billed time and observed turns/s. If a second L40S is unavailable, put the affinity hours toward longer knee runs.