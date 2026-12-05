---
title: "AWS Greenlight Explained: Using Automated Reasoning to Keep AI Agents Within Bounds"
description: "AWS Greenlight is a new preview service that drafts rules for AI agents, checks them with automated reasoning and blocks any tool call that breaks them. How it works, who is using it and its limits."
excerpt: "AWS Greenlight turns written procedures into rules for AI agents, proves the rules do not conflict, then blocks any action that breaks them. Here is how it works and where it falls short."
seoTitle: "AWS Greenlight: How Automated Reasoning Guards AI Agents"
seoDescription: "AWS Greenlight explained: LLM-drafted agent policies, automated reasoning checks, deny-by-default enforcement in AgentCore Gateway or Strands Box, customers and limits."
author: engineering-desk
category: ai-agents
tags: ["aws", "greenlight", "ai-agents", "automated-reasoning", "agent-security", "guardrails"]
type: news
publishDate: 2026-12-05
featured: false
editorsPick: false
trending: false
heroAlt: "AWS Greenlight automated reasoning for AI agents"
faq:
  - question: "What is AWS Greenlight?"
    answer: "AWS Greenlight is an automated reasoning service for AI agents, announced on 1 December 2026 and available in preview. It drafts rules for what an agent may do from your procedures and security standards, uses mathematical logic to check those rules for conflicts and gaps, and enforces them outside the agent so a call that breaks a rule is blocked before it runs."
  - question: "Is AWS Greenlight generally available?"
    answer: "No. It launched in preview. AWS says you need an AWS account with preview access, a supported Region and an agent or tool schema to govern. AWS had not published pricing or a Region list at launch."
  - question: "How is Greenlight different from prompt guardrails?"
    answer: "Prompt guardrails ask the model to behave. Greenlight sits outside the agent's harness and checks every tool call against formal rules, so the agent cannot talk its way past them or change them. New agents start with no access to tools or network destinations until you approve a policy."
  - question: "Which companies are using AWS Greenlight?"
    answer: "AWS named Delta Air Lines, LoanLogics, Datadog, ServiceNow, Accenture, Salesforce and Paylocity among companies planning to use or exploring the service. Most were described as planning or evaluating, not running it in production."
---

**Quick answer:** **AWS Greenlight** is a preview service, announced on 1 December 2026, that keeps AI agents inside rules you approve. A language model drafts the rules from your procedures, **automated reasoning** checks them mathematically for conflicts and gaps, and an enforcement layer outside the agent blocks any tool call that breaks a rule. New agents start **deny-by-default**, with no tool or network access until you approve a policy.

![In this article: What Greenlight does; How the rules are built; How enforcement works; Who is using it; The limits; What to do now](/images/articles/aws-greenlight-automated-reasoning-ai-agents-outline.webp)

## What problem does AWS Greenlight solve?

AI agents fail in a specific, expensive way: they take an action nobody intended. A support agent issues a refund it should not, a coding agent pushes to the wrong branch, a finance agent emails data outside the company. Most guardrails today work at the prompt level. They ask the model to follow instructions, and they fail when the model is confused, manipulated or simply wrong.

[Amazon's announcement](https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents) calls Greenlight "a first-of-its-kind automated reasoning service" that keeps agents "within bounds and on task." The key idea is that the rules are not suggestions to the model. They are enforced by a separate system the agent cannot change.

## How does Greenlight build the rules?

**Automated reasoning** is a branch of computer science that uses mathematical logic to prove whether a statement about a system is always true. AWS has used it for more than a decade behind products like IAM Access Analyzer and S3 Block Public Access.

Greenlight applies it to agents in three steps:

1. **Drafting.** You point Greenlight at sources you choose: procedures, security standards, runbooks, AWS Context graphs and past tool calls. A language model drafts candidate rules from them. You can also write rules in plain English.
2. **Checking.** The rules are translated into mathematical form. According to the [AWS Greenlight page](https://aws.amazon.com/greenlight/), automated reasoning then checks every combination of rules and flags where policies conflict or where access could reach something you did not approve. Conflicting passages are shown side by side.
3. **Approving.** A person reviews and approves the policy. Nothing is enforced until a human signs off.

This split is the clever part. The language model does what it is good at (reading messy documents), and the logic engine does what models are bad at (guaranteeing that two rules never contradict each other).

## How does enforcement work?

Approved policies are deployed to **Amazon Bedrock AgentCore Gateway** or **Strands Box**, an open source agent sandbox AWS released earlier. AWS says enforcement happens outside the agent's harness, where the agent cannot change or bypass it, and any call that breaks a rule is blocked before it runs.

New agents begin with a deny-by-default setup: no tools, no network destinations, until a policy allows them. After deployment you can feed Greenlight the agent's latest traces, and it proposes updated rules for the team to compare and approve.

For developers, AWS says Greenlight is available as a power for Kiro and as a plugin for Claude Code and Codex. If you build with Claude Code, our [Claude Code guide](/articles/claude-code-guide/) covers how plugins fit into the workflow.

## Who is using AWS Greenlight?

AWS listed a long set of companies "looking to use" the service. The ones with specifics:

| Company | What AWS says it is doing |
| --- | --- |
| Delta Air Lines | Plans to use Greenlight for agents in the travel experience |
| LoanLogics | Planning to use it for lending workflows |
| Datadog | Connecting its AI Gateway, for controls such as caps on cumulative model spend |
| ServiceNow | Governing agents alongside its own control tower product |
| Salesforce | Using it to check Agentforce agents mathematically |
| Accenture | Building it into its AWS agentic solutions |
| Paylocity | Exploring it to set clear boundaries for agents |

Note the verbs. Most are planning or exploring, which is normal for a preview.

## What are the limits?

Greenlight is promising, but read the fine print before you rely on it:

- **It is a preview.** AWS had not published pricing, a Region list or a general availability date at launch.
- **Rules are only as good as the sources.** If your written procedures are vague or wrong, the drafted rules inherit that. Automated reasoning proves rules are consistent, not that they are sensible.
- **Coverage depends on the gateway.** Enforcement applies to calls that pass through AgentCore Gateway or Strands Box. Reporting on the launch noted that raw requests made outside those checks are not covered, so your network design still matters.
- **Multi-agent systems come later.** AWS says support for multi-agent systems is a future feature.

## Should you care if you do not use AWS?

<!-- UNIQUE INSIGHT -->
**Our take:** the product matters less than the pattern. Greenlight makes three ideas mainstream that every agent team should adopt now, on any cloud: start agents with zero permissions, enforce policy outside the model where it cannot be argued with, and keep a human approval step for every rule change. You can build a rough version of all three today with an API gateway, an allowlist and code review. The teams that do will find agents much easier to put into production, whatever vendor wins this category.

The broader risks these controls address are covered in our guide to [AI security risks](/articles/ai-security-risks/). If you are choosing an agent platform in the first place, start with [the best AI agents](/articles/best-ai-agents/) and our explainer on [how MCP works](/articles/how-mcp-works/), since MCP tool calls are exactly the kind of action a policy layer needs to check.
