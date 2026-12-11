---
# Every measurement below was made in my lab on 2026-12-09, except the GSM8K run without the draft model (the
# evening of 2026-12-08), the section "Round two, the same night" (the evening of 2026-12-09 to the morning
# of 2026-12-10), and the section "Round three, the next day" and the numbers in "What's next" (2026-12-10).
# Source: my private lab notes; the model's sizes are from its Hugging Face pages. Most speeds are single
# measurements, and the text says where.
# Host names, addresses, ports and file paths are left out on purpose.
title: "Ergo at 262,144 tokens: a draft model, and experts that live in system RAM"
slug: ergo-262k-context-experts-in-ram
summary: >-
  My 4-bit build of Amazon Ergo, a 1.1-trillion-parameter mixture-of-experts model, started the day with a
  40,960-token context window at 23 tokens a second. It ended it with the full 262,144 tokens and Amazon's draft
  model at about 38 tokens a second (about 40 after two more rounds of tuning, described at the end), on two RTX
  PRO 6000 cards and four DGX Sparks, without the RTX
  5090 it had borrowed. The memory came from measuring instead of estimating, from repacking weights one expert at a
  time, and from keeping the model's least-used experts in the workstation's system RAM, where the cards read them
  over PCIe with the same results in my tests.
tags: [vllm, moe, amazon-ergo, speculative-decoding, long-context, dgx-spark, gb10, rtx-pro-6000, local-inference, performance]
date: 2026-12-09
keyMetric: "Context window of the served 1.1T model, in tokens = 40,960→262,144"
series: AI engineering notes
relatedPosts: [ergo-nvfp4-closer-to-the-original, hot-experts-on-the-fast-cards, one-model-across-five-machines]
---

*Since the evening of 2026-12-10 the build serves a 400,000-token window, at about the speeds of the round-three
table below: [the next post](/writing/ergo-400k-window-faster-agents).*

*Updated 2026-12-10: two sections are added near the end. "Round two, the same night": a cache that spills into
system RAM, drafts verified as a block, and what did not work. "Round three, the next day": a placement fitted to
replayed real coding sessions and a draft count that follows the load, together about 20% more speed for one
stream on those sessions.*

[The post before this one](/writing/ergo-nvfp4-closer-to-the-original) is about making a 4-bit build of
[Amazon Ergo](https://huggingface.co/Amazon-FMR/Ergo-bf16) and measuring it; the build is on
[Hugging Face](https://huggingface.co/willyb23/Ergo-NVFP4). This one is about running it. I use
these models mostly for coding agents, and an agent with a small context window is of little use: the instructions
and tool descriptions of one of my own repositories are 47,584 tokens before the first question, and the lane the
build was benchmarked on held 40,960. So the bar for the day was a window of at least 256,000 tokens, and after
that, speed.

The layout is the one from [the five-machine engine](/writing/hot-experts-on-the-fast-cards). Ergo has 64 layers,
and 63 of them hold 256 routed experts of 36 MiB each in my build, 16,128 in all and 98% of the parameters. Attention
and each layer's most-used experts run on a workstation's two RTX PRO 6000 cards, which I will call the trunk. The
other experts sit on four DGX Sparks, and each layer's work goes out to them and comes back. In the morning an RTX
5090 in a second workstation held some experts too.

Every step below ran on its own start of the engine before the next one was added (the one-at-a-time repack first
ran in the same start as the first 340 experts in system RAM), and each start takes ten to twelve minutes, so most
numbers are one measurement. Where I repeated one, three runs of the same prompt spanned 11% from the slowest to
the fastest.

## The window: measure, then plan

The key-value cache of this model costs 32,136 bytes per token on each trunk card, plus 0.54 GiB that does not
depend on the length (I got both numbers from the engine's own report at two cache sizes). A 262,144-token request
therefore needs 8.4 GiB per card where the morning's lane had 2. That is 6.4 GiB per card to find on cards that
were full.

None of it came from a trick. Three planning numbers were estimates, and measuring them showed where the room was:

- **A reserve nobody used.** My plan kept 2.3 GiB per card free for one kind of request, scoring every position of
  a prompt against the whole vocabulary. I use that for accuracy checks; no client sends it. Measured without it,
  the cards held 23 GiB beside experts and cache, not 25.
- **The Sparks' real overhead.** An expert server took 6 GiB beside its experts, not the 5 I had planned with, and
  that left less free memory than the plan said. Knowing the real number let me plan to it.
- **A fault in my own placement tool.** It handed each layer's leftover expert to the same Spark every time. Over
  63 layers that Spark held 46 experts more than the last one, 1.6 GiB, and it alone decided what fitted. Sharing
  the leftovers out in turn fixed it.

With those, 119 experts moved off each trunk card and the cache grew to 8.6 GiB per card. A prompt of 258,982
tokens came back with the right answer to a question about one line of it, and a prompt longer than the window is
refused cleanly. In a conversation that grows turn by turn, each later turn started in 3 to 5 seconds on a
29,000-token context, because the engine reuses what it has already read.

## The half minute that set the limit

After that, not one more expert fitted on a Spark, and the reason was not the memory a Spark needs while it
serves. It was half a minute at the start. The engine repacks the 4-bit weights into the layout its kernel reads,
a layer at a time, and makes a layer's new tensors beside the old ones. On a Spark with 48 experts in a layer that
took 5.3 GiB beside 106 GiB of loaded experts, and for those seconds the machine had 1.3 to 1.9 GiB left.

I rewrote that step for the expert servers to repack one expert at a time, into the memory the loaded weights
already occupy. It calls the same per-expert functions as the engine, and tests compare every tensor it returns
with the engine's own, byte for byte, on nine kinds of test layer and, in a separate run, on real experts of this
model; each server also checks two real experts against the engine's function before it trusts mine. The extra
memory fell from 5.3 GiB to 0.04 and the step from 28 seconds to 6. On the day's last layout, with 105 GiB of
experts on each Spark, the machines kept about 8 GiB free through that step.

## Experts in system RAM

The draft model needs about 6 GiB on each trunk card. The Sparks were full, and the cards were full. The
workstation, though, had well over 100 GiB of ordinary RAM doing nothing.

A graphics card can read pinned system memory directly, over PCIe, through a view of it; the engine I use,
[vLLM](https://github.com/vllm-project/vllm), already has a helper for that. So an expert does not have to be in a
card's memory for the card to run it. I measured that on real experts of this model with the engine's own kernel
before building anything:

| rows routed to the expert in one call | in the card's memory | in system RAM |
| --- | --- | --- |
| 1 (one decode token) | 0.06 ms | 0.78 ms |
| 64 each, six experts | 0.26 ms | 4.47 ms (0.74 ms an expert) |
| 512 each, six experts | 1.74 ms | 41.0 ms (6.8 ms an expert) |

The outputs were identical, bit for bit, up to 128 rows an expert. Above that the kernel does not repeat itself
even in card memory (two runs differ by one rounding step in about 0.1% of the values), so the 512-row line has
nothing exact to compare. The cost is one pass of the expert's 36 MiB over PCIe, about 49 GiB a second, for every
block of up to 64 rows routed to it, and nothing in a call that routes no row to it. That makes system RAM the
wrong place for a busy expert and a fine place for a quiet one. On the routing trace my layouts are fitted to, the
340 least-used experts (12 GiB) serve 0.04% of the reads while the model writes; the 1,232 of the final layout
(43 GiB) serve 0.49%. That trace is the one the layouts were fitted to, so it flatters them: other work will read
these experts more often, and I have not measured by how much.

So the trunk got a second, small set of experts per layer that never enters a card's memory. With 340 experts
there, the lane gave the same scores on my standard texts as the lane without (the difference was the size of
the difference between two runs of one lane), wrote at the same speed, read a new long prompt 5 to 6% more
slowly, and ran eight agent loops at once without trouble.

## The draft model

Amazon publishes [a small draft model](https://huggingface.co/Amazon-FMR/Ergo-dspark) for Ergo. It proposes eight
tokens at a time and the big model checks them, so the answers stay the big model's. With the room made above it
ran on my build at the full window. Both columns are one run each, from two starts that still had the RTX 5090,
with 340 experts in system RAM on the left and 380 on the right; the eight-loop gain (14%) is barely beyond what
two runs of the same thing can differ by:

| | without the draft model | with it |
| --- | --- | --- |
| one stream | 23 tokens a second | 38 |
| a small coding-agent test loop (decode speed) | 22 | 32 |
| eight such loops at once (total) | 42 | 48 |

On the full GSM8K set, a run with the draft model and the run without it from the evening before (on the
morning's layout) show no significant difference: 95.6% and 95.2% by the final answer, 18 questions right only with
the draft model and 13 only without, p = 0.47. The two runs differ in more than the draft model, so this says the
whole change did no harm that 1,319 questions can see; it is not a test of the draft model alone, and the last
section shows how far apart two runs of one lane can be.

## Three more steps, each with its price

**Without the RTX 5090.** Its experts went to the Sparks, and the Sparks' least-used ones to system RAM, which
then held 1,100 experts (39 GiB). Writing measured 1 to 5% slower at three context lengths and 12% faster in a
one-stream test. Two runs of the same thing can differ by that much here, so I read it as no clear change. Eight
agents were 7% slower in total and a new long prompt 9 to 13% slower, which I take to be because every chunk of a
prompt touches every expert in RAM and the Sparks carry the card's share.

**The draft model's own cache.** The engine bills the draft model's five layers like the big model's sixteen
long-range ones, up to the draft model's own attention window of 32,768 tokens. So a request's first 32,768 tokens
cost double, and eight agents with 15,000-token contexts filled 85% of a cache that holds one 262,144-token
request. The window is one number in the draft model's configuration; its weights stay as they are. I tried three
values:

| the draft model's own window | the cache holds | writing at 1.8K / 29K / 100K tokens of context | eight agents fill |
| --- | --- | --- | --- |
| 32,768 (as published) | 263,322 tokens | 35.6 / 30.3 / 27.9 tokens a second | 85% |
| 4,096 | 289,862 tokens | 33.7 (mean of three runs) / 33.6 / 27.4 | 55% |
| 512 | 296,533 tokens | 35.1 / 25.9 / 23.2 | 47% |

At 512, writing is 15 to 17% slower at 29K and 100K tokens of context, which I take to be the draft model's guesses
getting worse (I did not count how many it kept), and deep contexts are where I work. At 4,096 the speed there
matches the published window, and the cache holds 26,500 tokens more. I took 4,096.

**Larger chunks.** The engine reads a prompt in chunks. Chunks of 4,096 tokens instead of 2,048 read a new long
prompt 11% faster (958 tokens a second at 100,000 tokens, against 865), for about 1.2 GiB more on each trunk card,
0.45 GiB on each Spark and 15,800 tokens of cache (274,077 instead of 289,862: still the full window and a little
more). I had hoped for more. Reading is bound by the Sparks going through an expert's weights
once per block of rows, and a larger chunk only saves the blocks that were not full.

## Where it stands

The last start of the day put the steps together: the full window, the draft model with its own window at 4,096
tokens, prompt chunks of 4,096, no RTX 5090, and 1,232 of the 16,128 experts in system RAM. Three runs of one
stream wrote 36 to 39 tokens a second. Deep in a context it writes more slowly, 32 tokens a second at 29,000 tokens
and 27 at 100,000. A new prompt of 100,000 tokens took 108 seconds to its first token, and a 258,982-token prompt
was answered correctly again.

GSM8K ran twice on this final layout: 94.7% and 95.8%, against 95.2% for the run before any of this and 95.6% for
the afternoon's layout with the draft model. The two runs of the same lane are further apart than any two runs from
different layouts (10 questions right only in the first, 24 only in the second; a paired test that took them for
two different systems would say p = 0.02), and their mean is 95.2%, the figure from before any of this. So on this
benchmark the lane's own spread from one run to the next is about a point, and none of the day's layouts stands out
from it. It is also a caution for single comparisons, mine included: with four runs there are six pairs, and luck
alone puts one of six at p = 0.02 up to about one time in seven.

| | morning | evening |
| --- | --- | --- |
| context window | 40,960 tokens | 262,144 tokens |
| one stream | 23 tokens a second | 36 to 39 |
| a new long prompt | about 1,000 tokens a second | about 925 |
| graphics cards | two RTX PRO 6000, four DGX Sparks, one RTX 5090 | two RTX PRO 6000, four DGX Sparks |
| experts in system RAM | none | 1,232 of 16,128 (43 GiB) |

What it does not do well yet, plainly:

- **A new long prompt is slow.** At about 1,000 tokens a second, a prompt that fills the window works out to
  more than four minutes before the first token. A conversation that grows pays only for what is new, so an agent
  feels this once, at the start, and again whenever its context is rebuilt.
- **One long request nearly fills the cache.** There is room for one full window and a little more. Several agents
  share that room.
- **Most speeds here are one measurement.** The accuracy check is one benchmark, and two runs of it on one lane
  were a point apart. Version 3's five-benchmark comparison in the earlier post was made on the 40,960-token
  layout; I expect the same weights to answer the same way on this one, and GSM8K does not say otherwise, but I
  have not run the other four here.
- **One kind of request is off the table.** Scoring every position of a prompt against the whole vocabulary no
  longer fits beside real work on this lane, so I do not send accuracy-style scoring requests to it.
- **The code that serves it is not published.** It is my own layer on top of vLLM, and it is not ready for anyone
  else's machines.

## Round two, the same night

*Added 2026-12-10.* The list above ends with what the lane did not do well. The rest of that evening and the night
went into two of those points, the cache and reading a new prompt, and into speed with several agents. Four
changes held up; I tried each on a start of its own first and then put them together on one lane.

**A cache that spills into system RAM.** The cards' cache still holds one full window and a little more. What
changed is what happens to a context that gets pushed out: the engine can keep those cache blocks in host memory
and copy them back when the same prefix returns. I gave it 48 GiB of system RAM, enough for about 770,000 tokens.
Three new 100,000-token contexts in a row each took about 100 seconds to their first token; the first two, asked
again after the third had pushed them out of the cards' cache, had their first token after 3.2 and 2.0 seconds.
Without the store, the same test took 109 seconds each on the lane before. For agents that take turns on a cache
too small for all their contexts this should matter more than the speed numbers below. I tested one context
coming back, not a crowd of agents: my eight-agent loops used at most 56% of the cards' cache. I could not show
any cost to writing speed, but a few percent would hide in single runs.

**Drafts sampled and verified as a block.** The draft model proposes eight tokens a step. By default the engine
takes its most likely guesses and checks them one by one. The engine's own preset for this model samples the
drafts and accepts or rejects them as a block, which keeps the model's output distribution and keeps more of the
proposed tokens: 4.7 to 4.8 tokens a step instead of 3.7 to 4.1 in my coding-agent test loops, which run at
temperature 1.0. At temperature 0 the two methods give the same tokens by design, so nothing is gained there.
Nearly all of the agent gain in the table below comes from this change.

**The way the Sparks are called.** The trunk used to send a prompt chunk's rows to the four Sparks in two waves, a
setting I had tuned on another model. On Ergo one plain call to all four is faster: a new 100,000-token prompt
reaches its first token in about 100 seconds instead of 108 to 111.

**Another attention kernel for the long-range layers.** Sixteen of Ergo's 64 layers attend over the whole
context. With a different kernel for just those layers, writing no longer slows down between 29,000 and 100,000
tokens of context: 29.1 tokens a second at 100,000 with all four changes together, 27.3 before. The gain itself is
inside the noise of single runs (at 29,000 tokens it was 28.5 against 31.9 before, and at 1,800 it was 32.3
against 34.0: single runs, so I read no loss into them either); what I trust is that the slope is gone, on two
starts.

| | before | after round two |
| --- | --- | --- |
| eight coding-agent test loops at once, in total | 45 tokens a second | 58.5 |
| one coding-agent test loop, while it writes | 30 to 31 tokens a second | 35.4 |
| a new 100,000-token prompt, to its first token | 108 to 111 seconds | about 100 |
| a 100,000-token context that left the cards' cache, asked again | 109 seconds | 2 to 3 |
| GSM8K, two runs | 94.7% and 95.8% | 94.9% and 95.5% |
| free memory on the fuller trunk card | 3.8 GiB | 2.9 GiB |
| system RAM in use for the model | 43 GiB of experts | 43 GiB of experts and 48 GiB of cache |

Questions about one line of a 100,000-, 180,000- and 259,000-token prompt were answered correctly again. One
question says little, so I also asked 198 questions about 197 different lines of a single 259,000-token list.
Three answers were the code of another record, each time one with a similar number. That is 1.5% (3 of 198; with
so few errors the true rate could be anywhere from about 0.5% to 4%), and it is a property of this 4-bit build on
this lane: I have not run the check on the original model. It is worth knowing before trusting any single lookup
in a full window. The agent numbers are one run each; the two GSM8K runs sit inside the spread the lane showed
that evening.

Three things did not pay off or could not run, a line each:

- **Fewer drafts per step.** I expected two or three drafts to beat eight when several agents share a step. An
  A/B test inside one start, switching the draft count every 64 steps, says eight stays from two requests on.
  With exactly one request, five drafts looked 7 to 10% better, but the interval runs from about 1% to 29%, so
  that case is not settled; a longer test of it is next. My estimate had the fixed cost of a step three times too
  small.
- **Verifying only the promising drafts.** Not tried. The engine has a mode for it, but from its code it needs a
  kind of decode graph that the attention kernel these cards use (FlashAttention 2) does not provide; I did not
  test the other kernel.
- **A faster sum between the two trunk cards.** The trunk's two cards add their halves of every layer over PCIe.
  A newer backend for that sum made a one-request step 17.5% slower (158 milliseconds against 133 to 135, the same
  against two reference starts) and changed nothing with five to eight requests. The lane keeps the old one.

The measuring also explained where a one-request step goes. From the lane's own routing trace, a step of nine
rows (the new token and its eight drafts) reads about 40 distinct experts per layer, 24 of them on the Sparks, and
each layer waits for the Spark with the most to read. Step time fits 43.5 milliseconds plus 0.175 milliseconds
for every expert the slowest Spark reads, and 0.175 milliseconds is about what one Spark measured for reading one
expert's 36 MiB. So by that fit about two thirds of a one-request step is the Sparks reading weights (a separate
timing of one Spark gives about 60%). The one fixed split I tried, fitted on half of the trace, cut the slowest
Spark's reads by only about 2% on the other half, so I do not expect a fixed split to help.

## Round three, the next day

*Added 2026-12-10.* Two more changes made one stream about 20% faster on replays of my recent coding sessions:
36.4 tokens a second against 30.4. Neither touches the model's weights or the rule by which a drafted token is
accepted: one moves experts between machines, the other only sets how many drafted tokens are checked in a
step. GSM8K, run twice after the changes, sits where it did before (table below).

**A placement fitted to real work.** Which experts sit on the fast cards had been decided from a small routing
trace (a log of which experts the model picked for each token): about 8,900 written tokens of mixed traffic. I
recorded a larger one on this build: 143 requests replayed from 48 of my recent coding sessions (up to three
turns of each, tool calls as text, at most 600 tokens written per request, thinking on), about 66,000 written
tokens, plus a few thousand tokens of documents, general questions and agent loops. On the replayed sessions the
old placement served 38.5% of the expert reads from the two cards, not the 49% it served on its own trace.
Fitting a placement on one half of the sessions and counting on the other half gives 45 to 47%, where the old
placement has 38 to 39% on the same halves. The lane's new placement is fitted on all of them. Measured with the
same replay on a start with each placement, a step with one request is 7 to 9% shorter: 115 milliseconds instead
of 127 with eight drafts. Counting what the slowest Spark has to read in each step of the trace predicts 7 to 8%,
so the gain has its explanation.

**Fewer drafts when one request is alone.** The night before, five drafts instead of eight had looked better for
a single request, with an interval too wide to act on. A longer A/B test inside one start, on the replayed
sessions, settles it: with one request active, five drafts write 7 to 8% more than eight on the old placement and
9 to 11% more on the new one, and every 95% interval stays above +3%. From two requests on, eight stayed better
in the test of the night before. The engine can switch by the number of active requests, so the lane now drafts
five tokens for a lone request and eight otherwise; every draft is verified as before. Real sessions are harder
to guess than my test loop: a step yields about 4.0 tokens with eight drafts there, against 4.7 to 4.8 in the
loop, which is why shorter drafts pay.

The lane's own check after round three:

| | after round two | after round three |
| --- | --- | --- |
| one coding-agent test loop, while it writes | 35.4 tokens a second | 40.8 |
| eight coding-agent test loops at once, in total | 58.5 tokens a second | 63.7 |
| writing with 100,000 tokens of context | 29.1 tokens a second | 32.9 |
| a new 100,000-token prompt, to its first token | about 100 seconds | about 96 |
| GSM8K, two runs | 94.9% and 95.5% | 95.3% and 95.6% |

Questions about one line of a 100,000-, 180,000- and 259,000-token prompt were answered correctly, and two
100,000-token contexts that had left the cards' cache answered again after 2.3 and 2.4 seconds.

How solid this is: the 20% rests on the replay, with 8,000 to 9,000 steps a side, and on the count of reads. The
table's rows are one run on one start of each lane, and single runs and starts differ by 10% or more among
themselves, so the table shows where the lane stands rather than the size of the gain. One case shows no gain
outside the spread: a short, very predictable code prompt at temperature 0 gave 37 to 44 tokens a second before
round three and 38 to 48 after (three and five single runs). In the runs where I counted, six steps in ten kept
all five drafts, so longer drafts would probably have been kept too. A draft count that follows how well the
drafts are doing could cover both cases; this engine has no such switch, so it would have to be built.

## What's next

- **Moving experts while the lane runs.** The placement of round three is fitted on 48 of my recent coding
  sessions, and which experts are busy depends on the work. My DeepSeek setup trades experts between the cards
  and the Sparks while it serves, described in [the five-machine engine](/writing/hot-experts-on-the-fast-cards);
  bringing that to Ergo's engine is next. Counted on the trace, it is worth less than the refit was: for
  requests of 60 steps or more, cards re-picked once from the first half of a request serve 49% of its second
  half's reads instead of 45% (a step about 4% shorter), and the ceiling, re-picked from the second half
  itself, is 57.5% (a step 13% shorter). A policy that re-picked every 64 steps gained nothing on this trace,
  because the refit was fitted on these same sessions and each replayed request is only about 150 steps long.
  So I expect it to matter for long sessions on one task and for work the fit has not seen, and to keep the
  placement from ageing. The first piece is built: an expert repacked on its own now gets exactly the bytes it
  has inside its full layer (the layer's two scale factors are handed to it), checked on 24 real experts of
  one layer; a swap needs that.
- **Splitting experts across the Sparks.** A step waits for the Spark with the most experts to read. Counted
  on the trace, an even spread of each layer's reads over the four Sparks would take 21% off a one-request step
  before the Sparks' exchange of partial results is added, which I have not timed properly yet; reading a new
  prompt would get slower, by today's numbers about 14%. Splitting every expert across the four gives that even
  spread, but Ergo normalizes each expert's output on its own, so the split my DeepSeek setup uses does not
  carry over. A design that adds no rounding step the model does not have came out, on 8 real experts of one
  layer, within a bar I set after seeing the first runs (identical bits turned out to be impossible, because
  the kernel is not repeatable bit for bit between differently shaped calls): its finished rows differ from
  the whole expert's in 0.16 to 0.49% of the 16-bit values, against 0.04 to 0.27% between two differently
  shaped calls of the whole expert (a naive split changes 44% of the values of its second matrix product).
  What that does to predictions is the next test. Not decided.
- **Reading long prompts faster.** The Sparks read an expert's weights once for every 64 rows. Larger blocks, or
  letting the trunk take over the quiet experts only while a prompt is being read, both look worth measuring.
- **A longer window.** The model takes up to 1,048,576 tokens. Every GiB a trunk card gets back is 33,000 more
  tokens of cache, and system RAM is how it gets them back: experts moved there cost 0.7 ms for each use.
- **A coding benchmark.** Everything above is speed, lookups and one arithmetic benchmark. The work this lane is
  for is agentic coding, and it should be measured on that before anything that can change answers is adopted.

This build is unofficial and not affiliated with or endorsed by Amazon. Ergo is released under the
[Amazon Ergo Open-Weights License](https://huggingface.co/Amazon-FMR/Ergo-bf16/blob/main/LICENSE.md) and its
Acceptable Use Policy.
