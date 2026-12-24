---
# Every number below was measured on my two RTX PRO 6000 cards on 2026-12-18 (source: my private lab notes).
# Host names, addresses, ports, user names and keys are placeholders on purpose.
title: Mistral 5 Nano 95B on one RTX PRO 6000, twice as fast
summary: >-
  One coding request runs at 209 tok/s instead of 108 on one 96 GB card. Benchmark scores stay the same
  as with Mistral's own setup.
tags: [mistral-5, nemochonk, mistral, vllm, mxfp8, rtx-pro-6000, speculative-decoding, local-inference]
date: 2026-12-18
hardware: 1 × RTX PRO 6000 Blackwell (96 GB), Workstation Edition limited to 400 of 600 W, or Max-Q at 300 W; optionally both
model: Mistral 5 Nano 95B-A7B Preview, Mistral's own weights (rev 734979e), linear attention converted to MXFP8 at load
engine: vLLM nightly 12454414 + open pull requests and a few small patches · tensor-parallel 1 or 2 · built-in MTP, 2 drafts
status: in-use
results:
  - Workstation Edition, one coding request = 208–210 tok/s (stock settings 107–109)
  - Max-Q, one coding request = 180–183 tok/s (93–94)
  - Both cards as one engine, one request = 231–242 tok/s
  - One coding agent, wait before each step = 0.12 s (0.32 s before tuning for agents)
  - MMLU-Pro, 3,000 questions = 85.03% (stock 85.00% and 84.70%)
  - GSM8K, all 1,319 problems = 97.12% (stock 97.27% and 97.12%)
---

This is how I run Mistral 5 Nano 95B-A7B Preview (Mistral's repository name for it is NemoChonk Nano) on one RTX PRO 6000 with vLLM: the exact
checkpoint, the image, every flag, the measured speeds and the tests behind them. It is written so you can rebuild it.
Where my setup has an address, a port or a key, this page has a placeholder in angle brackets.

The short version: the model came out on 2026-12-17 with a reference engine for datacenter GPUs. vLLM's open pull request for it
runs on this card with one changed line, at about 108 tok/s for one coding request. A profile showed that most of a step went into
kernels that are slow on this chip, not into the model. Two changes mattered most: a faster kernel for the 8-bit layers, and an NVFP4
copy of the output layer that is used only to guess the next tokens. Together with four smaller ones they nearly double the speed, on
Mistral's own weights.

## What runs

| Part | What I used |
|---|---|
| Model | `mistralai/NemoChonk-Nano-95B-A7B-Preview`: a mixture-of-experts model, 95.2B parameters of which 6.7B are active, 512 routed experts and one shared expert per expert layer, 32 linear-attention (GDP) layers, 8 sparse-attention layers, a vision encoder and a built-in draft (MTP) layer |
| Checkpoint | [`mistralai/NemoChonk-Nano-95B-A7B-Preview`](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) at revision `734979ee6f2e51b194a223139ce58b00f7a6dde2`: 4 shards, 63.3 GB |
| Quantization | As released: experts in MXFP4, most other layers in MXFP8. Added at load time: the linear-attention projections in MXFP8, and an NVFP4 copy of the output layer for drafting only |
| Machines | One workstation with two RTX PRO 6000 Blackwell cards (96 GB each): a Workstation Edition limited to 400 of its 600 W, unless a row says 500 W, and a Max-Q at 300 W. One card is enough |
| Network | One machine; the two cards talk over PCIe |
| Host software | NVIDIA driver 595 and rootless Docker; everything else is inside the image |
| Engine | vLLM nightly at commit `12454414`, plus vLLM pull requests 75326, 75384, 75378 and 63161, a few small patches, and newer b12x kernels from a FlashInfer fork |
| Layout | Tensor-parallel 1, or 2 across both cards |
| Window | 262,144 tokens. KV pool on one card at memory utilization 0.90: about 3.4M tokens |
| Speculative decoding | The model's built-in MTP layer, 2 draft tokens per step |
| API | OpenAI-compatible, on the same machine, reached only through a small gateway (see Security notes) |

## The measured result

Updated 2026-12-24: the model is named Mistral 5 Nano throughout (this page first used Mistral's repository name, NemoChonk Nano), and the Hugging Face package moved to the matching name. No number or setting changed.

All numbers are from 2026-12-18, at temperature 1.0, top_p 1.0 and min_p 0.005 (Mistral's recommendation) with reasoning effort
high. "Stock" is the same checkpoint on the same card with the same nightly and the model's pull request, three drafts and the Humming
expert kernels, which are faster there than vLLM's own choice. Both runs after each start are shown where they differ.

| Test | Result |
|---|---|
| Workstation Edition, one coding request | 208–210 tok/s (stock 107–109) |
| Workstation Edition at 500 W, 8 coding requests at once | 782 and 783 tok/s in total (503 and 531 at 400 W) |
| Workstation Edition at 500 W, 32 coding requests at once | 1,613 and 1,614 tok/s in total (969 and 1,094 at 400 W) |
| Workstation Edition, one prose request | 213 tok/s (108) |
| Max-Q, one coding request | 180–183 tok/s (93–94) |
| Max-Q, 8 coding requests at once | 659 and 666 tok/s in total (427 and 471) |
| Max-Q, 32 coding requests at once | 1,278 and 1,287 tok/s in total (906 and 935) |
| Both cards as one engine, one coding request | 231–242 tok/s |
| GSM8K, all 1,319 problems | 97.12%, both cards 97.04% (stock, two runs: 97.27% and 97.12%) |
| MMLU-Pro, 3,000 sampled questions | 85.03%, both cards 85.33% (stock, two runs: 85.00% and 84.70%) |
| Lookups in prompts of 22K to 163K tokens, arithmetic, program output | 177 of 188 right (stock 179) |

### As a coding agent

An agent sends its whole context again at every step, and most of it is already cached. Then the wait before each step matters as much as
the writing speed. The loop here gives each agent a synthetic repository of 38K tokens and three tools; it has to read a module, fix two bugs
and run the tests, at the highest reasoning effort. "Before" is this same recipe without the two changes for agents (the last two rows of the
table in [The image](#3-the-image)).

| Workstation Edition | Before | Now |
|---|---|---|
| Wait before each step, one agent | 0.32 s | 0.12 s |
| Wait before each step, six agents | 0.52 s | 0.16 s |
| Output of one agent, waits included | 170 tok/s | 204 tok/s |
| Output of six agents, waits included | 372 tok/s | 414 tok/s |

All 24 tasks passed in both versions. On the Max-Q the same loops gained 17% for one agent and 8% for six. These are one run each with the same
prompts, so read the totals as rounded; the waits were the same in every run.

More power helps reading and crowds, not the writing of one agent, which waits for memory. Two cards help both:

| Waits included | Workstation, 400 W | Workstation, 500 W | Both cards as one engine (400 W + 300 W) |
|---|---|---|---|
| One agent | 204 tok/s | 204 and 205 tok/s | 233 tok/s |
| Six agents | 414 tok/s | 440 and 450 tok/s | 518 tok/s |
| Reading a new 10K-token prompt | 16,800 tok/s | 18,800 to 19,200 tok/s | 18,900 tok/s |

### Many requests

For many short requests at once, two engines with one card each serve more in total than one engine across both.

How each of these was measured is in [How I measured](#how-i-measured).

## 1. Hardware and network

- One card of the RTX PRO 6000 Blackwell family. The weights take 58 GB, so a 96 GB card leaves room for the KV cache.
- For two cards, GPU peer-to-peer over PCIe must really work. On my board that needs `iommu=pt` on the kernel command line.

## 2. The weights

```bash
hf download mistralai/NemoChonk-Nano-95B-A7B-Preview --revision 734979ee6f2e51b194a223139ce58b00f7a6dde2 \
  --cache-dir /srv/models/hub
```

The repository holds only safetensors and JSON files, no code. I checked every shard's sha256 against the Hub's LFS ids. If the weights
sit on ZFS, read the files once in order before the first start: vLLM's loader asks for many small tensors, and on 1 MB records that
made it read 1.7 TB for 59 GB of weights.

## 3. The image

The Dockerfile and all patches are on Hugging Face:
[`willyb23/Mistral-5-Nano-95B-RTX-PRO-6000-vLLM`](https://huggingface.co/willyb23/Mistral-5-Nano-95B-RTX-PRO-6000-vLLM). It starts from
the official vLLM nightly, pinned by digest, and changes only Python files:

| Change | What it does |
|---|---|
| [vLLM PR 75326](https://github.com/vllm-project/vllm/pull/75326) | Adds the model. One more line lets its sparse attention run on this chip family |
| [vLLM PR 75384](https://github.com/vllm-project/vllm/pull/75384) | Prefers the b12x kernel for MXFP8 layers on this chip family |
| [vLLM PR 75378](https://github.com/vllm-project/vllm/pull/75378) | Allows a quantized output layer for drafting only |
| Expert kernels | Connects vLLM's b12x experts to this model's activation function, with Mistral's recipe of 4-bit weights and 8-bit activations |
| Low-latency router | Switches on a small-batch kernel for the router and two other small layers, exact at 1 to 32 tokens on this card |
| Linear attention in MXFP8 | Converts the GDP projections at load time (`VLLM_ML5_GDP=mxfp8`) |
| Reasoning effort names | Maps `medium`, `xhigh`, `minimal` and `none` to the three levels the model knows, so coding agents do not get an error |
| [vLLM PR 63161](https://github.com/vllm-project/vllm/pull/63161) | Prepares the answer parser once. Before, every request compiled about 1,000 text patterns again, several times over |
| Fast path for longer prompts | A setting, not a patch: CUDA graphs for up to 8,192 new prompt tokens. vLLM stops at 192 here, and an agent step is nearly always longer |

## 4. Launch

```bash
docker run -d --name mistral-5 --gpus '"device=0"' --shm-size 32g \
  -v /srv/models/hub:/models/hub:ro -e HF_HUB_OFFLINE=1 -e VLLM_ML5_GDP=mxfp8 \
  -p 127.0.0.1:<PORT>:8000 vllm-mistral-5 \
  /models/hub/models--mistralai--NemoChonk-Nano-95B-A7B-Preview/snapshots/734979ee6f2e51b194a223139ce58b00f7a6dde2 \
  --served-model-name mistral-5-nano \
  --tokenizer-mode mistral --config-format mistral --load-format mistral \
  --reasoning-parser mistral --tool-call-parser mistral --enable-auto-tool-choice \
  --max-model-len 262144 --max-num-seqs 32 --gpu-memory-utilization 0.90 \
  --moe-backend b12x \
  --compilation-config '{"max_prefill_cudagraph_capture_tokens":8192}' \
  --speculative-config '{"method":"mtp","num_speculative_tokens":2,"draft_lm_head_quantization":"nvfp4"}'
```

- `VLLM_ML5_GDP=mxfp8` converts the linear-attention projections while loading. Leave it out for Mistral's BF16 layers.
- `--moe-backend b12x` picks the expert kernels. `humming` is level with it under load and about 4% slower for one request.
- `draft_lm_head_quantization` affects only the guesses; the full output layer checks every token.
- `max_prefill_cudagraph_capture_tokens` costs about 3 GB, so the KV cache is about 10% smaller.
- For two cards add `--gpus all --ipc host`, `--tensor-parallel-size 2` and `-e VLLM_ALLREDUCE_USE_FLASHINFER_PCIE_IPC=1`.

A start takes two to three minutes once the weights are in memory.

## 5. Using it

```bash
curl http://127.0.0.1:<PORT>/v1/chat/completions -H 'Content-Type: application/json' -d '{
  "model": "mistral-5-nano", "reasoning_effort": "high", "temperature": 1.0, "top_p": 1.0, "min_p": 0.005,
  "messages": [{"role": "user", "content": "What is 17 * 23? Reply with the number only."}]}'
```

The answer is `391`, with the thinking in its own `reasoning` field. The model always reasons; `low` is its shortest setting.

## What did not help

| Tried | Result |
|---|---|
| Experts as standard NVFP4 (4-bit weights and 4-bit activations) on vLLM's CUTLASS kernel | Slower: 95 tok/s for one request and 770 in total at 32. The weights convert almost without loss (worst tensor error 0.001%), but that kernel does not suit this model's shape |
| Three draft tokens | Agent loops accept the third more often than plain code writing (27% against 13%), but it costs as much as it brings: 208 tok/s for one agent on the Max-Q against 211 with two, and 170 against 185 for plain code |
| Larger prefill chunks (16,384 tokens instead of 8,192) | No difference: about 15,000 tokens per second on the Max-Q either way |

## How I measured

Speed: a small load script sends prompts of about 2,000 tokens (Python source code, with the instruction to write a new module, or an
essay for the prose rows) and asks for exactly 512 output tokens. Every prompt starts with a different random line, so the prefix cache
cannot answer. It counts output tokens from the first streamed token to the last for one request, and all output tokens over the wall
time for several. After each start an uncounted warm-up runs, then the whole set twice; the second run is usually a little faster, so I
compare equal runs. Both cards were measured at the same time.

Accuracy: GSM8K and MMLU-Pro at temperature 0 with effort low, the same questions in the same order for every build, scored by rule. I
ran the stock setup twice to see the noise: the two runs already disagree on 137 of the 3,000 MMLU-Pro answers. The final setup disagrees
with the first stock run on 137, split evenly (68 to 69). The long-prompt test is generated from a fixed seed and has one exact right
answer per question.

## How I got here

1. I read the release and the open vLLM pull request. Two people had already reported on it from this chip family, one of them on this
   exact card at 106 tok/s, which gave me a number to reproduce.
2. I expected a standard NVFP4 conversion to be the win. It converted cleanly and ran slower, so I dropped it.
3. A profile of one request showed where a step went: 26% in the old kernel for the 8-bit layers, about 22% in the output layer, which
   runs four times per step and three of them only to guess, and 13% in the BF16 linear-attention layers.
4. I took those one at a time and measured each: the b12x kernel (to 130 tok/s), the NVFP4 draft layer (161), two drafts (163), the
   low-latency router kernel (178), the b12x experts (185) and the MXFP8 linear attention (209).
5. Only the last step changes the model's arithmetic in a way Mistral did not ship, so it had to pass the accuracy tests. To convert
   those layers the way Mistral converts the others, I worked out their rule from the scales in the checkpoint: the smallest power of two
   per 32 weights that fits the largest one. It reproduces all 40.8 million of them.

## Security notes

- My engine container has no route to the internet. A small gateway in front of it forwards only `/v1/`, `/health` and `/metrics`.
- Run offline (`HF_HUB_OFFLINE=1`) with the weights mounted read-only. No remote-code flag is needed.
- If others can reach the port, put the API behind a key read from an env file (`VLLM_API_KEY`), never on the command line.
- The image contains unreleased code. Read the patches before you build; they are short, apart from the model's own pull request.

## Credits

- [Mistral](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) for the model (Mistral 5 Ecosystem Open-Weight License, a
  modified MIT licence), built with NVIDIA.
- The authors of vLLM pull requests [75326](https://github.com/vllm-project/vllm/pull/75326),
  [75384](https://github.com/vllm-project/vllm/pull/75384) and [75378](https://github.com/vllm-project/vllm/pull/75378), and the people who
  tested the first on an RTX PRO 6000 and a DGX Spark.
- [local-inference-lab/flashinfer](https://github.com/local-inference-lab/flashinfer) and the author of its pull requests
  [591](https://github.com/local-inference-lab/flashinfer/pull/591), [592](https://github.com/local-inference-lab/flashinfer/pull/592) and
  [593](https://github.com/local-inference-lab/flashinfer/pull/593) for the b12x kernels (Apache-2.0).
