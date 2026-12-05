---
title: "vLLM vs SGLang vs Ollama: Which Should You Use to Self-Host an Open-Weight LLM?"
description: "vLLM, SGLang and Ollama all run open-weight language models on your own hardware, but they solve different problems. A practical comparison of throughput, ease of setup, hardware needs and when to pick each."
excerpt: "Ollama is the fastest way to run a model on a laptop. vLLM and SGLang are built to serve many users from GPUs. Here is how to choose between them, and how much hardware you really need."
seoTitle: "vLLM vs SGLang vs Ollama: Best Way to Self-Host an LLM"
seoDescription: "Compare vLLM, SGLang and Ollama for self-hosting open-weight LLMs: setup, throughput, batching, hardware, OpenAI-compatible APIs and which to choose for your use case."
author: engineering-desk
category: llms
tags: ["vllm", "sglang", "ollama", "self-hosting", "open-weight-models", "inference"]
type: comparison
publishDate: 2026-12-05
featured: false
editorsPick: false
trending: false
heroAlt: "Comparison of vLLM, SGLang and Ollama for self-hosting LLMs"
faq:
  - question: "What is the difference between vLLM and Ollama?"
    answer: "Ollama is a desktop-friendly tool that downloads and runs quantized models with one command, aimed at a single user on a laptop or workstation. vLLM is a production inference server designed to serve many concurrent requests from GPUs with high throughput, using techniques such as PagedAttention and continuous batching."
  - question: "Is SGLang faster than vLLM?"
    answer: "It depends on the workload. SGLang is especially strong when many requests share the same prompt prefix, such as agents and chat with long system prompts, because its RadixAttention caches and reuses shared prefixes. vLLM is very mature and widely supported. Benchmark both on your own traffic before deciding."
  - question: "Can I self-host a large model like Amazon Ergo?"
    answer: "Only with serious hardware. Amazon Ergo has about 1.1 trillion parameters, and Dell has said it runs on a single server with eight Nvidia B300 GPUs. For a laptop or a single consumer GPU, choose a much smaller open-weight model, usually in quantized form."
  - question: "Do these tools offer an OpenAI-compatible API?"
    answer: "Yes. vLLM, SGLang and Ollama can all expose an OpenAI-compatible HTTP endpoint, so most apps written for the OpenAI API can point at your self-hosted model by changing the base URL and model name."
---

**Quick answer:** Use **Ollama** to run an open-weight model on your own laptop or workstation with almost no setup. Use **vLLM** to serve a model to many users from GPUs in production; it is the most widely adopted option. Use **SGLang** when your traffic reuses long shared prompts, such as agents and chatbots with big system prompts, because its prefix caching can raise throughput. All three can expose an **OpenAI-compatible API**.

![In this article: When to self-host; Ollama; vLLM; SGLang; Side-by-side comparison; How much hardware you need; Our pick](/images/articles/vllm-vs-sglang-vs-ollama-self-hosting-llms-outline.webp)

## Why self-host an open-weight model at all?

Open-weight models now trail the best closed models by only [about six months](/articles/open-weight-vs-closed-ai-models-gap-2026/), and some, like Amazon's new [Ergo](/articles/amazon-ergo-open-weight-model-explained/), name vLLM and SGLang as supported engines on day one. Self-hosting makes sense when:

- your data cannot leave your own infrastructure,
- you run enough volume that per-token API prices add up,
- you want to fine-tune a model and serve your own version,
- you need predictable latency without a third party's rate limits.

If none of these apply, a hosted API is usually simpler. Our [OpenAI API tutorial](/articles/openai-api-tutorial/) covers that route.

## What is Ollama best for?

[**Ollama**](https://ollama.com/) is a local model runner. You install it, run a single command with a model name, and it downloads a quantized version of the model and starts a chat session or a local API. **Quantization** stores model weights at lower precision (for example 4-bit instead of 16-bit) so a model fits in less memory, with some loss in quality.

Ollama is best for:

- developers trying models on a laptop, including Apple Silicon Macs,
- private, offline use by one person,
- prototyping an app against a local endpoint before moving to a server.

It is not designed to serve hundreds of simultaneous users from a GPU cluster. For that, move to vLLM or SGLang.

## What is vLLM best for?

[**vLLM**](https://docs.vllm.ai/) is an open source inference and serving engine that started at UC Berkeley. Its core idea, **PagedAttention**, manages the memory a model uses for its attention cache in small pages, the way an operating system manages RAM. That lets it pack many requests onto one GPU. Combined with **continuous batching**, which adds new requests to a running batch instead of waiting for a batch to finish, it delivers high throughput.

vLLM is best for:

- production APIs serving many users,
- teams that want broad model and hardware support and a large community,
- multi-GPU deployments using tensor parallelism for models too big for one card.

## What is SGLang best for?

[**SGLang**](https://github.com/sgl-project/sglang) is an open source serving framework that also started in academia. Its signature feature, **RadixAttention**, keeps a tree of previously computed prompt prefixes and reuses them across requests. If thousands of requests start with the same long system prompt or the same document, SGLang computes that part once.

That makes it a strong fit for:

- AI agents, which resend the same instructions and tool definitions on every step,
- chatbots with long system prompts,
- structured output workloads, where SGLang has strong support for constrained generation.

## vLLM vs SGLang vs Ollama: side by side

| | Ollama | vLLM | SGLang |
| --- | --- | --- | --- |
| Main use | Local, single user | Production serving | Production serving, prefix-heavy traffic |
| Setup effort | Very low | Moderate | Moderate |
| Typical hardware | Laptop, workstation, single GPU | Data centre GPUs | Data centre GPUs |
| Key technique | Quantized local models | PagedAttention, continuous batching | RadixAttention prefix reuse |
| Concurrency | Low | High | High |
| OpenAI-compatible API | Yes | Yes | Yes |

## How much hardware do you need?

For example, an 8 billion parameter model needs about 16 GB just for its weights at 16-bit, but only about 4 to 5 GB at 4-bit. The general rule of thumb: model weights need roughly **2 bytes per parameter at 16-bit precision**, about 1 byte at 8-bit, and about half a byte at 4-bit, plus extra memory for the attention cache, which grows with context length and the number of concurrent users.

- A **7 to 8 billion parameter** model at 4-bit fits on most modern laptops or a consumer GPU.
- A **70 billion parameter** model at 4-bit needs roughly 40 GB or more, so a large workstation GPU or two smaller GPUs.
- A **trillion-parameter** mixture-of-experts model like Ergo is server territory: [The Times of India reports](https://timesofindia.indiatimes.com/technology/tech-news/michael-dell-makes-an-amazon-announcement-says-yesterday-amazon-unveiled-ergo-today-its-running-on-/articleshow/136452744.cms) Dell saying Ergo runs on one PowerEdge server with eight Nvidia B300 GPUs.

Mixture-of-experts models compute with only a fraction of their parameters per token, but all the parameters still need to be loaded into memory.

## Which one should you choose?

<!-- UNIQUE INSIGHT -->
**Our take:** most teams should use two of these, not one. Prototype on Ollama, because the feedback loop is minutes, then deploy on vLLM or SGLang with the same OpenAI-compatible client code. Choose between vLLM and SGLang by measuring your own traffic: if most requests share a long prefix, as agent workloads do, test SGLang first; otherwise vLLM's maturity is the safer default. The switch costs little because both speak the same API.

Whatever you run, the model is only half the system. See [what RAG is](/articles/what-is-rag/) and our explainer on [vector databases](/articles/vector-databases-explained/) to connect a self-hosted model to your own data, and [how MCP works](/articles/how-mcp-works/) to connect it to your tools.
