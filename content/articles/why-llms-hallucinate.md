---
title: "Why Do LLMs Hallucinate? Causes and 9 Ways to Reduce It"
description: "Why LLMs hallucinate, from next-word prediction and rare facts to evaluations that reward guessing, plus practical ways to reduce hallucinations in prompts, RAG systems and production apps."
excerpt: "Language models hallucinate because they are trained to produce likely text and scored in ways that reward confident guesses. What causes it, which tasks are most at risk, and the techniques that actually reduce it."
seoTitle: "Why Do LLMs Hallucinate? Causes and How to Reduce It"
seoDescription: "Why LLMs hallucinate: next-word prediction, rare facts and evaluations that reward guessing. Plus 9 practical ways to reduce hallucinations in real apps."
author: engineering-desk
category: llms
tags: ["hallucinations", "llm-reliability", "rag", "prompt-engineering", "llm-evaluation"]
type: guide
publishDate: 2026-12-23
featured: false
editorsPick: false
trending: false
heroAlt: "Why do LLMs hallucinate: causes and ways to reduce it"
faq:
  - question: "What is an LLM hallucination?"
    answer: "It is an answer a language model states confidently that is false or not supported by the information it was given, such as an invented citation, a wrong date or a made-up product feature."
  - question: "Why do language models hallucinate?"
    answer: "They are trained to predict plausible next words, not to check facts, and rare facts cannot be reliably learned from patterns. OpenAI's 2025 research adds that common training and evaluation methods reward guessing over admitting uncertainty."
  - question: "Can hallucinations be eliminated completely?"
    answer: "No current technique removes them entirely. Grounding answers in provided documents, allowing the model to say it does not know, asking for citations and verifying claims reduce them substantially, but critical outputs still need checking."
  - question: "Does RAG stop hallucinations?"
    answer: "It reduces them by giving the model relevant source text, but the model can still misread sources or fill gaps when retrieval misses the right passage. Measure retrieval quality and require answers to cite the retrieved text."
  - question: "Do newer models hallucinate less?"
    answer: "Generally yes on many benchmarks, but every major provider still describes hallucination as an open problem. Rates vary a lot by task: rare facts, citations, numbers and long-tail questions remain the riskiest."
---

**Quick answer:** **Why do LLMs hallucinate?** Because they are trained to produce plausible text, not verified facts. Rare details, such as a specific person's birthday or an exact citation, cannot be reliably learned from patterns, so the model fills the gap with something that sounds right. OpenAI's 2025 research adds a second cause: most training and evaluation methods **reward confident guessing over saying "I don't know"**. You can reduce hallucinations a lot with grounding, permission to abstain, citations and verification, but not eliminate them.

![In this article: What a hallucination is; Why models hallucinate; Which tasks are riskiest; Nine ways to reduce it; Measuring hallucinations; When to keep a human in the loop](/images/articles/why-llms-hallucinate-outline.webp)

## What counts as an LLM hallucination?

A hallucination is an answer the model states confidently that is false, or that is not supported by the material it was given. Common forms include:

- **invented facts:** a wrong date, statistic or product specification;
- **fake references:** citations, case law or URLs that do not exist;
- **unfaithful summaries:** a summary that adds claims the source never made;
- **made-up tool results:** an agent reporting that it ran a test or found a file when it did not.

The danger is the confidence. A hallucinated answer usually reads exactly like a correct one.

## Why do language models hallucinate?

### They predict likely text, not true text

A language model learns, from enormous amounts of text, which words tend to follow which. That makes it excellent at grammar, style and common knowledge, which appear many times in the training data. But some facts appear rarely or only once. OpenAI's paper [Why language models hallucinate](https://openai.com/index/why-language-models-hallucinate/) argues that arbitrary low-frequency facts cannot be predicted from patterns alone, so errors on them are statistically expected.

### Scoring rewards guessing

The same research makes a sharper point. Under accuracy-only grading, a blank answer scores zero, while a guess sometimes scores a point. The paper uses a birthday example: guessing a date gives roughly a 1-in-365 chance of being right, while "I don't know" guarantees no credit. Models trained and compared on such scores learn that confident guessing pays. The authors propose penalising confident errors more than expressions of uncertainty.

### The prompt invites invention

Many hallucinations are encouraged by the request itself: asking for "five studies that prove X" when fewer exist, asking about a document the model was never given, or demanding an answer in a fixed format with no room for "not found".

### The context is missing, too long or contradictory

If the right information is not in the context, the model falls back on what it learned in training, which may be outdated or wrong. Very long inputs cause their own problems; see our guide to the [context window](/articles/what-is-a-context-window-llm/).

## Which tasks are most likely to hallucinate?

| Task | Risk | Why |
| --- | --- | --- |
| Rewriting or summarising text you provide | Lower | The answer is in the input |
| Common knowledge questions | Lower | Facts seen many times in training |
| Questions about recent events | High | After the training cutoff |
| Exact numbers, dates, quotes | High | Rare, precise details |
| Citations and references | High | Plausible-looking titles are easy to generate |
| Niche people, companies, products | High | Little training data |
| Long agent runs | Medium to high | Errors compound across steps |

## What are 9 practical ways to reduce hallucinations?

Anthropic's guide to [reducing hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations) and common production practice point to the same set of techniques:

1. **Allow "I don't know".** Explicitly tell the model it may say it lacks enough information. This single instruction can sharply cut invented answers.
2. **Ground answers in provided documents.** Supply the source text and instruct the model to use only that material, not general knowledge.
3. **Use retrieval for facts.** For product, policy or company questions, use [retrieval-augmented generation](/articles/what-is-rag/) so the model answers from current documents.
4. **Quote first, then answer.** For long documents, ask the model to extract the relevant word-for-word quotes before writing its answer.
5. **Require citations.** Ask for a source passage for every claim, and have the model remove any claim it cannot support.
6. **Lower randomness for factual tasks.** A lower temperature reduces creative drift; see [temperature vs top-p](/articles/llm-temperature-vs-top-p-explained/).
7. **Sample and compare.** Run the same question several times; disagreement between answers is a warning sign.
8. **Verify with tools.** Let the model check claims with search, a database query or code execution instead of relying on memory.
9. **Validate outputs in code.** Check that cited URLs resolve, IDs exist in your database and numbers add up before showing results.

## What does a hallucination-resistant prompt look like?

Here is a simple pattern for answering questions from your own documents. It combines several of the techniques above:

```text
Answer the question using only the documents below.

<documents>
{{DOCUMENTS}}
</documents>

Steps:
1. Copy the exact sentences from the documents that are relevant to the question.
2. Answer using only those sentences, citing each by number.
3. If the documents do not contain the answer, reply exactly:
   "The provided documents do not answer this question."

Question: {{QUESTION}}
```

Three details matter. The model has a clear, approved way to say it does not know. It must collect evidence before it writes the answer. And every claim points back to a quote you can check automatically or by eye.

For structured outputs, add a field such as `"confidence": "supported" | "not_found"` so your application can route unsupported answers to a fallback, a search or a person instead of showing them to the user.

## Is a hallucination the same as the model lying?

No. Lying implies intent, and a language model has no intention to deceive in the usual sense. It generates the continuation that its training makes most likely. When the most likely-sounding continuation happens to be false, you get a hallucination.

The distinction matters for how you fix it. You cannot make a model "more honest" by asking it to promise not to lie. You reduce hallucinations by changing what it sees (better context and retrieval), what it is allowed to say (permission to abstain), and what you check afterwards (citations and validation). Treat hallucination as an engineering problem with measurable rates, not a character flaw.

## How do you measure hallucinations?

You cannot fix what you do not measure. Build a test set of real questions with known answers, including questions whose correct answer is "not in the documents". Track three numbers separately:

- **correct answers;**
- **confident wrong answers** (the hallucinations);
- **appropriate abstentions** ("I don't have that information").

A model or prompt that answers slightly fewer questions but makes far fewer confident errors is usually the better choice for production. Our guide to [building an LLM evaluation set](/articles/how-to-build-llm-evaluation-set/) covers how to set this up.

## Does fine-tuning fix hallucinations?

Rarely on its own. Fine-tuning a model on your documents does not make it reliably recall them; it can even make the model more confident about half-remembered details. Fine-tuning helps with behaviour, such as following a format or declining questions outside its scope, and it can teach a model to abstain more often when trained on examples that reward "I don't know". For factual accuracy on your own data, retrieval and grounding work better. Our comparison of [fine-tuning vs RAG vs prompt engineering](/articles/fine-tuning-vs-rag-vs-prompt-engineering/) explains when each fits.

## How do hallucinations affect AI agents?

Agents make many model calls in a row, and an early error can carry through every later step. An agent might misread a file, assume a function exists, then write code that depends on it. Good agent design limits the damage:

- give the agent tools to check facts instead of assuming them;
- require it to show evidence, such as test output, for claims of success;
- keep runs short, with checkpoints a person or a test suite can verify;
- log every tool call so mistakes can be traced.

## When should a human stay in the loop?

Keep a person reviewing outputs whenever a mistake would be costly or hard to undo: medical, legal and financial content, anything published under your name, customer-facing commitments and changes to production systems. Use automation for drafting, searching and summarising, and human judgement for the final call.

Hallucinations are a property of how language models work, not a bug that the next release will remove. Treat model output as a strong first draft: ground it, check it, and design your system so a confident wrong answer is caught before it reaches a user.
