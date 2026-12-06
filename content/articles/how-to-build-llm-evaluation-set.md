---
title: "How to Build an LLM Evaluation Set: A Step-by-Step Guide for Choosing and Testing Models"
description: "Public benchmarks rarely predict how a model will do on your work. How to build a small, reliable LLM evaluation set from real tasks, write pass criteria, score with code, rubrics or an LLM judge, and use it to compare models and catch regressions."
excerpt: "Every new model launch comes with a benchmark chart. None of them are about your data. Here is how to build your own evaluation set in a day, and use it to pick models and catch regressions."
seoTitle: "How to Build an LLM Evaluation Set (Step by Step)"
seoDescription: "Build an LLM evaluation set: collect 50 to 200 real tasks, define pass criteria, score with code, rubrics or an LLM judge, and use it to compare models and catch prompt regressions."
author: engineering-desk
category: llms
tags: ["llm-evaluation", "evals", "benchmarks", "llm-as-judge", "model-selection", "testing"]
type: guide
publishDate: 2026-12-06
featured: false
editorsPick: false
trending: false
heroAlt: "How to build an LLM evaluation set"
faq:
  - question: "What is an LLM evaluation set?"
    answer: "An LLM evaluation set is a fixed collection of inputs that represent your real tasks, each paired with a way to judge the output, such as an expected answer, a rule a program can check or a scoring rubric. Running every model or prompt change against the same set lets you compare them fairly."
  - question: "How many examples does an LLM evaluation set need?"
    answer: "Start with 50 to 100 well-chosen examples. That is enough to spot large differences between models and catch obvious regressions. Grow toward a few hundred as you collect failures from real use, and keep a separate set of hard cases."
  - question: "Can I use an LLM to grade another LLM?"
    answer: "Yes, for open-ended answers where code cannot check correctness, an LLM judge with a clear rubric works well. Check it first: grade 30 to 50 outputs by hand and confirm the judge agrees with you most of the time. Prefer code checks wherever an answer can be verified exactly."
  - question: "Why not just use public benchmarks?"
    answer: "Public benchmarks measure general skills on someone else's tasks, may have leaked into training data, and are often chosen by vendors to flatter their models. They are useful for shortlisting, but only an evaluation on your own tasks tells you which model works for you."
---

**Quick answer:** An **LLM evaluation set** is a fixed list of real tasks from your work, each with a clear way to judge the answer. To build one, **collect 50 to 100 real inputs** and **write down what a good output looks like** for each. **Score with code where you can**, and with a rubric or LLM judge where you cannot. Then run every model and prompt change against the same set. It takes about a day and tells you more than any public benchmark.

![In this article: Why public benchmarks are not enough; Collect real tasks; Define pass criteria; Choose a scoring method; Run and compare; Keep it current](/images/articles/how-to-build-llm-evaluation-set-outline.webp)

## Why aren't public benchmarks enough?

New models arrive with charts. This week alone, [MedGemma 2](/articles/medgemma-2-open-health-ai-model-explained/) reported gains on medical agent benchmarks and [MiniMax M4](/articles/minimax-m4-explained-specs-pricing/) published its own scores. Those numbers help you shortlist, but they have three limits:

- **They are not your tasks.** A model that tops a coding benchmark may still mangle your invoice format.
- **They leak.** Popular test questions end up on the web and in training data, inflating scores. Researchers call this **data contamination**.
- **Vendors choose them.** Launch charts show the benchmarks a model wins.

Your own evaluation set fixes all three.

## Step 1: How do you collect real tasks?

Pull **50 to 100 real inputs** from the work the model will do: support tickets, documents to summarise, questions users actually asked, code changes your team made. Then:

- **Cover the spread.** Include easy, typical and hard cases in roughly the proportions you see.
- **Add known failures.** Every bad answer you have seen in testing or production is a valuable test case.
- **Remove sensitive data** or replace it with realistic fake values.
- **Freeze it.** Store the set in version control so every run uses identical inputs.

## Step 2: How do you define what a good answer looks like?

For each example, write down how to judge it. A pass criterion should be specific enough that two people would agree. Example: "The summary must name the customer, the product and the refund amount, and be under 80 words" works; "the summary should be good" does not.

## Step 3: Which scoring method should you use?

| Method | Best for | Example | Cost |
| --- | --- | --- | --- |
| Exact or code check | Answers that can be verified | Extracted JSON matches schema; total equals 412.50; unit tests pass | Free, instant |
| Rubric, human graded | Small sets, high stakes | Clinician rates a draft note 1 to 5 on accuracy | Slow, expensive |
| LLM judge with rubric | Open-ended text at scale | Judge model checks a summary against the rubric | Cheap, needs checking |
| Pairwise comparison | Choosing between two models | Judge picks the better of two answers | Cheap, good for ranking |

Use **code checks wherever possible**. They never drift and cost nothing. Use an **LLM judge** for the rest, with a short rubric and a request for a brief reason before the score. An **LLM judge** is a model prompted to grade another model's output. Research on the method, such as the [MT-Bench and Chatbot Arena study](https://arxiv.org/abs/2306.05685), found strong judges agree with human preferences most of the time, but also documented position bias and a tendency to favour their own answers.

<!-- UNIQUE INSIGHT -->
**Our take:** the single biggest mistake we see is trusting an LLM judge that nobody has checked. Before you rely on one, grade 30 to 50 outputs yourself and compare. If the judge disagrees with you on more than about one in five, fix the rubric before you trust any results. Also, never let a model judge its own outputs when comparing it with rivals; use a different model as the judge, or pairwise comparisons with the answer order swapped, to reduce self-preference and position bias.

## Step 4: How do you run and compare models?

1. Run each candidate model on the full set with the **same prompt, settings and temperature**.
2. Record the **pass rate**, plus **cost per task** and **latency**, not just quality.
3. **Read the failures.** A model at 85% that fails safely may beat one at 90% that fails badly.
4. Repeat runs for high-variance tasks; a few points of difference on 50 examples can be noise.

The same set also guards prompt changes. Run it before every prompt edit and model upgrade, and treat a drop in pass rate as a failed test, exactly as you would in software. Our [prompt engineering guide](/articles/prompt-engineering-guide/) covers the changes worth testing.

## Step 5: How do you keep the evaluation set useful?

- **Add every new production failure** as a test case.
- **Keep a hard set** of the toughest 20 to 30 examples to separate strong models.
- **Retire stale cases** when your product changes.
- **Version everything**: dataset, prompts, model names and judge rubric, so results stay comparable over time.

If you are evaluating [RAG systems](/articles/what-is-rag/) or [AI agents](/articles/best-ai-agents/), score each stage separately: did retrieval find the right document, and did the model use it correctly? A single end-to-end score hides where things break.

An evaluation set is the cheapest insurance in AI engineering. With one, switching to a cheaper [open-weight model](/articles/open-weight-vs-closed-ai-models-gap-2026/) is a measured decision rather than a guess.
