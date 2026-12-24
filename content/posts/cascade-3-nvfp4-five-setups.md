---
# Measured in my lab on 2026-12-19 (source: my private lab notes).
# Host names, addresses, ports and file paths are left out on purpose.
title: "Cascade-3 in 19 GB, my own 4-bit build: one gaming card, one or two PRO 6000s, one or four DGX Sparks"
slug: cascade-3-nvfp4-five-setups
summary: >-
  As of 19 December 2026, NVIDIA had released its 30B coding model Cascade-3 only in full precision, 63 GB. I made a 19 GB version that runs 2 to 2.7 times
  as fast on the same hardware, fits an RTX 5090, and scores the same on my benchmarks. Five setups compared.
tags: [nemotron, cascade-3, nvfp4, mxfp8, quantization, moe, vllm, rtx-pro-6000, rtx-5090, dgx-spark, performance, benchmarking]
date: 2026-12-19
keyMetric: "One request on an RTX 5090 = 387 tok/s"
series: AI engineering notes
relatedPosts: [one-giant-model-four-ways, deepseek-v41-flash-1214-four-sparks]
---

NVIDIA's Nemotron-Labs Cascade-3 is a 30B mixture-of-experts model for agentic coding, with about 3B parameters active per token. As of 19 December 2026 it was
out in full precision only: 63 GB. That is too big for a gaming card, and slower than it needs to be everywhere else. So I made a smaller version from
NVIDIA's files and measured it on everything I have.

## Results in short

My version is 19.3 GB. Tokens per second, without a draft model:

| | one request | 8 requests, total | 32 requests, total | NVIDIA's original: 1 / 8 / 32 |
| --- | --- | --- | --- | --- |
| RTX 5090 | **387** | 1,261 | 2,239 | does not fit |
| one RTX PRO 6000 | **380** | 1,268 | 2,286 | 190 / 526 / 997 |
| two RTX PRO 6000 | **447** | 1,796 | 3,271 | not measured |
| one DGX Spark | **72** | 224 | 400 | 29 / 82 / 155 |
| four DGX Sparks | **195** | 644 | 1,085 | 76 / 238 / 463 |

The one-request column is the writing speed after the first token. The 8 and 32 columns are all tokens written, divided by the whole run.

![Tokens per second for one request, my 19 GB version against NVIDIA's original. RTX 5090: 387, the original does not fit. One RTX PRO 6000: 380 and 190. Two RTX PRO 6000: 447, original not measured. One DGX Spark: 72 and 29. Four DGX Sparks: 195 and 76](/posts/cascade-3-nvfp4-five-setups/one-request.svg)

- **Same scores on the benchmarks.** GSM8K: 95.2% for both, 1,256 of 1,319 right each. MMLU-Pro, 3,000 questions: 71.3% against 71.7% for the original, a difference well inside chance (p = 0.61).
- **The gaming card is the surprise.** An RTX 5090 is level with the much more expensive PRO 6000, for one request and for 32. What the bigger card
  buys is room: more long contexts at the same time.
- **A DGX Spark gains the most.** 2.5 times as fast for one request, and 2.7 times for eight.

## What I changed

The model has three kinds of heavy layers, and I treated them differently:

| Part | NVIDIA's original | My version |
| --- | --- | --- |
| the routed experts, 93% of the weights | BF16 | NVFP4, 4 bits |
| Mamba projections, shared experts, output layer | BF16 | MXFP8, 8 bits |
| attention, router, embeddings, norms | BF16 | unchanged |

No calibration data was needed. The 4-bit scales are chosen per block of 16 weights by the smallest squared error, and the 8-bit layers scale their inputs while running.
After the conversion I read every tensor back and compared it with the original.

My first version changed only the experts. That is the usual first step, and it left a lot on the table. Only 6 of 128 experts per layer work on a token, but the Mamba layers,
the shared experts and the output layer work on every one. So although the experts are 93% of the file, they are less than half of what the chip
has to read per token:

| Version | Read per token, calculated | One DGX Spark | One RTX PRO 6000 |
| --- | --- | --- | --- |
| original | 6.4 GB | 29 tok/s | 190 tok/s |
| only the experts in 4 bits | 4.5 GB | 38 | 248 |
| **experts in 4 bits, the rest above in 8** | **2.8 GB** | **72** | **380** |

On a Spark, memory is the limit, and the table shows it. The last row also includes two engine settings on the PRO 6000, worth about 10% there.

## The smaller version I threw away

There was a third build, 18.9 GB. It also put the shared experts and the output layer in 4 bits, the way NVIDIA's own 4-bit release of its sister model, Nemotron 3.5 Lightning 30B-A3B, does. It was faster again: 82 tok/s
on a Spark, 404 on the 5090. GSM8K could not tell it from the original: 95.5%.

Then I gave all versions 260 questions about long lists, in prompts of 31,000 and 104,000 tokens. Each has one exact answer that has to come out of the context.

| | right, each run | average |
| --- | --- | --- |
| original | 218, 217 | 83.7% |
| only the experts in 4 bits | 216 | 83.1% |
| **my version** | 211, 213 | 81.5% |
| the smaller build | 197, 205, 203 | 77.6% |

The smaller build sometimes gave the code of a different record, or went in circles until it hit the length limit. It lost in all three runs. I do not use it.

My version is two points under the original. With 260 questions that is within what chance can do, and I cannot rule out a small real difference. If very long contexts are your main use, the version with only the experts in 4 bits is the
careful choice, at two thirds of the speed.

NVIDIA's Lightning was trained further after its conversion, by quantization-aware distillation, to win such losses back. Mine was not, so copying its layout was not enough.

## Coding agents

A short prompt is not how I use a coding model. So each agent here gets a repository of its own with 38,000 tokens, reads a module, fixes it and runs the tests, with thinking on. The speed counts every wait.

| | one agent | six agents, total | tasks solved |
| --- | --- | --- | --- |
| two RTX PRO 6000 | 265 tok/s | 730 tok/s | 14 of 14 |
| one RTX PRO 6000 | 228 | 553 | 9 of 14 |
| RTX 5090 | 288 | 587 | 23 of 28 |
| four DGX Sparks | 157 | 323 | 25 of 28 |
| one DGX Spark | 62 | 91 (four agents) | 12 of 15 |

That is 83 of 99 in all, 84%. The original solved 17 of 20, 85%, on one PRO 6000. The rows are small samples, so do not read a ranking into them: all five run the same model. The nine failures I looked into, three of the original's and six of mine, were all agents that ran out of their 14 turns.

## Keep thinking on

Cascade-3 can answer without thinking first. I would not use that. Asked "What is 17 * 23? Reply with the number only.", NVIDIA's original said 411 in all 64
tries, 32 one after another and 32 at once. With one unrelated line in front of the same question it was right in 64 of 64. With thinking on, it was right either way. So the model knows the answer, but without thinking a detail that has
nothing to do with the question can decide whether you get it.

There is a second reason. Without thinking, the answer depends on what else the engine is doing. I asked 64 questions alone, then all of them four times at once. The original changed 8 of its 64
answers, and my version between 10 and 16. Requests that run together are computed together, with slightly different rounding, and a model that has to answer with its first word tips over easily. The sister model
got the multiplication right every time, under the same load.

## Two cards, four Sparks

A second PRO 6000 makes one request 18% faster, and 32 requests 43%. Six agents go from 553 to 730 tok/s. So for one person it is a small step, and for several agents a real one. The cards have no NVLink. They add up their
results directly over PCIe, which is 4 to 6% faster than the standard library here.

Four Sparks as one engine are 2.7 times as fast as one for a single request. The network is what matters there: the boxes exchange small results for every layer. With the standard library
I got 132 tok/s, and with a direct RDMA all-reduce 195 and 201 in two runs. The table shows the later one, 195. For many independent jobs, one engine per Spark should write more in total: four times 400 is more than 1,085. I did not
run that.

## What did not help

- **A draft model.** There is none for Cascade-3. I tried the one NVIDIA made for the sister model. It gave one short request on a Spark about 10% more. With agents it
  lost everywhere: on the 5090, six agents fell from 547 to 250 tok/s (measured with the smaller build).
- **Copying from the prompt** as a free way to draft, tried on the sister model: 232 instead of 302 tok/s.
- **Other kernels for the experts.** Three kinds were within 3% of each other.

## Which one I would use

- **One RTX 5090** for one person, or a few agents. It read a prompt of 242,000 tokens in 23 seconds. It has room for about three quarters of a million tokens of context, shared by everything that runs.
- **One RTX PRO 6000** when many long conversations have to stay open. It holds about eleven times as much.
- **Two** when several agents work at once.
- **One DGX Spark** is now a fair home for this model. 72 tok/s is faster than I read.
- **Four Sparks** for one fast request, if you have them. I keep mine for a bigger model.

## How I measured

- **One client, one text.** Prompts of about 2,000 tokens, 512 tokens out, temperature 1.0 and top_p 0.95 as NVIDIA recommends. Every request starts with its own random line, so no cache can
  answer. Two rounds, the median is shown. I measured one PRO 6000 twice, hours apart: 368 and 380 tok/s for one request, 2,241 and 2,286 for 32. The table shows the later run.
- **Speed, two ways.** For one request the table gives the writing speed after the first token: 380 tok/s on one PRO 6000, where the whole request including its first token comes to 366. For 8 and 32 requests it gives all tokens written, divided by the whole run.
- **The same engine everywhere:** a vLLM nightly with a few open pull requests. The original ran with the expert kernel from NVIDIA's model card.
- **Accuracy:** temperature 0, thinking on, the same questions for every version. Answers that ran into the length limit of 16,384 tokens count as wrong: 14 for the original and 13 for mine on GSM8K, 430 and 411 on
  MMLU-Pro. That is why the MMLU-Pro scores look low. Of the answers that finished, 83.7% and 82.7% were right.
- **Power:** the single PRO 6000 is a Workstation Edition that I keep at 400 of its 600 W. The two-card rows add a Max-Q Edition at its 300 W. The RTX 5090 ran at 425 of its 575 W.
- **Heat:** four Sparks reading 104,000-token contexts non-stop reached 92 °C on one chip, and my guard stopped the test. Long agent runs on a single Spark reached 89 °C. The speed tests in the table stayed below 80.
- **Not tested:** the full window of one million tokens. The longest prompt was 242,000.
