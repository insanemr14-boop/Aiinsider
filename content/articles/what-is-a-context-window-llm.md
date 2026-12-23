---
title: "What Is a Context Window in an LLM? Tokens, Limits and Context Rot Explained"
description: "What a context window is in a large language model, what counts toward it, why bigger is not automatically better, and practical ways to manage long prompts, chats and agent runs."
excerpt: "The context window is a model's working memory for one request. What fills it, what happens when it runs out, and why curating what goes in matters as much as how big it is."
seoTitle: "What Is a Context Window in an LLM? Limits Explained"
seoDescription: "What a context window in an LLM is, what counts toward it, what happens at the limit, why long contexts degrade, and how to manage context in apps and agents."
author: engineering-desk
category: llms
tags: ["context-window", "tokens", "long-context", "llm-api", "ai-agents"]
type: guide
publishDate: 2026-12-23
featured: false
editorsPick: false
trending: false
heroAlt: "What is a context window in an LLM: tokens, limits and context rot"
faq:
  - question: "What is a context window in simple terms?"
    answer: "It is the amount of text, measured in tokens, that a language model can look at in a single request. It includes your instructions, the conversation so far, any documents or tool results, and the answer the model writes."
  - question: "Does a bigger context window mean better answers?"
    answer: "Not automatically. A larger window lets you include more material, but accuracy and recall tend to drop as the input grows, an effect Anthropic's documentation calls context rot. Sending only the relevant material usually beats filling the window."
  - question: "Is the context window the same as the model's memory?"
    answer: "No. Training data is what the model learned once, before release. The context window is short-term working memory for one request. When a chat app seems to remember earlier messages, it is resending them inside the context window."
  - question: "What happens when a conversation exceeds the context window?"
    answer: "The API rejects a request whose input is already too long. If the input fits but the reply runs out of room, generation stops early. Chat apps usually drop or summarise older messages so the conversation can continue."
  - question: "How many words fit in a context window?"
    answer: "It depends on the tokenizer, but a common rough guide for English is about three quarters of a word per token, so 100,000 tokens is in the region of 75,000 words. Code, tables and other languages often use more tokens per word."
---

**Quick answer:** A **context window in an LLM** is the model's working memory for a single request: everything it can read and write at once, measured in **tokens**. Your system prompt, the whole conversation so far, attached documents, tool definitions and tool results, and the model's own reply all count toward it. Windows now reach **hundreds of thousands to about a million tokens**, but more is not automatically better, because **accuracy tends to fall as the input grows**. Good apps decide what goes in, not just how much.

![In this article: What a context window is; What counts toward it; Tokens vs words; What happens at the limit; Why bigger is not always better; How to manage context; Context windows vs RAG](/images/articles/what-is-a-context-window-llm-outline.webp)

## What is a context window?

Anthropic's documentation defines it as "all the text a language model can reference when generating a response, including the response itself." It is separate from the training data. Training is what the model learned once, before release. The context window is what it can see right now, for this one request.

A useful picture is a desk. The model has read a huge library in the past, but in each request it can only work with the papers on its desk. Anything not on the desk, such as yesterday's chat or a file you did not attach, does not exist for that request.

That is why chatbots seem to remember a conversation. They do not store it inside the model. The app resends the earlier messages with each new one, inside the context window.

## What counts toward the context window?

Everything in the request, plus the answer. According to the [Claude context window documentation](https://platform.claude.com/docs/en/build-with-claude/context-windows), that includes:

| Part of the request | Counts? | Notes |
| --- | --- | --- |
| System prompt | Yes | Your instructions to the model |
| Every earlier message | Yes | Each turn is added to the next request |
| Documents, images, PDFs | Yes | Often the biggest share |
| Tool definitions | Yes | Many tools can use thousands of tokens before any work starts |
| Tool results | Yes | Search results and file reads pile up fast in agents |
| The model's reply | Yes | Including reasoning or thinking tokens, where used |
| Cached prompt prefixes | Yes | Caching changes the price, not whether tokens count |

Here is an example of how quickly a support agent can spend its budget. The figures are illustrative, not measured:

| Item | Tokens |
| --- | --- |
| System prompt and policies | 3,000 |
| 20 tool definitions | 8,000 |
| 30-turn conversation history | 25,000 |
| 3 retrieved help articles | 9,000 |
| 6 tool results (order lookups, logs) | 40,000 |
| Room left for the reply | 4,000 |
| **Total** | **89,000** |

Nearly half of that budget is tool results the agent may no longer need. Clearing them, or summarising them into a few lines, frees space and usually improves answers too.

The last row of the earlier table catches people out. Prompt caching makes repeated input cheaper, but cached tokens still take up space in the window.

## How do tokens relate to words?

Models do not read words; they read tokens, which are chunks of text from a tokenizer. A common rough guide for English is about three quarters of a word per token, so 100,000 tokens is in the region of 75,000 words. Code, tables, unusual names and many non-English languages use more tokens per word.

Tokenizers also change between model generations. Anthropic notes that its newer tokenizer counts the same text as noticeably more tokens than older Claude models, so a document that fitted comfortably on one model can use more of the window on another. When it matters, measure instead of guessing: most providers offer a token counting endpoint, and every API response reports the tokens a request used.

## What happens when you hit the limit?

It depends on where the limit is reached:

- **The input is already too big.** The API refuses the request with an error such as "prompt is too long". Nothing is generated.
- **The input fits, but the reply runs out of room.** Generation stops early. On recent Claude models the response ends with a stop reason that says the context window was exceeded.
- **In a chat app.** The app usually drops the oldest messages or summarises them so the conversation can continue. That is why a long chat can "forget" something you said at the start.

If you build on an API, handle all three cases on purpose rather than letting a long conversation fail at random. Count tokens before large requests, set a sensible limit on the reply length, and decide in advance what your app drops or summarises first when space runs short. Users notice a sudden "I can't continue" far more than a quiet summary of turns from an hour ago.

## Is a bigger context window always better?

No. A large window lets you include more material, but models do not use every part of a long input equally well. The 2023 paper [Lost in the Middle](https://arxiv.org/abs/2307.03172) found that models answered best when the relevant passage sat near the start or end of a long input, and worst when it was buried in the middle. Accuracy also fell as inputs grew longer.

Newer models have improved, but the general effect has not gone away. Anthropic's documentation describes it as context rot: "As token count grows, accuracy and recall degrade." It concludes that curating what goes into the context matters as much as how much space is available.

Long inputs have practical costs too. More tokens mean higher cost per request and slower responses, and a request full of loosely related material gives the model more chances to pick up the wrong detail.

## How should you manage context in apps and agents?

Treat the context window as a budget to spend, not a bucket to fill.

1. **Send only what the task needs.** Pick the relevant sections of a document instead of the whole file.
2. **Put the important material where it is easy to find.** Place key documents first, and the question or instructions at the end.
3. **Retrieve instead of stuffing.** Use [retrieval-augmented generation](/articles/what-is-rag/) to fetch the few passages that answer the question, backed by a [vector database](/articles/vector-databases-explained/) when the collection is large.
4. **Summarise or compact long conversations.** Replace old turns with a short summary. Some APIs now do this server-side, summarising earlier context automatically when a conversation nears the limit.
5. **Clear stale tool results in agents.** An agent that reads twenty files keeps all twenty in context unless you remove the ones it no longer needs.
6. **Keep tool lists lean.** Load tool definitions only when they are relevant.
7. **Measure.** Log token usage per request so you can see which part of your prompt is growing.

Clear instructions still matter more than raw length; our [prompt engineering guide](/articles/prompt-engineering-guide/) covers how to structure them.

## Context window vs RAG: which should you use?

They solve different problems and work well together.

| | Long context | RAG |
| --- | --- | --- |
| Best for | Reading one long document or codebase section closely | Answering questions over a large, changing collection |
| Setup | Simple: attach the material | Needs indexing, embeddings and retrieval |
| Cost per request | Grows with everything you send | Stays small: only the retrieved passages |
| Risk | Relevant detail lost in a long input | Retrieval misses the right passage |

A practical rule: if the material fits comfortably and the model needs to see all of it, send it. If the collection is far larger than the window, or most of it is irrelevant to any one question, retrieve.

## Does the context window affect self-hosted models?

Yes, and it costs memory. When you run an open-weight model yourself, the attention cache grows with the number of tokens in the context, so a long context needs much more GPU memory than a short one. Our guide to [how much GPU memory you need to run an LLM](/articles/how-much-gpu-memory-to-run-llm/) explains how to budget for it, and why many self-hosted setups cap the context below the model's advertised maximum.

The short version for any team: know your model's window, measure what you send, and spend the space on the material that actually answers the question.
