---
# Every number below was measured in my lab on 2026-12-05 (source: my private lab notes).
# Host names, addresses, ports and file paths are left out on purpose.
title: "One DGX Spark or four? Splitting a model that already fits"
slug: qwen4-one-spark-or-four
summary: >-
  Qwen4-35B-A3B fits on one DGX Spark. I ran it as one engine split across four of them anyway, over 200 GbE.
  One stream went from 58 to 86 tokens a second and the KV cache grew from 2.2 million to 11.5 million tokens,
  but four times the hardware bought about 1.5 to 1.7 times the speed. Here is what the split is good for, what
  it is not, and what four separate engines would do with the same boxes.
tags: [dgx-spark, gb10, tensor-parallel, sglang, qwen4, roce, moe, local-inference]
date: 2026-12-05
keyMetric: "Qwen4-35B-A3B, one stream: 1 Spark → 4 Sparks = 58 → 86 tok/s"
series: AI engineering notes
---

Splitting a model across machines is usually something you do because you have to: the model does not fit on one.
[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) does fit. In the build I
[wrote about earlier](https://willboyden.github.io/portfolio/writing/qwen4-faster-build-three-gpus/) it takes 44 GB
on a DGX Spark, which has 128 GB of unified memory, and runs at 55 to 58 tokens a second.

I have four Sparks on a 200 GbE switch. So the question was not "can I run it" but "is it worth tying four boxes
together for a model one of them already serves". I measured both, the same evening, with the same checkpoint and the
same flags.

| Measure | One Spark | Four Sparks, one engine |
|:--|--:|--:|
| One stream, code | 57.9 tok/s | 85.6 tok/s |
| One stream, prose | 55.9 tok/s | 86.9 tok/s |
| 4 requests at once, total | 122–126 tok/s | 205–208 tok/s |
| 8 requests at once, total | 167–169 tok/s | 289–292 tok/s |
| 16 requests at once, total | 207–211 tok/s | 365–368 tok/s |
| First token, 7.3K-token prompt | 1.8 s | 1.25 s |
| Model weights in memory, per box | 44.1 GB | 13.3 GB |
| KV cache | 2.2M tokens | 11.5M tokens |
| Linear-attention state slots | 277 | 2,564 |

## The setup

One Spark: [SGLang](https://github.com/sgl-project/sglang) with its Qwen4 image, tensor-parallel 1, memory fraction
0.65, the model's built-in draft head at one step, and my
[NVFP4 + FP8 build](https://huggingface.co/willyb23/Qwen4-35B-A3B-NVFP4-FP8-Dense) of the model.

Four Sparks: the same image, checkpoint and flags, plus `--tp 4 --nnodes 4 --node-rank <0..3>
--dist-init-addr <NODE0_IP>:<PORT>` on each box. Tensor parallelism splits every layer's weights four ways, so each
box computes a quarter of each layer and they exchange partial results many times per token. That exchange runs over
NCCL on RoCE (RDMA over the Ethernet fabric), using both halves of each box's ConnectX-7 port. The API listens on the
first box only.

The first box in the group ran a little hotter than the rest (up to 63 °C against 59–61 °C) and drew
the most power. Nothing came near a thermal limit.

## What the split bought

**A faster single stream.** 86 tokens a second against 58 is a 1.5× gain for one user. A long prompt also starts
sooner: a 61K-token prompt produced its first token after 9.3 seconds and then ran at 81 tokens a second; on one box
it was 13.1 seconds and 54.

**A much larger cache.** This surprised me more than the speed. On one box the n-gram embedding table and the
weights take 44 GB, and at a memory fraction of 0.65 the engine has room for a KV cache of 2.2 million tokens. Split
four ways, each box holds 13.3 GB of weights, and the same fraction leaves room for 11.5 million tokens and nine
times as many linear-attention state slots. For agents that keep long contexts alive between turns, cache size is
what decides how many of them can work at once before the engine starts evicting and re-reading prompts.

## What it did not buy

**Proportional speed.** Four times the hardware gave 1.5× for one stream and 1.7× at 8 to 16 parallel requests.
During the run the three follower boxes drew 12 to 21 watts on the GPU, against 32 to 36 watts for a single box
running the whole model. They spent most of each step waiting for the others, not computing.

**More total throughput than four separate engines.** The alternative use of the same four boxes is one engine on
each. I did not run that as one test, but it follows from the single-box numbers, because the boxes do not share
anything: four engines with four requests each would deliver about four times 122–126, close to 490 tokens a second
in total across 16 requests. One split engine delivered 365–368 at 16. Each of those 16 streams would also run at
about 39 tokens a second instead of 32.

## Which one to use

| If you want | Use |
|:--|:--|
| The fastest answer for one person | One engine across four boxes: 86 tok/s |
| The most total tokens for many independent requests | Four engines, one per box |
| Many agents with long contexts kept in cache | One engine across four boxes: 11.5M cached tokens in one pool |
| The boxes free for other work | One engine on one box, at 58 tok/s |

There is also a cost that a table does not show. One engine across four machines is one thing to start, but four
things that can fail, and when any rank dies the engine is down. Four separate engines fail one at a time.

## How I measured

Both runs used the same script from inside the engine's container: a 7.3K-token prompt (one coding prompt, one prose
prompt), 1,024 output tokens, streamed, thinking on, sampling as on the Qwen4 model card. "One stream" is the decode
speed between the first and the last token, the mean of three requests after a warm-up; "N requests at once" is all
output tokens divided by the wall time of N parallel requests. Each column is one engine start. The four-box run came
first and the one-box run followed immediately on one of the same boxes. Two starts of the same one-box setup differ
by a few percent on these machines (55 to 58 tokens a second across the day), so read differences under 10% as
nothing; the gaps in the table are far larger than that. The weight, cache and slot figures are the engine's own
startup log lines, and the power and temperature figures are `nvidia-smi` readings taken between test steps. The
61K-prompt rows are one request each in the same two runs.

## Notes for anyone repeating it

- Bind the API to a private address. The traffic between the ranks is not authenticated, so the network between the
  boxes must be private too.
- Every box needs the engine image and read access to the same checkpoint. Loading a large image onto three more
  boxes took longer than the benchmark.
- The memory fraction applies per box. With a quarter of the weights on each, the same fraction turns into a far
  larger cache; lower it if you want the memory back for something else.
- I did not tune the split. The draft length, the kernel choices and the network settings are the ones that were
  best on a single box and on my other four-box engines. There may be more speed in it.

The single-box flags are on the
[recipe page](https://willboyden.github.io/portfolio/ai-engineering/local-recipes/qwen4-35b-a3b-nvfp4-fp8-one-gpu/).
