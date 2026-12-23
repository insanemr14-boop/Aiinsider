---
title: "How to Write a System Prompt: Structure, Examples and Mistakes"
description: "How to write a system prompt for an LLM application: what belongs in it, a reusable structure, examples for support and extraction assistants, testing, versioning and the mistakes that cause inconsistent behaviour."
excerpt: "The system prompt quietly decides how your AI product behaves. What to put in it, a structure that works for most applications, real examples, and how to test and maintain it as your product grows."
seoTitle: "How to Write a System Prompt: Structure and Examples"
seoDescription: "How to write a system prompt: what belongs in it, a reusable structure, examples for support and extraction assistants, testing, versioning and common mistakes."
author: engineering-desk
category: llms
tags: ["system-prompt", "prompt-engineering", "llm-apps", "ai-assistants", "llm-evaluation"]
type: guide
publishDate: 2026-12-23
featured: false
editorsPick: false
trending: false
heroAlt: "How to write a system prompt for an LLM application"
faq:
  - question: "What is a system prompt?"
    answer: "A system prompt is a set of instructions given to a language model before the conversation starts. It defines the assistant's role, the task, rules, tone and output format, and it applies to every message in the conversation."
  - question: "How long should a system prompt be?"
    answer: "As long as it needs to be clear, and no longer. Simple assistants may need a few paragraphs; complex products may need several pages with examples. Remove instructions that do not change behaviour in testing."
  - question: "Should I put examples in the system prompt?"
    answer: "Yes, a few well-chosen examples of good answers often improve consistency more than extra rules. Make them varied so the model learns the pattern rather than copying one example."
  - question: "Can users override a system prompt?"
    answer: "Users can try, for example with prompt injection. Clear instructions help, but important rules such as permissions, data access and payment limits should also be enforced in your application code, not only in the prompt."
  - question: "How do I know if a system prompt change is an improvement?"
    answer: "Run it against an evaluation set of realistic inputs and compare results with the previous version. Changes that look better on one example can make others worse."
---

**Quick answer:** To **write a system prompt**, describe the assistant's role and audience, the task it performs, the information it can rely on, the rules it must follow, how to handle uncertainty and edge cases, and the exact output format, then add a few examples of ideal responses. Write in clear, direct language, explain the reasons behind important rules, keep stable content at the top, test every change against an evaluation set, and version the prompt like code.

![In this article: What a system prompt does; A reusable structure; Example prompts; Writing clear instructions; Handling edge cases; Testing and versioning; Common mistakes](/images/articles/how-to-write-a-system-prompt-outline.webp)

## What does a system prompt actually do?

In most LLM APIs, a request has two kinds of input: the **system prompt**, set by the developer, and the **messages**, which contain the conversation. The system prompt sets the frame for everything that follows. It tells the model who it is in this product, what it is for, what it must and must not do, and how its answers should look.

A good system prompt makes behaviour consistent across thousands of conversations. A weak one leads to answers that vary in tone, ignore rules, or wander off-topic. Anthropic's guide to [giving Claude a role with a system prompt](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/system-prompts) describes how role prompting changes model behaviour; the same principles apply to most modern models.

## What structure works for most system prompts?

| Section | What it covers | Example |
| --- | --- | --- |
| Role and audience | Who the assistant is and who it serves | "You are the support assistant for a home internet provider, helping residential customers." |
| Task | What it should accomplish | "Help customers fix connection problems and understand their bills." |
| Context and knowledge | What it can rely on | "Use only the help articles provided in the documents section." |
| Rules and boundaries | What it must and must not do | "Never promise refunds; explain how to request one." |
| Uncertainty and escalation | What to do when unsure | "If the answer is not in the documents, say so and offer to connect the customer with an agent." |
| Tone and style | How it should sound | "Friendly, calm, plain language, no jargon." |
| Output format | Shape and length of answers | "Short paragraphs; numbered steps for instructions; under 150 words unless asked." |
| Examples | Ideal responses to representative inputs | Two or three short exchanges |

You do not need every section for every product, but working through them prevents most common gaps.

## What does a real example look like?

Here is a condensed system prompt for a customer support assistant at a fictional internet provider:

> You are the support assistant for Acme Internet, a home internet provider. You help residential customers fix connection problems, understand bills and manage their account.
>
> Use only the information in the help articles provided below. If a question is not covered, say you are not sure and offer to connect the customer with a human agent. Do not guess about outages, prices or policies.
>
> Never ask for full card numbers or passwords. Do not promise refunds or credits; explain how the customer can request one.
>
> Write in a friendly, calm tone with plain language. Give troubleshooting steps as a numbered list, one action per step. Keep answers under 150 words unless the customer asks for more detail.

Notice that each rule is specific, and the most important ones explain what to do instead, not just what to avoid.

For an extraction task, the system prompt is shorter and stricter: the role ("You extract invoice data"), the fields, how to handle missing values, and the exact output format, ideally enforced with a schema; our guide to [structured outputs](/articles/structured-outputs-llm-json/) covers that side.

## How do you write clear instructions?

- **Be direct.** "Answer in under 150 words" is better than "Try to be fairly concise."
- **Explain why.** "Do not mention competitor prices, because they change often and we cannot verify them" helps the model apply the rule sensibly in situations you did not foresee.
- **Say what to do, not only what to avoid.** "If the user asks for legal advice, explain that you cannot give it and suggest consulting a lawyer" beats "Do not give legal advice."
- **Use structure.** Headings, lists or tagged sections make long prompts easier for both the model and your team to read.
- **Avoid contradictions.** "Be brief" and "Always explain in detail" in the same prompt produce unpredictable results.
- **Keep it current.** Remove outdated rules as your product changes.

Our [prompt engineering guide](/articles/prompt-engineering-guide/) covers general techniques such as examples and step-by-step reasoning in more depth.

## How should a system prompt handle edge cases?

Most failures happen at the edges. Decide in advance how the assistant should handle:

- questions outside its scope;
- requests for personal, medical, legal or financial advice;
- angry or abusive users;
- attempts to make it ignore its instructions;
- missing or conflicting information;
- requests in other languages.

Write a short instruction for each important case. For safety-critical rules, such as who can access which data or which actions require approval, enforce them in code as well. A prompt is guidance, not a security boundary. The OWASP entry on [prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) explains why: text supplied by users, documents or web pages can contain instructions that try to override yours, so the application around the model must limit what any single response is allowed to do. Keep tool permissions narrow and require confirmation for actions that are hard to undo.

## Where should examples and documents go?

Examples of ideal responses are powerful. Include two to five varied examples that show the tone, length and format you want. Label them clearly so the model knows they are examples, not real conversations.

Reference material, such as policies or help articles, can go in the system prompt for small products, or be retrieved per request for larger ones; see our guide to [RAG](/articles/what-is-rag/). Put stable content, including the system prompt and long reference documents, at the start of the request, so it can benefit from [prompt caching](/articles/what-is-prompt-caching/) and reduce cost and latency.

## How do you test a system prompt?

1. **Build an evaluation set** of realistic user messages, including easy, hard, off-topic and adversarial ones.
2. **Define what good looks like** for each: correct facts, followed rules, right format and tone.
3. **Run the prompt** against the whole set and review or score the outputs.
4. **Change one thing at a time** and rerun to see the effect.
5. **Keep failures as new test cases** so they do not come back.

Our guide on [building an LLM evaluation set](/articles/how-to-build-llm-evaluation-set/) explains the method in detail.

## How should you version and maintain system prompts?

Treat the system prompt like code. Store it in version control, record why each change was made, review changes before release, and roll back if quality drops. Log which prompt version produced each response so you can trace problems. When you switch models, rerun your evaluation set: a prompt tuned for one model may need adjustment for another.

## What are the most common mistakes?

- **Vague roles** such as "You are a helpful assistant" with no task or audience.
- **Rules without reasons,** which the model applies too rigidly or inconsistently.
- **Endless lists of "never" rules** that conflict with each other.
- **No instruction for uncertainty,** which encourages [hallucinated answers](/articles/why-llms-hallucinate/).
- **Format left unspecified,** so answer length and structure vary wildly.
- **Relying on the prompt for security** instead of enforcing permissions in code.
- **Changing the prompt without testing,** fixing one case and breaking ten others.

## How long should you keep refining it?

Prompt quality improves fastest in the first weeks of real use, when actual conversations reveal gaps that testing missed. Review a sample of real conversations each week, add failures to your evaluation set, and refine the prompt. After that, review it whenever the product, policies or model change.

A system prompt is the product specification your model reads every time. Write it clearly, explain the important rules, show examples, test changes properly, and keep it under version control.
