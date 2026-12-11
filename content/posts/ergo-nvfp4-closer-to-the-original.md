---
# Every measurement below was made in my lab from 2026-12-06 to 2026-12-10 (source: my private lab notes); the
# model's sizes and parameter counts are from its Hugging Face pages.
# Host names, addresses, ports and file paths are left out on purpose.
title: "Amazon Ergo in 4 bits, made from the original"
slug: ergo-nvfp4-closer-to-the-original
summary: >-
  Amazon Ergo is a 1.1-trillion-parameter mixture-of-experts model, released in BF16 (2.2 TB) and in an official
  4-bit MXFP4 build. I made my own 4-bit build straight from the BF16 original, with NVFP4 experts and GPTQ rounding
  calibrated on the original's own activations, then measured the whole model against the original, a model no
  machine here can serve, by running it one layer at a time. Version 3 has 30% less KL divergence from the original
  than the official build on 120 random pages of encyclopedia, Q&A and reference text, 30% less on code and
  documentation, and 29 to 38% less on 302 chat-formatted benchmark answers picked for the check.
  On five benchmarks, scored by the final answer and compared question by question, it shows no significant
  difference from the official build, and it is on Hugging Face.
tags: [quantization, nvfp4, gptq, vllm, moe, amazon-ergo, local-inference, evaluation]
date: 2026-12-08
keyMetric: "KL divergence from the BF16 original on 120 random held-out pages = 0.0195→0.0137"
series: AI engineering notes
relatedPosts: [hot-experts-on-the-fast-cards, one-model-across-five-machines, qwen4-faster-build-three-gpus]
---

*How it runs now: a 400,000-token window at about 40 tokens a second for one request on a short prompt, on the
machines described in [the post on the 400,000-token window](/writing/ergo-400k-window-faster-agents).*

*Updated 2026-12-10: the comparison with the original now also covers 120 random pages from sources outside the
calibration text ("The same check on random pages" below). Updated 2026-12-09: version 3 is finished and
measured, and this post now describes it. Version 2's benchmark results stay below, because they are why version 3
was made the way it was.*

[Amazon Ergo](https://huggingface.co/Amazon-FMR/Ergo-bf16) came out with three sets of weights: the original in BF16
(2.22 TB) and two quantized builds from Amazon, [MXFP8](https://huggingface.co/Amazon-FMR/Ergo-mxfp8) (1.17 TB) and
[MXFP4](https://huggingface.co/Amazon-FMR/Ergo) (626 GB). It is a mixture-of-experts model with 1.1 trillion
parameters, about 55 billion of them active per token: 63 of its 64 layers hold 256 routed experts each, and those
16,128 experts are 98% of the weights.

The MXFP4 build is the smallest of the three, and it is the one I ran first, on the
[five-machine engine](/writing/hot-experts-on-the-fast-cards). Then I asked a simple question: could a 4-bit build
made straight from the BF16 original be a closer copy of the model than the official one?

It can. Version 3 of my build has 30% less KL divergence from the original than the official build on 120 random
pages of encyclopedia, Q&A and reference text, 30% less on code and documentation, and 29 to 38% less on the 302
chat-formatted benchmark answers I picked for the check, measured over the whole model on texts that were not in
its calibration text. On five benchmarks, scored by the final answer and compared question by
question, it shows no significant difference from the official build, on any one of them or pooled, so it is now
on [Hugging Face](https://huggingface.co/willyb23/Ergo-NVFP4). Getting there took one more round than I planned: version 2
was already as close to the original on code, but it scored significantly lower on MMLU-Pro, and a build that does
significantly worse on any benchmark (scored by the final answer), or on all of them pooled, does not go on Hugging Face. This post covers how the build
is made, how I measured a model that does not fit on any machine I have, what the benchmarks found for both
versions, and what comes next.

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

## Rounding with the original's own activations

Plain rounding treats every weight as equally important. GPTQ does not: it rounds a matrix one column at a time and
moves each column's rounding error onto the columns not yet rounded, in the directions the matrix's real inputs use
least. For that it needs real inputs, and version 3 takes them from the original itself. About 306,000 tokens of
public code and prose
(files that ship in vLLM's container image: Python and C++ code from open-source projects, vLLM among them,
the Python language reference, READMEs, a list of word definitions and one public-domain book)
and 480 chat and coding conversations, about 606,000 positions in all, went through the BF16 original one layer at a time, by the
same pass that measures it (below), and for each of the 63 expert layers I kept the rows that actually reach it,
routed by the layer's own router.

The conversations are there so that chat answers are rounded as carefully as code. Their questions come from
MMLU's auxiliary-training and validation splits and the training splits of GSM8K and DROP, plus open questions and
coding requests, and none is identical to any of the 28,833 distinct test questions and passages of the five
benchmarks below (an exact-match check, after normalizing the text). Their answer-format instructions are worded differently from the benchmarks' own, and
the answers were written by version 2 at Amazon's recommended sampling settings. Version 2 had taken its rows from the code and prose alone, run through Amazon's MXFP4
build as a stand-in for the original.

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

The conversion ran on the two RTX PRO 6000 cards, one layer at a time, in about five hours.

## Measuring against a model that does not fit

The best check of a quantized build is the original itself: run the same texts through both and compare their
predictions, position by position. That seems to need the original running, and 2.2 TB of BF16 does not fit on any
machine here, not even across all six of them.

It does not have to run as a server, though. Predicting the next token at every position of a fixed text is a single
pass, and a single pass needs only one layer at a time: every text's hidden states go through layer 0, then layer 1,
up to layer 63, then the head, with one layer's 35 GB in memory at a time. I wrote that pass from vLLM's own
implementation of Ergo and checked it against vLLM on a three-layer cut of the model: with the same weights, its
numbers differ from vLLM's by a median of 0.016 to 0.021 in log-probability, about what vLLM differs from itself
between two of its own modes (0.015).

One piece of code computes the original and every 4-bit build, and only their routed experts differ, so the
comparison has no kernel noise in it at all. For version 3 the check took 81 minutes on one RTX PRO 6000 for 312
texts, none of them in any calibration text. They are not a random sample, though:

- ten are excerpts of three source files and one README of the vLLM project. Other files of that project are part
  of the calibration text, so this is the kind of text the builds were calibrated on;
- 302 are chat-formatted benchmark questions with the answers that Amazon's build and version 2 wrote: the 75 GSM8K
  questions that both answered correctly but worded differently, each with both answers, and the 152 MMLU and
  MMLU-Pro answers that ended without their answer line (more on those below). I picked them to study those two
  habits.

| KL divergence from the original / same top token | Version 3 | Version 2 | Amazon MXFP4 |
|:--|--:|--:|--:|
| Code and documentation (10 texts, 23,520 positions) | **0.0092 / 96.9%** | 0.0093 / 96.9% | 0.0132 / 96.3% |
| GSM8K answers, chat-formatted (150 texts, 43,039 positions) | **0.119 / 90.9%** | 0.154 / 89.2% | 0.192 / 89.9% |
| MMLU and MMLU-Pro answers, chat-formatted (152 texts, 51,836 positions) | **0.225 / 86.2%** | 0.253 / 85.8% | 0.319 / 84.9% |
| All 312 texts (118,395 positions) | **0.144 / 90.0%** | 0.168 / 89.3% | 0.212 / 89.0% |

Version 3 is closer to the original than Amazon's build on each of the ten code and documentation excerpts and on
300 of the 302 chat texts. Against version 2 the new calibration shows exactly where it was meant to: the chat texts
are 22% and 11% closer (closer on 276 of 302), and code and documentation, the kind of text version 2 was already
calibrated on, stay where they were. (The first version of this post gave 0.0090 and 0.0128 for version 2 and
Amazon's build on the code and documentation: that run was on the CPU, this one on a GPU.)

On the chat texts most of the divergence sits in the question part of each text, which no build wrote, so the
answers deserve a look of their own. On the answer tokens alone, the mean distance of the next token's
log-probability from the original's is 0.040 against Amazon's 0.052 on GSM8K, and 0.093 against 0.117 on the
multiple-choice answers.

### The same check on random pages

Those 312 texts leave a fair question open. Every one of them is the kind of text the build was calibrated on, so
the lead could come from the calibration text more than from the build. So I ran the check again on random pages
from sources that are not in the calibration text: 120 pages drawn with the random-page function of an offline
library, from English Wikipedia, five Q&A sites, the Rust, Go, JavaScript and PostgreSQL references and the Arch
Linux wiki. The rule was written down before any page was scored: draw until each source has its number of pages
with at least 2,500 characters of text, take up to the first 1,000 tokens of each, filter nothing else.
Documentation and Q&A sites near the calibration text (Python, C++, PyTorch and the like) were left out on purpose.
Two kinds of text are still on both sides: the calibration's DROP passages are Wikipedia paragraphs, and its prose
includes one programming-language reference, Python's.

| KL divergence from the original / same top token | Version 3 | Amazon MXFP4 | Version 3 closer (lower KL) on |
|:--|--:|--:|--:|
| Wikipedia articles (40 pages, 39,108 positions) | **0.0140 / 95.9%** | 0.0205 / 95.2% | 38 of 40 |
| Q&A pages from five Stack Exchange sites (40 pages, 38,331 positions) | **0.0106 / 95.1%** | 0.0129 / 94.7% | 35 of 40 |
| Reference documentation (25 pages, 24,516 positions) | **0.0084 / 98.8%** | 0.0158 / 98.2% | 25 of 25 |
| Arch Linux wiki (15 pages, 14,894 positions) | **0.0295 / 94.4%** | 0.0398 / 93.4% | 13 of 15 |
| All 120 pages (116,849 positions) | **0.0137 / 96.1%** | 0.0195 / 95.4% | 111 of 120 |

The lead is the same size as on the code excerpts: 30% less divergence from the original over all 120 pages (a
ratio of 0.70, with a 95% interval of 0.65 to 0.76 from resampling pages), and version 3 is the closer build on 111
of the 120 pages. The margin differs by kind: 18% less on the Q&A pages, 26% on the Arch Linux wiki, 31% on
Wikipedia and 47% on the reference documentation. Its divergence is lower in each of the eleven sources; in two of
them, a statistics Q&A site with ten pages and Super User with five, the lead is under 10% and too small to tell
from no difference on so few pages. The pages' own cross-entropy points the same way: 0.987 nats per token for the
original, 0.993 for version 3 and 0.997 for Amazon's build.

## The step that counted

The same layout with plain rounding, before GPTQ, is further from the original than Amazon's build: a KL divergence
of 0.0156 on the code and documentation, about 1.7 times version 3's. Layer by layer it had looked better than
Amazon's in all 63 layers; only the whole-model measurement showed that this was not the whole story, and that GPTQ is
the step that counted. It also changed how I judge a build: the whole model against the original, not one layer at
a time.

## Benchmarks

Every build ran the same five benchmarks with the same engine software and the same settings (NeMo Evaluator,
temperature 0, up to 4,096 new tokens, Ergo's reasoning block closed, so it reasons inside its answer, and the same
questions), and I compared them question by question. vLLM runs Amazon's MXFP4 experts on 8-bit activations, as
Ergo's reference implementation does, and my NVFP4 experts on 16-bit ones. The original itself cannot be served
here, so the benchmarks compare the two 4-bit builds with each other, not with the original. No coding or agentic
benchmark has been run yet.

Version 3 against Amazon's build:

| Benchmark (questions) | Version 3 | Amazon MXFP4 | Right only here / only there | p (McNemar) |
|:--|--:|--:|--:|--:|
| GSM8K (1,319, all) | 95.2% | 95.1% | 26 / 24 | 0.89 |
| MMLU (3,000) | 88.4% | 88.8% | 105 / 116 | 0.50 |
| DROP (2,000) | 91.8% | 91.9% | 37 / 39 | 0.91 |
| MMLU-Pro (3,000) | 79.2% | 78.9% | 160 / 151 | 0.65 |
| MATH-500 (500, all) | 86.4% | 89.2% | 22 / 36 | 0.087 |

No benchmark shows a significant difference, and neither do the five pooled: 350 questions were right only in
version 3 against 366 only in Amazon's build (p = 0.58). MATH-500 is the one place where version 3 is visibly lower,
by 2.8 points. With 500 questions that is not significant (p = 0.087), but version 2 showed a similar gap, so it may
be real.

Against version 2, compared the same way, version 3 is significantly better on MMLU-Pro (178 questions right only in
version 3 against 131 only in version 2, p = 0.009) and within noise on the other four; pooled, 373 against 307
(p = 0.013).

GSM8K and MATH-500 are scored by the final answer however it is written: the number after "The answer is", and the
last "Answer:" line with its LaTeX formatting removed. The benchmarks' own strict scorers give GSM8K 85.9%
against 89.2% and MATH-500 50.6% against 47.6%.

The strict GSM8K difference is significant (38 questions right only in version 3 against 81 only in Amazon's,
p = 0.0001), and it is a real habit. Version 3, like version 2, more often writes a unit or a currency sign next to
its final number ("32 hectares", "$45.00"), which an exact-match scorer counts as wrong, and it does so more often
than the original would: at 55 places where Amazon's answer has the plain number, the probability of a word right
after it is 0.24 for version 3, 0.14 for the original and 0.11 for Amazon's build. Calibrating on chat did not change
this one (version 2: 0.26). The strict MATH-500 difference is not significant (p = 0.24).

Against version 2, strict MATH-500 fell from 56.6% to 50.6% (47 questions right only in version 3, 77 only in
version 2, p = 0.009) while the final-answer scores are level (86.4% against 86.8%): what moved is how the last line
is written.

Version 2, for the record:

| Benchmark (questions) | Version 2 | Amazon MXFP4 | Right only here / only there | p (McNemar) |
|:--|--:|--:|--:|--:|
| GSM8K (1,319, all) | 94.7% | 95.1% | 31 / 36 | 0.63 |
| MMLU (3,000) | 88.3% | 88.8% | 92 / 108 | 0.29 |
| DROP (2,000) | 91.4% | 91.9% | 37 / 48 | 0.28 |
| MATH-500 (500, all) | 86.8% | 89.2% | 27 / 39 | 0.18 |
| MMLU-Pro (3,000) | 77.6% | 78.9% | 149 / 187 | 0.043 |

Version 2 was slightly lower on all five, within noise on four, but 1.3 points lower on MMLU-Pro (p = 0.043), and
pooled, 336 questions were right only in version 2 against 418 only in Amazon's (p = 0.003). The answers showed where
most of that came from. The multiple-choice prompts ask for a last line "Answer: X", and version 2 more often
finished without it: on MMLU-Pro 123 of its answers ended without that line against 75 of Amazon's, and a missing
line counts as wrong, whatever the answer above it says. Where both builds wrote the line, MMLU-Pro came out 96
questions right only in version 2 against 90 only in Amazon's.

Whose habit is that? At every place where one of the builds had stopped without the line (152 answers from MMLU and
MMLU-Pro), the one-layer-at-a-time pass computed the next token for the original and for both builds: end the turn
here, or go on?

| Where the answer stopped without the line | The original ends its turn | Version 2 | Amazon's build |
|:--|--:|--:|--:|
| Version 2's answers (84) | 56 | 59 | 30 |
| Amazon's answers (68) | 47 | 38 | 38 |

(How many times ending the turn is each model's first choice.) At version 2's stopping points the original ends its
turn about as often as version 2; Amazon's build would more often go on to write the line. So the habit looks like
the original's own: there version 2 was the faithful copy, and Amazon's build follows the format instruction more
often than the original would. MMLU-Pro rightly counts that difference, and my rule counts it too. Version 3's answer is not to
train the habit away, which would make the build a worse copy, but to round chat answers as carefully as code, from
the original's own activations, with answer-format instructions in the calibration conversations.

On the benchmarks it shows. On MMLU-Pro 81 of version 3's answers ended without the line, against 75 of Amazon's and
123 of version 2's (another 87, 92 and 95 ran into the 4,096-token limit before reaching it), and on MMLU 49, against
30 (and 5 more that could not be classified) and 57. Version 3 is not simply the more faithful copy here, though. In
its own check, ending the turn was its first choice at 50 of version 2's 84 stopping points, where the original chose
it 59 times and Amazon's build 31 (that run was on a GPU and the table above on the CPU, so the same model's counts
differ by a few). At Amazon's 68 stopping points it stops first at 31, below both the original (49) and Amazon's
build (43). On this one habit version 3 no longer copies the original: it goes on to write the answer line more often
than the original would, while its predictions as a whole are closer to the original than version 2's.

## Six machines, one model

The new build runs on the same engine as the earlier DeepSeek and MiniMax lanes: the two RTX PRO 6000 cards hold
attention, the routers and each layer's most-used experts, and four DGX Sparks and an RTX 5090 serve the other
experts. Loading NVFP4 experts into vLLM's Ergo takes a small patch to its model file, six hunks,
published with the build. Serving the whole model across the machines also uses my own multi-machine code on top of
vLLM, which is not published.

## What's next

Version 3 is on Hugging Face as [willyb23/Ergo-NVFP4](https://huggingface.co/willyb23/Ergo-NVFP4). Its card has the method, the measurements above and the
vLLM patch. Next:

- **Speed.** Amazon also publishes a small draft model for Ergo. On 2026-12-09 speculative decoding with it ran on
  this build for the first time: 38 tokens a second for one stream against 23 without it, and 32 against 22 tokens a
  second of decode speed in a small coding-agent test loop (read a file, fix it, run its tests). On the full GSM8K
  set a run with the draft model (on the 262,144-token layout described next) and the earlier run without it (a
  shorter window and a different expert placement) show no significant difference (95.6% and 95.2%, scored by the
  final answer; 18 questions right only with the draft model, 13 only without, p = 0.47); the two runs differ in more
  than the draft model. These are single first measurements, and the gain depends on the kind of text; next is tuning
  it on agent loops, which is how I use these models most: coding agents with long contexts.
- **A long-context layout.** The same day the build ran with a 262,144-token context window for the first time and
  answered a question about one line of a 259,000-token prompt correctly, and by the evening it did so without the
  RTX 5090, on the four DGX Sparks and the two RTX PRO 6000 cards.
  [The next post](/writing/ergo-262k-context-experts-in-ram) has how it fits and what each step cost.
- **Ergo on four DGX Sparks alone, for agentic coding.** Ergo's experts do not all fit in the memory of four Sparks,
  so the plan keeps the most-used experts in memory and reads the rest from each Spark's SSD, stored in the order the
  engine reads them, inside Amazon's own engine. The first piece, an expert cache backed by the SSD, runs on a
  cut-down model and gives the same outputs as the engine without it; next is the whole model with a 262,144-token
  window. First without any loss of precision; storing rarely used experts in fewer bits comes after, and only if
  the whole-model check and the benchmarks say it costs little.
- **The original as a yardstick.** The whole-model check takes a little over an hour on one card, so every future
  build gets it before it ships, with random held-out pages alongside chat-formatted text and code.

This is an unofficial community build, not affiliated with or endorsed by Amazon. Ergo is released under the
[Amazon Ergo Open-Weights License](https://huggingface.co/Amazon-FMR/Ergo-bf16/blob/main/LICENSE.md) and its
Acceptable Use Policy, and a published build of it carries the same license.
