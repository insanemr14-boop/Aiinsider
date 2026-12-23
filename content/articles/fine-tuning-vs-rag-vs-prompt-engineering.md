---
title: "Fine-Tuning vs RAG vs Prompt Engineering: Which Should You Use?"
description: "Fine-tuning vs RAG vs prompt engineering explained: what each changes, what each costs, when to use which, and why most teams should start with prompts and evaluation before training anything."
excerpt: "Prompting changes the instructions, RAG changes what the model can look up, and fine-tuning changes the model itself. A decision guide for picking the cheapest tool that actually fixes your problem."
seoTitle: "Fine-Tuning vs RAG vs Prompt Engineering: Which to Use?"
seoDescription: "Fine-tuning vs RAG vs prompt engineering: what each changes, cost and effort, when to use which, and a step-by-step order that saves teams time and money."
author: engineering-desk
category: llms
tags: ["fine-tuning", "rag", "prompt-engineering", "llm-api", "ai-development"]
type: guide
publishDate: 2026-12-23
featured: false
editorsPick: false
trending: false
heroAlt: "Fine-tuning vs RAG vs prompt engineering: which should you use"
faq:
  - question: "What is the difference between fine-tuning and RAG?"
    answer: "RAG gives a model relevant documents at the moment it answers, so it can use facts it was never trained on. Fine-tuning trains the model on examples so its behaviour changes, such as its style, format or how it handles a narrow task. RAG is for knowledge; fine-tuning is mostly for behaviour."
  - question: "Should I fine-tune a model to teach it my company's documents?"
    answer: "Usually not. Facts change, and fine-tuning is a poor way to store and update them. Retrieval-augmented generation keeps documents in a searchable store, so you can update them instantly and show sources. Fine-tuning suits consistent behaviour, not changing knowledge."
  - question: "Is fine-tuning cheaper than long prompts?"
    answer: "Sometimes at very high volume, because a fine-tuned smaller model may need shorter prompts. But training, data preparation, evaluation and hosting add upfront and ongoing costs. Microsoft's Azure guidance warns of higher upfront costs and paying to host a custom model."
  - question: "Can I combine RAG and fine-tuning?"
    answer: "Yes. A common pattern is RAG for current facts plus a fine-tuned or carefully prompted model for a consistent tone and output format. Most teams add fine-tuning last, once prompts and retrieval are already measured and working."
  - question: "What should I try first?"
    answer: "Prompt engineering with a clear evaluation set. It is the fastest and cheapest to change. Add RAG when failures are caused by missing or outdated knowledge, and consider fine-tuning only when prompts and retrieval cannot reach the quality, format or cost you need."
---

**Quick answer:** In **fine-tuning vs RAG vs prompt engineering**, each fixes a different problem. **Prompt engineering** changes the instructions and examples you send; it is fast, cheap and should come first. **RAG (retrieval-augmented generation)** gives the model the right documents at answer time; use it when the model lacks knowledge or the facts change. **Fine-tuning** trains the model on examples to change its behaviour; use it last, for a consistent style, format or narrow task that prompts cannot reach.

![In this article: What each method changes; A side-by-side comparison; When to use prompt engineering; When to use RAG; When to use fine-tuning; Combining them; A decision order](/images/articles/fine-tuning-vs-rag-vs-prompt-engineering-outline.webp)

## What does each approach actually change?

The simplest way to choose is to ask what is wrong with the answers.

- **Prompt engineering** changes the request. Clearer instructions, a few examples, a set output format or a better role description can fix a surprising number of problems with no infrastructure at all. Our [prompt engineering guide](/articles/prompt-engineering-guide/) covers the techniques.
- **RAG** changes what the model can see. Your system searches a document store for passages related to the question and puts them in the prompt, so the model answers from your material. See [what is RAG](/articles/what-is-rag/) for the full picture.
- **Fine-tuning** changes the model. You train it on hundreds or thousands of example inputs and ideal outputs, so the behaviour is built in instead of described in every request.

If the model does not know something, that is a knowledge problem: RAG. If it knows enough but responds in the wrong way, that is a behaviour problem: prompts first, then fine-tuning.

## How do the three compare?

| | Prompt engineering | RAG | Fine-tuning |
| --- | --- | --- | --- |
| What it changes | Instructions and examples | Information the model sees | The model's weights |
| Best for | Most tasks, format, tone, reasoning steps | Private, large or changing knowledge | Consistent style or format, narrow repeated tasks |
| Setup effort | Hours | Days to weeks | Weeks, including data and evaluation |
| Updating | Edit the prompt | Update the documents | Retrain the model |
| Shows sources | No | Yes, if you return them | No |
| Main risk | Long prompts, inconsistency | Retrieval misses the right passage | Poor data bakes in bad behaviour |

## When is prompt engineering enough?

More often than teams expect. Modern models follow detailed instructions well, and a few good examples often fix format and tone. Prompting is the right first step when:

- you are still working out what "good" looks like;
- the task changes often;
- you need results this week, not next quarter;
- the volume is moderate, so a longer prompt costs little.

Anthropic's prompt engineering guidance starts with two prerequisites: a clear definition of success and a way to test against it. That matters for every approach. Build a small set of test cases first, as in our guide to [building an LLM evaluation set](/articles/how-to-build-llm-evaluation-set/), so you can tell whether a change helped.

## When should you use RAG?

Use RAG when failures come from missing or stale knowledge:

- answering questions about your products, policies or internal documents;
- content that changes weekly or daily, such as prices, stock or support articles;
- collections far larger than the model's [context window](/articles/what-is-a-context-window-llm/);
- cases where users need citations they can check.

RAG needs a search layer, usually embeddings in a [vector database](/articles/vector-databases-explained/), plus good chunking and ranking. Most RAG quality problems are retrieval problems: the right passage never reached the model. Measure retrieval separately from answer quality.

## When is fine-tuning worth it?

Fine-tuning earns its cost in a narrower set of cases:

- a strict, repeated output format the model keeps drifting from;
- a consistent brand voice across thousands of outputs;
- a narrow classification or extraction task at high volume, where a fine-tuned smaller model can match a larger one more cheaply;
- reducing prompt length when the same long instructions are sent millions of times.

Microsoft's [Azure OpenAI guidance on fine-tuning](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/prepare-dataset) advises teams to evaluate a base model with prompt engineering or RAG first to get a baseline, and warns of a higher upfront cost to training plus paying to host a custom model. Fine-tuning is also only as good as its training data: a few hundred inconsistent examples can make a model worse.

Do not fine-tune to teach facts. The model may blend or misremember them, you cannot easily update them, and it cannot show where an answer came from.

## Can you combine them?

Yes, and mature systems usually do. A typical stack looks like this:

1. A well-structured prompt with clear instructions and examples.
2. RAG to supply current, relevant documents.
3. Optionally, a fine-tuned model that reliably follows the house format and tone.

Each layer handles what it is good at. The prompt sets the task, retrieval supplies the facts and fine-tuning makes the behaviour consistent and cheaper at scale.

## Which should you try first? A decision order

Follow this order, and only move on when measurement says you must:

1. **Write an evaluation set** of 30 to 100 real examples with expected answers.
2. **Improve the prompt** and re-run the evaluation after each change.
3. **Try a stronger or different model** if quality is close but not there.
4. **Add RAG** if errors come from missing, private or outdated information.
5. **Improve retrieval** with better chunking, metadata filters and re-ranking.
6. **Consider fine-tuning** only for remaining behaviour, format or cost problems, with a clean dataset and the same evaluation set to prove it helped.

Teams that skip to step 6 often spend weeks training a model to fix a problem a better prompt or a working search index would have solved in an afternoon.

## What does this look like on a real project?

Take a support team that wants an assistant to answer customer questions about a software product. The path usually goes like this, and the numbers below are illustrative:

1. **Prompt only.** The model answers general questions well but invents details about the product's settings. Around half of the test questions fail, almost all because the model does not know the product.
2. **Prompt plus RAG.** The help centre is indexed and the top five passages are added to each request. Most knowledge failures disappear. The remaining errors come from passages that were never retrieved, so the team improves chunking and adds product-version filters.
3. **Tone and format.** Answers are now correct but vary in length and tone. Clearer instructions and three example answers in the prompt fix most of it.
4. **Fine-tuning, maybe.** Only if the team handles very high volume, and wants a smaller, cheaper model to match the quality, does fine-tuning on a few thousand reviewed answers make sense.

Each step was chosen by looking at why the remaining test cases failed, not by picking the most advanced technique first.

## What mistakes do teams make with these methods?

- **Fine-tuning for facts** that change next month, then retraining again and again.
- **No evaluation set**, so nobody can say whether a change helped or hurt.
- **Blaming the model for retrieval failures.** If the right passage never reached the prompt, no model can answer correctly.
- **Stuffing everything into the prompt.** Longer is not always better; models use long inputs unevenly, as the [Lost in the Middle](https://arxiv.org/abs/2307.03172) study showed.
- **Ignoring model choice.** Sometimes a different model, not a different technique, closes the gap.
- **Training on unreviewed data**, which teaches the model your past mistakes.

Anthropic's [prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) are a good reference before you decide prompts have hit their limit.

## What does each option cost to run?

Costs come from different places, so compare total cost per correct answer, not just price per token:

| Cost | Prompting | RAG | Fine-tuning |
| --- | --- | --- | --- |
| Upfront | Low | Indexing and search setup | Data preparation and training runs |
| Per request | Longer prompts cost more tokens | Retrieved passages add tokens | Shorter prompts, possibly a smaller model |
| Ongoing | Prompt maintenance | Keeping the index current | Retraining when needs change, hosting where required |

For self-hosted models, fine-tuning and serving also need GPU capacity; our guide to [how much GPU memory you need to run an LLM](/articles/how-much-gpu-memory-to-run-llm/) helps you size it.

The cheapest option is the one that reaches your quality bar with the least ongoing work. For most teams, that is a good prompt plus retrieval, measured against a real evaluation set.
