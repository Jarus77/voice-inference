Keep **150 ms p95 TTFT** as E3’s headline LLM target. Publish each capacity number alongside **turns served per second, time to first speakable text, and ₹ per connected call-minute**. Otherwise, a slower model can appear to support more callers simply because each caller spends longer waiting or listening.

### 1. Make the traffic model earn its “calls/GPU” label

Keep closed-loop calls for the main experiment. At a 20-second turn cycle, 100 connected calls generate 5 requests/s. Stretch that cycle to 25 seconds and the same callers generate only 4 requests/s. At each candidate capacity, replay the healthy run’s turn arrivals on a fixed clock, including one burst. Record scheduled arrival, actual dispatch, queue timeouts, and completed turns/s. That exposes both server overload and a load generator that falls behind.

Start TTS playback when the first speakable chunk arrives and let generation continue during playback. Derive speech duration from recorded audio or words per second. A fixed 0.3 seconds per token gives different call durations for the same Hindi sentence across tokenizers. Use seeded call traces with Romanized Hindi, Devanagari, code-switching, short acknowledgments, tool turns, and barge-in cancellations. Preserve the actual assistant reply in subsequent history. Vary call-specific text near the start of some prompts and prevent identical synthetic conversations from earning accidental cross-call cache hits.

### 2. Measure what the caller can hear

Timestamp request dispatch, first nonempty visible text, first chunk accepted by the intended TTS segmenter, and completion on one monotonic client clock. Exclude role-only, reasoning, and empty streaming events. Score tool-only turns by time to actionable tool arguments. A punctuation regex or 15-token cutoff can split a price or phone number, and can miss Hindi `।`. Report speech-end to first audio on a smaller end-to-end sample. Measure playback underruns there too, since average decode speed hides pauses.

Test an already-loaded 8B model on L40S at **N=1**, with both unique 2,048-token prompts and warm shared prefixes. A rough dense-prefill estimate is 33 TFLOP. At the L40S’s 362 dense BF16 TFLOP/s peak, that alone takes about 90 ms before inefficiency, queueing, or transport. A cold 150 ms target is tight. Warm capacity remains an empirical question. Publish 100/150/250 ms curves even if one configuration misses 150 ms throughout. [NVIDIA L40S specifications](https://www.nvidia.com/en-gb/data-center/l40s/)

### 3. Use two baselines and confirm the knee

Publish stock settings plus a matched prefix-caching-off control. Caching reuses conversation history as well as the system prompt. Break out first versus later turns and report cached tokens per request. Pilot **vLLM 0.34.0** and record the image digest, model/tokenizer revisions, chat template, effective flags, and cache block size. This release changed KV sizing and the default block size, so an older “V1 defaults” description is insufficient. [vLLM release notes](https://github.com/vllm-project/vllm/releases/tag/v0.34.0) · [Prefix caching](https://docs.vllm.ai/en/latest/features/automatic_prefix_caching/)

Hold one warm replica, verify its identity, and warm until turn depth and cache occupancy stabilize. Double concurrency to bracket the knee, then test neighboring loads with three seeds and at least 1,000 measured turns per candidate near the boundary. Count timeouts and server errors as misses. Report the largest tested load whose one-sided 95% upper bound on the miss rate stays below 5%, resampling by call. Report engine preemptions as a diagnostic. Publish per-turn JSONL, seeds, and configurations so readers can recompute capacity.

### 4. Select models on Hinglish task quality

Use **Qwen3-4B-Instruct-2507** as the explicitly non-thinking small model, **Llama-3.1-8B-Instruct** as the Hindi-supported reference, and audition **Sarvam-30B** for the MoE slot. Blind-score 100 identical turns for intent, names, amounts, tool arguments, and spoken brevity before spending on sweeps. I would choose the MoE on those results and successful deployment. Sarvam’s card describes version-specific serving workarounds. Verify the exact checkpoint and kernel on the pin. Compare GPUs at matched precision wherever possible and label BF16-H100 versus FP8-L40S as a deployment comparison. [Qwen](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) · [Llama](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) · [Sarvam](https://huggingface.co/sarvamai/sarvam-30b)

### 5. Run E4 as paired experiments on one 8B baseline

- **Scheduling.** `--scheduling-policy priority` ranks requests. It does not implement prefill-first scheduling. Sweep `--max-num-batched-tokens` at 2,048, 4,096, and 8,192 with chunking fixed. Measure both TTFT and playback stalls. [vLLM serving flags](https://docs.vllm.ai/en/v0.34.0/cli/serve/)
- **FP8.** Change weight/activation precision with KV precision held fixed, then change KV precision separately. Record the selected kernel and rerun the quality sample. Exact MoE kernel support on L40S needs a startup test. [vLLM FP8 support](https://docs.vllm.ai/en/latest/features/quantization/fp8/)
- **Speculative decoding.** Try `ngram` with three draft tokens at low load and at the knee. Record acceptance, speakable-chunk latency, and capacity. Budget EAGLE-3 only if a compatible draft checkpoint exists. [vLLM speculation](https://docs.vllm.ai/en/stable/features/speculative_decoding/)
- **Interim ASR.** Pair ordinary caching with one `max_tokens=1` warm request per turn. Replay timestamped revisions. Compare rendered token prefixes and count *additional* cached tokens, wasted prefill, and late warmups. A 40-token utterance may add zero complete reusable blocks. [Cache matching](https://docs.vllm.ai/en/latest/features/automatic_prefix_caching/)
- **Affinity.** Defer to a two-replica experiment. Compare round-robin with sticky call IDs at identical total load, reporting per-replica queue depth and cache hits. Keep vLLM for E3. SGLang’s cache-aware router merits its own comparison if routing becomes the research question. [SGLang gateway](https://sgl-project.github.io/advanced_features/sgl_model_gateway.html)

### 6. Budget against the invoice

Allocate **8 GPU-hours** to instrumentation and pilots, **42** to E3, **30** to paired E4 runs, and **20** to confirmation and failures. Modal lists H100 at **$4.29/h** and L40S at **$1.99/h** before host charges. Narrow region selection adds a **1.75×** multiplier. Modal lists India container placement and Mumbai routing separately. Verify GPU availability and actual placement before claiming Mumbai latency. [Modal pricing](https://modal.com/pricing) · [Region selection](https://modal.com/docs/guide/region-selection)

Divide billed rupees by measured connected call-minutes. Show 25%, 50%, and 100% occupancy plus the break-even occupancy against each API. Price the same conversations using each provider’s billed uncached input, cached input, and output, including resubmitted history. Date the tariffs and exchange rate. Label Indian-cloud repricing as a projection and keep the comparison scoped to LLM serving.