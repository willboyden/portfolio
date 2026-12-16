---
# Measured in my lab on 2026-12-16 unless the text gives another date (source: my private lab notes).
# Host names, addresses, ports and file paths are left out on purpose.
title: "DeepSeek-V4.1-Flash-1214 on four DGX Sparks, tuned for coding agents"
slug: deepseek-v41-flash-1214-four-sparks
summary: >-
  On four DGX Sparks, DeepSeek 1214 writes code at 115.5 tok/s for one request, up from 77.5. Two fixes mattered more
  to agents: idle long contexts stay cached far longer, tool arguments keep their whitespace.
tags: [deepseek, sglang, speculative-decoding, dgx-spark, gb10, local-inference, performance]
date: 2026-12-16
keyMetric: "DeepSeek-V4.1-Flash-1214, one request on four DGX Sparks, decode tok/s = 77.5 → 115.5"
series: AI engineering notes
relatedPosts: [dgx-spark-busy-polling-heat, one-model-across-five-machines, hot-experts-on-the-fast-cards]
---

DeepSeek released V4.1-Flash-1214, and I am moving everything in my lab from 1017 to it. Most of the time it will
run on four DGX Sparks alone: GB10 boxes with 128 GB each, joined at 200 Gb/s through a switch, serving DeepSeek's own weights
(510 GB) as one SGLang engine at tensor-parallel 4. I use it mainly for agentic coding, with thinking on, long
contexts cached between turns, and tool calls in parallel. So the numbers that matter here come from agent loops.

Since October the engine on the Sparks had run the base profile of MiaAI-Lab's
[recipe for DeepSeek-V4.1-Flash on DGX Sparks](https://github.com/MiaAI-Lab/DeepSeek-v4.1-Flash-DGX-Sparks). The
recipe's faster options were in my image the whole time, switched off. This post is what turning them on gave, and
two problems I measured on the way that matter more to an agent than speed.

## Results in short

| Four DGX Sparks, DeepSeek-V4.1-Flash-1214 | before: October settings | after: what runs now |
| --- | --- | --- |
| one agent, seconds per task (two runs) | 16.3 / 14.1 s | **11.9 / 10.0 s** |
| four agents at once, seconds per task | 26.5 / 25.2 s | **20.1 / 18.3 s** |
| eight agents at once, seconds per task | 43.2 / 42.6 s | **35.9 / 33.0 s** |
| one request on a coding prompt, decode | 77.5 tok/s (56.6 ms a step) | **115.5 tok/s** (39.6 ms a step) |
| a returning 63K-token context, to its first token | 12.2–12.7 s, read again (see below) | **0.8–1.4 s**, from cache |
| parallel tool-call test | 36 of 48 right | **48 of 48** right |
| engine start | 941 s | 330 s |
| GSM8K, paired, of 499 questions | 485 right | 484 right (p = 1.0) |
| questions about single lines of long lists | 0 of 192 wrong | 0 of 192 wrong |

The returning-context "before" was measured with the speed options already on and the engine's default cache setting.
October's settings had the same default, so I expect the same there; I did not rerun it on them. The weak point is
heat: a long burst of new prompts took the hottest box to 92 °C.

Speed was the expected part. Two other results matter more for coding agents, and my usual benchmark showed neither.

## Long contexts that took turns lost their cache

When an agent comes back after a pause, its context should come from the prefix cache, and only its new turn should
be read. On this engine that failed once several long contexts took turns.

The cause is in how the cache serves this model's sliding-window layers. To continue a cached prompt, the engine needs
the last window of that prompt for those layers still in memory. SGLang sizes room for these "tails" when it starts: by
default four per request slot, 64 here. As far as I can tell from the code and these runs, a long prompt read in chunks
uses several of them; exactly how many, I did not pin down. Once enough other text had been read, the idle contexts'
tails were gone, and the engine read the whole context again.

The recipe's own notes warn about this for sessions near 1M tokens, and its users report a fix
(`--swa-full-tokens-ratio 0.065`, issues #27 and #43 there). It reached my setup at 63K.

I tested it with 63K-token contexts that take turns, each asked a new question when it comes back:

- With 64 tails, eight such contexts: every return was read again from the start, 12.2 to 12.7 s to the first token.
- With 384 tails, sixteen contexts, 1.0M tokens in all: all 16 came back from cache (62,464 of 62,662 tokens), 0.8 to
  1.4 s to the first token. A trial with 256 tails and bigger prefill chunks did the same.

![Seconds to the first token for a returning 63K-token context. With 64 prefix tails, the engine's default, every return of eight contexts was read again from the start: 12.2 to 12.7 seconds. With 384 tails every return of sixteen contexts, 1.0M tokens in all, came from cache: 0.8 to 1.4 seconds](/posts/deepseek-v41-flash-1214-four-sparks/returning-context.svg)

My usual test, eight agents with 38K-token repositories, had a prefix hit rate of 91% before and after. It was too
small to run the pool dry. Larger contexts taking turns showed the problem at once.

I used another SGLang setting, `--swa-prefix-tails`, which names the number of tails directly. With 384, all sixteen
contexts stayed; I did not measure where 384 runs out. Each tail costs about 9.5 MB per box, taken from the room for
cached contexts.

## A tool-call parser that trimmed whitespace

1214's model card says it uses parallel tool calls much more, so I wrote a test for parallel tool calls. The same
weights passed it 48 of 48 on vLLM. On SGLang they passed 36 of 48, and all 12 failures were the same case: a call
whose argument carries the contents of a file.

The version of SGLang in my image trimmed leading and trailing whitespace from every text argument in DeepSeek's
tool-call format. A file the agent wrote lost its last newline. An edit lost its indentation. It is a plain correctness
bug, and it had been on my setup since October.

I patched my image so that text arguments pass through exactly as the model wrote them, and the final setting passed 48
of 48. While checking this post I saw that SGLang had fixed the same thing two days earlier
([pull request 53065](https://github.com/sgl-project/sglang/pull/53065)), so a newer version does not need a patch. A
speed benchmark never looks at these bytes, and a coding agent depends on every one of them.

## The speed steps

The options in this section are the work of others: MiaAI-Lab's public recipe and the four-Spark profile knapcio
contributed to it; b12x's mixture-of-experts kernels and its RoCEnante RDMA collectives (local-inference-lab); rhys101's
SGLang overlays, which send the collectives to RoCEnante and split prefill; and
[SGLang](https://github.com/sgl-project/sglang) itself. My part was turning them on, pinning one polling thread, the
tails setting, the parser patch, and measuring each step with agent loops.

One request (a coding prompt, thinking off, temperature 0), and the time from start to serving:

| Step | ms per decode step | decode | engine start |
| --- | --- | --- | --- |
| October settings (the recipe's base profile) | 56.6 ms | 77.5 tok/s | 941 s |
| + the recipe's production profile without its RDMA parts | 47.1 ms | 100.2 tok/s | 342 s |
| + one-shot RDMA collectives, polling thread on the efficient cores | 39.6 ms | 113.8 tok/s | 332 s |
| + 256 prefix tails, prefill chunk 8,192 (a trial; the chunk was not kept) | 39.4 ms | 115.5 tok/s | 332 s |
| final: the RDMA step + 384 prefix tails, chunk 4,096 | 39.6 ms | 115.5 tok/s | 330 s |

Each step checks several drafted tokens and keeps the ones the model agrees with, so tokens per second are well
above 1,000 divided by the milliseconds per step.

The agent loops, two runs per setting (a / b):

| Step | 1 agent, tok/s | 1 agent, s per task | 4 agents, s per task | 8 agents, s per task | 8 new 38K contexts at once, first read | hottest SoC in these runs |
| --- | --- | --- | --- | --- | --- | --- |
| October settings | 81.0 / 89.5 | 16.3 / 14.1 | 26.5 / 25.2 | 43.2 / 42.6 | 73.0 / 73.8 s | 89 °C |
| + production profile without RDMA | 97.7 / 99.7 | 10.3 / 11.1 | 21.0 / 23.5 | 34.2 / 32.8 | 56.7 / 57.1 s | 89 °C |
| + one-shot RDMA, pinned thread | 121.5 / 135.9 | 8.9 / 6.5 | 22.0 / 21.6 | 32.2 / 34.3 | 57.4 / 57.5 s | 89 °C |
| + 256 tails, chunk 8,192 (trial) | 120.7 / 130.0 | 8.9 / 8.5 | 20.2 / 21.2 | 32.0 / 32.7 | 54.1 / 52.3 s | 91 °C |
| final: 384 tails, chunk 4,096 | 127.3 / 127.4 | 11.9 / 10.0 | 20.1 / 18.3 | 35.9 / 33.0 | 57.3 / 57.4 s | 89 °C |

The last three rows write at about the same speed. Their seconds per task still differ, most of all for one agent,
because at temperature 1 an agent thinks for a different length each time and one agent's run is only three tasks.
Read the last three rows as equal.

![Milliseconds per decode step for one request on four DGX Sparks. October settings 56.6 ms (77.5 tok/s); with the recipe's production profile without its RDMA parts 47.1 ms (100.2 tok/s); with one-shot RDMA collectives and the polling thread on the efficient cores 39.6 ms (113.8 tok/s); the trial with 256 prefix tails and a prefill chunk of 8,192, 39.4 ms (115.5 tok/s); the final setting with 384 prefix tails and a chunk of 4,096, 39.6 ms (115.5 tok/s)](/posts/deepseek-v41-flash-1214-four-sparks/decode-step.svg)

**The recipe's production profile without its RDMA parts.** Every Spark holds a quarter of every expert, on b12x's newer
kernels, so no group of experts waits for another. Drafting for sampled requests stays inside the CUDA graph. Agents
send temperature 1, and a benchmark at temperature 0 never runs that path. A confidence head decides which drafts are
worth verifying. Prefill work is split over the four boxes, some weights are read from exact fp8 copies, and the lookups
in the model's n-gram tables run on a side stream. Loading reads only what each box needs, and the kernel tuning is kept
from one start to the next; the engine started in 342 s instead of 941. One request went from 56.6 to 47.1 ms a step, and
one agent's task from 16.3 / 14.1 s to 10.3 / 11.1 s.

**One-shot RDMA collectives, with the polling thread pinned.** Small all-reduces and all-gathers now go between the
boxes in one RDMA shot through RoCEnante, where NCCL carried them before. During each of them the next weights are
read into L2, and a few layers that every box used to compute in full are split over the four. One request went from
47.1 to 39.6 ms a step, and one agent wrote at 121.5 / 135.9 tok/s. At four and eight agents the two runs of this
step and of the one before overlap, so that part is not settled. Like the new kernels and the prefill split before it,
this step is not bit-identical to what it replaces; the recipe says so. The accuracy checks below found no difference.

**256 tails and a bigger prefill chunk, as a trial.** One request barely changed (39.4 ms). Eight new 38K contexts
were read in 54.1 / 52.3 s, against 57.4 / 57.5 s, and the hottest reading rose to 91 °C. The tails stayed, at 384 in
the end; the chunk went back to 4,096.

![Seconds per coding-agent task on four DGX Sparks, mean of two runs per setting. One agent: 15.2 s with the October settings, 10.95 s with the final settings. Four agents at once: 25.85 s and 19.2 s. Eight agents at once: 42.9 s and 34.45 s](/posts/deepseek-v41-flash-1214-four-sparks/agents.svg)

The chart compares the October settings with the final ones. Each bar is the mean of that setting's two runs; the runs
themselves are in brackets and in the table.

### Long prompts

One request at a time, on the final settings:

| new prompt | first token | the same prompt again, from cache |
| --- | --- | --- |
| 36.6K tokens | 7.0 s | 0.3 s |
| 73K tokens | 8.2 s | 0.3 s |
| 147K tokens | 15.4 s | 0.6 s |
| 293K tokens | 34.8 s | 0.8 s |
| 580K tokens | 84.8 s | 1.2 s |
| 764K tokens | 215.2 s | 1.6 s |

In October, on 1017 with the settings of that time, the engine took 8.5 s for 48.9K tokens, 20.0 s for 97.8K, 48.1 s
for 195K and 109.6 s for 391K, and a prompt of about 760K was stopped by my limit of 88 °C. This time the 764K
prompt finished, with the hottest sensor at 80 °C. The prompt sizes and the weights differ, so take that as a rough comparison.

## Heat

Steady load first. With 16 requests running for 10 minutes on the RDMA step, the hottest Spark peaked at 82 °C and
was at 76 °C at the end, at 269 tok/s. In October, on the old settings and 1017, 15 minutes of 16 requests settled at
83.9 °C, at 251 tok/s. The two runs differ in length and in weights, so read them as a rough comparison.

Bursts of new prompts are the problem. Eight new 38K-token contexts sent at once peak at 85 to 91 °C, which is
what a group of agents does when they all start a task at the same moment. Sixteen new 63K contexts read one after the
other, about three minutes of reading without a pause, took the hottest box to 92 °C. One of my boxes has switched
itself off at 92 to 94 °C before, so a large group of agents should not start all at once.

The one-shot RDMA collectives need a proxy thread that busy-polls. In October I found that spinning
threads on the fast cores of a GB10 heat the package far more than the same threads on its efficient cores. So this
thread sits on the ten efficient cores. In the agent runs the RDMA step then peaked at 89 °C, the same as the step before
it, and in short runs of one request both reached 65 °C. Unpinned, in short runs on 1017 on 2026-12-12, the ring variant
of the same RDMA package had run the boxes 10 to 12 °C hotter than NCCL.

## What I tried and did not keep, and what did not change

**A bigger prefill chunk.** With chunks of 8,192 tokens, in one run per size, the largest prompt was read faster: 580K
tokens reached the first token in 73.4 s, against 84.8 s at 4,096. At 293K the two were level. But on the 580K prompt free
memory fell to 3.5 GiB on a box whose CPU and GPU share one memory, against 6.0 GiB at 4,096, so I went back to 4,096.

**Accuracy.** I compared the final settings against the October ones:

- GSM8K, 500 questions, thinking on, paired, scored by the last number in the answer: 485 right of 499 before and 484
  after (one request failed in the first run and is left out). Three questions were right only
  before and two only after (p = 1.0).
- 192 questions about single lines of two long lists, of 39K and 78K tokens: none wrong on the October settings, none
  on the final ones, and none on the five-machine setup in the next section.
- Every round of every agent run passed, 39 of 39 per run.

## The same model across the workstation and the Sparks

I also run this model as one vLLM engine across a workstation with two RTX PRO 6000 cards and the same four Sparks,
as in [the post on hot experts](/writing/hot-experts-on-the-fast-cards). The cards hold everything except the routed
experts, plus the most-read of those, and the Sparks serve the other experts. It needs the workstation's cards as well, and most of the time
1214 will run on the Sparks alone.

Its first start on 1214 used the expert layout fitted on 1017. One run of the same agent loops:

| agents at once | tok/s per agent | seconds per task |
| --- | --- | --- |
| 1 | 182.8 | 6.5 |
| 4 | 80.9 | 12.3 |
| 8 | 53.3 | 17.8 |

Eight new 38K contexts were read in a median of 24.8 s.

Which experts a model reads most changes with its weights, and 1214 is a new set of weights. To see how well the old
layout fits, I replayed real past coding sessions and counted over everything the engine had served since its start:
mostly that replay, plus my first agent run and the reference checks. The cards had served 68.2% of the expert reads with
the old layout, and 72.7% with the one that live placement (the engine trading experts between the cards and the Sparks
while it runs) had reached. A layout fitted to the counts would have served 78.8%, on the same counts it was fitted to,
so that is an upper bound.

After a restart with the fitted layout, two runs of the same loops:

| agents at once | tok/s per agent | seconds per task |
| --- | --- | --- |
| 1 | 200.7 / 189.9 | 6.1 / 5.5 |
| 4 | 86.0 / 82.5 | 10.7 / 12.7 |
| 8 | 50.0 / 56.0 | 18.5 / 18.5 |

Nothing is settled at one, four or eight agents: the differences are within what two starts can differ by. The loops use
synthetic repositories and the layout was fitted mostly to real sessions, so they may not show what it is worth in use.
This setup is still clearly faster than the Sparks alone on these loops. The Sparks-only one leaves the workstation's two
cards free for other models.

## How I measured

- **The agent loop.** N copies of a coding agent at once, each with its own synthetic repository of about 38K tokens
  in the prompt and three tools. Each one reads a module, fixes it and runs its tests, three rounds per agent, with
  thinking on at the xhigh setting and temperature 1. A run covers 1, 4 and 8 agents at once: 39 rounds. "Seconds per
  task" is the median round.
- **Two runs per setting, one start per setting** (one run for the five-machine setup's first start). Two starts of the
  same setting can differ, so a difference under about 10% between settings is not settled here. The big steps are
  well outside that; some of the four- and eight-agent differences are not.
- **One run each** for the long prompts, the 10-minute load, the burst that reached 92 °C and the returning contexts.
- **Narrow accuracy checks.** GSM8K and single-line lookups in long lists catch a broken setting. They are not a full
  quality evaluation.
- **One request.** The ms per decode step are one coding prompt with thinking off at temperature 0, 600 tokens, two trials
  per setting. Prose is slower in the
  recipe's own numbers.
- **Temperatures** are the hottest sensor of the hottest box.

## Notes for someone repeating it

The recipe's production profile sets these in the engine's environment. I used the recipe's own values, except
where a line says otherwise:

- `EP_SIZE=1`, `DSV41_MOE_B12X_NEXT`, `DSV41_MOE_B12X_NEXT_DETERMINISTIC`: every box holds a quarter of every expert,
  on b12x's newer kernels. Equivalent in accuracy by the recipe, not bit-identical.
- `SGLANG_DSPARK_FOLDED_SAMPLING`, `DSV41_BLOCK_VERIFY`, `DSV41_DRAFT_TAU`: drafting for sampled requests stays in the
  CUDA graph. Measure it at the temperature your agents use.
- `DSV41_VERIFY_CAP`, `DSV41_ROUTER_LIVE`: verify only the drafts the confidence head expects to survive. The recipe
  describes the drafting options as exact in distribution, so a poorly fitted value should cost speed, not correctness.
  The values were fitted on 1017, not on 1214.
- `DSV41_ENGRAM_PREFETCH`, `DSV41_WO_A_W8`, `DSV41_WO_A_W8_MID`, `DSV41_WO_A_W8_DROP`, `DSV41_DRAFT_HEAD_FP8`,
  `DSV41_DRAFT_HEAD_FP8_IMPL`: table lookups on a side stream, and weights read from exact fp8 copies. The recipe
  describes the target model's path as bit-identical.
- `DSV41_FOLDED_FENCE`: closes a race on results.
- `DSV41_HC_FUSED`: a prefill statistic in one pass, bit-identical by the recipe.
- `DSV41_PREFILL_SP`, `DSV41_PREFILL_SP_FP8`, `SPARK_PREFILL_TP_SPLIT` with `SPARK_PREFILL_TP_MIN_CONTEXT` and
  `SPARK_PREFILL_TP_MIN_ROWS`: prefill work split over the boxes. With `DSV41_PREFILL_SP` the sums come in another order.
- `DSV41_FAST_LOAD` and its `DSV41_FAST_LOAD_*` companions, `DSV41_AUTOTUNE_KEEP`: shorter starts, and kernel tuning
  kept from one start to the next.

For the one-shot RDMA collectives:

- `SGLANG_ROCE_ALLREDUCE`, `SGLANG_ROCE_MAX_SIZE`, `DSV41_ROCE_GATHER`: small all-reduces and all-gathers by RDMA
  instead of NCCL. I left `DSV41_ROCE_RING` unset.
- `B12X_ROCE_HCA`: the RDMA devices to use. I name both PCIe halves of the port that is cabled to my switch; the
  recipe's example names the other port.
- `B12X_ROCE_CACHE_DIR`, `B12X_COMPILE_CACHE_DIR`: where b12x keeps its caches.
- `DSV41_L2_PREFETCH`: reads the next weights into L2 during each collective.
- `DSV41_REPLICATED_SPLIT=wqkv_a,engram.wkv`, `DSV41_DRAFT_MAIN_PROJ_SPLIT`: layers every box computed in full, split
  over the boxes. They gather their results, so I turned them on together with the RDMA gather.
- Pin the RDMA proxy's polling thread to the ten efficient cores, the same list as `NCCL_PROXY_CPUSET` in
  [the busy-polling post](/writing/dgx-spark-busy-polling-heat). My image does it with a small hook of its own. Read
  back the thread's allowed CPU list afterwards.

For agents:

- `--swa-prefix-tails 384` (an SGLang server flag): room for more sliding-window tails, so idle contexts stay usable. Test it with
  long contexts that take turns; a benchmark with small contexts will not show the difference.
- `CHUNKED_PREFILL_SIZE=4096` (the recipe's variable for the prefill chunk): 8,192 left too little free memory on very
  long prompts.
- Test your tool-call parser with a string argument that starts with indentation and ends with a newline, and
  compare the bytes that arrive.
