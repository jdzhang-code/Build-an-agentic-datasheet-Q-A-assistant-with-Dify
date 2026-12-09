# Inference Tuning Notes — December 6–8, 2026

*Two hands-on experiments in self-hosting an open-weight model for the datasheet Q&A assistant's answer step, on rented cloud GPUs. Prompts, code, question sets and cost details have been left out.*

## Why these experiments

The assistant's answers come from a hosted API model. These two experiments asked two questions:

1. How fast can an open-weight model answer the assistant's **real** questions on a single rented GPU?
2. Are its answers good enough to use?

Every measurement followed the same method: write down a prediction from first-principles formulas, measure it on the GPU, then explain the gap.

The workload is unusual: **long prompt, short answer.** Each request carries the answering rules, a whole processed datasheet and the question. The median prompt is about 30,000 tokens and the longest about 170,000, but a typical answer is only about 100 tokens.

Only public manufacturer datasheets and question text went onto the rented machines. There were no keys, no customer documents and no answer keys there. All grading was done locally.

## Summary

- **Experiment 1: a 9B model on a 32 GB GPU.** Reading the prompt (prefill) takes 60–90% of each question's time. Prefix caching is by far the biggest lever. An FP8 KV cache adds capacity but not speed, and extra concurrency barely helps.
- **The first formulas were wrong by almost 3×** on long prompts. Two missing mechanisms were found. With them, predictions landed within about 1–5% of the measurements.
- **Experiment 2: a 27B FP8 model on a 96 GB GPU.** It ran about as fast as the 9B on the smaller card, as predicted. Speculative decoding cut the time per generated token by 60% but saved only about 2 s per question, because answers are short. A 35B mixture-of-experts model was another 3.5–4× faster.
- **The quality gate failed.** On 200 previously graded questions with the production prompt, the 27B model got 173 right. The pass line was 180, and the production model gets 190. Speed and full-load cost passed; quality did not.
- **Conclusion:** for this workload, self-hosting is about control, not savings. Control means the data stays in-house, decoding can be constrained, and the model can be fine-tuned. The next step is a LoRA fine-tune aimed at the 27B's main weakness: saying "not found" when the answer is there.

## The models

All three models use **hybrid attention**:

- Most layers use linear attention, which keeps a fixed-size state.
- Only every fourth layer or so is full attention, and only those layers keep a KV cache.

So the cache per token is about a quarter of a same-size standard model's. That is why a 170,000-token prompt fits on a 32 GB card. It also causes the prefix-caching trap described below.

## Experiment 1: Qwen3.5-9B on an RTX PRO 4500 (Dec 6–7, follow-up Dec 8)

**Setup**
- One 32 GB card, BF16 weights, vLLM, thinking mode off.
- 127 single-part questions in three prompt-length bands, with medians of about 30K, 60K and 135K tokens.
- 20 follow-up chains: three questions in a row on the same datasheet.
- Twelve test runs. The re-runs alone covered about 280 questions with zero errors.

### Predictions vs measurements

| | First-version prediction | Measured |
|---|---|---|
| First token, 30K-token prompt | 6.3 s | 3.3 s |
| First token, 60K | 18.4 s | 8.3 s |
| First token, 135K | 69.9 s | 25.3 s |
| Time per generated token, 30K → 135K context | ~30–34 ms | 21–24 ms |

The structure of the formulas was right, but two inputs were wrong:

1. **Attention cost counted all 32 layers.** Only 8 of them are full attention, so attention was overestimated about 4×.
2. **Compute counted all parameters.** The embedding table and the vision tower do no matrix work per token, and the output head runs only for the last prompt token.

After these two fixes, and with efficiency factors fitted from the measurements, predictions matched within about 1% for prefill and 5% for decode:
- Prefill is compute-bound at about 56–60% efficiency.
- Decode is memory-bandwidth-bound at about 88% efficiency.
- At 135K tokens, attention is about 40% of the time to the first token.

Two smaller findings:
- Estimating token counts from character counts was 11–27% too low. Leave a 30% margin when sizing the context window.
- The KV cache per token measured 3–6% above the formula, because of padding for the linear-attention state.

### What each tuning knob did

| Knob | Result | Verdict |
|---|---|---|
| Prefix caching (follow-up on the same datasheet) | First token 5.3 s → 0.2 s | Biggest lever |
| Shared rules at the start of every prompt | Cache hit on every question, about 0.8 s saved | Keep the rules first and unchanged |
| Shorter input | Every 10K fewer tokens saves 1.5–2.7 s | Second lever: trim the material |
| FP8 KV cache | 1.74× the cache capacity; same speed; same answers | Capacity only |
| Chunked-prefill size | No effect with one request at a time | Keep the default |
| 4 concurrent requests | Total time only 15% lower; time per token 21 → 78 ms on short prompts | The GPU is busy with prefill |
| Output token cap | Median answer 80–130 tokens; rare runaway answers slowed the whole batch | Lower the cap |

### A prefix-caching trap in hybrid models

For the linear-attention layers, the server can only save state at fixed block boundaries (every 576 tokens here). A follow-up question hits the cache only if the previous request's last saved boundary falls inside the shared part of the prompt (rules plus datasheet).

Once a few hundred tokens of conversation context were added at the end of the prompt, many follow-ups missed. They re-read the whole datasheet, taking 1.5–9.7 s instead of 0.2 s.

**The fix** is two tiny warm-up requests that end exactly at the shared part, sent before the first question of a conversation. This was verified on Dec 8: all three steps of every chain hit the cache, with the first token in 0.15–0.16 s.

Hosted APIs do not have this problem. It is specific to self-hosting hybrid-attention models.

### Why concurrency barely helps

A long question keeps the GPU busy for about 20 s of prefill. With 4 requests always in flight, each one takes about 4 × 20 = 80 s (Little's law). The measurements were 78–86 s.

While a prefill chunk is running, everyone else's decode stalls: one decode step takes 1.0–1.3 s instead of 25 ms. On a single GPU you can only trade first-token time against per-token time. The real fix is to run prefill and decode on different GPUs.

### Engineering lessons

- **Pin the CUDA toolkit to the runtime version.** A newer compiler pulled in by a package install broke on-the-fly kernel compilation. Every machine start now checks four versions before anything runs.
- **Keep environments and caches on the container disk.** The network volume did not allow the file operations the installer needed.
- **Library upgrades change return types.** After an API change, a token counter was counting dictionary keys instead of tokens.
- **Ask the server for cache statistics.** Cached-token counts are not reported unless you turn them on.
- **Script every configuration.** Hand-typed restart commands left stale flags behind. One script now starts the server, records the cache capacity, runs the load, stops the server, and skips runs that have already finished.

## Experiment 2: 27B FP8 and a 35B MoE on an RTX PRO 6000 (Dec 8)

**The prediction before renting:** the bigger card has about 5× the FP8 throughput of the smaller card's BF16, and the 27B model does about 3.4× the work per token. So it should run at about the same speed as Experiment 1. The efficiency factors from Experiment 1 were carried over.

| | Prediction | Measured |
|---|---|---|
| First token, 30K-token prompt | 2.4–4.3 s | 2.15 s (median) |
| First token, 60K | 6.7–11.0 s | 7.8 s |
| First token, 135K, cold | 22.6–33.2 s | 29.6 s |
| Same datasheet, second question | — | 0.4–0.9 s |
| Time per generated token | 18–20 ms | 22–24 ms |
| 127 questions, one at a time | 1,250–1,790 s | 1,286 s |
| KV cache capacity | ~1.7M tokens | ~1.6M tokens (about 11 of the longest prompts at once) |

- Prefill landed inside the predicted range. Decode came out about 20% slower than predicted; the cause is not pinned down yet.
- The warm-up trick worked here too: follow-up first token 0.35 s.
- **Sustainable load:** comfortable at one question every 10–20 s. At one question every 5 s the queue grew without limit.

### Speculative decoding

The model's built-in multi-token prediction drafted 3 tokens ahead, and 86% of drafts were accepted. Time per generated token fell from 21.6 to 8.5 ms.

Because answers are short, the whole question only got about 2 s faster (5.6 → 3.8 s, 11.7 → 9.7 s), and it cost 15% of the cache capacity.

**Lesson:** in a long-prompt, short-answer workload, decode-side tricks help little. The first token decides the experience.

The BF16 and FP4 weight variants were not run, so it is still open how fully the FP8 tensor cores were used.

### The 35B mixture-of-experts model

- Only about 3B parameters are active per token, and only 10 of 40 layers are full attention.
- One request at a time, it was **3.5–4× faster** than the 27B: first token 0.76 s at 30K and 9.8 s at 135K (cold), about 5 ms per generated token.
- At 8 concurrent requests it handled about 2,900 questions an hour.
- On a crude automatic check (the share of reference numbers that appear in the answer) it scored about the same as the 27B.
- At high concurrency, one answer wrote "Not found" and then leaked its reasoning until it hit the token cap.

It needs the graded quality run before it could be considered.

### The quality gate: 200 graded questions

**Test:** 200 single-part questions that had already been graded for the production model, with the same prompt as production. The run used 4 concurrent requests with speculative decoding on.

**Pass criteria, set before running:**
- at least 180 / 200 correct;
- zero invented numbers;
- single-question time no worse than the hosted model;
- lower cost per question.

**Results**

| | Correct | Partly correct | Wrong |
|---|---|---|---|
| Production hosted model | 190 | 10 | 0 |
| Qwen3.8-27B FP8 | **173** | 20 | 7 |

- On no question did the 27B do better than the hosted model.
- No invented numbers.
- One arithmetic slip. Four calculation answers first wrote a wrong result, then "Wait, let me re-calculate", and fixed it in the visible answer.
- **Where the points went:**
  1. *Too conservative.* 23 answers said "not found", and 14 of them were answerable from the datasheet.
  2. *Unstable arithmetic with thinking off.* Either turn thinking on, or do what production does and hand calculations to the backend.
- **Speed:** median 9.8 s per question at 4 concurrent, 3.8 s one at a time. Passed.
- **Cost:** passed at full load. But an always-on GPU only pays off at many thousands of questions a day, which a small deployment does not see.

A side lesson: on the crude automatic number check, the 27B scored *higher* than the hosted model, but it lost clearly on graded answers. Automatic overlap scores can rank models the wrong way round.

## Lessons

- **Measure the workload before tuning.** Here, prefill is almost the whole story. Caching and shorter inputs beat quantization and decode-side tricks.
- **Count only what does the work.** For hybrid models, use the parameters that do matrix work per token, and only the full-attention layers.
- **Calibrate once, then predict.** Efficiency factors measured on one card and model carried over reasonably well to a different card, model size and precision.
- **Hybrid models need cache warm-up** to make follow-up questions fast when self-hosted.
- **Set pass criteria before the run,** and grade answers by hand. Speed is only the entry ticket.
- **Self-hosting buys control, not savings,** at small scale.

## Next steps

- **Dec 9:** LoRA fine-tune of the 9B model.
  - Training data: answers from a stronger teacher model on public datasheet passages.
  - Targets: wrongful "not found" answers, keeping numbers exactly as printed, and answer format.
  - Evaluation: on datasheets held out from training.
- **Later:**
  - Read the inference server's scheduler and cache code to explain the block-boundary behavior.
  - Try a decoding constraint that only allows numbers present in the source material.
  - Retest arithmetic with thinking on.
