---
title: "Structured Outputs: How to Get Reliable JSON From an LLM"
description: "How to get reliable JSON from large language models: prompting, JSON Schema, tool calling and structured output modes, validation, retries, and the mistakes that break production pipelines."
excerpt: "Free text is fine for chat, but software needs predictable data. How to get valid, schema-matching JSON from an LLM every time, and how to handle the cases where it still goes wrong."
seoTitle: "Structured Outputs: Getting Reliable JSON From an LLM"
seoDescription: "Structured outputs explained: get reliable JSON from an LLM with JSON Schema, tool calling, constrained output modes, validation and retries."
author: engineering-desk
category: ai-apis
tags: ["structured-outputs", "json-schema", "llm-apis", "tool-use", "prompt-engineering"]
type: guide
publishDate: 2026-12-23
featured: false
editorsPick: false
trending: false
heroAlt: "Structured outputs: getting reliable JSON from a large language model"
faq:
  - question: "What are structured outputs in LLMs?"
    answer: "Structured outputs are model responses that follow a defined format, usually JSON matching a schema, instead of free text. They let software read the result directly, for example to save extracted fields to a database or call another service."
  - question: "Is asking for JSON in the prompt enough?"
    answer: "It works most of the time with modern models, but not every time. For production systems, use a provider feature that constrains output to a schema where available, and always validate the result in your code."
  - question: "What is the difference between JSON mode and structured outputs?"
    answer: "JSON mode generally guarantees syntactically valid JSON but not that it matches your fields and types. Schema-based structured outputs constrain the response to a specific JSON Schema, so required fields and types are respected."
  - question: "Can structured outputs still be wrong?"
    answer: "Yes. A response can match the schema perfectly and still contain wrong values, such as a misread date or an invented field value. Schema enforcement guarantees shape, not truth, so add business-rule checks and evaluation."
  - question: "Should I use tool calling to get JSON?"
    answer: "Tool calling is a common and reliable way to get structured data, because the model fills in arguments defined by a schema. Many teams use it for extraction even when no real tool is executed."
---

**Quick answer:** **Structured outputs** are LLM responses that follow a fixed format, usually **JSON** that matches a schema, so software can use them directly. To get reliable JSON, define a JSON Schema for the data you need, use your provider's structured output or tool-calling feature to constrain the response to it, validate every response in code, and handle failures with a retry or a fallback. Prompt-only JSON works most of the time; production systems need enforcement plus validation.

![In this article: Why structured outputs matter; Four ways to get JSON; Designing the schema; Validation and retries; Common mistakes; Testing and monitoring](/images/articles/structured-outputs-llm-json-outline.webp)

## Why do structured outputs matter?

Language models naturally produce prose. That is perfect for chat, but most real applications need data a program can act on: fields extracted from an invoice, a category for a support ticket, a list of action items from a meeting, or parameters for an API call.

If the model returns free text, your code has to parse it, and parsing natural language is fragile. A response that starts with "Sure! Here is the JSON:" or wraps the data in a Markdown code block, adds a trailing comment, or renames a field will break a naive parser. At scale, even a 1% failure rate means thousands of broken records.

Structured outputs turn the model into a dependable component: input goes in, data with a known shape comes out.

## What are the main ways to get JSON from a model?

| Approach | How it works | Reliability | When to use |
| --- | --- | --- | --- |
| Prompt only | Ask for JSON and show an example | Good, not guaranteed | Prototypes, low-stakes scripts |
| Prefill or format hints | Start the response with an opening brace or give strict format rules | Better | Simple cases on providers that allow it |
| Tool calling | Define a tool whose input schema is the data you want; the model returns arguments | High | Extraction, classification, agent actions |
| Schema-constrained output | The provider constrains generation to your JSON Schema | Highest for shape | Production pipelines where available |

Many providers now support constraining output to a supplied JSON Schema, and tool calling works in a similar way. Anthropic's documentation on [structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) explains how schema-constrained responses work for its models. Whatever the provider, the principle is the same: give the model a precise schema and let the API enforce it where it can.

## How do you design a good schema?

The schema is a contract between the model and your code. A good one makes the model's job easy and your validation simple.

- **Keep it flat where possible.** Deeply nested objects add complexity without benefit for many tasks.
- **Use clear field names** such as `invoice_date` and `total_amount`, not `d1` or `val`.
- **Add descriptions** to fields. Descriptions act as instructions: "Total including tax, as a number without currency symbols."
- **Use enums for categories.** `"priority": {"enum": ["low", "medium", "high"]}` prevents invented labels such as "urgent-ish".
- **Make unknowns explicit.** Allow `null` or a value like `"not_found"` for fields that may be missing, so the model does not invent a value.
- **Mark required fields** so the response always includes what your code depends on.
- **Choose types carefully.** Dates as ISO 8601 strings, amounts as numbers, booleans as true or false.

The [JSON Schema specification](https://json-schema.org/) documents the full vocabulary, but most applications need only types, required fields, enums and descriptions. Check which schema features your provider supports, because constrained modes often accept only a subset.

## What does a simple example look like?

Suppose you want to classify support emails. A schema might define:

- `category`: one of billing, technical, account, other
- `priority`: one of low, medium, high
- `summary`: a string of at most two sentences
- `customer_name`: a string or null
- `needs_human`: a boolean

The prompt explains the categories and what counts as high priority. The schema guarantees the shape. Your code then routes the ticket using `category` and `priority`, shows `summary` to the agent, and escalates when `needs_human` is true. Because every field has a fixed type and allowed values, a dashboard can count tickets by category and priority without any cleanup, and adding a new category later is a deliberate change to the schema rather than something the model invents on its own.

## Why do you still need validation?

Schema enforcement guarantees structure, not correctness. A response can be perfectly formed and still wrong. Add checks in code:

1. **Parse and validate** against the schema with a standard library, even when the API claims enforcement. It protects you from configuration mistakes and provider changes.
2. **Apply business rules:** totals equal the sum of line items, dates fall in a sensible range, an ID matches a known pattern.
3. **Cross-check against the source:** for extraction, confirm that key values such as invoice numbers actually appear in the input text.
4. **Flag low-confidence cases** for human review instead of silently accepting them.

## How should you handle failures?

Even good pipelines see occasional failures: a timeout, a refusal, a truncated response because the output limit was reached, or a value that fails business rules.

- **Retry once with feedback.** Send the validation error back: "The field total_amount must be a number. Return corrected JSON." This fixes most problems.
- **Set a sensible output limit.** Truncated JSON is invalid JSON; make sure the maximum output length fits the largest expected response.
- **Fall back gracefully.** After a retry, route the item to a review queue rather than looping.
- **Log everything.** Keep inputs, outputs and errors so you can find patterns and improve prompts or schemas.

## What mistakes break structured output pipelines?

- **Asking for too much in one call.** Extracting 60 fields from a 40-page contract in one response invites errors. Split the task.
- **No room for "unknown".** Required fields with no null option push the model to guess. This is a common source of [hallucinated values](/articles/why-llms-hallucinate/).
- **Free-text categories.** Without enums, you get many spellings of the same label.
- **Ignoring truncation.** Long lists can hit output limits and cut off mid-object.
- **Schema drift.** Changing field names in code without updating the schema and prompts breaks things silently.
- **Trusting shape as truth.** Valid JSON is not the same as accurate JSON.

## How do structured outputs relate to tool use and agents?

Tool calling is structured output with a purpose: the model produces arguments that match a tool's schema, and your code executes the tool. Agents rely on this constantly. Each action an agent takes, such as searching, booking or updating a record, is a structured call. Our guide on [AI agents versus chatbots](/articles/ai-agent-vs-chatbot/) explains how those loops work. Reliable structured output is the foundation of a reliable agent.

## How do you test and monitor structured outputs?

Build an evaluation set of real inputs with the expected outputs, including messy cases: missing fields, unusual formats, multiple languages, very long inputs. Measure:

- the **schema validity rate**, which should be at or near 100% with enforcement;
- **field-level accuracy** for each important field;
- the **retry rate** and **human review rate**;
- **cost and latency** per item.

Run the set whenever you change the model, prompt or schema. Our guide to [building an LLM evaluation set](/articles/how-to-build-llm-evaluation-set/) covers the method. In production, track validation failures over time; a sudden rise usually means the input data or a dependency has changed.

## Does structured output change cost or speed?

The schema and instructions add input tokens to every request, and a verbose schema repeated thousands of times adds up. Keep descriptions concise, and where the same schema and instructions are sent repeatedly, prompt caching can reduce the cost of that repeated prefix; see our guide to [prompt caching](/articles/what-is-prompt-caching/). Output tokens depend on how much data you ask for, so request only the fields you actually use.

Structured outputs are what turn a capable model into a dependable part of your software. Define a clear schema, let the API enforce it, validate every response, handle the rare failure calmly, and measure accuracy, not just validity.
