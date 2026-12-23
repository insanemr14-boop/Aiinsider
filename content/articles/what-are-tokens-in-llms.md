---
title: "What Are Tokens in LLMs? How AI Models Count Text, Cost and Limits"
description: "What tokens are in large language models, how tokenizers split text, why token counts drive cost, context limits and speed, and practical ways to use fewer tokens."
excerpt: "Every LLM reads and writes in tokens, not words. What tokens are, why the same text costs different amounts on different models, and how to keep token use under control."
seoTitle: "What Are Tokens in LLMs? Cost, Limits and Counting"
seoDescription: "What tokens in LLMs are, how tokenizers split text, why tokens drive cost, context limits and speed, how to count them, and practical ways to use fewer."
author: engineering-desk
category: llms
tags: ["tokens", "tokenization", "llms", "ai-costs", "context-window"]
type: guide
publishDate: 2026-12-23
featured: false
editorsPick: false
trending: false
heroAlt: "What are tokens in LLMs: how AI models count text, cost and limits"
faq:
  - question: "What is a token in an LLM?"
    answer: "A token is the unit of text a language model reads and writes. It can be a whole word, part of a word, a punctuation mark or a space. Models convert text into tokens before processing it and generate their answers one token at a time."
  - question: "How many words is a token?"
    answer: "It depends on the model's tokenizer and the language. In English, common words are often a single token while long or rare words split into several, so a token is usually a little less than a word on average. Other languages and code often use more tokens for the same meaning."
  - question: "Why do tokens matter for cost?"
    answer: "Most AI APIs charge per token, usually with separate prices for input tokens you send and output tokens the model generates. Long prompts, long documents and long answers all increase the bill."
  - question: "Do all models count tokens the same way?"
    answer: "No. Each model family has its own tokenizer, so the same text can produce different token counts. Anthropic's documentation notes that newer Claude models use a tokenizer that produces roughly 30 percent more tokens for the same input than earlier ones."
  - question: "How can I count tokens before sending a request?"
    answer: "Use the provider's token counting tool or API. Anthropic, for example, offers a token counting endpoint that accepts the same input as a normal request and returns the number of input tokens."
---

**Quick answer:** **Tokens in LLMs** are the small pieces of text a language model actually reads and writes: whole words, parts of words, punctuation and spaces. Before a model sees your prompt, a tokenizer splits it into tokens, and the model generates its answer one token at a time. Tokens matter because they decide **what you pay, how much fits in the context window and how fast responses arrive**.

![In this article: What a token is; How tokenizers split text; Why languages and code differ; Tokens and cost; Tokens and context limits; How to count tokens; Ways to use fewer tokens](/images/articles/what-are-tokens-in-llms-outline.webp)

## What is a token?

Language models do not work with letters or words directly. They work with a fixed vocabulary of text pieces, typically tens of thousands to a few hundred thousand entries, each mapped to a number. A token is one of those pieces.

Frequent words such as "the" or "and" are usually one token. Less common words split into several pieces: a word like "tokenization" might become "token" plus "ization". Spaces, punctuation, numbers and emoji all become tokens too.

The model's whole job can be described in token terms: take a sequence of tokens in, predict the most likely next token, add it, and repeat until the answer is complete.

## How do tokenizers split text?

Most modern models use subword tokenizers built with methods such as byte-pair encoding. The idea is simple:

1. Start with individual characters or bytes.
2. Look through a large training corpus for the pairs that appear together most often.
3. Merge those pairs into new tokens, and repeat many thousands of times.

The result is a vocabulary where common words and word parts are single tokens, while rare words are built from smaller pieces. Hugging Face's [tokenizer summary](https://huggingface.co/docs/transformers/tokenizer_summary) walks through byte-pair encoding, WordPiece and SentencePiece with worked examples if you want the details. Because tokenizers work on bytes, they can represent any text, including names, typos and new words the model never saw in training.

Each model family trains its own tokenizer, so **the same sentence produces different token counts on different models**. Anthropic's [token counting documentation](https://platform.claude.com/docs/en/build-with-claude/token-counting) notes, for example, that newer Claude models use a newer tokenizer that produces roughly 30 percent more tokens for the same input than earlier models, and advises recounting prompts against the model you plan to use.

## Why do languages and code use different numbers of tokens?

Tokenizers are trained mostly on the text that dominates their training data. Text that resembles that data packs efficiently; text that does not breaks into more pieces.

| Content | Typical token efficiency | Why |
| --- | --- | --- |
| Everyday English prose | High | Common words are often single tokens |
| Technical English | Medium | Jargon and long terms split into pieces |
| Code | Medium to low | Symbols, indentation and identifiers add tokens |
| Many non-Latin scripts (for example Hindi, Tamil, Thai) | Often lower | Fewer whole words in the vocabulary, so more pieces per word |
| Numbers, IDs and URLs | Low | Digits and random strings split into many tokens |
| JSON and markup | Low | Brackets, quotes and keys repeat on every line |

This has real consequences. A support bot serving customers in Hindi may use noticeably more tokens per conversation than the same bot in English, which affects both cost and how much conversation history fits. Test with your actual content rather than relying on English averages.

## How do tokens affect cost?

Most AI APIs price usage per token, usually quoted per million tokens, with separate rates for:

- **input tokens:** everything you send, including the system prompt, conversation history, retrieved documents and tool definitions;
- **output tokens:** everything the model generates, which typically costs several times more per token than input.

Some providers also discount **cached input**, where a repeated prompt prefix such as a long system prompt is stored and reused. Check your provider's current price list, because rates change often and differ by model.

A useful habit is to estimate the cost of one typical request, then multiply by expected daily volume. A prompt that looks small in testing can become expensive when it carries a long conversation history and runs thousands of times a day.

## How do tokens relate to the context window?

A model's [context window](/articles/what-is-a-context-window-llm/) is measured in tokens, and it has to hold everything for one request: instructions, history, documents, tool results and the answer. When the total gets close to the limit, something has to give: older messages are dropped or summarised, documents are trimmed, or the request fails.

Longer contexts also cost more and can be slower, and models do not always use information buried in the middle of very long inputs as reliably as information near the start or end. Fitting more into the window is not the same as getting better answers.

## How do tokens affect speed?

Models generate output one token at a time, so long answers take longer. Response speed is often described as tokens per second, and the delay before the first token appears grows with input length. For interactive products, shorter prompts and focused answers make the experience feel faster, and streaming the output lets users start reading straight away.

## How do you count tokens?

You have three main options:

- **Provider tools:** many APIs offer a token counting endpoint. Anthropic's accepts the same input as a normal message, including system prompts, tools, images and PDFs, and returns the input token count. The documentation notes the count is an estimate that may differ slightly from the final usage.
- **Usage fields in responses:** every API response reports the input and output tokens actually used. Log these numbers; they are the ground truth for your bill.
- **Local tokenizers:** some providers publish tokenizer libraries you can run yourself for quick estimates.

Never assume a token count measured on one model applies to another.

## What does a token budget look like in practice?

Here is a simple way to reason about one request in a customer support assistant, using round illustrative numbers rather than any provider's real prices:

| Part of the request | Illustrative tokens |
| --- | --- |
| System prompt with policies and tone | 1,500 |
| Tool definitions (order lookup, refunds) | 800 |
| Conversation history so far | 2,000 |
| Retrieved help-centre passages | 3,000 |
| Customer's new message | 100 |
| **Total input** | **7,400** |
| Model's answer | 300 |

Two lessons stand out. First, the customer's own message is a tiny share of the input; the fixed parts and the history dominate. Second, input usually outweighs output by a wide margin in assistants like this, so trimming the system prompt, caching it, and retrieving fewer but better passages often saves more than shortening answers.

Run this exercise with your real prompts and the usage numbers your API returns. It quickly shows which part of the request is worth optimising first.

## How can you use fewer tokens without hurting quality?

- **Trim the system prompt.** Remove repeated instructions and examples that do not change results.
- **Send only relevant context.** Use retrieval to pick the passages that matter rather than pasting whole documents; see our guide to [embeddings](/articles/what-are-embeddings-in-ai/).
- **Summarise long conversations** instead of resending every turn.
- **Ask for concise output** and set a maximum output length that fits the task.
- **Use compact formats.** Plain text or short keys instead of verbose JSON where possible.
- **Cache stable prefixes** if your provider supports prompt caching.
- **Pick the right model.** A smaller, cheaper model may handle simple tasks such as classification just as well.

Measure before and after each change. The goal is the lowest token use that still passes your quality checks, not the shortest prompt possible.

## Common misunderstandings about tokens

- **"A token is a word."** Often it is part of a word, and sometimes several characters of punctuation or whitespace.
- **"Token limits only apply to my prompt."** The context window includes the model's answer and any tool results.
- **"Token counts are the same everywhere."** Tokenizers differ by model and even by model version.
- **"Images are free."** Images and PDFs are converted into tokens too, and they can be expensive.

Tokens are the meter running behind every AI product. Understand how your content tokenizes, log real usage, and design prompts so that every token earns its place.
