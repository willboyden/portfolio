---
# Every measurement below was made in my lab on 2026-12-10, except the "evening before" column of the first table
# (2026-12-09, the state the post "Ergo at 262,144 tokens" first described).
# Source: my private lab notes. Most speeds are single measurements, and the text says where.
# Host names, addresses, ports and file paths are left out on purpose.
title: "Ergo at 400,000 tokens, and faster for coding agents"
slug: ergo-400k-window-faster-agents
summary: >-
  One evening my 4-bit build of Amazon Ergo served a 262,144-token window. A day of tuning later, the same build on
  the same machines serves 400,000 tokens with the cache kept at full 16-bit precision, one coding agent writes 25
  to 30% faster, writing with 100,000 tokens of context is 25% faster, and a 100,000-token context asked for again
  after two others answers in 2 to 3 seconds instead of 109. The weights did not change, a question about one line
  of a 399,000-token prompt was answered correctly, and GSM8K stayed inside the range of this build's earlier runs.
tags: [vllm, moe, amazon-ergo, speculative-decoding, long-context, dgx-spark, gb10, rtx-pro-6000, local-inference, performance]
date: 2026-12-10
keyMetric: "Context window of the served 1.1T model, in tokens = 262K→400K"
series: AI engineering notes
relatedPosts: [ergo-262k-context-experts-in-ram, ergo-nvfp4-closer-to-the-original, hot-experts-on-the-fast-cards]
---

[The post before this one](/writing/ergo-262k-context-experts-in-ram) ended on the evening of 2026-12-09 with my
4-bit build of [Amazon Ergo](https://huggingface.co/Amazon-FMR/Ergo-bf16) serving a 262,144-token window on two
RTX PRO 6000 cards, four DGX Sparks and the workstation's system RAM. A day later the same build, on the same
machines, serves a 400,000-token window and is faster for agents and with long contexts. The weights are the ones
on [Hugging Face](https://huggingface.co/willyb23/Ergo-NVFP4); everything that changed is in how I serve them.

## Results in short

| | the evening before | now |
| --- | --- | --- |
| context window | 262,144 tokens | **400,000 tokens** |
| one coding-agent test loop, while it writes | 30 to 31 tokens a second | **39** |
| writing with 100,000 tokens of context | 27 tokens a second | **34** |
| writing with 389,000 tokens of context | (beyond the window) | 36 |
| one request on a short prompt | 36 to 39 tokens a second | 39 to 45 |
| a new 100,000-token prompt, to its first token | 108 seconds | 97 |
| a 100,000-token context asked again after two other long ones | 109 seconds | **2 to 3** |
| a question about one line of the longest prompt | right, at 259,000 tokens | right, at 399,000 tokens |
| GSM8K (school-maths word problems), final answer, two runs | 94.7% and 95.8% | 95.4% and 94.9% |

The speeds are single runs on one or two starts of each lane, and starts of one lane differ by up to about 10%: the
short-prompt row is about level, while the window, the 100,000-token writing speed and the agent loop are well
outside that.
On the 400,000-token lane the three 100,000-token contexts of that test all stay in the cards' cache; when the cache
is full, a store in system RAM brings a context back in 2 to 3 seconds (measured on the 262,144-token lane with the
same store).

## How it got there

Two rounds of tuning, described in the previous post as "Round two, the same night" and "Round three, the next
day", and then the window. Each change was measured on a start of its own before it was added to the others:

- **A cache that spills into system RAM** (round two). When a context is pushed out of the cards' cache, its
  blocks wait in 48 GiB of the workstation's memory and come back in 2 to 3 seconds instead of being read again.
- **Drafts checked as a block** (round two). A small draft model guesses several tokens ahead and the big model
  checks the guesses; checking them together, the way the engine's own preset for this model does, keeps more of
  them each step.
- **Work sent to the four Sparks in one go, and a different attention routine** (round two) for the 16 layers that
  look at the whole context: new prompts are read faster, and writing slows down much less as the context grows.
- **A placement fitted to real work, and fewer guesses for a lone request** (round three). Which experts sit on
  the fast cards was refitted on replays of my own coding sessions (on those sessions the cards served 46% of the
  expert reads instead of 38.5%), and a single request now drafts five tokens a step instead of eight. Together
  about 20% for one stream on those replays.

Then the window.

## 400,000 tokens at full precision

The cards' cache is where the model keeps what it has read. On this lane it costs 32 KB per token on each card, so
138,000 more tokens of window need about 4.1 GiB more on each card; with the same small reserve as before it is
4.3 GiB, the room of 123 experts. So each card now holds 123 fewer experts. They went to the Sparks, and the Sparks
in turn handed 246 of their least-used experts to the workstation's system RAM, where the cards read them over PCIe
when they are needed. The experts in system RAM went from 43 to 52 GiB. None of this changes the weights or the
precision of the cache, which stays at 16 bits.

The longer window costs a little speed. Counting what each step of my replayed sessions reads with the new layout,
a one-request step gets about 2.5% longer. In my checks the agent loops on the 400,000-token lane ran 4 to 10%
below the same lane at 262,144 tokens (one loop 39 against 41 tokens a second, eight together 57 to 60 against
64): more than the count, and about the size of the difference between starts. For coding agents that need the
room, that is a good trade.

The checks on the 400,000-token lane, one question at each length: a question about one line of a 100,000-,
180,000-, 259,000- and 399,000-token prompt was answered correctly each time. Writing ran at 37.7, 37.4, 34.0 and 35.8
tokens a second with 1,800, 29,000, 100,000 and 389,000 tokens of context. GSM8K scored 95.4% and 94.9%, inside the
range of this build's earlier runs (94.7 to 95.8%). Reading a whole new 389,000-token prompt takes about seven
minutes, but an agent's context grows a turn at a time, and the lane only reads what is new.

## Where a step's time goes

The two fast cards run the part of the model I call the trunk: attention, the weights every token uses, and the
most-used experts. I profiled them on the round-three lane while a replayed session was writing. Of a step of about
90 milliseconds with one request, the Sparks reading their experts take about 60 (the cards run their own experts
at the same time), reading the trunk's dense weights once takes about 19 at the cards' memory speed, and everything
else about 10. The two cards adding up their halves of each layer, which I had suspected, takes only 2.

The same picture predicts step times well. Counting what the slowest Spark has to read in each step of a recorded
session, plus a fixed part for the trunk, gave 96.8, 90.6 and 82.8 milliseconds for steps with five, four and three
drafts, and the engine measured 96.2, 90.4 and 82.7 (five drafts was part of the fit, four and three were not). So
a change of placement or draft count can now be priced before the engine starts. Five drafts stay: four and three
were no faster on real sessions.

## Several agents at once

I run coding agents on this, often several together. On the 400,000-token lane, with a scripted agent that reads a
module, fixes it and runs its tests, thinking on:

| agents at once | tokens a second each, while writing | in total |
| --- | --- | --- |
| 1 | 39 | 33 |
| 2 | 27 | 41 |
| 4 | 19 | 50 |
| 8 | 12 | 60 |

"In total" counts the whole run, including the pauses while each agent's new turn is read (the runs had 6, 4, 4 and
3 rounds per agent). With eight agents the cache was at most 39% full, so it has room for longer contexts. The
engine runs eight requests at once, so a ninth agent would wait for a slot; more agents at once is the next thing to
test.

## What's next

- **Several agents at once, faster.** The workstation has about 50 GB of system RAM to spare. On recordings of my
  sessions the most promising use I have counted is a second copy of the Sparks' busiest experts, so the fast cards
  can take work from whichever Spark is slowest in a step: about 5 to 10% for one request by my counts, before the
  cost of choosing between the two copies inside each step, with several agents still to be counted. Room for more
  requests at once and for more contexts is the other candidate. Each is measured on real agent sessions before it
  is kept.
- **An agentic coding benchmark.** WorkBuddy-Bench's 80 coding tasks are running now: each is a real repository and
  a task an agent solves with tools, scored by the task's own tests, in a sandbox with no internet access. The
  results will be a post of their own.

This build is unofficial and not affiliated with or endorsed by Amazon. Ergo is released under the
[Amazon Ergo Open-Weights License](https://huggingface.co/Amazon-FMR/Ergo-bf16/blob/main/LICENSE.md) and its
Acceptable Use Policy.
