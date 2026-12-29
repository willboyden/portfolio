---
# Measured in my lab on 2026-12-24, the speeds again on 2026-12-29 (source: my private lab notes). NVIDIA's own figures are from its model card and marked as such.
# Host names, addresses, ports and file paths are left out on purpose.
title: "Dory 2.0 on an RTX 5090: the second loop is worth it"
slug: dory-2-loops-rtx-5090
summary: >-
  NVIDIA's Dory 2.0 is a 4B model that can run the middle of its network one to four times for every token, and each request picks how often. On one RTX 5090
  a second loop got 216 of 300 exam questions right instead of 192, in almost the same time. And one drafted token instead of the model card's three made
  16 requests at once 30 to 50% faster. Since 29 December it writes about 50% faster still, because its small matrices now run in 16 bits.
tags: [nemotron, dory, looped-transformer, reasoning, speculative-decoding, nvfp4, quantization, vllm, rtx-5090, local-inference, benchmarking]
date: 2026-12-24
keyMetric: "Right answers of 300, one loop → two loops = 192 → 216"
series: AI engineering notes
relatedProject: nemo-console
relatedPosts: [cascade-3-nvfp4-five-setups, building-nemo-console]
---

NVIDIA released [Dory 2.0](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-NVFP4) on 22 December 2026. It is a small model, 4B parameters, with one unusual idea: the middle part of its
network can run more than once for every token. NVIDIA calls these passes loops, and each request picks one to four of them. So the same 3.5 GB file can answer quickly or think harder.

I put it on one RTX 5090, asked it the same questions at every loop count, and gave it a page in my console.

**Update, 29 December 2026:** it now writes about 50% faster: 164 tokens per second at four loops instead of 105, and 272 at one instead of 181. [How that works](#small-matrices-in-16-bits) is a section of its own below. The speeds in the first table are the new ones. Where the text still uses a speed from before, it says so.

## Results in short

NVIDIA's 4-bit version in the settings I ended up with, the same 300 exam questions in every column:

| | 1 loop | 2 loops | 3 loops | 4 loops |
| --- | --- | --- | --- | --- |
| Right answers, of 300 | 192 | 216 | 224 | 226 |
| Tokens per answer | 6,672 | 5,674 | 5,128 | 4,924 |
| Time per answer, 16 at once, before the update | 56 s | 59 s | 63 s | 70 s |
| Tokens per second, one request | 272 | 227 | 189 | 164 |
| Tokens per second, 16 requests | 3,352 | 2,717 | 2,297 | 2,001 |

![Three bar charts by loop count. Right answers, of 300: 1 loop 192, 2 loops 216, 3 loops 224, 4 loops 226. Tokens per answer: 1 loop 6,672, 2 loops 5,674, 3 loops 5,128, 4 loops 4,924. Seconds per answer: 1 loop 56 s, 2 loops 59 s, 3 loops 63 s, 4 loops 70 s.](/posts/dory-2-loops-rtx-5090/loops.svg)

- **The second loop is worth it.** It got 216 of the 300 questions right, one loop 192. That cost only 3 seconds more per answer, 59 instead of 56, because the answers got shorter. An earlier run of the same questions showed the same gap: 221 against 197.
- **Loops three and four add a little.** Over all runs of the 4-bit version, 1,200 answers each, four loops got 895 right and two loops 871. That is two points more, for about a fifth more time.
- **One draft instead of three.** The model writes ahead and checks itself, three tokens at a time in the model card's command. With one token 16 requests at once ran 30 to 50% faster, and a single request about as fast or faster. An exam answer came a fifth to a third sooner.
- **The 4-bit version keeps up.** On 600 further questions at four loops it got 448 right, NVIDIA's full version 447.
- **As a coding agent it needs the loops most.** A small bug fix with tools took 56 seconds at one loop, 23 at two and 22 at four, and one loop failed 4 of 15 runs.

For scale: of the same 300 questions, Cascade-3, NVIDIA's 30B coding model, got 215 in my runs, and Mistral 5 Nano, a 95B model, got 253, each at its own settings.

The answers and their times are from the first version, 24 December. In the faster one I ran the questions again at four loops only: an answer now takes 53 seconds instead of 70.

## What a loop costs

Only the middle of the network loops: 24 of its 52 layers. The 14 before and the 14 after them run once. So a token passes through 52 layers at one loop and through 124 at four. That is 2.4 times the work, and without any drafting it took 2.4 times as long:
before the update, one request wrote 218 tokens per second at one loop and 90 at four.

Two things win most of that back. The answers get shorter: on my exam questions by 15% at two loops and by 26% at four. NVIDIA reports the same for its own benchmarks, 34, 42 and 44% fewer tokens at two, three and four loops. And the model can draft for itself.

## One draft, not three

Dory writes a few tokens ahead at one loop, which is cheap, and then checks them all in one pass at the full number of loops. NVIDIA's command drafts three tokens. At the temperature NVIDIA recommends, 1.0, about three of four first guesses are kept, and later ones less often. So I measured no drafts, one, two and three (all before the update):

| Tokens per second | one request, 2 loops | one request, 4 loops | 16 requests, 2 loops | 16 requests, 4 loops |
| --- | --- | --- | --- | --- |
| no drafts | **148** | 90 | **2,032** | 1,245 |
| **one draft** | 146 | 105 | 1,863 | **1,353** |
| two drafts | 146 | **114** | 1,409 | 1,116 |
| three drafts, as in the model card | 137 | 108 | 1,309 | 1,045 |

One draft is the best all-round setting, and it is what I run. There are two exceptions. At one loop a draft costs as much as the real thing, so a server that only ever uses one loop should not draft at all: 218 tokens per second instead of 181. And code is easier to guess than prose:
a single coding agent at four loops wrote 120 tokens per second with three drafts and 103 with one. With four agents at once that shrank to 80 against 76.

After the update I measured one, two and three drafts again. One is still the best all-round setting: 2,634 tokens per second for 16 requests at two loops, against 2,288 with two drafts and 2,026 with three.

## Small matrices in 16 bits

The 4-bit version stores most of its matrices in 4 or 8 bits, and vLLM's code for Dory runs every one of them with the same kernel, Marlin. I looked at where the time goes and found about 80% of the GPU's work in that kernel, in close to a thousand separate calls per step. Many of them were for tiny matrices. A call costs 9 to 27 microseconds there, even for a small matrix. The same values in 16 bits (BF16) take 2.5 to 4.

So I changed what happens when the model loads:

- **Small matrices are unpacked to BF16.** The big ones stay packed on Marlin, which is faster for them.
- **Matrices that read the same input are joined into one.** A linear-attention layer had six calls and now has three.

| Tokens per second | 1 loop | 2 loops | 3 loops | 4 loops |
| --- | --- | --- | --- | --- |
| One request, before | 181 | 146 | 121 | 105 |
| **One request, now** | **272** | **227** | **189** | **164** |
| 16 requests, before | 2,341 | 1,863 | 1,557 | 1,353 |
| **16 requests, now** | **3,352** | **2,717** | **2,297** | **2,001** |

It costs 0.3 GB of memory. Unpacking keeps the numbers almost exactly as they were, so the answers should not get worse, and I checked: on the same 300 questions at four loops the new form got 221 right and the old one 226. A gap that small is within chance (p = 0.33), though 300 questions cannot rule out a loss of up to four points.

Reading a long prompt is as fast as before. The gain is in writing.

## The 4-bit version

NVIDIA offers Dory 2.0 in full size (BF16, 8.2 GB) and in 4 bits (NVFP4, 3.5 GB). Its model card does not say what the 4 bits cost in accuracy, so I gave both versions the same questions:

| Right answers | full version | 4-bit version | p |
| --- | --- | --- | --- |
| 300 questions, 1 loop | 203 | 197 | 0.39 |
| 300 questions, 2 loops | 219 | 221 | 0.86 |
| 300 questions, 4 loops | 233 | 221 | 0.012 |
| **600 other questions, 4 loops** | **447** | **448** | **1.00** |

The third row looked like a real loss. So I asked both versions 600 other questions at four loops, and decided before I saw a result that only those would count. They came out level. What my questions cannot rule out is a loss of two to three points.

I run the 4-bit version. Alone it is a little faster than the full one, and it leaves room for a window of 235,520 tokens.

## How many loops to use

It is one field in the request:

```json
{
  "model": "dory-2.0-4b",
  "messages": [{ "role": "user", "content": "..." }],
  "vllm_xargs": { "num_loops": 2 }
}
```

- **Two loops** for most things. NVIDIA suggests it as the starting point too.
- **Four loops** for coding agents, and when a right answer is worth a little more time. NVIDIA's own agent tests gain more from them than my exam questions do: 65.5% of SWE-bench Verified, against 61.5% at two loops and 47.1% at one.
- **One loop** only for short and easy requests. It writes fastest and starts after 21 milliseconds, but on the exam questions it wrote so much more that an answer took about as long as at two loops.
- **A limit for the thinking**, if you ask it hard questions: `"thinking_token_budget": 12288` in the request. At four loops 26 of 300 answers had run into my limit of 16,384 tokens. With the budget none did, 225 were right instead of 221, which is within chance, and an answer came after 47 seconds instead of 53.
- On easy questions it hardly matters how many loops you take. Of 300 school maths problems (GSM8K) one loop got 284 right and four loops 291.

## As a coding agent

I also gave it a small coding job with tools: 38,000 tokens of a made-up project in its context, and one bug to find, fix and test, thinking on. The bug is the same in every run and the tools are simulated, so this shows how it works as an agent, not how hard a bug it can solve. One agent did the job 3 times, then four agents at once did it 12 times.

| | 1 loop | 2 loops | 4 loops |
| --- | --- | --- | --- |
| Runs that fixed the bug, of 15 | 11 | 14 | **15** |
| Time per run, one agent | 56 s | 23 s | **22 s** |
| Time per run, four at once | 82 s | 41 s | **36 s** |
| Tokens per run | 9,300 | 2,900 | 2,200 |

One loop writes faster and still needs more than twice as long, because it writes three to four times as much. It also failed 4 of 15 runs, where four loops failed 1 of 60 over all my draft settings. That is why my server uses four loops when a request does not say.

This table is from before the update. At four loops the faster version fixed the bug in 15 of 15 runs too, in 20 seconds for one agent and 30 for four at once.

## Running it

vLLM's support for Dory 2.0 is [still in review](https://github.com/vllm-project/vllm/pull/69214). I put the changes from the branch that NVIDIA's model card names on top of an official nightly. Besides the drafts, three settings mattered:

- **The attention kernel.** The model card uses FlashAttention. On my card FlashInfer was about twice as fast: 176 instead of 93 tokens per second for one request (full version, one loop, temperature 0), and far more drafts were kept. I do not know why, and it may be my setup, so try both.
- **One cache per loop.** The model can also keep a single cache for all loops, which saves memory. By NVIDIA's figures that costs 1.4 points on average at four loops, and 5.7 on long documents, so I kept one per loop.
- **The window.** With one cache per loop, 235,520 tokens fit on the card. A prompt of 229,000 tokens takes about 68 seconds to read, and Dory found three of three single lines in it. (This post first said 48.5 seconds. I could not repeat that, in the old version or the new one.)

## A page for it

I added Dory 2.0 to [Nemo Console](/projects/nemo-console), my local control page for NVIDIA's AI tools. The page starts and stops the model and shows what I measured. Its Loops tab sends one prompt at several loop counts, one after the other, and puts the
answers side by side with their time and tokens. It is not in a release yet.

![The Loops tab: one counting question sent at one, two and four loops. All three answers say 54. Time 25.83, 31.17 and 53.91 seconds, tokens 5,062, 4,891 and 6,059.](/posts/dory-2-loops-rtx-5090/loops-tab.png)

Here all three loop counts found the right number, and one loop was the quickest. A single prompt says little about a model, which is why the tables above rest on hundreds.

## How I measured

- **Questions:** from MMLU-Pro, a set of exam questions with up to ten options, always the same ones for the rows I compare. Thinking on, temperature 1.0 and top_p 0.95 as NVIDIA recommends, 16 questions at a time.
- **Runs:** The answers in the first table are one run with one draft, from before the update; its speeds are from 29 December. The comparison of the two versions comes from earlier runs with three drafts, which by design change the speed and not the answers. The first of them used the same 300 questions and got 197, 221, 223 and 221 right at one to four loops.
- **Cut answers:** an answer that reached 16,384 tokens was cut and counts as wrong. In the first table that happened 42, 29, 23 and 18 times at one to four loops, and 26 times at four loops in the faster version.
- **p** is the exact McNemar test on the questions that only one side got right. Four loops against two: p = 0.12 on the 900 questions I had planned for it. The final run repeats 300 of them; with it, and every question counted once, a sign-flip test gives 0.02.
- **Speed:** the middle of twelve answers of 600 tokens, one after another; for 16 requests all tokens divided by the time. Temperature 1.0.
- **The card:** an RTX 5090 held at 425 of its 575 W. It stayed below 60 °C.
