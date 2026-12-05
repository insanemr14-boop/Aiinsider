---
title: "Amazon Ergo Explained: AWS's 1.1 Trillion Parameter Open-Weight Model, Pricing and Licence"
description: "Amazon Ergo is AWS's first open-weight model: 1.1 trillion parameters, about 55 billion active, a 1M-token context and Bedrock pricing of $1 per million input tokens. What it is, what the licence allows and who should try it."
excerpt: "AWS has released Ergo, a 1.1 trillion parameter mixture-of-experts model with open weights and aggressive Bedrock pricing. Here is what is in it, what the licence really allows and how it compares."
seoTitle: "Amazon Ergo: Specs, Pricing, Licence and How It Compares"
seoDescription: "Amazon Ergo explained: 1.1T-parameter MoE, ~55B active, 1M context, $1/$3 per million tokens on Bedrock, the Ergo Open Weights License, and how it stacks up."
author: research-desk
category: open-source-llms
tags: ["amazon", "aws", "ergo", "open-weight-models", "bedrock", "trainium"]
type: news
publishDate: 2026-12-05
featured: false
editorsPick: false
trending: false
heroAlt: "Amazon Ergo open-weight model explained"
faq:
  - question: "What is Amazon Ergo?"
    answer: "Ergo is an open-weight large language model from Amazon Web Services, unveiled at re:Invent 2026. It is a mixture-of-experts model with about 1.1 trillion total parameters and roughly 55 billion active per token, a context window of 1 million tokens and a maximum output of 128,000 tokens."
  - question: "Is Amazon Ergo open source?"
    answer: "No. The weights are downloadable under the Amazon Ergo Open Weights License, which permits quantizing, fine-tuning, reinforcement learning and distillation. That is an open-weight licence, not an OSI-approved open source licence, so read its terms before building a product on it."
  - question: "How much does Amazon Ergo cost on Bedrock?"
    answer: "The Next Platform reports Bedrock pricing of $1 per million input tokens, $3 per million output tokens and 3 cents per million cached tokens. You can also download the weights and run them yourself with inference engines such as vLLM or SGLang."
  - question: "How does Ergo compare with closed frontier models?"
    answer: "AWS claims Ergo is 3.5 times faster than Claude Opus 5.5 at one tenth of the cost on its FMR-Bench benchmark. That is a vendor benchmark. An independent tracker cited by The Register found Ergo reached the level of Claude Fable 5 about 177 days after that model's release, so it trails the closed frontier by roughly six months."
---

**Quick answer:** **Amazon Ergo** is AWS's first open-weight large language model. It is a mixture-of-experts model with about **1.1 trillion parameters**, roughly **55 billion active** per token, a **1 million token** context window and up to 128,000 output tokens. It is available on Amazon Bedrock at a reported **$1 per million input tokens and $3 per million output tokens**, and the weights can be downloaded under a custom licence that allows fine-tuning and distillation but is not open source.

![In this article: What Amazon Ergo is; Specs at a glance; What the licence allows; Pricing and speed claims; How it compares; Who should try it](/images/articles/amazon-ergo-open-weight-model-explained-outline.webp)

## What is Amazon Ergo?

AWS unveiled Ergo at re:Invent 2026. The most detailed account so far comes from [The Next Platform](https://www.nextplatform.com/ai/2026/12/04/aws-takes-a-different-tack-with-ergo-open-weight-ai-models/5314775), which covered the launch on 4 December. AWS executive Peter DeSantis framed the goal plainly: "We set out to build the fastest, most cost-effective model for doing real work."

That framing matters. Ergo is not pitched as the smartest model in the world. It is pitched as a model that does agentic and coding work at a price and speed that make it practical to run all day. A **mixture-of-experts (MoE)** model splits its parameters into many specialist sub-networks and only activates a few of them for each token. That is how Ergo can hold 1.1 trillion parameters yet compute with only about 55 billion at a time, which keeps inference cost closer to a mid-sized dense model.

## Amazon Ergo specs at a glance

| Item | Amazon Ergo |
| --- | --- |
| Architecture | Mixture of experts |
| Total parameters | About 1.1 trillion |
| Active parameters per token | About 55 billion |
| Context window | 1 million tokens |
| Maximum output | 128,000 tokens |
| Weights | Downloadable, Amazon Ergo Open Weights License |
| Hosted access | Amazon Bedrock, with SageMaker for fine-tuning |
| Self-hosting | Supported inference engines include SGLang and vLLM |

All figures are as reported by The Next Platform from AWS's launch material.

## What does the Ergo licence allow?

The weights ship under the **Amazon Ergo Open Weights License**. According to The Next Platform, it lets you quantize the model, fine-tune it, run reinforcement learning on it and distill it into smaller models. Those are the rights most teams actually want.

It is still not open source in the strict sense. Open source licences approved by the Open Source Initiative do not restrict who may use the software or for what. Custom model licences usually do carry conditions, so before you ship a product built on Ergo, have someone read the licence text itself rather than relying on a summary. Our roundup of [the top open-source LLMs](/articles/top-open-source-llms/) explains why the difference between "open weights" and "open source" matters for commercial use.

## How much does Ergo cost, and how fast is it?

The Next Platform reports these Bedrock prices:

- **Input:** $1 per million tokens
- **Output:** $3 per million tokens
- **Cached input:** 3 cents per million tokens

The cached price is the one to watch for agents. Coding and research agents resend the same long context (a repository, a document set, a system prompt) on every step. If most of that context is cached, the effective cost of a long agent run drops sharply.

On speed, AWS says Ergo runs at more than 400 tokens per second on its Trainium 3 chips, and about 2,200 tokens per second when a Trainium 3SR system handles the decode stage. Dell has separately said Ergo runs on a single PowerEdge server with eight Nvidia B300 GPUs, so the model is not tied to Amazon hardware.

## How does Ergo compare with other models?

AWS's own chart, presented by Matt Wood, claims Ergo is **3.5 times faster than Claude Opus 5.5 at one tenth of the cost** on a benchmark called FMR-Bench, and 50% faster with 10% lower cost than Moonshot's Kimi. Treat these as vendor numbers: FMR-Bench is AWS's choice of test, and launch benchmarks are picked to flatter.

Independent data tells a more measured story. [The Register](https://theregister.com/ai-and-ml/2026/12/04/chinese-open-weight-models-now-about-six-months-behind-the-leaders/5314471) cites Sebastian Raschka's analysis, which found Ergo reached the level of Claude Fable 5 about **177 days** after that model shipped. Security firm Novee placed Ergo among the Chinese open-weight models in the middle of its agentic pentesting benchmark, and noted problems such as the model locking itself out of accounts.

So the honest summary is: Ergo looks like a strong, cheap open-weight workhorse, roughly half a year behind the best closed models. For many workloads, that is exactly the right trade.

## Who should try Amazon Ergo?

- **Teams already on AWS** running high-volume agent or coding workloads where cost per task matters more than peak quality.
- **Companies that need to self-host** for data residency or compliance, and want a large model they can run on their own GPUs.
- **Builders who distill**: the licence explicitly allows distillation, so Ergo can serve as a teacher for smaller, task-specific models.

It is less obviously the right pick if you need the very best reasoning on hard problems, or if you are not on AWS and only want a hosted API. In that case compare it against the hosted options in our [Claude vs ChatGPT](/articles/claude-vs-chatgpt/) guide.

## What Ergo says about AWS's AI strategy

<!-- UNIQUE INSIGHT -->
**Our take:** Ergo is less a bid for the top of the leaderboard than a bid for the bill. AWS earns money when tokens run on its chips, and the cheapest way to make tokens run there is to give away a capable model and price the hosted version near cost. The 3 cent cached rate is the tell: it targets exactly the long, repetitive context that agents generate. If that pricing holds, the pressure lands first on other hosted mid-tier models, not on the frontier labs.

It also shows that "open" has become a distribution tactic for cloud providers, not only for research labs. Expect more open-weight releases tied to a specific cloud's hardware and pricing, and expect the licence terms, not the parameter counts, to decide which ones businesses can actually use.

If you are planning an agent build around a model like Ergo, our guide to [the best AI agents](/articles/best-ai-agents/) covers the frameworks that sit on top of it, and [how MCP works](/articles/how-mcp-works/) explains how to connect it to your tools.
