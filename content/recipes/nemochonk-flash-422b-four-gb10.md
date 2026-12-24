---
# Every number below was measured on my four-GB10 lane on 2026-12-18 (source: my private lab notes).
# Host names, addresses, ports, user names and keys are placeholders on purpose.
title: Mistral 5 Flash 422B on four DGX Sparks, 43 tok/s
summary: >-
  One coding request runs at 43 tok/s instead of 26 on four DGX Sparks. Benchmark scores match
  Mistral's precision.
tags: [mistral-5, nemochonk, mistral, vllm, mxfp8, gb10, dgx-spark, rdma, local-inference]
date: 2026-12-18
hardware: 4 × DGX Spark (NVIDIA GB10, 128 GB unified memory each), one 200 GbE ConnectX-7 port per box through a switch
model: Mistral 5 Flash 422B-A24B Preview, Mistral's own weights (rev 418b84a), BF16 layers converted to MXFP8 at load
engine: vLLM nightly 12454414 + open pull requests and small patches · tensor-parallel 4 · built-in MTP, 3 drafts
status: in-use
results:
  - One coding request = 43–44 tok/s (stock settings 26)
  - One prose request = 39–42 tok/s (24)
  - 4 coding requests at once = 87–88 tok/s in total (72)
  - 16 coding requests at once = 179 tok/s in total
  - GSM8K, all 1,319 problems = 97.42% (Mistral's precision 97.65%)
  - MMLU-Pro, 600 questions = 87.67% (Mistral's precision 87.17%)
---

This is how I run Mistral 5 Flash 422B-A24B Preview (Mistral's repository name for it is NemoChonk Flash) as one vLLM engine across four DGX Sparks: the exact
checkpoint, the image, every flag, the measured speeds and the tests behind them. It is written so you can rebuild it. Where my setup
has a machine name, an address, a port or a key, this page has a placeholder in angle brackets.

The short version: Mistral lists two to eight datacenter GPUs for this model. Four Sparks hold it with about 27 GB to spare on each, and with
stock settings they write 26 tok/s for one coding request. Two things were in the way. The boxes have to add up their results after every
layer, and the standard path for that is slow for such small messages. And Mistral ships the parts outside the experts in 16-bit, which
these machines' memory has to read again for every token. A direct RDMA path between the boxes and 8-bit versions of those layers bring it
to 43–44 tok/s.

## What runs

| Part | What I used |
|---|---|
| Model | `mistralai/NemoChonk-Flash-422B-A24B-Preview`: a mixture-of-experts model, 422B parameters of which 24B are active, 512 routed experts and one shared expert per expert layer, 40 linear-attention (GDP) layers, 12 sparse-attention layers, a vision encoder and a built-in draft (MTP) layer |
| Checkpoint | [`mistralai/NemoChonk-Flash-422B-A24B-Preview`](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) at revision `418b84aa0a1f4c912fe220f544f515a44b259389`: 13 shards, 258.3 GB |
| Quantization | Experts in MXFP4, as released. Converted at load time: attention, linear-attention, shared-expert and dense layers from BF16 to MXFP8, and an NVFP4 copy of the output layer for drafting only |
| Machines | Four DGX Sparks: GB10 (sm_121), 128 GB of unified memory each |
| Network | One ConnectX-7 port per box at 200 GbE, RoCE v2, through one switch, both halves of the port in use |
| Host software | NVIDIA's DGX OS and Docker; everything else is inside the image |
| Engine | vLLM nightly at commit `12454414`, plus vLLM pull requests 75326, 75384, 75378 and 63161, a few small patches, and b12x from a FlashInfer fork for the RDMA path |
| Layout | Tensor-parallel 4, one process per box |
| Window | Set to 1,048,576 tokens, with a 16 GiB KV cache per box (1.98M tokens). Tested with prompts of up to 163,000 tokens |
| Speculative decoding | The model's built-in MTP layer, 3 draft tokens per step |
| API | OpenAI-compatible, on node 0, behind an API key |

## The measured result

Updated 2026-12-24: the model is named Mistral 5 Flash throughout (this page first used Mistral's repository name, NemoChonk Flash), and the Hugging Face package moved to the matching name. No number or setting changed.

All numbers are from 2026-12-18, at temperature 1.0, top_p 1.0 and min_p 0.005 (Mistral's recommendation) with reasoning effort high.
"Stock" is the same checkpoint and engine without the conversions, the RDMA path and the draft copy.

| Test | Result |
|---|---|
| One coding request | 43–44 tok/s (stock 26) |
| One prose request | 39–42 tok/s (24) |
| 4 coding requests at once | 87–88 tok/s in total (72) |
| 4 prose requests at once | 93–98 tok/s in total (64) |
| 16 coding requests at once | 179 tok/s in total |
| GSM8K, all 1,319 problems | 97.42% (Mistral's precision 97.65%) |
| MMLU-Pro, 600 sampled questions | 87.67% (Mistral's precision 87.17%) |
| Lookups and pointer chains in prompts of 22K and 163K tokens | 24 of 24 right |
| One all-reduce of 4 × 5,632 BF16 values between the four boxes | 22 µs (an eager NCCL call: 65 µs) |
| Free memory per box while serving | 26 to 30 GB |

How each of these was measured is in [How I measured](#how-i-measured).

## 1. Hardware and network

- Four boxes with 128 GB each. The weights take about 60 GB per box.
- RoCE v2 between the boxes, with the same GID index on each. The RDMA path needs the RDMA devices and an unlimited memlock in the container.
- Heat: network and engine threads that wait in a busy loop heated node 0's chip to 91 °C while its GPU was at 65 °C. With them on the
  efficient cores it peaked at 74 °C under 16 requests. The start script pins NCCL's threads, and
  `cool.sh` in the same folder moves the rest: run it once on each box while the engine is working.
- A very long prompt is the hardest load: at about 890,000 tokens one box's chip reached 91 °C within a few minutes and my temperature guard
  stopped the run. I have not tested a prompt of that size to the end.

## 2. The weights

```bash
hf download mistralai/NemoChonk-Flash-422B-A24B-Preview --revision 418b84aa0a1f4c912fe220f544f515a44b259389 \
  --local-dir /srv/models/NemoChonk-Flash-422B-A24B-Preview
```

The repository holds only safetensors and JSON files, no code. I checked every shard's sha256 against the Hub's LFS ids. My boxes read the
files from one storage server over NFS, read-only.

## 3. The image

The Dockerfile, the patches and the start script are on Hugging Face:
[`willyb23/Mistral-5-Flash-422B-four-DGX-Spark-vLLM`](https://huggingface.co/willyb23/Mistral-5-Flash-422B-four-DGX-Spark-vLLM). It starts
from the official vLLM nightly, pinned by digest, and changes only Python files:

| Change | What it does |
|---|---|
| [vLLM PR 75326](https://github.com/vllm-project/vllm/pull/75326) | Adds the model. One more line lets its sparse attention run on this chip family |
| RDMA all-reduce | Sends sums of up to 1 MiB straight between the boxes' pinned memory, in one GPU launch; larger ones stay on NCCL |
| MXFP8 at load | Converts the BF16 layers on the CPU while loading, with the rule behind Mistral's own 8-bit scales |
| [vLLM PR 75384](https://github.com/vllm-project/vllm/pull/75384) | Prefers the b12x kernel for MXFP8 layers on this chip family |
| [vLLM PR 75378](https://github.com/vllm-project/vllm/pull/75378) | Allows a quantized output layer for drafting only |
| [vLLM PR 63161](https://github.com/vllm-project/vllm/pull/63161) | Prepares the answer parser once instead of on every request, which shortens the wait before each answer |
| NVLink path off | The model's fused all-reduce needs NVLink and fails across machines |
| Reasoning effort names | Maps `medium`, `xhigh`, `minimal` and `none` to the three levels the model knows |

## 4. Launch

Fill in `cluster.env` once (the four addresses, the network device, its RDMA devices) and copy the folder to every box. Then start ranks 3, 2
and 1, and rank 0 last:

```bash
docker build -t vllm-mistral-5-flash .      # on every box
./start-rank.sh 3                           # on node 3, then 2 on node 2, 1 on node 1, 0 on node 0
curl http://<NODE0_IP>:<PORT>/health        # ready after about 9 minutes
```

The engine part of the command:

```bash
--tensor-parallel-size 4 --nnodes 4 --node-rank <RANK> --master-addr <NODE0_IP> --master-port <MASTER_PORT> \
--max-model-len 1048576 --kv-cache-memory-bytes 17179869184 --max-num-seqs 16 --max-num-batched-tokens 8192 \
--tokenizer-mode mistral --config-format mistral --load-format mistral \
--reasoning-parser mistral --tool-call-parser mistral --enable-auto-tool-choice --moe-backend humming \
--speculative-config '{"method":"mtp","num_speculative_tokens":3,"draft_lm_head_quantization":"nvfp4"}'
```

- `VLLM_ALLREDUCE_B12X_ROCE=1` turns on the RDMA path, `VLLM_ML5_TRUNK=mxfp8` and `VLLM_ML5_GDP=mxfp8` the conversions.
- The KV cache is set in bytes, so the memory left over does not depend on what else runs on a box.
- The script starts a small memory guard beside the engine. On these machines CPU and GPU share one memory, and a box that runs out stops
  answering, so the guard stops the engine while 10 GB are still free.

## 5. Using it

```bash
curl http://<NODE0_IP>:<PORT>/v1/chat/completions -H "Authorization: Bearer $VLLM_API_KEY" -H 'Content-Type: application/json' -d '{
  "model": "mistral-5-flash", "reasoning_effort": "high", "temperature": 1.0, "top_p": 1.0, "min_p": 0.005,
  "messages": [{"role": "user", "content": "What is 17 * 23? Reply with the number only."}]}'
```

The answer is `391`, with the thinking in its own `reasoning` field. Tools, JSON schema and images work.

## How I measured

Speed: a small load script on another machine sends prompts of about 2,000 tokens (Python source code, with the instruction to write a new
module, or an essay for the prose rows) and asks for exactly 400 output tokens. Every prompt starts with a different random line, so the
prefix cache cannot answer. One request is the median of three; several are all output tokens over the wall time. An uncounted warm-up
runs first. Every run was watched by a script that stops the load if a chip gets too hot.

Accuracy: GSM8K and MMLU-Pro at temperature 0 with effort low, the same questions in the same order for both versions, 12 at a time, scored
by rule. "Mistral's precision" is the same engine with the conversions off, so the layers stay in BF16. Of the
1,319 maths problems the converted version got 5 wrong that the other had right, and 2 the other way round; of the 600 MMLU-Pro
questions it lost 5 and won 8 (exact McNemar test: p = 0.45 and 0.58).

The all-reduce: 200 replays of a captured CUDA graph on all four boxes, with the sums checked against the exact result. The NCCL figure is the mean of 100 eager calls.

## How I got here

1. The plain model came up with stock vLLM settings plus the model's pull request, after I switched off one fused kernel that expects NVLink.
   It wrote 26 tok/s and the GPUs drew about 32 W each: they were mostly waiting.
2. Converting the layers that Mistral ships in 8-bit for the smaller Nano model, and drafting through an NVFP4 output layer, gave 32 tok/s.
   I worked out the conversion rule from Nano's checkpoint; it reproduces all 40.8 million of its scales.
3. I wrote a small plug-in that lets vLLM use the b12x RDMA all-reduce, and tested it alone before loading the model: right sums every
   time, three times faster than NCCL for the messages this model sends.
4. That and 8-bit linear attention together gave 44 tok/s. The accuracy runs above decided that the conversions stay.

## Security notes

- Keep the network between the boxes private: the engine's traffic between ranks is not authenticated.
- Put the API behind a key read from an env file (`VLLM_API_KEY`), never on the command line, and bind it to the private address only.
- Run offline (`HF_HUB_OFFLINE=1`) with the weights mounted read-only. No remote-code flag is needed.
- The image contains unreleased code. Read the patches before you build; they are short, apart from the model's own pull request.

## Credits

- [Mistral](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) for the model (Mistral 5 Ecosystem Open-Weight License, a
  modified MIT licence), built with NVIDIA.
- [tonyd2wild](https://github.com/tonyd2wild/Mistral5-NemoChonk-Flash-4x-DGX-Spark) ran this model on four Sparks first and published that
  8-bit layers and a one-shot RDMA all-reduce are the way to go. I used the ideas, not the code.
- The authors of vLLM pull requests [75326](https://github.com/vllm-project/vllm/pull/75326),
  [75384](https://github.com/vllm-project/vllm/pull/75384) and [75378](https://github.com/vllm-project/vllm/pull/75378).
- [local-inference-lab/flashinfer](https://github.com/local-inference-lab/flashinfer) for b12x and its RDMA all-reduce (Apache-2.0).
