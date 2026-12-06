---
title: "MiniMax M4 Explained: 2.74 Trillion Parameters, 1M Context, Pricing and Open Weights Plan"
description: "MiniMax M4 is a natively multimodal model with 2.74 trillion total parameters and 66 billion active per token, a 1M-token context and API pricing of $0.80 per million input tokens. Specs, claims, the weights timeline and the cyber restrictions."
excerpt: "MiniMax has detailed M4, a 2.74 trillion parameter multimodal model trained under compute limits and served on Huawei chips. What is in it, what it costs, what the benchmark claims do and do not show, and when the weights arrive."
seoTitle: "MiniMax M4: Specs, Pricing, Benchmarks and Open Weights"
seoDescription: "MiniMax M4 explained: 2.74T total and 66B active parameters, 1M context, MSA2 sparse attention, $0.80/$3.10 per million tokens, weights promised in weeks, and a separate Cyber edition."
author: research-desk
category: llms
tags: ["minimax", "minimax-m4", "open-weight-models", "chinese-ai", "llm-pricing", "huawei"]
type: news
publishDate: 2026-12-06
featured: false
editorsPick: false
trending: false
heroAlt: "MiniMax M4 model explained"
faq:
  - question: "What is MiniMax M4?"
    answer: "MiniMax M4 is a large language model from Chinese AI company MiniMax. According to MiniMax, it is natively multimodal, has 2.74 trillion total parameters with 66 billion active per token, supports a 1 million token context window and uses a new sparse attention method called MSA2 in all 68 attention layers."
  - question: "Is MiniMax M4 open source?"
    answer: "Not yet. MiniMax says it will continue to open-source its model weights and hopes to complete this within the next few weeks. Until the weights and their licence are published, M4 is available only through MiniMax's API and subscription plan."
  - question: "How much does the MiniMax M4 API cost?"
    answer: "MiniMax lists $0.80 per million input tokens, $3.10 per million output tokens and $0.05 per million cached input tokens. It also offers access through its M Plan subscription."
  - question: "Why is MiniMax M4's cybersecurity capability limited?"
    answer: "MiniMax says it attenuated cybersecurity capabilities in the public general-purpose version of M4. A separate Cyber edition is reserved for compliant security research institutions."
---

**Quick answer:** **MiniMax M4** is a natively multimodal large language model from MiniMax with **2.74 trillion total parameters** and **66 billion active per token**, a **1 million token** context window and API pricing of **$0.80 per million input tokens and $3.10 per million output tokens**. MiniMax says the **weights will be open-sourced within weeks**, but they are not out yet, and the public version has deliberately weakened cyber capabilities.

![In this article: What MiniMax M4 is; Specs at a glance; Pricing; Reading the benchmark claims; Open weights and the cyber edition; Who should try it](/images/articles/minimax-m4-explained-specs-pricing-outline.webp)

## What is MiniMax M4?

MiniMax set out the details in a research post titled [MiniMax M4: The Intelligence Frontier Under Compute Constraints](https://www.minimax.io/blog/m4), with a technical report on [GitHub](https://github.com/MiniMax-AI/MiniMax-M4). The title is the point: M4 was built by a Chinese lab with limited access to top NVIDIA hardware, and MiniMax argues it has reached frontier-class scale anyway.

The headline design choice is sparsity. Only 66 billion of M4's 2.74 trillion parameters work on any given token, about 2.4%. That is the same idea behind [mixture-of-experts models](/articles/what-is-mixture-of-experts-model/) such as Amazon Ergo, though MiniMax's post does not use that label. M4 also uses a new sparse attention method, **MSA2**, in all 68 attention layers, which is how it handles a million-token context without the cost exploding.

## MiniMax M4 specs at a glance

| Item | MiniMax M4 |
| --- | --- |
| Total parameters | 2.74 trillion |
| Active parameters per token | 66 billion |
| Input | Natively multimodal |
| Context window | 1 million tokens |
| Attention | MSA2 sparse attention, all 68 attention layers |
| Weights | Promised "within the next few weeks" |
| API price | $0.80 input, $3.10 output, $0.05 cached input (per million tokens) |

All figures are from MiniMax's own post.

## How does MiniMax M4 pricing compare?

At $0.80 in and $3.10 out, M4 sits in the same low-cost band as other large sparse models. [Amazon Ergo](/articles/amazon-ergo-open-weight-model-explained/), for comparison, is reported at $1 input and $3 output on Bedrock. The 5 cent cached-input rate matters most for agents, which resend long context on every step.

Price per token is not cost per task, though. A model that needs more steps or more retries can cost more overall. Test on your real workload before switching.

## How should you read the M4 benchmark claims?

MiniMax's benchmark tables are published as images. The figures it states in text are:

- **Posttrain Bench v1.2:** M4 scores 38.2.
- **Throughput:** at 100 tokens per second per user, M4 on Huawei's 950DT chips delivers 3 times the throughput of Kimi K3.1 on NVIDIA GB300, using SemiAnalysis data for the Kimi side.
- **Showcase:** a browser M4 built from scratch scores 100/100 on the Acid3 compatibility test.

The throughput claim is the most interesting, because it suggests serious inference performance on Chinese hardware. But these are vendor numbers, and the showcase is a demo rather than a standard benchmark. Wait for independent leaderboards. Our look at [the gap between open-weight and closed models](/articles/open-weight-vs-closed-ai-models-gap-2026/) shows how the leading open models have trailed the closed frontier.

## When will M4's weights be released?

MiniMax writes that it will "continue to open-source the model weights" and hopes to finish within the next few weeks. No licence has been named. When the weights do land, check the licence before building on them; "open weights" can carry use restrictions that "open source" does not, as our [top open-source LLMs](/articles/top-open-source-llms/) guide explains.

Self-hosting will not be casual. A 2.74 trillion parameter model needs multiple high-memory GPU nodes even when quantised, because every parameter must sit in memory even if only a fraction is used per token. Our guide to [how much GPU memory an LLM needs](/articles/how-much-gpu-memory-to-run-llm/) shows the arithmetic.

## What is the M4 Cyber edition?

MiniMax says it **attenuated** cybersecurity capabilities in the public model and keeps a separate **Cyber edition** for compliant security research institutions. That mirrors a wider trend of labs gating offensive-security skills. For defenders, it means the public M4 may be weaker at tasks such as exploit analysis than its raw size suggests. Our coverage of [AI security risks](/articles/ai-security-risks/) explains why labs are doing this.

## Who should try MiniMax M4?

- **Cost-sensitive teams** running long-context or agentic workloads, where the cached-input price matters.
- **Builders planning to self-host** later, who can trial the API now and switch when weights arrive.
- **Teams tracking non-NVIDIA inference**, since M4 is the clearest claim yet of frontier-scale serving on Huawei hardware.

<!-- UNIQUE INSIGHT -->
**Our take:** the most important number in the M4 post is not 2.74 trillion, it is the throughput claim on Huawei chips. If a Chinese lab can train and serve a model this large on domestic hardware at competitive speed, export controls slow the frontier less than intended, and the price floor for capable models keeps falling. For buyers outside China, the practical question is licensing and data handling, not capability: read the terms when the weights land, and keep sensitive data on a self-hosted copy rather than a foreign API.
