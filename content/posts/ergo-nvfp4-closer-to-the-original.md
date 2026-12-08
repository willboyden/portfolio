---
# Every measurement below was made in my lab from 2026-12-06 to 2026-12-08 (source: my private lab notes); the
# model's sizes and parameter counts are from its Hugging Face pages.
# Host names, addresses, ports and file paths are left out on purpose.
title: "Amazon Ergo in 4 bits, made from the original"
slug: ergo-nvfp4-closer-to-the-original
summary: >-
  Amazon Ergo is a 1.1-trillion-parameter mixture-of-experts model, released in BF16 (2.2 TB) and in an official
  4-bit MXFP4 build. I made my own 4-bit build straight from the BF16 original, with NVFP4 experts and GPTQ rounding,
  then measured the whole model against the original, a model no machine here can serve, by running it one layer at
  a time. On code and documentation the new build has 30% less KL divergence from the original than the official
  build. On benchmarks it is slightly lower on all five, significantly so on MMLU-Pro, where it more often leaves out
  the final answer line. A second check against the original showed that the habit is the original's own: my build
  keeps it, and Amazon's build departs from it. The build is not published yet; version 3, calibrated on chat text
  and on the original's own activations, is coming soon.
tags: [quantization, nvfp4, gptq, vllm, moe, amazon-ergo, local-inference, evaluation]
date: 2026-12-08
keyMetric: "KL divergence from the BF16 original, code and docs = 0.0128→0.0090"
series: AI engineering notes
relatedPosts: [hot-experts-on-the-fast-cards, one-model-across-five-machines, qwen4-faster-build-three-gpus]
---

[Amazon Ergo](https://huggingface.co/Amazon-FMR/Ergo-bf16) came out with three sets of weights: the original in BF16
(2.22 TB) and two quantized builds from Amazon, [MXFP8](https://huggingface.co/Amazon-FMR/Ergo-mxfp8) (1.17 TB) and
[MXFP4](https://huggingface.co/Amazon-FMR/Ergo) (626 GB). It is a mixture-of-experts model with 1.1 trillion
parameters, about 55 billion of them active per token: 63 of its 64 layers hold 256 routed experts each, and those
16,128 experts are 98% of the weights.

The MXFP4 build is the smallest of the three, and it is the one I ran first, on the
[five-machine engine](/writing/hot-experts-on-the-fast-cards). Then I asked a simple question: could a 4-bit build
made straight from the BF16 original be a closer copy of the model than the official one?

It can. My build has 30% less KL divergence from the original on code and documentation that were not in its
calibration text, measured over the whole model. On five task benchmarks, compared question by question with the
official build, it scores slightly lower on all five: within noise on four, but 1.3 points lower on MMLU-Pro, which
is significant, and the five pooled lean significantly the same way. Most of the MMLU-Pro gap comes from one habit:
my build more often leaves out the "Answer: X" line the prompt asks for. A check against the original then showed
whose habit that is: the original's. Where my build stopped without the line, the original would have stopped too,
about as often; Amazon's build would more often have gone on to write it. My rule is that a build that does
significantly worse on any benchmark, or on all of them pooled, is not published, so this version stays in the lab
and is not on Hugging Face. Version 3 is on its way. This post covers how the build was made, how I measured a model
that does not fit on any machine I have, what the benchmarks found, and what comes next.

## A copy, not a copy of a copy

Amazon's MXFP4 file converts to NVFP4 almost exactly: every MXFP4 number has an NVFP4 twin, apart from a few
negligible rows. But a copy of a copy can only be as good as the copy. To do better, the 4-bit numbers have to come
from the original, so the first step was the 2.22 TB download, every file checked against the sha256 the Hub lists
for it.

NVFP4 and MXFP4 both store each weight in 4 bits (FP4, E2M1). They differ in the scales: MXFP4 shares one
power-of-two scale among 32 weights, NVFP4 gives every 16 weights an FP8 scale of their own, plus one FP32 scale per
matrix. Finer scales follow the weights more closely, for 5% more space: 660 GB against 626 GB. Only the routed
experts are 4-bit, in both builds; everything else, attention, the shared experts, the routers, the embeddings and
the head, stays exactly as Amazon released it, byte for byte.

## Rounding with the model's own activations

Plain rounding treats every weight as equally important. GPTQ does not: it rounds a matrix one column at a time and
moves each column's rounding error onto the columns not yet rounded, in the directions the matrix's real inputs use
least. For that it needs real inputs. So I ran about 306,000 tokens of public code and prose through the whole model
and kept, for each of the 63 expert layers, the rows that actually reach it, routed by the layer's own router. The
original cannot run whole here, so those activations came from Amazon's MXFP4 build, a close stand-in.

Then, for each of the 16,128 experts:

- each neuron is rescaled between the expert's two matrices before rounding. That is exact, because Ergo's experts
  use ReLU², and ReLU² of a scaled input is the unscaled output times the scale squared;
- where a neuron's whole output column rounds to zero, its slot is reused for the rounding leftover of another
  neuron. The slot repeats that neuron's input row, so the expert computes the same function and the engine sees an
  ordinary expert of 4,096 neurons;
- GPTQ on the input matrix against the expert's real input rows, then on the output matrix against what the
  *rounded* input matrix actually produces;
- of plain rounding and two GPTQ variants, the one closest to the original on the expert's own calibration rows is
  kept.

The conversion ran on the two RTX PRO 6000 cards, one layer at a time, in about eight hours.

## Measuring against a model that does not fit

The best check of a quantized build is the original itself: run the same texts through both and compare their
predictions, position by position. That seems to need the original running, and 2.2 TB of BF16 does not fit on any
machine here, not even across all six of them.

It does not have to run as a server, though. Predicting the next token at every position of a fixed text is a single
pass, and a single pass needs only one layer at a time: every text's hidden states go through layer 0, then layer 1,
up to layer 63, then the head, with one layer's 35 GB in memory at a time. I wrote that pass from vLLM's own
implementation of Ergo and checked it against vLLM on a three-layer cut of the model: with the same weights, its
numbers differ from vLLM's by a median of 0.016 to 0.021 in log-probability, about what vLLM differs from itself
between two of its own modes (0.015). It ran overnight on the workstation's CPU, at low priority, while the
benchmarks below kept the GPUs busy: about two hours for ten texts, the original and three builds, reading the
2.2 TB of weights from disk once, a layer at a time.

One piece of code computes the original and every 4-bit build, and only their routed experts differ, so the
comparison has no kernel noise in it at all. The texts are three source files and one README of the vLLM project,
none of them in the calibration text:

| 23,520 positions of code and documentation | KL divergence from the original | Same top token | NLL |
|:--|--:|--:|--:|
| BF16 original | 0 | 100% | 0.8575 |
| **NVFP4, this build** | **0.0090** | **97.0%** | **0.8588** |
| MXFP4, Amazon's build | 0.0128 | 96.4% | 0.8596 |

That is 30% less KL divergence from the original, lower on each of the ten texts, and 18% less by the mean distance
of the next token's log-probability. On chat-formatted math, 75 GSM8K questions picked because the two builds wrote
their answers differently, the new build is closer too, by less: a KL divergence of 0.151 against 0.162, lower for 54
of the 75 questions, with the gain on the answer tokens, though there it picks the original's top token slightly
less often (89.2% against 90.2%). The served engines tell the same story on the same ten texts of code and docs:
the same texts through each running build put this build at a mean distance of 0.055 from the original's
log-probabilities and Amazon's at 0.066 to 0.068, with repeat runs within 0.002 of each other.

## The step that counted

The same layout with plain rounding, before GPTQ, is further from the original than Amazon's build: a KL divergence
of 0.0156. Layer by layer it had looked better than Amazon's in all 63 layers; only the whole-model measurement showed
that this was not the whole story, and that GPTQ, which takes 42% off the divergence, is the step that counted. It
also changed how I judge a build from now on: the whole model against the original, not one layer at a time.

## Benchmarks

Both builds ran the same five benchmarks with the same engine software and the same settings (NeMo Evaluator,
temperature 0, up to 4,096 new tokens, Ergo's reasoning block closed, so it reasons inside its answer, and the same
questions), and I compared them question by question. vLLM runs Amazon's MXFP4 experts on 8-bit activations, as
Ergo's reference implementation does, and this build's NVFP4 experts on 16-bit ones. No coding or agentic benchmark
has been run yet.

| Benchmark (questions) | This build | Amazon MXFP4 | Right only here / only there | p (McNemar) |
|:--|--:|--:|--:|--:|
| GSM8K (1,319, all) | 94.7% | 95.1% | 31 / 36 | 0.63 |
| MMLU (3,000) | 88.3% | 88.8% | 92 / 108 | 0.29 |
| DROP (2,000) | 91.4% | 91.9% | 37 / 48 | 0.28 |
| MATH-500 (500, all) | 86.8% | 89.2% | 27 / 39 | 0.18 |
| MMLU-Pro (3,000) | 77.6% | 78.9% | 149 / 187 | 0.043 |

GSM8K and MATH-500 are scored by the final answer however it is written: the number after "The answer is", and the
last "Answer:" line with its LaTeX formatting removed. The benchmarks' own strict scorers give GSM8K 86.1% against
89.2% and MATH-500 56.6% against 47.6%.

Every difference is small, and four of the five are within noise on their own. For scale: Amazon's own build, run
three times on GSM8K (once with its draft model), scored 95.1%, 95.6% and 96.2%; this build's 94.7% is just below all
three. MMLU-Pro is the exception, 1.3 points lower with p = 0.043. And all five lean the same way: pooled, 336
questions are right only here against 418 only there (p = 0.003).

The answers show where most of that comes from. The multiple-choice prompts ask for a last line "Answer: X", and my
build more often finishes without it: on MMLU-Pro 123 of its answers end without that line against 75 of Amazon's,
and on MMLU 57 against 30. Answers cut off at the 4,096-token limit are about equal for both builds. A missing line
counts as wrong, whatever the answer above it says. On MMLU-Pro that accounts for the gap: where both builds wrote the
line, 96 questions are right only here against 90 only there (71 against 71 on MMLU). Across all five benchmarks the
questions both builds answered come out 258 against 279, within noise, but Amazon's build is still ahead on three of
the five, so the small lean on DROP, GSM8K and MATH-500 is not the answer line. GSM8K showed a cousin of the same habit: my build writes "The answer is 32
hectares" where Amazon's writes "32", and a check against the original at those points found the original between
the two, nearer Amazon's.

The answer line got the same kind of check, against the original itself. At every place where one of the builds
had stopped without the line (152 answers from MMLU and MMLU-Pro), the one-layer-at-a-time pass computed the next
token for the original and for both builds: end the turn here, or go on?

| Where the answer stopped without the line | The original ends its turn | This build | Amazon's build |
|:--|--:|--:|--:|
| This build's answers (84) | 56 | 59 | 30 |
| Amazon's answers (68) | 47 | 38 | 38 |

(How many times ending the turn is each model's first choice.) At this build's stopping points the original ends
its turn about as often as this build; Amazon's build would more often go on to write the line. At Amazon's
stopping points the original ends even more often than either build. So the habit is the original's: here my build
is the faithful copy, and Amazon's build follows the format instruction more often than the original would.
MMLU-Pro rightly counts that difference; it is just not something the rounding took away.

## Six machines, one model

The new build runs on the same engine as the earlier DeepSeek and MiniMax lanes: the two RTX PRO 6000 cards hold
attention, the routers and each layer's most-used experts, and four DGX Sparks and an RTX 5090 serve the other
experts. Loading NVFP4 experts into vLLM's Ergo took a small patch to its model file, six hunks, which will be published with
the build.

## What's next

- **Version 3, coming soon.** The same layout and the same GPTQ, with a better calibration, so that chat answers
  stay as close to the original as code already does (the GSM8K unit habit is one place where this build still
  drifts from the original's answer style). The calibration text gains about 420 chat conversations: questions from training splits, never a benchmark's test questions, with
  answer-format instructions worded differently from the benchmarks' own, answered by the current build, part of them
  with its reasoning in its own block, plus 60 coding requests. And the calibration rows will come from the original BF16
  model itself, computed one layer at a time by the same pass that measured it, instead of from Amazon's 4-bit
  build. Version 3 goes through the same whole-model check and the same five paired benchmarks, and once it passes
  it goes on Hugging Face.
- **Speed.** Amazon also publishes a small draft model for Ergo. Next after that is speculative decoding with it,
  tuned on agent loops, which is how I use these models most: coding agents with long contexts.
- **A long-context layout.** A 262,144-token context window on the machines that stay in the cluster: the four DGX
  Sparks and the two RTX PRO 6000 cards.
- **Ergo's own reasoning.** Ergo always reasons. The benchmarks here ran with its reasoning block closed, so it
  reasoned inside its answers, and every benchmark number above comes from that setting. Next come the same
  benchmarks with the reasoning in its own block, the way Ergo is meant to run, and agent-loop tests at 1, 8 and 32
  agents at once.
- **The original as a yardstick.** The whole-model check takes about two hours on a CPU, so every future build gets
  it before it ships, with chat-formatted text alongside code and prose.

This is an unofficial community build, not affiliated with or endorsed by Amazon. Ergo is released under the
[Amazon Ergo Open-Weights License](https://huggingface.co/Amazon-FMR/Ergo-bf16/blob/main/LICENSE.md) and its
Acceptable Use Policy, and a published build of it carries the same license.
