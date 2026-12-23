---
title: "What Is Prompt Caching? How It Cuts LLM Cost and Latency"
description: "What prompt caching is, how it works in LLM APIs, what it costs, how to structure prompts for cache hits, common mistakes and when caching is worth using."
excerpt: "Prompt caching lets an LLM API reuse the unchanged start of your prompt instead of processing it again. How it works, what it saves, and how to structure prompts so it actually hits."
seoTitle: "What Is Prompt Caching? How It Cuts LLM Cost and Latency"
seoDescription: "What prompt caching is, how it works in LLM APIs, cache pricing, how to order prompts for cache hits, common mistakes and when it is worth using."
author: engineering-desk
category: ai-apis
tags: ["prompt-caching", "llm-costs", "latency", "claude-api", "optimization"]
type: guide
publishDate: 2026-12-23
featured: false
editorsPick: false
trending: false
heroAlt: "What is prompt caching: how it cuts LLM cost and latency"
faq:
  - question: "What is prompt caching in simple terms?"
    answer: "Prompt caching lets an AI API remember the processed start of a prompt for a short time. When the next request begins with exactly the same content, the API reuses that work instead of processing it again, which lowers cost and speeds up the response."
  - question: "Does prompt caching change the model's answers?"
    answer: "No. Caching reuses the processing of identical input. The model sees the same prompt either way, so caching affects cost and speed, not the content of responses."
  - question: "How long does a prompt cache last?"
    answer: "It depends on the provider. On the Claude API, the default lifetime is 5 minutes, refreshed each time the cached content is used, with an optional 1-hour duration at a higher write price."
  - question: "Why am I not getting cache hits?"
    answer: "The most common reasons are content that changes at the start of the prompt, such as a timestamp, prompts below the minimum cacheable length, requests spaced further apart than the cache lifetime, or changes to tools or the system prompt."
  - question: "When is prompt caching worth it?"
    answer: "When many requests share a long, stable prefix such as a large system prompt, tool definitions, reference documents or a growing conversation, and those requests arrive within the cache lifetime."
---

**Quick answer:** **Prompt caching** lets an LLM API store the processed version of the unchanged beginning of your prompt, such as a long system prompt, tool definitions or a reference document, and reuse it on later requests that start the same way. Cached input is billed at a fraction of the normal price and responses start faster. The catch: only an **identical prefix** is reused, and the cache expires after a few minutes, so prompt structure decides whether you save money.

![In this article: What prompt caching is; How it works; What it costs; Structuring prompts for hits; Cache lifetime; Common mistakes; When to use it](/images/articles/what-is-prompt-caching-outline.webp)

## What is prompt caching?

Every time you send a request to a language model, the model processes all of the input tokens before it can write a reply. In many applications, most of that input is the same on every request: the system prompt, tool definitions, examples, a product manual or the earlier turns of a conversation.

Prompt caching avoids repeating that work. The provider stores the processed state of a prompt **prefix** for a short time. When the next request begins with exactly the same prefix, the API resumes from the stored state and only processes what is new. If you are new to how input is measured, our guide to [tokens in LLMs](/articles/what-are-tokens-in-llms/) explains the basics.

## How does prompt caching work?

Using Anthropic's [prompt caching documentation](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) as the reference example, the flow is:

1. You mark where the reusable part of the prompt ends, either with an explicit cache breakpoint (`cache_control`) or by turning on automatic caching.
2. On a request, the system checks whether that prefix is already cached from a recent request.
3. If it is, the cached prefix is reused: a **cache hit**.
4. If not, the full prompt is processed and the prefix is written to the cache for next time: a **cache write**.

The prefix follows a fixed order: tools first, then the system prompt, then messages. Because each level builds on the one before, a change to the tool definitions invalidates everything after them, while a change in the latest message leaves the earlier cached parts intact.

## What does prompt caching cost?

Caching changes how input tokens are priced. On the Claude API, the documentation sets these multipliers relative to the normal input price:

| Token type | Price relative to base input |
| --- | --- |
| Normal input | 1x |
| Cache write, 5-minute lifetime | 1.25x |
| Cache write, 1-hour lifetime | 2x |
| Cache read (hit) | 0.1x |
| Output | Unchanged |

So the first request pays a little more to write the cache, and every hit afterwards pays only a tenth of the input price for the cached part. If the same long prefix is reused even a couple of times within the lifetime, caching usually pays for itself. Output tokens are not affected, so caching helps most when input is large relative to output.

Current per-model prices are listed on Anthropic's [pricing page](https://platform.claude.com/docs/en/about-claude/pricing). Other providers implement caching differently, some automatically and with different discounts, so check the documentation for the API you use.

## How long does the cache last?

On the Claude API, a cache entry lives for 5 minutes by default, and the lifetime is refreshed at no extra cost each time the entry is used. A 1-hour lifetime is available at the higher write price for workloads where requests are spread out, such as an agent that pauses for tool calls or a user who replies slowly.

The documentation also notes a subtle point: the lifetime is counted from the start of the request that reads or writes the cache, so time spent generating a long response counts against it.

## How should you structure prompts for cache hits?

Order matters more than anything else. Put content that never changes first and content that changes on every request last:

1. **Tool definitions**, kept identical across requests.
2. **System prompt** with instructions, policies and examples.
3. **Reference material**, such as documents or a codebase summary, that many requests share.
4. **Conversation history**, which grows but whose earlier turns do not change.
5. **The new user message**, which is different every time.

Place the cache breakpoint on the last block that stays identical across the requests you want to share a cache. Anything that varies, such as the current date, a request ID or user-specific data, should come after it, never before.

## What does the saving look like in a worked example?

Take an illustrative support assistant with a 10,000-token prefix (system prompt, tool definitions and policy documents) and a 200-token user message, handling 20 questions within a few minutes. Measured in "base input token units":

| Scenario | First request | Next 19 requests | Total input units |
| --- | --- | --- | --- |
| No caching | 10,200 | 19 x 10,200 = 193,800 | 204,000 |
| 5-minute caching | 12,500 write + 200 = 12,700 | 19 x (1,000 read + 200) = 22,800 | 35,500 |

Using the multipliers above, caching cuts input cost for this burst of traffic by roughly 80 percent, and every request after the first starts faster because the long prefix is not processed again. The exact saving depends on your prefix length, how many requests reuse it and how closely they arrive, which is why logging real usage matters more than any estimate.

## What are the most common prompt caching mistakes?

- **A timestamp or ID at the top of the system prompt.** It changes every request, so the prefix never matches and you pay for a cache write each time.
- **Prompts that are too short.** Each model has a minimum cacheable length; below it, the API processes the prompt normally without caching and returns no error.
- **Reordering or editing tool definitions** between requests, which invalidates the whole cache.
- **Requests spaced beyond the lifetime**, so the cache expires before the next request.
- **Not checking usage fields.** API responses report cache reads and writes separately; if you are not logging them, you cannot tell whether caching works.
- **Changing settings that affect the prefix**, such as switching models or certain request options mid-conversation.

## When is prompt caching most useful?

- **Chat assistants with long system prompts**, where every turn resends the same instructions.
- **Multi-turn conversations**, where earlier turns can be cached as the conversation grows.
- **Document question answering**, where many questions are asked about the same long document.
- **Coding agents**, which resend large amounts of repository context on every step.
- **Agents with many tools**, whose definitions are long and identical on every call.
- **Batch jobs** that apply the same instructions and examples to many inputs.

It helps much less when every request is short and unique, or when requests arrive too rarely to reuse the cache within its lifetime.

## How do you measure the savings?

Log the usage fields from every response: normal input tokens, cache write tokens, cache read tokens and output tokens. From those you can calculate:

- **cache hit rate:** the share of input tokens served from the cache;
- **effective input cost** per request compared with no caching;
- **time to first token**, which typically drops on cache hits.

A healthy setup for a chat assistant shows most of the input coming from cache reads after the first turn. If you mostly see cache writes, something early in your prompt is changing.

## How does caching relate to other cost controls?

Prompt caching works alongside, not instead of, other techniques: trimming unnecessary instructions, retrieving only relevant passages, summarising long conversations and choosing the right model size. The [context window](/articles/what-is-a-context-window-llm/) still limits how much you can send, cached or not, and very long prompts can still reduce answer quality even when they are cheap to process.

Prompt caching is one of the simplest optimisations available in LLM APIs: no change to the model or the answers, just a cheaper, faster way to resend what you were already sending. Put stable content first, keep it byte-for-byte identical, check the usage fields, and let the cache do the rest.
