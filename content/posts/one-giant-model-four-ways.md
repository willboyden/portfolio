---
# Measured in my lab on 2026-12-18 and 2026-12-19 (source: my private lab notes).
# Host names, addresses, ports and file paths are left out on purpose.
title: "One 475 GB model, four ways: one card, two cards, four DGX Sparks, or all of it"
slug: one-giant-model-four-ways
summary: >-
  DeepSeek-V4.1-Flash-1214 runs on a single 96 GB card at 28.1 tok/s, with most of its experts in system memory and on an
  NVMe drive. Two cards reach 66.2. I measured both against four DGX Sparks, and against the cards and the Sparks together.
tags: [deepseek, moe, vllm, nvme, rtx-pro-6000, dgx-spark, speculative-decoding, local-inference, performance, benchmarking]
date: 2026-12-19
keyMetric: "475 GB model on one 96 GB card, writing code = 28.1 tok/s"
series: AI engineering notes
relatedPosts: [deepseek-v41-flash-1214-four-sparks, hot-experts-on-the-fast-cards, one-model-across-five-machines]
---

DeepSeek-V4.1-Flash-1214 is a 475 GB download. An RTX PRO 6000 holds 96 GB. I wanted to know whether one such card can serve it
at a speed I would use, what stops it from going faster, and how that compares with the bigger setups I already run. So I measured
the same model, with DeepSeek's own weights, on four setups.

## Results in short

| | one RTX PRO 6000 | two RTX PRO 6000 | four DGX Sparks | two cards + four Sparks |
| --- | --- | --- | --- | --- |
| code, one request | **28.1 tok/s** | **66.2** | **111.5** | **157.6** |
| prose, one request | 20.0 tok/s | 42.0 | 60.2 | 65.3 |
| eight requests at once, total | 20.2 tok/s | 54.3 | 143.3 | 334.2 |
| a new prompt of 29K tokens, to the first token | 11.9 s | 5.3 s | 5.3 s | 4.5 s |
| one coding agent, seconds per task | 54.0 s | 22.6 s | 13.0 s | 8.1 s |
| four coding agents at once, seconds per task | 142.4 s | 62.5 s | 31.4 s | 20.9 s |

![Tokens per second for one request on the four setups. Code: one card 28.1, two cards 66.2, four Sparks 111.5, two cards and four Sparks 157.6. Prose: 20.0, 42.0, 60.2 and 65.3](/posts/one-giant-model-four-ways/writing.svg)

The single card does run it, at a speed I would accept for one person. A second card more than doubles that, because it brings its own connection
to the computer, and that connection is what the first card was waiting for. The four Sparks on their own write faster than the two cards, and read
long prompts equally fast. Everything together is the fastest, and its lead over the Sparks grows with the load: 1.4 times for one request writing code, 2.3 times
for eight requests, 2.6 times with 64 agents.

## How one card serves a model five times its size

The model is a mixture of experts: 40 layers with 384 experts each, 15,360 in all, 19 MB apiece. A token uses six experts per
layer. The other 378 do nothing for it. And the next token often wants the same experts again.

So the experts live in three places, and move:

- **The card** holds 72 slots per layer, 2,880 experts, plus everything that is not an expert.
- **System memory** holds about 6,700 more, in 118 GiB of pinned memory. One of them reaches the card in 0.34 ms.
- **The NVMe drives** hold all of them. From there one takes 1.4 to 1.8 ms.

When a layer needs an expert that is not on the card, it is loaded into the slot that has been unused the longest. The one that
leaves goes back to system memory. Every expert a token asks for is computed, with its original weights. Nothing is skipped or
approximated, and the accuracy check below agrees.

It is an addition of my own to vLLM, a few hundred lines. The idea of loading experts on demand is not mine: llama.cpp and
several research projects do it in their own ways.

### What made it faster

One request writing code, stage by stage (one run each, so read differences under 10% as equal):

| Stage | tok/s |
| --- | --- |
| almost everything from one drive, 12 GiB in system memory | 9.1 |
| 90 GiB in system memory | 17.1 |
| 120 GiB, more slots on the card, and copies in both directions at once | 22.9 |
| a second drive, and decode steps as captured GPU graphs | 27.6 |

- **System memory helped most.** A step with five drafted tokens touches about 1,000 different experts. With only the card and the
  drive, a replay of recorded traffic had to fetch 375 of them from the drive per step. With 96 GiB of memory between them it was 70 to 80.
- **PCIe carries both directions at once.** At first, the experts leaving the card waited in the same queue as those arriving.
- **The engine's own Python took 86 to 104 ms of a 190 ms step.** The host has to look at every layer to see what is missing, so a step
  could not be one captured graph. It is now a chain of 40, with a short host step between them. That left 8 to 11 ms.
- **Drafts cost more here.** On one card, each extra drafted token adds about 20 ms to a step, because it brings experts of its own.
  The engine now checks only the drafts that are likely to be kept. Prose went from 15.7 to 18.1 tok/s.

### What I expected to help, and did not

**Reading ahead.** I used each next layer's router one layer early to guess which experts it would want, and started those reads sooner.
With a few guesses per layer, 84% of the early reads were used, and the speed changed by 2 to 4%, which is within the noise. With more guesses nearly every
expert was there in time, and code got 20% *slower*. The wrong guesses kept the drives busy, and pushed useful experts out of memory.

**A cleverer rule for what stays on the card.** In a replay, simple least-recently-used was as good as the variants I tried. Even a rule that
knows the future would only have saved about 45% of the loads.

**GPUDirect Storage.** This was my first idea: let the drive write straight into the card. I have not tested it, because it needs a
driver setting and a reboot. But the measurements say what it could give. The drives already deliver 10.6 to 13.2 GB/s through system memory,
of the 14.8 GB/s they can do, and a step waits for them during 16 to 33 of its 70 to 130 ms. I estimate 3 to 8%. The limit is the card's PCIe
link, and GPUDirect goes through that too.

## Two cards: more than twice as fast

With two cards, each one owns half of the experts. It has its own slots, its own share of system memory, and its own PCIe link.
Together they hold 6,720 experts, 44% of the model. With system memory behind them, almost nothing is left for the drives: about
five experts per step.

An extra drafted token now costs 7.7 ms instead of 20. Code goes from 28.1 to 66.2 tok/s, and the 29K-token prompt is
read in 5.3 s, the same as on the four Sparks.

## Adding the four Sparks

The combined setup works the other way round. Experts do not travel at all. The two cards keep the 5,486 most-read ones, and the Sparks keep
a quarter of each of the others in their own memory. For every layer, the cards send the Sparks the rows to compute, about 10 KB per
token, and get partial results back. Sending a question is far cheaper than fetching a 19 MB expert. I described that engine in
[the post on hot experts](/writing/hot-experts-on-the-fast-cards).

The Sparks on their own run the model as one SGLang engine: every box holds a quarter of every expert, as in
[the post on tuning them](/writing/deepseek-v41-flash-1214-four-sparks).

![Seconds for one coding-agent task on the four setups. One agent: one card 54.0, two cards 22.6, four Sparks 13.0, two cards and four Sparks 8.1. Four agents at once: 142.4, 62.5, 31.4 and 20.9](/posts/one-giant-model-four-ways/agent-task.svg)

## Several requests at once

| total tok/s | one card | two cards | four Sparks | two cards + four Sparks |
| --- | --- | --- | --- | --- |
| 1 request | 16.1 | 35.9 | 66.6 | 93.5 |
| 4 requests | 19.7 | 43.7 | 117.2 | 206.2 |
| 8 requests | 20.2 | 54.3 | 143.3 | 334.2 |

These are short answers of 160 tokens, code and prose mixed, with thinking on. Each number includes the wait for the first token, so they are lower
than the single-request speeds above.

One card barely gains from more requests: each brings its own experts, and the PCIe link is already full. It is a setup for one person.

## A crowd of agents

What the biggest setup is really good at shows only with many agents. Here all of them work on one code base of 38K tokens, as a team would, and start one second apart.
All tokens per second, together:

| agents at once | four Sparks | two cards + four Sparks | seconds per task (Sparks) | seconds per task (cards + Sparks) |
| --- | --- | --- | --- | --- |
| 32 | 213 | 465 | 93.9 s | 37.3 s |
| 64 | 223 | 575 | 172.6 s | 52.3 s |
| 128 | 229 | 725 | 335.6 s | 70.4 s |

The Sparks' lane takes 16 requests at a time, which is how I run it, so from 32 agents on the others wait in line, and its total barely moves.
The combined setup takes up to 128. With 128 agents it wrote 725 tok/s in total, and all 256 tasks passed. In its run with 64, one of 128 tasks failed: that agent had fixed the
bug and kept improving its code until it ran out of turns. The hottest Spark reached 83 °C.

## Does it still give the same answers?

I compared 200 short greedy answers with those of my reference engine for this model (the cards-and-Sparks one), which had been run twice to measure its own noise.
The number is the mean difference in log-probability of the most likely next token.

| | mean difference, nats | same first token |
| --- | --- | --- |
| one card against the reference | 0.0444 | 92.5% |
| two cards against the reference | 0.0443 | 93.5% |
| the reference against itself | 0.0445 | 94.5% |

None of the 200 texts took a turn that the reference was sure was wrong. In the prompt tests, the lane also found the right line in lists of 6.6K and 29K tokens
every time. This is a narrow check. It shows that the weights arrive intact and the right experts run. It is not a full quality evaluation.

## Does this wear out the drive?

It reads a lot: 17.5 TB from the main drive in a few hours of testing. But reading wears flash very little compared with writing, and this setup
only reads. It wrote 0.8 TB once, to a drive rated for 4,800 TB. Two other drives in the same machine have each read about 900 TB and report 0% and 1% of
their life used.

## Which one I would use

- **One card** is enough to try a model of this size, or to let it work on something while you do something else. An agent's first answer on a new repository takes about
  18 seconds, and it is for one person at a time.
- **Two cards** make it a tool I would use. One request writes faster than I read, and long prompts are read as fast as on the Sparks.
- **Four Sparks** are my everyday setup for this model, and stay it. They are faster than the two cards, and they leave the cards free for other models.
- **Everything together** is for days with several agents at once. It also occupies everything.

If you have one big card and a lot of system memory, the model that "does not fit" may be worth a try. Buy memory before a faster drive.

## How I measured

- **The same script on every setup.** One request: three runs of 300 tokens, thinking off, temperature 0, median shown. Several
  requests: 60 seconds each. Prompts: two per size. Every prompt started with its own random line, so no cache could answer for it.
- **Agents.** Each one gets a repository of its own, about 38K tokens, with three tools. It reads a module, fixes it and runs the tests, with thinking on. Two rounds
  per agent, and the median round is shown. That is only two tasks for one agent, so treat small differences as equal. With one and four
  agents every task passed on every setup.
- **One start per setup.** Two starts of the same setup can differ by up to 10%.
- **The engines differ.** The cards run vLLM with my additions, and the Sparks run SGLang with a community recipe. This compares setups as I
  would use them, not engines.
- **Power.** One card is a Max-Q at 300 W. The other is a Workstation Edition that I keep at 400 of its 600 W. The single-card numbers are from the Max-Q.
- **Memory.** The single card needs about 150 GiB of free system memory beside it. With less, it falls back towards the first rows of the table above.
