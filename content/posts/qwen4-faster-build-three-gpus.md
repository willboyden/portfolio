---
# Every number below was measured in my lab on 2026-12-05 (source: my private lab notes).
# Host names, addresses, ports and file paths are left out on purpose.
title: "Qwen4 was two days old. The published build left 7.6 GB unquantized"
slug: qwen4-faster-build-three-gpus
summary: >-
  Qwen4-35B-A3B came out on 2026-12-04. The fastest build I could download quantizes the experts and leaves the
  attention layers in full precision. Converting those to FP8 with a CPU-only script, and drafting one token ahead
  instead of three, took a DGX Spark from 40 to 55 tokens a second, fit the full 262K window on a 32 GB card, and
  raised one RTX PRO 6000 from about 1,160 to about 1,400 tokens a second at 32 parallel requests. On GSM8K, MMLU
  and MATH-500 the two builds give the same scores. The build is on Hugging Face.
tags: [quantization, nvfp4, fp8, sglang, qwen4, speculative-decoding, moe, local-inference, hugging-face]
date: 2026-12-05
keyMetric: "Qwen4-35B-A3B on a DGX Spark = 40 → 55 tok/s"
series: AI engineering notes
---

[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) was released on 2026-12-04 under Apache-2.0. It is a
mixture-of-experts model: 35B parameters, about 3B active per token, 40 layers with 256 routed experts each, a mix of
linear and sparse attention, a built-in draft head for speculative decoding, and a 262,144-token window. The same day,
RadixArk published an [NVFP4 build](https://huggingface.co/RadixArk/Qwen4-35B-A3B-NVFP4) for
[SGLang](https://github.com/sgl-project/sglang) and a launch command to go with it. That is the build to beat: it is
what you get if you follow the instructions.

I spent the next day measuring it on three machines I own, a 96 GB RTX PRO 6000, a DGX Spark and a 32 GB RTX 5090,
and then trying to do better. This is what worked, what did not, and how I checked that the result is still the same
model. The build is published as
[willyb23/Qwen4-35B-A3B-NVFP4-FP8-Dense](https://huggingface.co/willyb23/Qwen4-35B-A3B-NVFP4-FP8-Dense), and the
[recipe page](https://willboyden.github.io/portfolio/ai-engineering/local-recipes/qwen4-35b-a3b-nvfp4-fp8-one-gpu/)
has every flag.

| Machine | Published build, model-card settings | My build, best setting |
|:--|--:|--:|
| DGX Spark, one stream | 40 tok/s | 55 tok/s |
| DGX Spark, 8 requests at once | 127 tok/s in total | 165 tok/s in total |
| RTX 5090, window with drafting on | 65,536 tokens | 262,144 tokens |
| RTX PRO 6000, 32 requests at once | 1,157–1,167 tok/s in total | 1,382–1,449 tok/s in total |
| RTX PRO 6000, one stream, DFlash2 drafter | 275 tok/s | 312 tok/s |

## What the published build leaves alone

A safetensors file starts with a header that lists every tensor, its type and its size, so you can audit a
checkpoint without loading it. RadixArk's build stores the routed experts in NVFP4 (4-bit weights) and the n-gram
embedding table in FP8. Everything else is BF16: the attention layers, the shared expert in every layer, the
embeddings, the output head and the whole draft head. That is 7.6 GiB of a 46.9 GB checkpoint. Qwen's own FP8 release
makes the same choice.

It is a reasonable choice for a day-one build. The experts are most of the parameters, and they are the part with a
dedicated 4-bit kernel. But on a machine where memory bandwidth sets the speed, or where memory is simply short,
7.6 GiB of 16-bit weights that every single token passes through is worth a second look.

## Block FP8, with no GPU and no data

SGLang's loader for these checkpoints reads a quantization type per layer from a JSON file in the checkpoint. So a
checkpoint can carry more layers in FP8 than its publisher chose, as long as the file says so.

The conversion I used is the one Qwen's FP8 release uses for its experts: cut each weight matrix into 128×128 blocks,
give each block one scale (`max|w| / 448`), and store the scaled values as 8-bit floats. Activations stay as they
are. It needs no calibration data and no GPU; the script runs on the CPU in a few minutes. I applied it to the
attention projections, the linear-attention projections and the shared experts: 250 tensors, 2.65% average relative
weight error, and a checkpoint 1.4 GB smaller.

Two things made me trust it:

- **A check against the publisher's own bytes.** Before touching anything new, I ran my quantizer on the BF16
  original's experts and compared the output with Qwen's official FP8 release. All 27 tensors I compared matched
  byte for byte. Whatever my script does, it is what Qwen's does.
- **A first build that failed loudly.** The first converted checkpoint wrote garbage, and not one drafted token was
  accepted. The checkpoint's config also carries a list of layer groups to leave unquantized, and my converted
  layers were still on it, so the engine read 8-bit codes as ordinary numbers. Narrowing that list fixed it. I was
  glad the failure was total: a subtle version of the same mistake would have been much harder to see.

I built it one component at a time (sparse attention, linear attention, shared experts) and tested each alone before
combining them. One candidate did not make it: converting the draft head's experts cut the draft acceptance from 2.68
to 1.89 tokens per round, and I do not know why yet, so the draft head stays in BF16.

## What the smaller build bought

On the DGX Spark the converted build ran at 44.7–45.4 tokens a second against 39.5–41.3 for the published one, with
the same engine and flags. A 10% difference is the size of this machine's run-to-run noise, so I did not take it from
one pair of runs: I alternated starts of the two checkpoints, three of one and four of the other, and the ranges do
not overlap.

On the RTX 5090 the gain is not speed but fit. With the published build, drafting on and the n-gram table moved to
host memory, the card had room for a 64K window and one request at a time. The freed gigabyte is the difference: my
build serves the full 262,144-token window with drafting on and two requests at once. A 182K-token prompt produced
its first token after 10.6 seconds and then ran at 238 tokens a second.

On the RTX PRO 6000 memory is not short, and the build alone is worth only a few percent.

## Three draft steps is two too many

Qwen4 ships a small draft head: it guesses the next few tokens, and the full model verifies the guesses in one pass.
The model card sets it to three steps ahead. Each extra step makes every decoding round more expensive, and pays off
only when the later guesses are usually right.

I swept it on my speed test, which is single-turn generation: a 7.3K-token prompt and 1,024 new tokens. There, one
step was faster than three on every machine, with either build:

| Machine | 3 steps | 2 steps | 1 step |
|:--|--:|--:|--:|
| DGX Spark, one stream | 45 tok/s | 50 tok/s | 55 tok/s |
| DGX Spark, 8 requests | 131–136 | 141–152 | 159–165 |
| RTX PRO 6000, one stream | 235–244 | 246–248 | 241–247 |
| RTX PRO 6000, 32 requests | 1,212–1,221 | 1,335–1,340 | 1,382–1,449 |

On the big card a single stream does not care, but under load every step removed adds throughput. Four steps was
worse again (1,086 at 32 requests). Draft length is a pure speed setting: drafted tokens are verified by the full
model before they are emitted.

## On an agent loop the answer moves (added later on 2026-12-05)

That test is not how I mostly use these machines. Agentic coding is tool calls, short edits and text that repeats
what is already in the context, and the usual advice there is three to five draft tokens. So I ran the sweep again
on an agentic-coding gate: a synthetic repository in the system prompt, three tools, a bug to read, fix and test,
with thinking on. One agent for four rounds, then a crowd of agents at once, each with its own repository. Every
setting ran once on each of two machines of a kind.

| Draft steps | DGX Spark, one agent (two boxes) | DGX Spark, 8 agents | RTX PRO 6000, one agent | RTX PRO 6000, 32 agents |
|:--|--:|--:|--:|--:|
| 1 | 62.7, 60.9 | 84.5, 84.1 | 280 | 551 |
| 2 | 55.2, 66.2 | 86.6, 90.2 | 316 | 544 |
| 3 | 57.9, 55.3 | 86.4, 82.9 | 310 | 526 |
| 4 | 50.8, 51.6 | 77.2, 77.4 | 291 | 495 |
| 5 | 47.6, 45.7 | 76.1, 75.5 | 272 | 493 |

The picture changes, though not all the way to "three to five":

- **One agent on the RTX PRO 6000 wants two or three steps.** 316 and 310 tokens a second against 280 with one
  step. A second card showed the same order.
- **A crowd does not care between one and three.** With 32 agents on the big card, and 8 on the Spark, the three
  shortest settings are within a few percent of each other.
- **Four and five lose everywhere**, by 10 to 25%.

The reason is in the engine's counters. With one step it emits 1.87 tokens per round, so 87% of first guesses are
right. With two it is 2.4, with three 2.6, with four 2.75 and with five 2.8. Each extra step makes every round more
expensive and the later guesses are right less and less often. For this model's built-in draft head, acceptance on
an agent loop is no higher than on free-running code.

So my settings are now: **two steps for an agentic lane**, one step for a lane that mostly serves many single-turn
generations, and never four or more with the built-in head. The single-turn result above still stands for that
workload; it just was not the whole answer. The lesson is the old one: measure the setting on the work you
actually do.

## The separate drafter: fastest alone, slowest in a crowd

RadixArk also publishes [DFlash2](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2), a separate five-layer draft
model that proposes eight tokens at a time. On the RTX PRO 6000 it gave me the fastest single stream of the whole
exercise: 312 tokens a second on my build, against 275 on the published build with the same drafter, and 241–247
with the built-in head.

Under load it turns around. At 8 parallel requests it was 8% behind the one-step built-in head, and at 32 it was 20%
behind (1,123 against 1,382–1,439 tokens a second). It also makes the engine keep its KV cache in 16-bit instead of
4-bit, which leaves room for about a quarter of the tokens. For one person at a keyboard, use it. For a crowd of
agents, do not.

## Is it still the same model?

Speed is easy to measure. The honest question about any re-quantized checkpoint is whether it still answers the
same. I served both builds side by side, one GPU each, same engine and flags, and gave them the same seeded benchmark
samples with thinking on and temperature 0.

| Benchmark | Published build | My build | Where they disagree |
|:--|--:|--:|:--|
| GSM8K, 1,315 problems both answered | 97.49% | 97.41% | 11 problems: 6 to 5 |
| MMLU, 2,918 sampled questions both answered | 91.06% | 91.33% | 90 questions: 41 to 49 |
| MATH-500, 495 problems both answered | 81.82% | 81.82% | 28 problems: 14 to 14 |
| MMLU-Pro, 2,717 sampled questions both answered | 87.15% | 87.56% | 105 questions: 47 to 58 |
| DROP, 1,933 sampled questions both answered | 95.60% | 96.02% | 30 questions: 11 to 19 |

An exact McNemar test on the disagreements gives p = 1.00, 0.46, 1.00, 0.33 and 0.20. There is no difference these
five can see (MMLU-Pro and DROP were added later the same day). Two cautions belong next to that table. GSM8K and MMLU are easy for this model, so they bound a loss rather
than prove equality on harder work. And scoring matters more than I expected: the evaluation harness's own GSM8K
scorer reads the text after "The answer is" literally, so `**25**.` counts as wrong, and it reported about 70% for
both builds. I rescored from the saved answers on the last number in that sentence. The MATH-500 figures are the
harness's strict string match, which marks `[-2, 7]` wrong against `x \in [-2,7]`, so the absolute number is low for
both; the comparison between builds is what it is good for.

I also ran a long-context test of my own (exact lookups and pointer-chasing in prompts up to 223K tokens, arithmetic,
program output; 188 questions). My build scored 152–156 over four runs and the published one 154–157 over three.
Two runs of the same build differ by 2–4 questions there, which is why I went and ran the larger benchmarks.

## What did not work

- An adaptive draft-length flag ran out of memory while the engine was starting, at two different memory settings.
- A mixed-chunk prefill flag killed the engine at 8 parallel requests.
- A 4-bit draft head made no speed difference.
- Both 96 GB cards as one tensor-parallel engine gave only 20–25% more than one card. Two separate engines, one per
  card, give more in total.
- Storing the KV cache in 16-bit or 8-bit instead of the 4-bit default made no quality difference in my test, so
  the default stays.
- The output head cannot be stored in FP8 without changing the engine, because the sampler multiplies its raw
  weight. I left it.

## What I would tell someone doing this

- **Read the file headers before believing the name.** "NVFP4" described the experts. Almost a third of the bytes on the
  GPU were something else.
- **Check your quantizer against a published artifact** when one exists. Byte-for-byte agreement with the vendor's
  own FP8 file is a far stronger statement than a small error number.
- **Do not trust one pair of runs for a 10% claim.** Alternate the starts, or bracket the variant with two baseline
  runs. Several of my early "results" were noise, and one was caused by which card the desktop was drawn on.
- **Model-card settings are a starting point, and so are mine.** Three draft steps lost to one on single-turn
  generation and to two on agent loops. Which is right depends on the workload.
- **Benchmark both builds on the same questions** and look at the disagreements, not only at two percentages.

The flags per machine, the conversion steps and the measurement method are on the
[recipe page](https://willboyden.github.io/portfolio/ai-engineering/local-recipes/qwen4-35b-a3b-nvfp4-fp8-one-gpu/).
The checkpoint, with the converter script and a record of every converted tensor, is at
[willyb23/Qwen4-35B-A3B-NVFP4-FP8-Dense](https://huggingface.co/willyb23/Qwen4-35B-A3B-NVFP4-FP8-Dense). Credit for
the model goes to Qwen, and for the NVFP4 build, the launch command and the drafter to RadixArk and the SGLang
project.
