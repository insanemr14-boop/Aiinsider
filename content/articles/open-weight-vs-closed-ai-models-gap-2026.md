---
title: "How Far Behind Are Open-Weight AI Models? The Gap Is About Six Months"
description: "New analyses from Epoch AI and Sebastian Raschka put open-weight AI models roughly three to seven months behind the closed frontier in late 2026, with Chinese labs leading open releases. The numbers, the caveats and what it means for choosing a model."
excerpt: "Open-weight models from labs like Moonshot, Z.ai and Amazon now trail the best closed models by months, not years. Here is what the data shows, where it is shaky and how to use it when picking a model."
seoTitle: "Open-Weight vs Closed AI Models: How Big Is the Gap in 2026?"
seoDescription: "Open-weight AI models trail closed frontier models by about six months, per Epoch AI. Kimi K3.1 Pro closed to 93 days. The data, caveats and what it means for you."
author: research-desk
category: open-source-llms
tags: ["open-weight-models", "kimi", "glm", "epoch-ai", "benchmarks", "model-selection"]
type: analysis
publishDate: 2026-12-05
featured: false
editorsPick: false
trending: false
heroAlt: "Open-weight versus closed AI model capability gap"
faq:
  - question: "How far behind closed models are open-weight models?"
    answer: "About six months on average. Epoch AI's October 2026 data put the open-weight frontier, led by Z.ai's GLM-5.3, about six to seven months behind the closed frontier. Sebastian Raschka's analysis found Moonshot's Kimi K3.1 Pro matched Anthropic's Claude Fable 5.1 just 93 days after its release."
  - question: "Which open-weight models are closest to the frontier?"
    answer: "In late 2026 the leading open-weight models come mostly from Chinese labs, including Moonshot AI's Kimi K3.1 Pro and Z.ai's GLM-5.3. US open-weight models trail OpenAI's models by about 9 to 13 months on Epoch's data. Amazon's new Ergo reached the level of Claude Fable 5 about 177 days after that model's release."
  - question: "Is the gap between open and closed models shrinking?"
    answer: "Not clearly. Epoch's data shows the gap stayed in a four to seven month range through 2026, and Raschka says it stayed more or less the same over the year. The closest it ever came was in January 2025, when DeepSeek-R1 arrived just over a month after OpenAI's o1."
  - question: "Should I use an open-weight model instead of a closed one?"
    answer: "Use open weights when you need to self-host, control costs at high volume, fine-tune heavily or keep data in-house, and when a model that is roughly six months behind the frontier is good enough for the task. Use closed frontier models for the hardest reasoning tasks or where errors are costly."
---

**Quick answer:** Open-weight AI models trail the best closed models by **about six months** in late 2026. [Epoch AI's](https://epoch.ai/data-insights/open-closed-cyber-eci-gap) October data put the open-weight frontier, led by Z.ai's GLM-5.3, **six to seven months** behind closed leaders such as Claude Opus 5.5 and GPT-6 Astra. A separate analysis by researcher Sebastian Raschka found Moonshot's **Kimi K3.1 Pro matched Claude Fable 5.1 in 93 days**. The gap has held roughly steady all year.

![In this article: What the gap is; How it is measured; Which open models lead; Is it shrinking; The caveats; How to use this when choosing a model](/images/articles/open-weight-vs-closed-ai-models-gap-2026-outline.webp)

## How big is the open versus closed gap?

[The Register](https://theregister.com/ai-and-ml/2026/12/04/chinese-open-weight-models-now-about-six-months-behind-the-leaders/5314471) pulled together three independent sources on 4 December. Their headline figures:

| Source | Method | Finding |
| --- | --- | --- |
| Epoch AI | Epoch Capabilities Index (ECI) | Open-weight frontier about 6 to 7 months behind closed frontier (October 2026) |
| Sebastian Raschka | Artificial Analysis Progress Index, days until an open model matches a closed one | Kimi K3.1 Pro matched Claude Fable 5.1 after 93 days; Amazon Ergo matched Claude Fable 5 after 177 days |
| Novee | PWNBench agentic pentesting benchmark | Frontier closed models still clearly ahead on precision; Ergo sits with Chinese mid-pack models |

An **open-weight model** is one whose trained parameters you can download and run yourself. That is different from open source, which also implies an unrestricted licence and often the training code and data. Our list of [the top open-source LLMs](/articles/top-open-source-llms/) explains the difference in practice.

## How is the gap measured?

Both main methods compare scores on broad benchmark indexes over time, then ask how long it took an open model to reach a score a closed model had already reached.

- **Epoch's ECI** combines many benchmarks into a single capability score. Epoch notes an uncertainty of about plus or minus 3 points, so small differences are noise.
- **Raschka's method** measures days from a closed model's release until an open model matches its score on the Artificial Analysis Progress Index.

Because the methods differ, so do the answers. Raschka's 93 days for Kimi is about half the gap Epoch reports. Neither is wrong; they are measuring slightly different things with different benchmark mixes.

## Which open-weight models lead?

In late 2026, Chinese labs dominate the open frontier. Kimi K3.1 Pro from Moonshot AI and GLM-5.3 from Z.ai are the names that come up most. Alibaba's Qwen line and DeepSeek remain important too, though DeepSeek has reportedly published a policy on when it will withhold its most capable models from open release.

US open-weight models trail further. Epoch's data, as reported by The Register, puts 2026 US open releases such as Gemma 4 31B IT and Nemotron 3 Ultra about **9 to 13 months** behind comparable OpenAI models. Amazon's new [Ergo model](/articles/amazon-ergo-open-weight-model-explained/), at 177 days behind Claude Fable 5, is the strongest US-made open-weight entry so far. Mistral, which we covered when it released [Mistral Large 4 with open weights](/articles/mistral-large-4-open-weights/), remains Europe's main contender.

## Is the gap shrinking?

Not much. Epoch's data shows the gap stayed in a four to seven month range throughout 2026, and Raschka says it "stayed more or less the same over the course of the year." The closest it has ever been was January 2025, when DeepSeek-R1 landed just over a month after OpenAI's o1.

The Register suggests one reason: anti-distillation efforts by Anthropic and OpenAI in 2026 may have made it harder for open labs to learn from frontier model outputs. That is the publication's speculation, not a measured effect.

## What are the caveats?

- **Benchmarks are not your workload.** A model that matches another on an index can still be worse at your specific task, language or format.
- **Release cycles cause noise.** Raschka notes the gap "always fluctuates a bit due to release cycles," and December and January are busy months for Chinese releases.
- **Labs hold back their best.** Raschka points out that Anthropic and OpenAI reportedly have more capable models internally than they have released.
- **Reliability is not capability.** Novee found some open models made agent-specific mistakes, such as Ergo locking itself out of accounts, that a capability score does not capture.

## What does this mean when you choose a model?

<!-- UNIQUE INSIGHT -->
**Our take:** treat "six months behind" as a planning tool, not a ranking. If a closed model did your task well enough six months ago, an open-weight model can very likely do it now, at a lower cost and on hardware you control. If the task only became possible with the latest frontier release, stay on a closed model and re-test open options next quarter. Teams that run this check every quarter quietly cut their AI bills without giving up quality.

A practical routine:

1. Write 20 to 50 real test cases from your own work.
2. Run them on your current closed model and on one or two leading open-weight models.
3. Switch the tasks where the open model is good enough; keep the rest on the frontier model.
4. Repeat each quarter, because the line keeps moving.

For hosted options, compare our [Claude vs ChatGPT](/articles/claude-vs-chatgpt/) and [Gemini vs Claude](/articles/gemini-vs-claude/) guides. If you are building retrieval on top of an open model, our explainer on [what RAG is](/articles/what-is-rag/) is the next read.
