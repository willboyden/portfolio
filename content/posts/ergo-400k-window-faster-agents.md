---
# Every measurement below was made in my lab on 2026-12-10, except the "evening before" column of the first table
# (2026-12-09, the state the post "Ergo at 262,144 tokens" first described) and the section "Six agents at once"
# (2026-12-11).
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
3 rounds per agent). With eight agents the cache was at most 39% full, so it has room for longer contexts. In my own
work about six agents at once is the sweet spot, so that is the load I tune for next.

## Six agents at once (2026-12-11)

Six coding agents at once finish about 1.7 times as many tasks an hour as two at once, each writing about half as
fast. I measured that the next day with real sessions: OpenCode, thinking on, each agent solving a task in a real
repository with tools, six at once against the same tasks two at once. The six-agent run also carried the draft
test described below, so half of its steps still used the old draft setting.

Speeds with the new draft setting, by how many requests the lane was writing in a step (OpenCode adds a few small
requests of its own):

| requests at once | tokens a second each, while writing |
| --- | --- |
| 1 | about 34 |
| 2 | about 23 |
| 3 to 4 | about 17 |
| 5 to 8 | about 13 |

- A task took about 1.7 times as long with six agents as with two. With three times as many agents working, the
  lane finishes about 1.7 times as many tasks an hour.
- The cards' cache was at most 81% full, and no running request was ever paused for lack of room. Contexts that
  left the cards came back from the store in system RAM: about 510,000 prompt tokens were brought back from there
  instead of being read again.
- With six agents, about 95% of a step is the time the slowest Spark takes to read its experts, by the same kind of
  count as in the section above, refitted on this run. With one request it is about two thirds.

One setting changed. The draft model guessed eight tokens ahead whenever two or more requests were running. That
setting came from my scripted agent loop, whose text is easier to guess than real coding sessions. To compare the
two settings fairly, the engine switched between them every 64 steps while the six sessions ran (an A/B inside one
start). Five guesses were 4 to 6% faster than eight whenever three or more requests were running, and in each case
the 95% confidence interval stayed above zero. The lane now guesses five tokens at every load. The big model still
checks every guess. With the new setting GSM8K scored 94.8% and 94.9%: the low end of the range of the earlier
runs, with no difference in paired tests.

Very predictable text goes the other way. GSM8K's maths, eight problems at once, ran about 6% slower than the day
before. That compares two starts, not an A/B, but the second run after each of three earlier starts agreed within
1%. The big model keeps about 80% of the guesses on that text, against about 60% in my scripted agent loops and
about 53% in the real sessions, so guessing further ahead pays there.

The step model also priced the other options for this load. A second copy of the Sparks' busiest experts in the
workstation's RAM would take about 2% off a step of five requests with 18 or 35 GiB of copies, and about 6% with
53 GiB (which also lets a card take more of the slowest Spark's reads). These are estimates: the model's fit is off
by up to about 6% at some loads. Giving up 80,000 tokens of the window would make room for about 70 more experts on
each card, which by my estimate is worth less than the smallest of those copies.

## What's next

- **An agentic coding benchmark.** WorkBuddy-Bench is on hold part-way: I stopped it to tune for six agents first.
  Once it is complete, its results will get a post of their own.

This build is unofficial and not affiliated with or endorsed by Amazon. Ergo is released under the
[Amazon Ergo Open-Weights License](https://huggingface.co/Amazon-FMR/Ergo-bf16/blob/main/LICENSE.md) and its
Acceptable Use Policy.
