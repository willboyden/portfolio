---
# Every number below was measured on my one-GPU Qwen4 lanes (an RTX PRO 6000, a GB10 box and an RTX 5090) on
# 2026-12-05 (source: my private lab notes).
# Host names, addresses, ports, user names and keys are placeholders on purpose.
title: Qwen4-35B-A3B (NVFP4 + FP8) on one GPU, three ways
summary: >-
  Qwen4-35B-A3B on SGLang with attention layers also in FP8 and a one-step draft. 55 tok/s
  on a GB10 box against 40, and the 262K window fits in 32 GB.
tags: [qwen4, sglang, nvfp4, fp8, gb10, rtx-5090, speculative-decoding, local-inference]
date: 2026-12-05
hardware: 1 × RTX PRO 6000 Blackwell (96 GB), or 1 × NVIDIA GB10 (DGX Spark class, 128 GB unified), or 1 × RTX 5090 (32 GB)
model: Qwen4-35B-A3B, NVFP4 experts (RadixArk quant, rev 7d83fac) with attention and shared experts converted to block FP8
engine: SGLang Qwen4 day-one image · tensor-parallel 1 · built-in draft head, 1-2 steps (or the DFlash2 drafter)
status: in-use
results:
  - GB10, one stream = 55 tok/s (published build and settings 40)
  - GB10, 8 requests at once = 165 tok/s in total (127)
  - RTX PRO 6000, 32 requests at once = 1,382–1,449 tok/s in total (1,157–1,167)
  - RTX PRO 6000, one stream with the DFlash2 drafter = 312 tok/s (275)
  - RTX 5090, window with drafting on = 262,144 tokens (65,536)
  - Weights on the GPU = 22.0 GB (23.0 GB)
---

This is how I run Qwen's Qwen4-35B-A3B on one GPU with SGLang, on three different machines: the exact checkpoint, how
I changed it, the image, every flag, the measured speeds and the tests behind them. It is written so you can rebuild
it. Where my setup has a machine name, an address, a port or a key, this page has a placeholder in angle brackets.

The short version: I started from RadixArk's NVFP4 build and the launch command on its model card, the day after the
model came out. Two changes mattered. The published builds quantize only the routed experts and leave 7.6 GiB of
attention, shared experts, embeddings and draft head in BF16; I converted the attention layers and shared experts to
block FP8 with a small CPU-only script, which made the GB10 box 10–12% faster and freed the gigabyte that lets a 32 GB
card hold the full window. And the model card's three draft steps are too many: one step is faster on every machine I
tried, by about 20% on the GB10 box and at 32 parallel requests on the big card.

## What runs

| Part | What I used |
|---|---|
| Model | `Qwen/Qwen4-35B-A3B`: a mixture-of-experts model with 40 layers, 256 routed experts and one shared expert per layer, linear and sparse attention, an n-gram embedding table, a vision tower and a built-in draft head |
| Checkpoint | [`RadixArk/Qwen4-35B-A3B-NVFP4`](https://huggingface.co/RadixArk/Qwen4-35B-A3B-NVFP4) at revision `7d83fac3c8f038eebf69d6373e332853fb5001a7`: 11 shards, 46.9 GB, then modified as described in section 3 |
| Quantization | Routed experts NVFP4 and the n-gram table FP8, as released. Added by me: sparse-attention q/k/v/o, linear-attention `in_proj_qkv` / `in_proj_z` / `out_proj` and the shared experts in block FP8 (128×128 blocks, no calibration data). Embeddings, output head, draft head and vision tower stay BF16 |
| Machines | One GPU per engine: an RTX PRO 6000 Blackwell (96 GB, capped at 400 W), a GB10 box (128 GB unified memory) or an RTX 5090 (32 GB) |
| Network | One machine. The weights are read from a storage server over NFS |
| Host software | NVIDIA driver 595 and rootless Docker; everything else is inside the image |
| Engine | SGLang, the `lmsysorg/sglang:qwen4` image as published on 2026-12-04, unpatched |
| Layout | Tensor-parallel 1, one process |
| Window | 262,144 tokens. KV pool on the 96 GB card at memory fraction 0.85: 5.47M tokens (4-bit KV cache, the engine's default for this model) |
| Speculative decoding | The model's built-in draft head, 1 step (2 draft tokens). For one stream on the big card: the separate DFlash2 drafter, 8-token blocks |
| API | OpenAI-compatible, on the same machine, reached only through a small gateway (see Security notes) |

## The measured result

All numbers are from 2026-12-05, with thinking on and the sampling settings of the Qwen4 model card. Speeds are
tokens per second on a 7.3K-token coding prompt with 1,024 output tokens. The value in brackets is RadixArk's build
with its model-card settings on the same machine.

| Test | Result |
|---|---|
| GB10, one stream | 55 tok/s (published build and settings 40) |
| GB10, 8 requests at once | 165 tok/s in total (127) |
| GB10, 16 requests at once | 203–205 tok/s in total |
| RTX PRO 6000, one stream, built-in draft head | 241–247 tok/s (225–238) |
| RTX PRO 6000, 32 requests at once | 1,382–1,449 tok/s in total (1,157–1,167) |
| RTX PRO 6000, one stream with the DFlash2 drafter | 312 tok/s (275) |
| RTX 5090, window with drafting on | 262,144 tokens (65,536) |
| RTX 5090, one stream | 241–246 tok/s (223–225) |
| RTX 5090, a 182K-token prompt | first token after 10.6 s, then 238 tok/s |
| Weights on the GPU | 22.0 GB (23.0 GB) |
| GSM8K, 1,315 problems both builds answered | 97.41% (97.49%); they disagree on 11 problems, 5 to 6 |
| MMLU, 2,918 sampled questions both builds answered | 91.33% (91.06%); they disagree on 90 questions, 49 to 41 |

Updated 2026-12-05: draft length measured on an agent loop (two steps for agentic coding; see Launch), and MMLU-Pro,
DROP and MATH-500 added to the comparison in the write-up linked below.

How each of these was measured is in [How I measured](#how-i-measured).

## 1. Hardware and network

- Any one of the three GPUs runs the whole model. What must match is the GPU family: the NVFP4 expert kernels need
  an NVIDIA Blackwell GPU.
- The 96 GB card has room to spare: the engine takes about 90 GB at memory fraction 0.85, almost all of it KV cache.
- The 32 GB card is the tight one. Weights and draft head take about 25.5 GB; what is left has to hold the KV cache,
  the linear-attention state and the engine's working memory. Section 4 has the settings that fit.
- On the GB10 box the GPU stayed at 57–63 °C during these runs.
- My big card is capped at 400 W. The same card uncapped will be somewhat faster.

## 2. The weights

Download RadixArk's build pinned to the revision, and Qwen's own FP8 build if you want to repeat the converter check
in section 3. I checked the sha256 of each shard against the Hub's LFS ids.

```bash
hf download RadixArk/Qwen4-35B-A3B-NVFP4 \
  --revision 7d83fac3c8f038eebf69d6373e332853fb5001a7 --cache-dir /srv/models/hub
hf download RadixArk/Qwen4-35B-A3B-Dflash2 \
  --revision cb9d9b21871526620506c9a6fb4d3f5ffff1bdc7 --cache-dir /srv/models/hub   # optional drafter, 0.79 GB
```

The repository ships Python files (tokenizer and processor) that the engine runs with `--trust-remote-code`. Read
them before you run them.

## 3. Converting the dense layers to FP8

SGLang's mixed-precision loader reads a quantization type per layer from `hf_quant_config.json`, so a checkpoint may
carry more layers in FP8 than its publisher chose. The conversion is small enough to describe completely:

1. For every 2-D weight named `self_attn.{q,k,v,o}_proj`, `linear_attn.{in_proj_qkv,in_proj_z,out_proj}` or
   `mlp.shared_expert.{gate,up,down}_proj` in the 40 layers (250 tensors): split it into 128×128 blocks, set each
   block's scale to `max|w| / 448`, divide, and store the result as FP8 E4M3. Do the arithmetic in bfloat16.
2. Store the scales as float32 beside the weight, under the same name with `weight_scale_inv` in place of `weight`.
3. In `hf_quant_config.json`, add each converted layer to `quantized_layers` as
   `{"quant_algo": "FP8_PB_WO", "group_size": 128}`.
4. Narrow the `exclude_modules` list. RadixArk's file excludes whole groups (every `self_attn*`, for example). A
   layer that is still excluded is built unquantized and reads the FP8 codes as plain numbers: the model then
   writes garbage and no draft token is ever accepted. My first build did exactly that. Replace each such pattern
   with patterns for the siblings you did not convert (the sparse-attention indexer, the linear-attention
   `in_proj_a`, `in_proj_b`, `in_proj_ba` and `conv1d`).

It runs on the CPU in a few minutes and needs no calibration data. I checked the quantizer first on the BF16
original: it reproduces the expert tensors of Qwen's official FP8 release byte for byte (27 of 27 checked). The
converted tensors differ from the BF16 ones by 2.65% on average (relative Frobenius norm). The checkpoint shrinks from
46.9 to 45.5 GB.

What I left alone: the output head (the engine's sampler multiplies its raw weight, so this needs an engine change),
the embeddings, and the draft head's experts (with those in FP8 the draft acceptance fell from 2.68 to 1.89 tokens
per round, and I do not know why yet).

## 4. Launch

The image is `lmsysorg/sglang:qwen4`, pinned by the digest I pulled on 2026-12-04
(`sha256:1a2931d9cb1e2815cc08b05b9c92a83a0e319ccf9519514dc31ccb2affc8165f` for x86-64). I run it without patches,
offline, with the weights mounted read-only.

```bash
docker run -d --gpus device=<GPU_UUID> --shm-size 32g --network <INTERNAL_NET> \
  --cap-drop ALL --security-opt no-new-privileges \
  -e HF_HUB_OFFLINE=1 -e TRANSFORMERS_OFFLINE=1 -e HF_HOME=/tmp/hf \
  -v /srv/models/hub:/models/hub:ro --entrypoint python <IMAGE> -m sglang.launch_server \
  --model-path /models/hub/<CONVERTED_CHECKPOINT> --served-model-name qwen4-35b-a3b \
  --trust-remote-code --host 0.0.0.0 --port 8000 --tp 1 \
  --qsa-indexer-dtype fp8_e4m3 \
  --linear-attn-prefill-backend flashinfer --linear-attn-decode-backend flashinfer \
  --mamba-ssm-dtype bfloat16 \
  --speculative-algorithm NEXTN --speculative-num-steps 1 --speculative-eagle-topk 1 \
  --speculative-num-draft-tokens 2 \
  --reasoning-parser qwen4 --tool-call-parser qwen4 \
  --mem-fraction-static 0.85 --chunked-prefill-size 8192 --context-length 262144 \
  --enable-metrics
```

Everything except the draft length is the command on RadixArk's model card with the SGLang cookbook's notes for
this card. What I changed:

- `--speculative-num-steps 1 --speculative-num-draft-tokens 2`: one draft step instead of three. Draft tokens are
  always steps plus one. One step is the fastest for single-turn generation. For agentic coding use two
  (`--speculative-num-steps 2 --speculative-num-draft-tokens 3`): on the RTX PRO 6000 one agent decoded at 316 tok/s
  with two steps against 280 with one, and on the GB10 box one to three steps were level. Four or more steps were
  slower on every machine and workload.

Per machine:

| Machine | Change to the command |
|---|---|
| RTX PRO 6000, many requests | add `--moe-runner-backend flashinfer_cutlass`: prompts are read about 15% faster and 32–64 requests gain 5–8%, for 5–8% less single-stream speed |
| RTX PRO 6000, one stream | replace the four `--speculative-*` flags with the DFlash2 drafter's: `--speculative-algorithm DFLASH --speculative-draft-model-path <DRAFTER> --speculative-dflash-block-size 8 --speculative-draft-kv-cache-dtype bf16 --speculative-use-block-verification` |
| GB10 | `--mem-fraction-static 0.65` and `--moe-runner-backend flashinfer_cutlass` (no single-stream cost there) |
| RTX 5090 | `--mem-fraction-static 0.92 --ple-offload-embedding --max-mamba-cache-size 16 --max-total-tokens 270000 --max-running-requests 4 --chunked-prefill-size 2048` and 2 draft steps |

On the 32 GB card the pools must be given explicitly. Sized by the memory fraction alone, the engine leaves itself no
working memory and dies at warm-up. With 24 or more linear-attention state slots four requests run at once, but a
182K-token prompt then fails; 16 slots is the setting where long prompts work.

## 5. Using it

```bash
curl http://<HOST>:<PORT>/v1/chat/completions -H 'Content-Type: application/json' -d '{
  "model": "qwen4-35b-a3b", "max_tokens": 2048,
  "messages": [{"role": "user", "content": "What is 17 * 23? Reply with the number only."}]}'
```

A correct answer has `391` in `content` and the model's thinking in `reasoning_content`. Send
`"chat_template_kwargs": {"enable_thinking": false}` to switch thinking off: the same answer then takes 4 output
tokens instead of 16. Tool calls and images (as `data:` URLs) work through the same endpoint.

## What did not help

| Tried | Result |
|---|---|
| 4 draft steps (RTX PRO 6000) | 216 tok/s single and 1,086 at 32 requests, against 235–244 and 1,212–1,221 with 3 |
| 5 draft steps, or no drafting (GB10, published build) | 32 and 30 tok/s, against 40 with 3 steps |
| `--speculative-adaptive` (RTX PRO 6000) | out of memory while capturing graphs, also at memory fraction 0.78 |
| `--enable-mixed-chunk` (RTX PRO 6000) | the engine died at 8 parallel requests |
| A 4-bit draft head (`--speculative-draft-model-quantization modelopt_fp4`) | no speed difference |
| Both 96 GB cards as one tensor-parallel-2 engine | only 20–25% more than one card: two one-card engines give more in total |
| BF16 or FP8 KV cache instead of the 4-bit default | no quality difference in my test up to 223K-token prompts, so the default stays |
| The DFlash2 drafter under load | 800 tok/s at 8 requests and 1,123 at 32, against 868 and 1,382–1,439 with the one-step built-in head; it also makes the engine keep the KV cache in BF16 (1.42M tokens instead of 5.30M) |
| FP8 for the draft head's experts | draft acceptance fell from 2.68 to 1.89 tokens per round |

## How I measured

Speed rows: a script inside the engine's container sends a 7.3K-token coding prompt (and a prose prompt of the same
length as a cross-check) asking for 1,024 output tokens, streamed, with thinking on. One stream is the decode speed
between the first and the last token, the mean of 3–4 requests after a warm-up request; "N requests at once" is all
output tokens divided by the wall time of N parallel requests. Each engine start is one sample. Ranges are several
starts; a single number is one start. Two starts of the same setup differ by a few percent within the hour and by up
to 10–15% across a day on these machines, so I treated a difference under 10% between single starts as no result:
the GB10 build comparison comes from alternating starts of the two checkpoints (three and four starts), and the
drafter comparison on the big card is bracketed by a baseline start before and after it. The weight and KV pool sizes
are the engine's own startup log lines. The 32 GB card's long-prompt row is one 182K-token request. The numbers in
brackets are RadixArk's build with the model card's flags on the same machine, the same day.

Quality rows: both checkpoints were served side by side with the same image and flags, one GPU each, and given the
same seeded samples by NVIDIA's NeMo Evaluator: all 1,319 GSM8K problems and 3,000 MMLU questions, thinking on,
temperature 0, an 8,192-token output cap. GSM8K is scored on the last number after "The answer is" with markdown and
currency signs removed (the harness's literal scorer counts `**25**.` as wrong). The rows compare only the questions
both builds answered: 4 GSM8K requests failed at my rate limiter, and on MMLU 45 and 54 answers were empty because
the thinking used the whole output cap. Counting those as wrong, MMLU reads 89.17% for the published build and 89.23%
for mine. An exact McNemar test on the disagreements gives p = 1.00 and p = 0.46: no difference these benchmarks can
see. Both are easy for this model, so they bound a loss; they do not prove equality on harder work. Three more
benchmarks and the agent-loop draft sweep are in the
[write-up](https://willboyden.github.io/portfolio/writing/qwen4-faster-build-three-gpus/).

## How I got here

1. I started from RadixArk's NVFP4 build and the launch command on its card, plus the SGLang cookbook's notes per
   card, and measured that as the baseline on all three machines, along with Qwen's own FP8 build on the big card
   (211–213 tok/s single stream, slower than NVFP4).
2. Reading the checkpoint's headers showed that only the routed experts and the n-gram table were quantized. The
   engine's loader takes a quantization type per layer, so I wrote the converter in section 3, one component at a
   time. The first build produced garbage until I found the exclusion list (step 4 there).
3. On the GB10 box the converted build was 10–12% faster with nothing else changed. On the 32 GB card the freed
   gigabyte was the difference between a 64K window with one request and the full window with two.
4. Sweeping the draft length showed the card's default of 3 steps losing to 2 and to 1 everywhere: the GB10 box went
   from 45 to 50 to 55 tok/s, and the big card from 1,212 to 1,335 to 1,449 tok/s at 32 requests with single-stream
   speed unchanged.
5. The cutlass expert kernel read prompts about 15% faster on all three machines, at a single-stream cost only on
   the two desktop cards.
6. Last, the separate DFlash2 drafter: the fastest single stream on the big card, slower than the one-step built-in
   head from 8 requests up.

## Security notes

- The image is a day-one build and the checkpoint needs `--trust-remote-code`, so I treat both as untrusted: the
  engine runs on a container network with no route out, and clients reach it through a small reverse proxy that
  forwards only the OpenAI paths, the health check and the metrics.
- Put the API behind a key if anything but your own machine can reach it, and bind it to a private address only.
- Run offline (`HF_HUB_OFFLINE=1`) with the weights mounted read-only.
- Read the tokenizer and processor Python files in the checkpoint before you let the engine run them.

## Credits

- [Qwen](https://huggingface.co/Qwen/Qwen4-35B-A3B) for the model and its FP8 build (Apache-2.0).
- [RadixArk](https://huggingface.co/RadixArk/Qwen4-35B-A3B-NVFP4) for the NVFP4 build this starts from, its launch
  command, and the [DFlash2 drafter](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2).
- [SGLang](https://github.com/sgl-project/sglang) for the engine, its Qwen4 image and the cookbook's per-card notes.
- [NVIDIA Model Optimizer](https://github.com/NVIDIA/Model-Optimizer) for the mixed-precision checkpoint format.
