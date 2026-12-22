---
title: "Temperature vs Top P in LLMs: What Each Does and Which to Change"
description: "Temperature vs top p explained with a worked example, starting values by task, and what current Claude, GPT and Gemini APIs do when you send either setting. Includes a tuning routine for models that still accept them."
excerpt: "Temperature reshapes the odds, top_p cuts off the unlikely tail. Here is how to choose between them, and why many current APIs now reject or ignore both."
seoTitle: "Temperature vs Top P in LLMs: Which Should You Change?"
seoDescription: "Temperature vs top p with a worked example, starting values by task, and which current Claude, GPT and Gemini models reject or ignore these sampling settings."
author: engineering-desk
category: llms
tags: ["temperature", "top-p", "sampling", "llm-api", "prompt-engineering"]
type: guide
publishDate: 2026-12-22
featured: false
editorsPick: false
trending: false
heroAlt: "Temperature vs top p in LLMs: what each setting does and which to change"
faq:
  - question: "Should I change temperature or top_p?"
    answer: "Change temperature first and leave top_p at its default. OpenAI's API reference recommends altering one or the other but not both, and Claude's API returns an error if a request contains both. Use top_p instead when you want to keep normal variety but remove the least likely words."
  - question: "What is the best temperature for coding or data extraction?"
    answer: "On models that accept it, start at 0 to 0.2 for extraction and classification, and 0 to 0.3 for code. Those are starting points, not rules, so compare two or three values on your own test prompts. On newer reasoning models, leave temperature out and adjust the prompt or the reasoning effort."
  - question: "Does temperature 0 make an LLM deterministic?"
    answer: "Not reliably. Temperature 0 means the model always picks its most likely next token, but the serving system can still introduce small differences between runs. The vLLM documentation, for example, says results are not guaranteed to be reproducible by default. Treat temperature 0 as more consistent, not identical."
  - question: "Why does the API say temperature is not supported?"
    answer: "Many reasoning models no longer accept custom sampling settings. GPT-5.4 accepts temperature and top_p only when reasoning effort is set to none, and Claude 4.7 and later models reject non-default values. Remove both fields from the request, and check whether your SDK or framework adds them automatically."
  - question: "Does a lower temperature stop hallucinations?"
    answer: "No. A low temperature makes the model repeat its most likely answer, and that answer can still be wrong. To reduce made-up facts, give the model source material to work from, ask it to say when the answer is missing, and check outputs against a test set."
---

**Quick answer:** When choosing between **temperature vs top p**, **change temperature first and leave top_p alone**. Temperature reshapes the odds of every possible next word, while top_p removes the least likely words before one is picked. Before tuning either, check your model: **Claude 4.7 and later reject custom values**, Gemini 4 models silently ignore them, and GPT-5.4 accepts them only with reasoning turned off.

![In this article: What temperature does; What top_p does; A worked example; Which one to change; Starting values by task; Which APIs still accept them; What to use instead](/images/articles/llm-temperature-vs-top-p-explained-outline.webp)

## What does temperature do in an LLM?

**Temperature controls how strongly the model favours its most likely next token.** A language model writes one token (a word or part of a word) at a time. At each step it gives every token in its vocabulary a probability, then one is drawn from that list.

Temperature changes the shape of the list before the draw:

- **Below 1**, the likely tokens become even more likely. Output is more focused and repeatable.
- **At 1**, the model's own probabilities are used unchanged.
- **Above 1**, the gap narrows, so unusual tokens are chosen more often.
- **At 0**, the model takes the top token every time. This is called greedy decoding.

Nothing is ever removed by temperature alone. Even at a low setting, a strange token keeps a tiny chance of being picked.

## What does top_p do?

**Top_p sets a cut-off: only the most likely tokens whose probabilities add up to p stay in the draw.** With top_p at 0.9, the model ranks the tokens, keeps adding them until it reaches 90%, and discards the rest.

The method is also called **nucleus sampling**. It comes from a 2019 paper by Ari Holtzman and colleagues, [The Curious Case of Neural Text Degeneration](https://arxiv.org/abs/1904.09751), which proposed sampling from this changing "nucleus" to keep variety while dropping the unreliable tail.

The useful part is that the cut-off adapts. When the model is sure of the next word, one or two tokens may fill the 90%. When many words would fit, dozens can stay in. A related setting, **top_k**, is cruder: it always keeps a fixed number of tokens, however confident the model is.

## How do temperature and top_p work together?

**They stack, so changing both at once makes the result hard to predict.** Here is a made-up example with five candidate tokens. We applied temperature first, then worked out how many tokens a top_p of 0.9 would keep.

| Token | Temperature 0.5 | Temperature 1.0 | Temperature 1.5 |
| --- | --- | --- | --- |
| A | 73.4% | 50% | 40.0% |
| B | 18.3% | 25% | 25.2% |
| C | 6.6% | 15% | 17.9% |
| D | 1.4% | 7% | 10.8% |
| E | 0.3% | 3% | 6.1% |
| **Tokens kept by top_p 0.9** | **2** | **3** | **4** |

The top_p value never moved, yet it kept two tokens in one case and four in another. That is why a pair of settings copied from a forum post can behave oddly once you adjust one of them.

There is a second trap if you host your own models: **the order is not the same everywhere.** The [llama.cpp server documentation](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) lists its default sampler order with top_p before temperature. In our example, that order would keep three tokens at any temperature, because the cut is made on the original probabilities. Identical numbers can therefore give different text in two different runtimes.

## Temperature vs top p: which one should you change?

**Pick one, and for most work make it temperature.** OpenAI's [API reference](https://developers.openai.com/api/reference/resources/responses/methods/create/index.md) says of each setting that it recommends altering it or the other, "but not both". Anthropic goes further: its [parameter table](https://platform.claude.com/docs/en/build-with-claude/thinking/reference/configuration#sampling-parameters) says a Claude request containing both returns a 400 error.

| If you want to | Change | Leave alone |
| --- | --- | --- |
| Get steadier, more repeatable answers | Temperature, down | top_p |
| Get more varied ideas or phrasing | Temperature, up a little | top_p |
| Keep normal variety but cut odd word choices | top_p, to about 0.9 | Temperature |
| Always take the most likely token | Temperature, to 0 | top_p (it no longer matters) |

**Our take:** temperature is easier to reason about and to explain to a colleague. We would reach for top_p only when the output is mostly good but an occasional strange word slips in.

## What values should you start with?

**Start low for tasks with one right answer, and near the default for open-ended writing.** These are our suggested starting points for models that accept the settings, with top_p left at its default. They are not vendor figures, so test them.

| Task | Starting temperature | Why |
| --- | --- | --- |
| Data extraction, classification, tagging | 0 to 0.2 | One correct answer, variety only adds errors |
| Code generation | 0 to 0.3 | Syntax and names must be exact |
| Question answering over documents | 0 to 0.3 | The answer should stay close to the source |
| Summaries, support replies | 0.3 to 0.7 | Natural wording, stable facts |
| Marketing copy, dialogue | 0.7 to 1.0 | Repeated phrasing is the bigger problem |
| Brainstorming many options | 1.0 | You will discard most ideas anyway |

Check your runtime's defaults too, because they are not all 1. Ollama's [Modelfile documentation](https://github.com/ollama/ollama/blob/main/docs/modelfile.mdx) lists a default temperature of 0.8 with top_p 0.9, while llama.cpp's server lists 0.8 with 0.95. If the same model feels different in two tools, compare these numbers before blaming the weights. Our [vLLM vs SGLang vs Ollama comparison](/articles/vllm-vs-sglang-vs-ollama-self-hosting-llms/) covers the other differences.

## Which AI models still accept temperature and top_p?

**Fewer than most guides suggest.** We checked the vendors' own documentation on 22 December 2026, and support now depends on the model, the API version and whether reasoning is on.

| API | What happens to custom values |
| --- | --- |
| Claude 4.7 and later | 400 error for non-default values |
| Claude Opus 4.6, Sonnet 4.6, Opus 4.5, Haiku 4.5 | Accepted with thinking off on API version 2023-06-01, one setting at a time |
| Any Claude model on API version 2026-10-21 | 400 error, even for the default value |
| GPT-5.4 and GPT-5.2 | Accepted only with reasoning effort set to `none` |
| GPT-5, GPT-5 mini, GPT-5 nano | Error |
| Gemini 4, and Gemini 3.5 to 3.8 Flash models | In-range values silently ignored with a normal 200 response |
| Self-hosted open models | Accepted; you control the sampler |

The Claude rows come from Anthropic's parameter table and its [API migration notes](https://platform.claude.com/docs/en/api/migration-2026-10-21). The GPT rows come from OpenAI's [GPT-5.4 guide](https://developers.openai.com/api/docs/guides/latest-model/gpt-5.4.md), and the Gemini row from Google's [text generation guide](https://ai.google.dev/gemini-api/docs/text-generation).

The Gemini behaviour deserves the most care. An error tells you something is wrong. A silent 200 lets a team believe it has "set temperature to 0" when the setting did nothing. Google also warns that future models may return an error for any custom value, and advises removing the parameters.

## How do you fix an "unsupported parameter" error?

**Remove temperature and top_p from the request completely, rather than setting them to 1.** Work through it in this order:

1. **Delete both fields.** Sending the default can still fail. OpenAI's reference notes that its Responses API can reject an explicit top_p of 1 when reasoning is enabled.
2. **Look for hidden defaults.** Frameworks, SDK wrappers and saved prompt templates sometimes add the fields for you. Log the final request body to see what is really sent.
3. **Check the reasoning setting.** On GPT-5.4, any effort level other than `none` rules out custom sampling values.
4. **Make the settings per model.** Keep them in a config entry for each model, not in one shared default, so that switching models does not break your calls.

If you are building your first integration, our [OpenAI API tutorial](/articles/openai-api-tutorial/) walks through the basic request structure.

## What should you use instead of temperature?

**Use the prompt, the output format and the reasoning level.** They control the things people usually wanted from temperature in the first place.

- **For consistency:** ask for a fixed format, give two or three examples, and use structured output with a schema where the API offers it.
- **For variety:** ask for it directly. "Give me eight headlines, each using a different angle" gives you more control than a high temperature.
- **For harder problems:** raise the reasoning effort. OpenAI suggests reasoning depth and output verbosity as the alternatives on its GPT-5 models.
- **For facts:** supply the source text and tell the model to say when the answer is not there.

One honest caveat: Anthropic's migration notes say that no other setting replaces the consistency a lowered temperature gave on older models. Expect to do some prompt work, and test again after the move. Our [prompt engineering guide](/articles/prompt-engineering-guide/) covers formats and examples in detail.

## How do you tune these settings properly?

**Change one setting at a time and score the results on real prompts.** A single good reply proves little, because the next run may differ.

1. Collect 30 to 50 real prompts with notes on what a good answer contains.
2. Run them at the default settings and score the answers.
3. Try two other temperatures, such as 0.2 and 0.7, keeping top_p unchanged.
4. Run each prompt at least three times per setting, so you can see the spread as well as the average.
5. Keep the setting with the fewest failures, then write down the model version beside it.

Repeat the test whenever you change model. A value that suited one model says little about the next. For scoring methods, see [how to build an LLM evaluation set](/articles/how-to-build-llm-evaluation-set/).

## Key takeaways

- **Temperature** reshapes all the probabilities. **Top_p** removes the unlikely tail.
- Change **one, not both**, and make it temperature unless you have a clear reason.
- **Temperature 0 is more consistent, not guaranteed identical.** The [vLLM reproducibility page](https://github.com/vllm-project/vllm/blob/main/docs/usage/reproducibility.md) says so for its own engine.
- On current Claude, GPT and Gemini reasoning models, **leave both out** and steer with the prompt and reasoning effort.
- On open models you host yourself, both settings still work. Check the defaults and the sampler order first.
