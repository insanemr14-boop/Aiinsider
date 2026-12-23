---
title: "What Are Embeddings in AI? A Plain-English Guide for Builders"
description: "What embeddings are in AI, how they turn text into vectors, how similarity search works, how to choose dimensions and models, and practical tips for search, RAG and recommendations."
excerpt: "Embeddings turn text, images and code into lists of numbers where similar meanings sit close together. How they work, what they are good for, and the choices that matter when you build with them."
seoTitle: "What Are Embeddings in AI? A Plain-English Guide"
seoDescription: "What embeddings in AI are, how similarity search works, choosing models and dimensions, quantization, and practical tips for search, RAG and recommendations."
author: engineering-desk
category: rag
tags: ["embeddings", "vector-search", "rag", "semantic-search", "vector-databases"]
type: guide
publishDate: 2026-12-23
featured: false
editorsPick: false
trending: false
heroAlt: "What are embeddings in AI: a plain-English guide for builders"
faq:
  - question: "What is an embedding in simple terms?"
    answer: "An embedding is a list of numbers that represents the meaning of a piece of text, an image or code. Items with similar meanings get similar lists of numbers, so a computer can find related items by measuring how close their embeddings are."
  - question: "Are embeddings the same as a language model?"
    answer: "No. A chat model generates text. An embedding model produces a fixed-length vector for its input and generates no text at all. Many AI systems use both: embeddings to find relevant material and a chat model to write the answer."
  - question: "How many dimensions should an embedding have?"
    answer: "Common sizes range from a few hundred to a few thousand. More dimensions can capture more detail but cost more storage and search time. Many current models let you choose a smaller size, such as 256 or 512, with modest quality loss."
  - question: "Does Anthropic offer an embedding model?"
    answer: "No. Anthropic's documentation states that it does not offer its own embedding model and points to providers such as Voyage AI. You can pair any embedding provider with any chat model."
  - question: "Do I need a vector database to use embeddings?"
    answer: "Not for small collections: a few thousand vectors can be searched in memory with a simple similarity calculation. A vector database helps when you have many vectors, need filtering, or want fast search at scale."
---

**Quick answer:** **Embeddings in AI** are lists of numbers (vectors) that capture the meaning of text, images or code. An embedding model maps similar meanings to nearby points, so "refund policy" and "how do I get my money back" end up close together even though they share no words. That makes embeddings the engine behind **semantic search, retrieval-augmented generation (RAG), recommendations, deduplication and clustering**.

![In this article: What an embedding is; How similarity works; Where embeddings are used; Choosing a model; Dimensions and quantization; Chunking; Common mistakes](/images/articles/what-are-embeddings-in-ai-outline.webp)

## What is an embedding?

An embedding model reads an input, such as a sentence, a paragraph, an image or a function, and outputs a fixed-length list of numbers, for example 1,024 decimal values. Each input always produces a vector of the same length, whatever its size.

The numbers themselves do not mean anything to a person. What matters is the **geometry**: inputs with similar meaning produce vectors that point in similar directions. The model learns this during training on huge amounts of data, so it captures synonyms, paraphrases, topics and even relationships between languages.

A useful mental picture is a map. Keyword search looks for exact words on the map's labels; embedding search looks for places that are near each other, whatever they are called.

## How does similarity search work?

To find relevant items, you embed your documents once and store their vectors. When a query arrives:

1. Embed the query with the same model.
2. Compare the query vector with each stored vector using a similarity measure.
3. Return the closest matches.

The most common measures are **cosine similarity** (the angle between vectors), **dot product** and **Euclidean distance**. Anthropic's [embeddings guide](https://platform.claude.com/docs/en/build-with-claude/embeddings) notes that when vectors are normalised to length 1, as Voyage AI's are, cosine similarity and dot product give the same result, and the dot product is faster to compute.

Many retrieval models also distinguish between **queries and documents**. The same guide recommends setting an input type, so the model knows whether it is embedding a short question or a passage to be found.

## What does a simple embedding search look like in code?

Here is the whole idea in a few lines of Python, adapted from the quickstart in Anthropic's embeddings guide, which uses Voyage AI:

```python
import numpy as np
import voyageai

vo = voyageai.Client()  # reads VOYAGE_API_KEY from the environment

documents = [
    "Our refund window is 30 days from delivery.",
    "Orders ship within two business days.",
    "You can change your delivery address before dispatch.",
]
doc_vecs = vo.embed(documents, model="voyage-4", input_type="document").embeddings

query = "How long do I have to get my money back?"
q_vec = vo.embed([query], model="voyage-4", input_type="query").embeddings[0]

scores = np.dot(doc_vecs, q_vec)        # vectors are normalised, so dot = cosine
print(documents[int(np.argmax(scores))])  # -> the refund window sentence
```

The query shares almost no words with the refund sentence, yet it ranks first, because the vectors capture meaning. That is the whole trick behind semantic search. In production, the only differences are scale (a vector database instead of a Python list), metadata filters, and usually a re-ranking step on the top results.

For a deeper explanation of the distance measures, Pinecone's guide to [vector similarity](https://www.pinecone.io/learn/vector-similarity/) compares cosine, dot product and Euclidean distance with diagrams.

## Where are embeddings used?

| Use | How embeddings help | Example |
| --- | --- | --- |
| Semantic search | Finds results by meaning, not exact words | Help-centre search that understands paraphrases |
| RAG | Retrieves passages to ground a chat model's answer | Support assistant answering from company docs |
| Recommendations | Finds items similar to what a user liked | "Related articles" on a blog |
| Deduplication | Spots near-identical records or tickets | Merging duplicate support tickets |
| Clustering | Groups items by topic without labels | Sorting thousands of survey answers into themes |
| Classification | Feeds vectors into a simple classifier | Routing emails to the right team |
| Anomaly detection | Flags items far from normal patterns | Unusual transactions or log lines |

If you are building a question-answering system, start with our guide to [retrieval-augmented generation](/articles/what-is-rag/), then read [vector databases explained](/articles/vector-databases-explained/) for storage and search at scale.

## How do you choose an embedding model?

Consider these factors, which mirror the guidance in Anthropic's documentation:

- **Domain fit:** general models work for most text, but specialised models exist for code, legal and financial documents.
- **Languages:** check multilingual performance if your users write in more than one language.
- **Context length:** how much text one input can contain before it is cut off.
- **Quality vs cost and speed:** providers usually offer a large, a standard and a lite model.
- **Modality:** some models embed images, screenshots and video alongside text.
- **Hosting:** API-only models vs open-weight models you can run yourself.

Anthropic does not offer its own embedding model; its documentation uses Voyage AI as the example provider. Whatever you choose, test candidates on your own data with a small evaluation set of real queries and the documents that should be found; our guide to [building an LLM evaluation set](/articles/how-to-build-llm-evaluation-set/) covers the method.

**Important:** vectors from different models are not compatible. If you change models, re-embed your whole collection.

## What about dimensions and quantization?

Two settings control how much storage and compute embeddings need:

- **Dimensions.** Many current models support several output sizes, such as 256, 512, 1,024 or 2,048. These are often "Matryoshka" embeddings, where the first numbers carry the most information, so a shorter vector keeps most of the quality.
- **Quantization.** Storing each number as an 8-bit integer instead of a 32-bit float cuts storage by 4x; binary (1-bit) storage cuts it by 32x, according to the same documentation. Quality drops somewhat, so test it.

| Setting | Storage per 1M vectors at 1,024 dimensions | Typical use |
| --- | --- | --- |
| 32-bit float | About 4 GB | Highest accuracy |
| 8-bit integer | About 1 GB | Large collections, good accuracy |
| Binary | About 128 MB | First-pass search, then re-rank |

A common pattern is to search with small or quantized vectors first, then re-rank the top results with full vectors or a dedicated reranker model.

## How should you chunk documents before embedding?

Long documents are usually split into chunks, because one vector for a 40-page PDF blurs every topic together. Practical rules:

- split on natural boundaries such as headings and paragraphs, not fixed character counts;
- aim for chunks that answer one idea, often a few hundred tokens;
- add a little overlap or a heading prefix so each chunk keeps its context;
- store metadata (source, date, section, permissions) next to each vector for filtering;
- test chunk sizes against real queries rather than guessing.

Some newer models produce "contextualised" chunk embeddings that take the whole document into account, which reduces the problem of chunks losing their context.

## What mistakes do teams make with embeddings?

- **Mixing models**, so queries and documents live in different vector spaces.
- **Skipping evaluation** and trusting that "similar" results are good results.
- **Relying on embeddings alone** for exact matches such as product codes, names or error numbers. Combine embedding search with keyword search (often called hybrid search).
- **Forgetting permissions**, so a search returns documents a user should not see.
- **Never refreshing**, leaving deleted or outdated documents in the index.
- **Embedding boilerplate** such as navigation menus and footers along with real content.

## How do you measure whether embedding search works?

Build a small test set of 50 to 100 real queries, each paired with the document or chunk that should be found. Then track:

- **Recall at k:** how often the right chunk appears in the top 5 or top 10 results. This matters most for RAG, because the chat model can only use what retrieval returns.
- **Mean reciprocal rank:** how high the right chunk appears on average.
- **Failure patterns:** which kinds of query fail, such as exact codes, very short queries or questions in another language.

Run the same test whenever you change the model, chunk size, dimensions or quantization. Small changes can move retrieval quality more than switching the chat model does.

## Do you need embeddings at all?

Not always. If your collection fits comfortably in a model's [context window](/articles/what-is-a-context-window-llm/) and changes rarely, you can sometimes send it directly with the question. Embeddings become worthwhile when the collection is large, changes often, or when you need fast, cheap retrieval across many users.

Embeddings are one of the most practical tools in applied AI: cheap to compute, fast to search and useful far beyond chatbots. Pick a model that fits your data, keep queries and documents in the same vector space, chunk thoughtfully, and measure retrieval quality before you trust it.
