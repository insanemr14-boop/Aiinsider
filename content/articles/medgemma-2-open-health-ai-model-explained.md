---
title: "MedGemma 2 Explained: Google's Open Health AI Model, Sizes, Benchmarks and Limits"
description: "MedGemma 2 is Google's new open model for health AI developers, built on Gemma 4 with tool calling and grounding. The 26B MoE and E4B variants, hardware needs, benchmark gains and what it is not for."
excerpt: "Google has released MedGemma 2, an open model for building clinical agents and workflow tools. Here are the two sizes, how much memory they need, what the benchmark gains really mean and where the limits are."
seoTitle: "MedGemma 2: Sizes, Benchmarks, Hardware and Limits"
seoDescription: "MedGemma 2 explained: 26B MoE (4B active) and on-device E4B, built on Gemma 4, tool calling, about 58 GB and 18 GB memory, benchmark gains over Gemma 4 and clinical-use limits."
author: research-desk
category: google-ai
tags: ["medgemma", "google", "gemma", "health-ai", "open-weight-models", "ai-agents"]
type: news
publishDate: 2026-12-06
featured: false
editorsPick: false
trending: false
heroAlt: "MedGemma 2 open health AI model explained"
faq:
  - question: "What is MedGemma 2?"
    answer: "MedGemma 2 is an open model from Google for health AI developers, announced on 3 December 2026. It is built on Gemma 4, accepts multimodal input such as text, 2D medical images, clinical audio and FHIR records, outputs text, and adds tool calling and grounding for building clinical agents."
  - question: "What sizes does MedGemma 2 come in?"
    answer: "Two: MedGemma 2 26B, a mixture-of-experts model that activates about 4 billion of its 26 billion parameters per token, and MedGemma 2 E4B, an effective 4 billion parameter model designed for on-device use. Google lists about 58 GB and 18 GB of inference memory respectively at 16-bit precision."
  - question: "Can MedGemma 2 be used to diagnose patients?"
    answer: "No. Google's disclaimer says its outputs are not intended to directly inform clinical diagnosis, patient management decisions or treatment recommendations, and that it should not be used without appropriate validation. It is a starting point for developers, not a medical device."
  - question: "Where can I download MedGemma 2?"
    answer: "The weights are on Hugging Face as google/medgemma-2-26b-a4b-it and google/medgemma-2-e4b-it, under Google's Health AI Developer Foundations terms of use. Google also lists support in Transformers, vLLM, llama.cpp, Ollama, MLX, Unsloth and LiteRT-LM, and hosted access through Model Garden."
---

**Quick answer:** **MedGemma 2** is Google's open model for health AI developers, released on **3 December 2026**. It is built on **Gemma 4**, comes in a **26B mixture-of-experts** version (about 4B active per token) and an on-device **E4B** version, and adds **tool calling and grounding** so developers can build clinical agents. It is not cleared for diagnosis: Google says outputs should not directly inform clinical decisions without validation.

![In this article: What MedGemma 2 is; The two sizes; Hardware you need; What the benchmarks show; Licence and limits; Who should use it](/images/articles/medgemma-2-open-health-ai-model-explained-outline.webp)

## What is MedGemma 2?

Google announced MedGemma 2 on [The Keyword](https://blog.google/innovation-and-ai/technology/health/medgemma-2/) and in a more technical [Google Research post](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers) on 3 December. Google calls it its "most capable open model for health AI developers."

The first MedGemma was mainly a model you asked questions. MedGemma 2 is aimed at **agents and workflows**: it can call tools, ground its answers in supplied records and handle several input types. Google's research post describes multimodal input and text output, covering 2D medical imaging, clinical audio and text, including **FHIR** records (the common standard for exchanging electronic health data).

Adoption explains why Google is investing. The research post says the MedGemma family passed 10 million downloads from more than 60,000 users, with over 1,000 derivative models.

## MedGemma 2 sizes at a glance

| | MedGemma 2 26B MoE | MedGemma 2 E4B |
| --- | --- | --- |
| Design | Mixture of experts, about 4B of 26B parameters active per token | Effective 4B parameter model |
| Target | Servers and cloud | On-device and edge |
| Memory at 16-bit (Google figure) | About 58 GB | About 18 GB |
| Smaller build | Not listed | 4/8-bit .litertlm build, about 4 to 5 GB |
| Hugging Face ID | google/medgemma-2-26b-a4b-it | google/medgemma-2-e4b-it |

A **mixture-of-experts (MoE)** model holds many specialist sub-networks and activates only a few per token, so it computes like a small model while storing the knowledge of a larger one. Our explainer on [mixture-of-experts models](/articles/what-is-mixture-of-experts-model/) covers the trade-offs, including why the memory bill still follows the total size.

## What hardware do you need to run MedGemma 2?

Going by Google's numbers, the 26B MoE needs a single 80 GB data-centre GPU or a multi-GPU setup at full 16-bit precision. The E4B at 16-bit fits on a 24 GB card, and the quantised LiteRT-LM build fits in about 4 to 5 GB, which puts it within reach of laptops and some phones.

Google lists support in Hugging Face Transformers, vLLM, llama.cpp, Ollama, MLX, Unsloth and LiteRT-LM. If you are choosing a serving engine, our comparison of [vLLM vs SGLang vs Ollama](/articles/vllm-vs-sglang-vs-ollama-self-hosting-llms/) explains which fits a prototype and which fits production, and our guide to [GPU memory for LLMs](/articles/how-much-gpu-memory-to-run-llm/) shows how to work out the numbers yourself.

## What do the MedGemma 2 benchmarks show?

Google reports gains **relative to Gemma 4**, not absolute scores against other medical models:

| Benchmark | 26B MoE vs Gemma 4 | E4B vs Gemma 4 |
| --- | --- | --- |
| MedAgentBench (accuracy) | +6% relative | +9% relative |
| AgentEHR (F1) | +31% relative | Over 2.5x |
| MedCalc-Bench-Verified (accuracy) | +10% relative | +56% relative |
| Internal grounded clinical QA | +5% relative | +11% relative |

Two cautions. Relative gains over a general model show the medical tuning works, but they do not tell you how MedGemma 2 compares with closed health models. And one of the four results is on an internal Google benchmark that outsiders cannot check. Build your own evaluation on your own records before trusting it; our guide to [building an LLM evaluation set](/articles/how-to-build-llm-evaluation-set/) walks through how.

## What licence and limits apply?

The research post links MedGemma 2 to Google's [Health AI Developer Foundations](https://developers.google.com/health-ai-developer-foundations) programme and its terms of use and prohibited use policy. Read those terms before building a product, the same way you would with any [open-weight model](/articles/open-weight-vs-closed-ai-models-gap-2026/).

The disclaimer is explicit: outputs are not intended to directly inform clinical diagnosis, patient management or treatment recommendations, and the model should not be used without appropriate validation. In practice that means MedGemma 2 can draft, summarise, retrieve and route, but a qualified clinician must stay in the loop, and anything patient-facing needs its own regulatory review.

## Who should use MedGemma 2?

- **Health-tech developers** building record summarisation, coding support, triage routing or clinical search, who want to self-host for privacy.
- **Hospitals and research groups** that cannot send patient data to a third-party API and need a model they can run inside their own network.
- **Edge and device makers**: the E4B build is small enough to test offline, on-device assistants.

<!-- UNIQUE INSIGHT -->
**Our take:** the important change is not the benchmark gains, it is tool calling. A medical model that only answers questions has to know everything; a model that can look up a lab value, query a FHIR record or run a dosing calculator only has to know when to ask. That makes the open, self-hostable version far more useful to hospitals, because the data never leaves their network. It also moves the risk: once a model acts on records, the safety work shifts from "is the answer right" to "did it call the right tool with the right patient," which is exactly what teams should test first.

For the wider picture of how agents use tools, see our explainers on [how MCP works](/articles/how-mcp-works/) and [what RAG is](/articles/what-is-rag/).
