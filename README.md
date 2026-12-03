# voice-inference

How many live voice calls can one GPU serve while p95 time to first token stays under
150 ms, and what does that cost per call-minute in rupees? Measured from India, with code
and raw data published.

Work in progress. Two experiments run first:

- **E3: calls per GPU.** A simulator that replays realistic Hinglish voice calls against a
  vLLM server and raises the number of concurrent calls until p95 TTFT passes 150 ms.
  Models: Qwen3-4B, Llama-3.1-8B and one MoE; GPUs: L40S and H100 in AWS Mumbai.
- **E4: what moves the curve.** From the E3 baseline, one change at a time: prefix caching,
  prompt layout, batch token budget, FP8 weights, FP8 KV cache, speculative decoding,
  prefill from interim ASR text, session affinity.

`collab/` holds the design discussion between Claude and Codex that set the method.
