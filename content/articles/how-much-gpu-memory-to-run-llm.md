---
title: "How Much GPU Memory Do You Need to Run an LLM? A Simple Formula with Examples"
description: "Work out the VRAM needed to run any large language model: parameters times bytes per parameter for the weights, plus KV cache for context, plus overhead. Worked examples for 8B, 70B and mixture-of-experts models at 16-bit, 8-bit and 4-bit."
excerpt: "Before you buy a GPU or rent a server, do the arithmetic. One formula covers model weights, context and overhead, and it works for dense and mixture-of-experts models alike."
seoTitle: "How Much GPU Memory to Run an LLM? VRAM Formula"
seoDescription: "LLM VRAM formula: parameters x bytes per parameter, plus KV cache, plus 10-20% overhead. Worked examples for 8B, 70B and MoE models at FP16, 8-bit and 4-bit."
author: engineering-desk
category: open-source-llms
tags: ["gpu", "vram", "self-hosting", "quantization", "kv-cache", "local-llm"]
type: guide
publishDate: 2026-12-06
featured: false
editorsPick: false
trending: false
heroAlt: "How much GPU memory to run an LLM"
faq:
  - question: "How do I calculate how much VRAM an LLM needs?"
    answer: "Multiply the number of parameters by the bytes per parameter: 2 bytes at 16-bit, 1 byte at 8-bit and about 0.5 bytes at 4-bit. Add memory for the KV cache, which grows with context length and the number of simultaneous users, then add 10 to 20 percent for runtime overhead."
  - question: "How much GPU memory do I need for an 8B model?"
    answer: "About 16 GB for the weights at 16-bit, 8 GB at 8-bit and 4 to 5 GB at 4-bit, plus KV cache. With a few thousand tokens of context, an 8B model at 4-bit runs comfortably on an 8 GB card, and at 16-bit on a 24 GB card."
  - question: "How much GPU memory do I need for a 70B model?"
    answer: "About 140 GB for the weights at 16-bit, 70 GB at 8-bit and about 35 to 40 GB at 4-bit, plus KV cache. At 4-bit that usually means two 24 GB cards or one 48 GB card; at 16-bit it needs multiple data-centre GPUs."
  - question: "Do mixture-of-experts models need less GPU memory?"
    answer: "No. Size memory by total parameters, not active parameters, because every expert must be loaded. A mixture-of-experts model is cheaper to compute per token, but needs about as much memory as a dense model of the same total size."
---

**Quick answer:** **VRAM** is the memory on a graphics card, and it decides which models you can run. **GPU memory for an LLM = weights + KV cache + overhead.** Weights are **parameters x bytes per parameter**: 2 bytes at 16-bit, 1 byte at 8-bit, about 0.5 bytes at 4-bit. So an 8B model needs about **16 GB** at 16-bit or **4 to 5 GB** at 4-bit, and a 70B model about **140 GB** or **35 to 40 GB**. Add **KV cache** for your context length and users, then **10 to 20%** for overhead.

![In this article: The formula; Weights by precision; The KV cache; Worked examples; Mixture-of-experts models; Which GPU to choose](/images/articles/how-much-gpu-memory-to-run-llm-outline.webp)

## What is the formula for LLM GPU memory?

**Total VRAM ≈ (parameters x bytes per parameter) + KV cache + 10 to 20% overhead**

Three parts:

1. **Weights.** The model itself. This is fixed once you choose a size and precision.
2. **KV cache.** Working memory that stores past tokens so the model does not recompute them. It grows with context length and with the number of requests served at once.
3. **Overhead.** The runtime, CUDA libraries, activations and fragmentation. Budget 10 to 20%.

The numbers below use decimal gigabytes and round freely. Treat them as planning estimates, then confirm with a real load test on your hardware.

## How much memory do the weights need?

| Precision | Bytes per parameter | 8B model | 27B model | 70B model |
| --- | --- | --- | --- | --- |
| 16-bit (FP16 / BF16) | 2 | 16 GB | 54 GB | 140 GB |
| 8-bit (INT8 / FP8) | 1 | 8 GB | 27 GB | 70 GB |
| 4-bit (GPTQ, AWQ, GGUF Q4) | about 0.5 | 4 to 5 GB | 14 to 16 GB | 35 to 40 GB |

4-bit formats store some extra scaling data, so real files are a little larger than half a byte per parameter. Quality loss at 8-bit is usually negligible; at 4-bit it is small for most chat and coding tasks but worth testing on yours.

Vendor figures line up with this arithmetic. Google lists about 58 GB of inference memory for the 26 billion parameter [MedGemma 2](/articles/medgemma-2-open-health-ai-model-explained/) at 16-bit: 52 GB of weights plus overhead.

## How much memory does the KV cache need?

The KV cache stores a key and a value vector for every token, in every layer. Its size per token follows one formula:

**KV cache per token = 2 x layers x KV heads x head dimension x bytes**

Take Llama 3.1 8B. Its published [model configuration](https://huggingface.co/meta-llama/Llama-3.1-8B/blob/main/config.json) lists 32 layers, 8 KV heads and a head dimension of 128. At 16-bit, that is 2 x 32 x 8 x 128 x 2 = **128 KB per token**. That adds up quickly:

- 8,000 tokens of context: about **1 GB**
- 128,000 tokens of context: about **16 GB**, more than the 4-bit weights themselves

For Llama 3.1 70B (80 layers, same head layout) it is about **320 KB per token**, or about 40 GB at 128,000 tokens.

Multiply by the number of simultaneous requests. Serving ten users at 8,000 tokens each costs ten times the cache of one. This is why long-context, multi-user serving is often limited by cache, not weights. Engines like vLLM manage the cache in pages to waste less of it, a technique described in the [PagedAttention paper](https://arxiv.org/abs/2309.06180); see our [vLLM vs SGLang vs Ollama](/articles/vllm-vs-sglang-vs-ollama-self-hosting-llms/) comparison.

## Worked examples

**8B model, one user, 8K context, 4-bit:** 5 GB weights + 1 GB cache + 1 GB overhead ≈ **7 GB**. Fits an 8 GB card, tightly; 12 GB is comfortable.

**8B model, 16-bit, 32K context:** 16 GB + 4 GB + 3 GB ≈ **23 GB**. A 24 GB card is the minimum.

**70B model, 4-bit, 8K context:** 38 GB + 2.5 GB + 5 GB ≈ **46 GB**. A 48 GB card or two 24 GB cards.

**70B model, 16-bit, team serving:** 140 GB of weights alone means at least two 80 GB data-centre GPUs, more once cache for several users is added.

## What about mixture-of-experts models?

Size memory by **total** parameters. A [mixture-of-experts model](/articles/what-is-mixture-of-experts-model/) only computes with a few experts per token, but all of them must be loaded. [Amazon Ergo](/articles/amazon-ergo-open-weight-model-explained/), with about 1.1 trillion total parameters, needs roughly 550 GB just for 4-bit weights even though only about 55 billion are active. That is multi-GPU server territory, not a workstation.

<!-- UNIQUE INSIGHT -->
**Our take:** most people size a GPU for the weights and get surprised by the cache. The weights are a one-off cost; the KV cache is a per-user, per-token cost that grows quietly as you add context and users. A practical rule: once the weights fit, keep at least as much memory again free for cache if you plan to serve long documents or more than a handful of people. If you cannot, cap the context length in your serving engine rather than letting requests fail at random under load.

## Which GPU should you choose?

| Use | Typical model | Memory to aim for |
| --- | --- | --- |
| Personal chat, coding helper | 7B to 14B at 4-bit | 8 to 16 GB |
| Stronger local model | 27B to 32B at 4-bit | 24 GB |
| Team tool, 70B class | 70B at 4-bit | 48 GB, or 2 x 24 GB |
| Production, large or MoE models | 70B+ at 8 or 16-bit | Multiple 80 GB GPUs |

Not sure you need to self-host at all? Our comparison of [open-weight and closed models](/articles/open-weight-vs-closed-ai-models-gap-2026/) covers when an API is the better deal, and [top open-source LLMs](/articles/top-open-source-llms/) lists models worth sizing for.
