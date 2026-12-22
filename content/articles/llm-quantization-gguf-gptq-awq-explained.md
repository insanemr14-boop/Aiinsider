---
title: "LLM Quantization Explained: GGUF vs GPTQ vs AWQ, and Which One to Use"
description: "What quantization does to a large language model, how 8-bit and 4-bit weights save memory, and the practical differences between GGUF, GPTQ and AWQ. Includes a quick chooser by hardware and a checklist for testing quality loss."
excerpt: "Quantization is why a 70B model can run on two consumer GPUs. Here is what it actually changes, what you lose, and how to pick between GGUF, GPTQ and AWQ files."
seoTitle: "LLM Quantization Explained: GGUF vs GPTQ vs AWQ"
seoDescription: "How LLM quantization works, how much memory 8-bit and 4-bit save, and when to use GGUF, GPTQ or AWQ. A simple chooser by hardware plus a quality test checklist."
author: engineering-desk
category: open-source-llms
tags: ["quantization", "gguf", "gptq", "awq", "self-hosting", "local-llm"]
type: guide
publishDate: 2026-12-22
featured: false
editorsPick: false
trending: false
heroAlt: "LLM quantization explained: GGUF, GPTQ and AWQ"
faq:
  - question: "What is quantization in an LLM?"
    answer: "Quantization stores a model's weights with fewer bits, for example 8 or 4 bits instead of 16. The model needs less memory and often runs faster, at the cost of a small loss in accuracy that you should measure on your own tasks."
  - question: "Is GGUF better than GPTQ or AWQ?"
    answer: "None is better in general. GGUF is the format for llama.cpp and tools built on it such as Ollama and LM Studio, and it runs on CPUs, Apple Silicon and GPUs. GPTQ and AWQ are GPU formats used by serving engines such as vLLM. Pick the format your runtime supports best."
  - question: "How much quality does 4-bit quantization lose?"
    answer: "For most chat and coding tasks, a good 4-bit quantization of a model with 7 billion parameters or more loses little that users notice, while smaller models and tasks such as maths and long reasoning are more sensitive. The only reliable answer is to compare the quantized and full-precision model on your own evaluation set."
  - question: "Which GGUF quantization should I download?"
    answer: "Q4_K_M is the common default: a good balance of size and quality. Choose Q5_K_M or Q6_K if you have memory to spare and want to stay closer to the original, Q8_0 for near-lossless results, and go below 4 bits only when the model would not fit otherwise."
---

**Quick answer:** **Quantization** stores a model's weights in fewer bits, usually **8-bit or 4-bit instead of 16-bit**, cutting memory by about **half or three quarters**. **GGUF** is the file format of llama.cpp (and Ollama, LM Studio) and runs on CPUs, Macs and GPUs. **GPTQ** and **AWQ** are GPU-focused 4-bit methods used with serving engines like vLLM. Pick the format your runtime supports, start at 4-bit (for GGUF, **Q4_K_M**), and test quality on your own prompts.

![In this article: What quantization is; How much memory it saves; GGUF; GPTQ; AWQ; Which one to choose; How to test quality loss](/images/articles/llm-quantization-gguf-gptq-awq-explained-outline.webp)

## What is quantization?

A large language model is mostly a huge table of numbers called **weights**. Models are usually trained and released with each weight stored as a 16-bit number (FP16 or BF16). Quantization converts those weights to a smaller format, typically 8-bit or 4-bit integers, plus a little extra data (scales) needed to map them back to approximate the original values.

Fewer bits per weight means:

- **Less memory.** The model fits on smaller or fewer GPUs, or on a laptop.
- **Often faster generation.** Generating text is usually limited by how fast weights can be read from memory, so smaller weights can mean more tokens per second.
- **Some accuracy loss.** Rounding numbers loses information. Good methods keep that loss small.

Quantization of this kind happens **after training**. You do not need to retrain the model; you download (or produce) a quantized copy of it.

## How much memory does it save?

Weights take roughly **parameters x bytes per parameter**. For the same model, the precision you choose changes the size directly:

| Precision | Bytes per weight | 8B model | 70B model |
| --- | --- | --- | --- |
| 16-bit (FP16 / BF16) | 2 | about 16 GB | about 140 GB |
| 8-bit | 1 | about 8 GB | about 70 GB |
| 4-bit | about 0.5 to 0.6 | about 4.5 to 5 GB | about 38 to 42 GB |

Real 4-bit files are a little larger than half a byte per weight, because each small group of weights carries its own scale values, and some layers are often kept at higher precision. Remember that the **KV cache** for your context length comes on top of the weights. Our guide to [how much GPU memory you need to run an LLM](/articles/how-much-gpu-memory-to-run-llm/) walks through the full calculation.

## What is GGUF?

**GGUF** is the model file format of the open-source [llama.cpp](https://github.com/ggml-org/llama.cpp) project. It replaced the older GGML format in 2023. A single GGUF file holds the weights, the tokenizer and the model settings, which makes it easy to share and load.

Why people use it:

- **Runs almost anywhere.** CPUs, Apple Silicon (Metal), NVIDIA and AMD GPUs, and mixes of CPU and GPU, where some layers sit on the GPU and the rest in system RAM.
- **Many sizes from one model.** Quantization types range from 2-bit to 8-bit. Names like **Q4_K_M** mean roughly 4-bit using llama.cpp's "K-quant" scheme, medium variant. Q5_K_M and Q6_K are larger and closer to the original; Q8_0 is near-lossless.
- **Used by popular desktop tools.** Ollama and LM Studio both build on llama.cpp and use GGUF files.

GGUF is the natural choice for **local use on a laptop, a Mac or a single consumer GPU**, and for any setup where the model will not fully fit in GPU memory.

## What is GPTQ?

**GPTQ** is a post-training quantization method described in a [2022 research paper](https://arxiv.org/abs/2210.17323) by Frantar and colleagues. It quantizes a model one layer at a time and uses a small **calibration dataset** to adjust the remaining weights so that each layer's output changes as little as possible after rounding.

What that means in practice:

- It is **GPU-oriented**: GPTQ models are served with GPU kernels in engines such as vLLM and Hugging Face Transformers.
- It usually targets **4-bit** (sometimes 3-bit or 8-bit) with group-wise scales.
- Because it uses calibration data, results can depend slightly on what text was used to calibrate.

## What is AWQ?

**AWQ (Activation-aware Weight Quantization)** comes from a [2023 paper](https://arxiv.org/abs/2306.00978) by Lin and colleagues. Its key observation is that a small fraction of weights matter much more than the rest, and you can find them by looking at the **activations** (the values flowing through the model) on sample data. AWQ scales those important channels so they keep more precision once everything is rounded to 4-bit.

In practice AWQ is, like GPTQ, a **4-bit GPU format** widely supported by serving engines including vLLM. Many open models are published with both GPTQ and AWQ variants by the community, so you can often try both.

## GGUF vs GPTQ vs AWQ: which should you use?

The deciding question is **which runtime you will use**, not which method is "best".

| Your setup | Good starting choice | Why |
| --- | --- | --- |
| Laptop, Mac or CPU-only machine | GGUF (Q4_K_M) | Runs on CPU and Apple Silicon, simple single file |
| One consumer GPU, model does not fully fit | GGUF | Can split layers between GPU and system RAM |
| Ollama or LM Studio | GGUF | These tools are built on llama.cpp |
| GPU server with vLLM, many users | AWQ or GPTQ 4-bit, or FP8 | Fast GPU kernels and batching |
| Quality matters most and memory allows | 8-bit (Q8_0 or FP8) | Close to full precision at half the size |

For production serving, also look at **FP8**, an 8-bit floating-point format supported by recent NVIDIA data-centre GPUs and by vLLM. It halves memory with very small quality loss. For running engines side by side, see our [vLLM vs SGLang vs Ollama comparison](/articles/vllm-vs-sglang-vs-ollama-self-hosting-llms/).

A few rules of thumb:

1. **A bigger model at 4-bit often beats a smaller model at 16-bit** that uses the same memory. Test it on your tasks.
2. **Small models suffer more.** A 1B to 3B model loses more from 4-bit than a 70B model does. Use 5-bit to 8-bit for small models if you can.
3. **Below 4 bits gets risky.** 2-bit and 3-bit files exist, but quality drops faster. Use them only when nothing else fits.
4. **Mixture-of-experts models still need all their weights in memory.** Quantization helps them a lot, but size them by total parameters. See [what a mixture-of-experts model is](/articles/what-is-mixture-of-experts-model/).

## How do you check how much quality you lost?

Benchmarks published with a quantized file rarely match your workload. A simple test takes an afternoon:

1. **Collect 50 to 200 real prompts** from your use case, with what a good answer looks like.
2. **Run the full-precision model and the quantized model** on the same prompts with the same settings (temperature 0 or a fixed seed).
3. **Score both** with the same method: exact checks where possible (correct JSON, right number, passing tests), and a rubric or a blind side-by-side review for open-ended answers.
4. **Compare speed and memory too.** Note tokens per second and peak memory, since the point of quantizing is the trade-off.
5. **Pick the smallest version whose score you can accept.**

Our guide on [how to build an LLM evaluation set](/articles/how-to-build-llm-evaluation-set/) covers this in more detail.

## Common mistakes

- **Mixing formats and runtimes.** A GPTQ folder will not load in Ollama, and a GGUF file is not what vLLM is optimised for. Check your runtime's supported formats first.
- **Forgetting the KV cache.** A 4-bit model that "fits" can still run out of memory at long context. Some runtimes can also quantize the KV cache; test it, as it can affect long-context quality.
- **Comparing models at different precisions.** If you compare two models, quantize them the same way.
- **Trusting one benchmark score.** Average scores hide failures on the specific skills you need.

## The bottom line

Quantization is the reason open models are practical outside big data centres. Start with **GGUF Q4_K_M** for local and desktop use, **AWQ, GPTQ or FP8** for GPU serving, move up to 5-bit or 8-bit when memory allows, and always confirm on your own prompts that the smaller model is still good enough. For model choices to quantize, see our roundup of [top open-source LLMs](/articles/top-open-source-llms/).
