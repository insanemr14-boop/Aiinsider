---
title: "How to Reduce LLM Latency: 12 Practical Techniques"
description: "How to reduce LLM latency in real applications: measure time to first token, stream responses, shorten prompts, use prompt caching, pick the right model, parallelise calls and cut output length."
excerpt: "Slow AI features lose users. Where LLM latency actually comes from, how to measure it properly, and the practical techniques that make responses feel fast without sacrificing quality."
seoTitle: "How to Reduce LLM Latency: 12 Practical Techniques"
seoDescription: "How to reduce LLM latency: measure time to first token, stream output, shorten prompts, cache prefixes, choose smaller models, parallelise calls and limit output."
author: engineering-desk
category: ai-apis
tags: ["llm-latency", "performance", "llm-apis", "prompt-caching", "streaming"]
type: guide
publishDate: 2026-12-23
featured: false
editorsPick: false
trending: false
heroAlt: "How to reduce LLM latency: practical techniques for faster AI responses"
faq:
  - question: "What causes LLM latency?"
    answer: "Latency comes from network time, queueing at the provider, processing the input prompt, and generating output tokens one at a time. For most applications, output length and model size have the largest effect, followed by prompt length."
  - question: "What is time to first token?"
    answer: "Time to first token is how long it takes from sending a request to receiving the first piece of the response. With streaming, it largely determines how fast an application feels to users."
  - question: "Does streaming make the model faster?"
    answer: "Streaming does not reduce the total generation time, but users see text appearing almost immediately instead of waiting for the full answer, which makes the experience feel much faster."
  - question: "Is a smaller model always faster?"
    answer: "Smaller models generally generate tokens faster and cost less, but they may need more retries or longer outputs for complex tasks. Test speed and quality together on your own tasks."
  - question: "How does prompt caching reduce latency?"
    answer: "When a long, repeated prompt prefix is cached, the provider can skip reprocessing it, which reduces time to first token as well as cost for requests that reuse the same prefix."
---

**Quick answer:** To **reduce LLM latency**, first measure time to first token and total response time separately. Then stream responses so users see output immediately, shorten prompts and outputs, cache long repeated prompt prefixes, use the smallest model that meets your quality bar, run independent calls in parallel, and avoid unnecessary round trips. Output length is usually the biggest lever: every generated token takes time, so asking for exactly what you need is the fastest optimisation of all.

![In this article: Where latency comes from; Measuring it properly; Streaming; Prompt and output length; Prompt caching; Model choice; Parallel calls; Architecture choices](/images/articles/how-to-reduce-llm-latency-outline.webp)

## Where does LLM latency come from?

A request to a language model passes through several stages, and each adds time:

1. **Network:** sending the request and receiving the response.
2. **Queueing:** waiting for capacity at the provider, which varies with load.
3. **Input processing (prefill):** the model reads the whole prompt. Longer prompts take longer.
4. **Output generation (decode):** the model produces tokens one at a time. This is usually the largest part for long answers.
5. **Your own code:** retrieval, database lookups, tool calls, validation and post-processing.

Because output tokens are generated sequentially, a response of 800 tokens takes far longer than one of 80, even on the same model. Our guide to [tokens in LLMs](/articles/what-are-tokens-in-llms/) explains how text maps to tokens.

## How should you measure latency?

Measure before you optimise. Track at least:

| Metric | What it tells you |
| --- | --- |
| Time to first token (TTFT) | How quickly users see something happen |
| Output tokens per second | How fast the model generates once started |
| Total response time | End-to-end wait for the full answer |
| p50 and p95 latency | Typical experience and the slow tail |
| Time in your own code | Retrieval, tools and processing outside the model |

Look at percentiles, not just averages. A feature with a fast median but a slow 95th percentile still frustrates one user in twenty.

## What are the 12 techniques that reduce LLM latency?

The techniques below are ordered roughly from quickest win to most involved. Anthropic's guide to [reducing latency](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-latency) covers several of the same ideas from a provider's point of view.

### 1. Stream the response

Streaming sends tokens as they are generated. Total time stays the same, but users see text almost immediately, which changes how fast the product feels. Most provider APIs support streaming; Anthropic's [streaming documentation](https://platform.claude.com/docs/en/build-with-claude/streaming) shows how it works for its models. Stream whenever a person is waiting and reading.

### 2. Ask for shorter output

Because generation is sequential, cutting output length cuts latency almost proportionally.

- ask for concise answers, bullet points or a fixed number of items;
- request only the fields you need in structured output;
- set a sensible maximum output length;
- avoid asking the model to repeat the input back.

Our guide to [structured outputs](/articles/structured-outputs-llm-json/) shows how a tight schema keeps responses short and predictable.

### 3. Shorten the prompt

Long prompts increase input processing time and cost. Remove repeated instructions, unused examples and irrelevant context. In retrieval systems, send the most relevant passages rather than everything that matched; our guide to [RAG](/articles/what-is-rag/) covers retrieval quality. A focused prompt is often both faster and more accurate.

### 4. Cache repeated prompt prefixes

If many requests share a long beginning, such as a system prompt, tool definitions or a reference document, prompt caching lets the provider reuse processed work instead of recomputing it. This can reduce time to first token as well as cost. Order prompts so stable content comes first and changing content comes last. Our guide to [prompt caching](/articles/what-is-prompt-caching/) explains how it works.

### 5. Choose the right model size

Larger models are more capable but usually slower. Many tasks, such as classification, extraction, routing and short rewrites, work well on smaller, faster models. Test candidate models on your own evaluation set and pick the smallest one that meets your quality bar. Remember that a faster model needing frequent retries may end up slower overall.

### 6. Route requests by difficulty

Instead of one model for everything, send simple requests to a fast model and complex ones to a more capable model. A lightweight classifier, rules, or the fast model itself can decide the route. This keeps the common case fast while preserving quality where it matters.

### 7. Run independent calls in parallel

If a workflow makes several model calls that do not depend on each other, such as summarising five documents, run them concurrently rather than one after another. Total time drops to roughly the slowest single call instead of the sum of all of them. Respect rate limits and use a concurrency cap.

### 8. Reduce round trips in agent loops

Agents often call the model, run a tool, then call the model again, many times. Each loop adds latency. Reduce it by:

- giving tools clear descriptions so the model picks the right one first time;
- allowing the model to request several independent tool calls in one turn where supported;
- returning compact tool results rather than large raw payloads;
- stopping when the task is done instead of continuing to "check".

### 9. Speed up retrieval and tools

Often the slowest part is not the model. Profile retrieval, database queries and external APIs. Add indexes, cache frequent lookups, fetch data in parallel and move slow work out of the critical path. A 2-second search before a 1-second model call is a retrieval problem, not a model problem.

### 10. Precompute what you can

If answers can be prepared in advance, such as product summaries, category descriptions or daily reports, generate them in batch and serve them instantly. Reserve real-time generation for what is genuinely personal or new.

### 11. Cache final responses

For frequently repeated questions with stable answers, cache the response itself. Even a short cache lifetime can remove a large share of model calls for popular queries. Make sure cached answers expire when the underlying information changes.

### 12. Design the interface for waiting

Some waits are unavoidable. Good interface design helps:

- show a clear progress indicator or the first streamed words quickly;
- show intermediate steps for long tasks, such as "Searching documents";
- let users keep working while a background task runs;
- send results by notification when a task takes minutes rather than seconds.

## What does a before-and-after example look like?

Consider a support assistant that answers customer questions using a help-centre search. A first version might:

- run the search, wait, then call a large model with 20 retrieved articles;
- ask for a detailed answer with background, steps and a summary;
- wait for the full response before showing anything.

Users stare at a spinner while the model reads thousands of tokens and writes a long reply. An improved version:

- sends only the five most relevant passages;
- asks for a short answer with steps, under a fixed length;
- uses a smaller model for common questions and routes complex ones to a larger model;
- keeps the system prompt and tool definitions at the start so they can be cached;
- streams the answer as soon as generation starts.

Each change is modest on its own, but together they cut both the wait before the first words appear and the total time, while answers often become clearer because they are shorter and more focused.

## Which techniques give the biggest gains?

| Technique | Typical effect | Effort |
| --- | --- | --- |
| Streaming | Much better perceived speed | Low |
| Shorter output | Large reduction in total time | Low |
| Smaller or routed model | Faster generation, lower cost | Medium |
| Parallel calls | Big gains in multi-step workflows | Medium |
| Prompt caching | Faster first token for long shared prefixes | Low to medium |
| Faster retrieval and tools | Large gains when they are the bottleneck | Varies |

Start with streaming and output length, then measure again before tackling anything more complex.

## How do you keep latency low over time?

Add latency to your monitoring dashboards alongside cost and quality. Alert on rising p95 latency, and include speed in your [evaluation process](/articles/how-to-build-llm-evaluation-set/) whenever you change prompts or models. Prompts tend to grow over time as people add instructions; review them regularly and trim what no longer helps.

Fast AI features are designed, not lucky. Measure where the time goes, stream to users, ask only for what you need, and match the model to the task.
