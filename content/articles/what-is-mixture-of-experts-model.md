---
title: "What Is a Mixture-of-Experts (MoE) Model? Total vs Active Parameters Explained"
description: "A mixture-of-experts model splits its layers into many expert sub-networks and a router sends each token to only a few of them. How MoE works, what total and active parameters mean, the real trade-offs and why most new large models use it."
excerpt: "Amazon Ergo, MiniMax M4 and MedGemma 2 all advertise one huge parameter count and one small one. Mixture of experts is why. Here is how it works in plain English, and what it means for cost, speed and hardware."
seoTitle: "What Is a Mixture-of-Experts Model? MoE Explained"
seoDescription: "Mixture of experts (MoE) explained: how routers pick experts per token, total vs active parameters, why MoE is cheaper to run but not to host, and examples from Mixtral to Ergo."
author: engineering-desk
category: llms
tags: ["mixture-of-experts", "moe", "llm-architecture", "active-parameters", "inference", "open-weight-models"]
type: guide
publishDate: 2026-12-06
featured: false
editorsPick: false
trending: false
heroAlt: "What is a mixture-of-experts model"
faq:
  - question: "What is a mixture-of-experts model in simple terms?"
    answer: "A mixture-of-experts (MoE) model is a neural network whose layers contain many smaller sub-networks called experts. For each token, a small router network picks a few experts to process it and skips the rest. The model can store a very large number of parameters while only using a small share of them for each token."
  - question: "What is the difference between total and active parameters?"
    answer: "Total parameters are every weight the model contains, which decides how much memory you need to load it. Active parameters are the weights actually used to process one token, which decides how much compute each token costs. A model with 1.1 trillion total and 55 billion active parameters stores a lot but computes like a much smaller model."
  - question: "Is a mixture-of-experts model cheaper to run?"
    answer: "Cheaper per token to compute, yes, because only the active parameters do work. But not cheaper to host, because all experts must sit in GPU memory in case the router picks them. MoE models save compute and time, not memory."
  - question: "Which AI models use mixture of experts?"
    answer: "Mistral's Mixtral 8x7B popularised open MoE models in 2023, and DeepSeek-V3 uses 671 billion total parameters with 37 billion active. Recent examples include Amazon Ergo and MedGemma 2's 26B version, which activates about 4 billion parameters per token."
---

**Quick answer:** A **mixture-of-experts (MoE) model** is a neural network whose layers are split into many smaller **expert** sub-networks, with a **router** that sends each token to only a few of them. That is why new models quote two sizes: **total parameters** (everything stored, which sets memory needs) and **active parameters** (what each token actually uses, which sets compute cost). MoE makes huge models cheap to run per token, but not cheap to host.

![In this article: How MoE works; Total vs active parameters; Why labs use it; The trade-offs; Examples; What it means for you](/images/articles/what-is-mixture-of-experts-model-outline.webp)

## How does a mixture-of-experts model work?

A standard ("dense") transformer sends every token through every weight in every layer. An MoE model replaces some of those layers, usually the feed-forward blocks, with a set of parallel experts plus a small router.

For each token, step by step:

1. The token arrives at an MoE layer.
2. The **router** scores every expert for that token.
3. Only the top few experts, often two, process it.
4. Their outputs are combined, weighted by the router's scores, and passed on.

Different tokens take different routes. Experts tend to specialise loosely, for example on code, certain languages or punctuation, but they are not neat human-style "specialists" in medicine or law. The specialisation is learned, statistical and often hard to interpret.

The idea is old. A 2017 Google paper by Noam Shazeer and colleagues, [Outrageously Large Neural Networks](https://arxiv.org/abs/1701.06538), showed sparse MoE layers could scale language models cheaply, and Google's Switch Transformer pushed it further in 2021.

## What do total and active parameters mean?

| | Total parameters | Active parameters |
| --- | --- | --- |
| What it counts | Every weight in the model | Weights used for one token |
| Decides | Memory needed to load the model | Compute and time per token |
| Example: Amazon Ergo | About 1.1 trillion | About 55 billion |
| Example: MiniMax M4 | 2.74 trillion | 66 billion |
| Example: MedGemma 2 26B | 26 billion | About 4 billion |

The ratio tells you how sparse a model is. [MiniMax M4](/articles/minimax-m4-explained-specs-pricing/) uses about 2.4% of its weights per token. [Amazon Ergo](/articles/amazon-ergo-open-weight-model-explained/) uses about 5%. [MedGemma 2](/articles/medgemma-2-open-health-ai-model-explained/) uses about 15%.

## Why do AI labs use mixture of experts?

- **More knowledge per unit of compute.** Training and inference costs follow active parameters, so a lab can grow total capacity without growing cost per token at the same rate.
- **Faster responses.** Fewer active weights per token means fewer calculations, so tokens come out quicker on the same hardware.
- **Lower API prices.** Cheaper compute per token is a big part of why sparse models are priced at around $1 per million input tokens rather than many times that.

## What are the trade-offs of MoE models?

<!-- UNIQUE INSIGHT -->
**Our take:** the most common misunderstanding about MoE is that "55 billion active" means it runs like a 55 billion parameter model on your hardware. It does not. Every expert has to be in memory because the router might pick any of them, so a 1.1 trillion parameter MoE needs roughly the memory of a 1.1 trillion parameter dense model. MoE is a compute discount, not a memory discount. That is why the biggest MoE models are excellent value through an API and expensive to self-host.

Other trade-offs:

- **Load balancing.** If the router keeps choosing the same few experts, the rest are wasted. Training uses extra techniques to spread tokens evenly.
- **Communication overhead.** When experts are spread across many GPUs, tokens have to travel between them, which can eat into the speed gain.
- **Quantisation and fine-tuning are trickier.** Rarely used experts get less training signal, and compressing them can hurt quality unevenly.
- **Batching matters.** MoE efficiency shines with many simultaneous requests; for a single user on one machine the advantage shrinks.

## Which models use mixture of experts?

Mistral's **Mixtral 8x7B**, released in December 2023, made MoE mainstream for open models: eight experts per layer, two used per token, about 47 billion total and 13 billion active parameters. **DeepSeek-V3** followed with 671 billion total and 37 billion active. Most large open-weight releases since, including several in our [top open-source LLMs](/articles/top-open-source-llms/) list, use some form of sparse expert design.

## What does MoE mean for choosing a model?

- **Using an API?** Look at price and quality; MoE is why big models have become cheap.
- **Self-hosting?** Size your GPUs by **total** parameters, not active ones. Our guide to [how much GPU memory you need to run an LLM](/articles/how-much-gpu-memory-to-run-llm/) shows the formula.
- **Comparing models?** Compare active parameters for speed and cost, total parameters for memory, and benchmarks you run yourself for quality. See [how to build an LLM evaluation set](/articles/how-to-build-llm-evaluation-set/).

For serving MoE models efficiently, engines such as vLLM and SGLang have dedicated support; our [vLLM vs SGLang vs Ollama](/articles/vllm-vs-sglang-vs-ollama-self-hosting-llms/) comparison explains which to use.
