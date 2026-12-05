---
title: "Did Anthropic's AI Break Post-Quantum Encryption? What the Lattice Papers Actually Show"
description: "Anthropic published four lattice cryptography papers found with an internal Claude research model. Cloudflare and independent cryptographers say ML-KEM and ML-DSA remain safe, but the work sped up post-quantum plans. What happened and what it means."
excerpt: "An internal Claude research model found a new quantum attack idea against structured lattices. It does not break today's post-quantum standards, but it has already pushed Cloudflare and the US government to move faster."
seoTitle: "Anthropic Lattice Papers: Is Post-Quantum Crypto Still Safe?"
seoDescription: "Anthropic's AI-found lattice attack explained: what the four papers claim, why Cloudflare says ML-KEM and ML-DSA are still safe, and why PQ timelines moved up."
author: research-desk
category: anthropic
tags: ["anthropic", "claude", "post-quantum-cryptography", "ml-kem", "cloudflare", "ai-research"]
type: analysis
publishDate: 2026-12-05
featured: false
editorsPick: false
trending: false
heroAlt: "Anthropic lattice cryptography papers and post-quantum security"
faq:
  - question: "Did Anthropic break post-quantum cryptography?"
    answer: "No. Anthropic published four theoretical papers on 30 November 2026 describing new strategies against the lattice problems behind ML-KEM and ML-DSA. Cloudflare's analysis says a straightforward implementation would need a quantum computer with at least billions of logical qubits, and that the results do not indicate a fundamental flaw in either standard."
  - question: "How were the lattice papers produced?"
    answer: "According to CSO Online, the papers are based on discoveries made by an internal Claude research model, and were published on GitHub with formal proofs written in the Lean theorem prover. Anthropic shared the findings with several independent cryptographers about two weeks before publishing."
  - question: "Why did Cloudflare move its post-quantum deadline to 2027?"
    answer: "Cloudflare said AI-accelerated research gave it a reason to move faster, and cited a joint statement from the NSA, the Office of the National Cyber Director and CISA calling for an expedited upgrade. On 3 December 2026 it moved its target to be fully post-quantum from 2029 to 2027."
  - question: "What should companies do about this?"
    answer: "Keep migrating to post-quantum cryptography, not pause it. Inventory where RSA and elliptic curve cryptography are used, prefer hybrid key exchange, and, as the independent cryptographers' group recommends, choose the highest security level your applications can support."
---

**Quick answer:** **Anthropic's lattice research** is a set of four theoretical papers, published on 30 November 2026 and based on findings from an internal Claude research model, that describe a new quantum attack idea on the math behind the **ML-KEM** and **ML-DSA** post-quantum standards. It does not break them. [Cloudflare's analysis](https://blog.cloudflare.com/pq-is-still-safe/) says running it would need a quantum computer with **at least billions of logical qubits**, and the work shows no fundamental flaw in either standard.

It has still changed plans: within three days the US government called for a faster migration and Cloudflare moved its own deadline from 2029 to 2027.

![In this article: What Anthropic published; What the attack targets; Why the standards still hold; How the industry reacted; Why AI-found math matters; What to do now](/images/articles/anthropic-lattice-cryptography-papers-post-quantum-safe-outline.webp)

## What did Anthropic publish?

Cloudflare's post opens with the basic facts: "On November 30, Anthropic published four math papers about lattice-based cryptography, along with their Lean formalization." **Lean** is a theorem prover, software that checks mathematical proofs line by line, so the results come with machine-checked proofs rather than only prose arguments.

[CSO Online](https://www.csoonline.com/article/4255093/anthropics-ai-driven-cryptography-breakthrough-puts-enterprise-crypto-agility-to-the-test.html) reports that the papers were based on discoveries made by an internal Claude research model, and that Anthropic shared them with several independent cryptographers on 16 November, two weeks before going public.

## What does the attack target?

**ML-KEM** (for exchanging encryption keys) and **ML-DSA** (for digital signatures) are the post-quantum standards NIST finalised to replace RSA and elliptic curve cryptography. For example, when your browser opens a secure connection to a site behind Cloudflare today, ML-KEM is usually part of the key exchange.

Both standards rest on hard math problems over structured lattices, known as Module-LWE and Module-SIS.

According to CSO, one of the papers describes a new quantum attack on structured lattices. The speed-up applies when a parameter called the ring degree grows while another, the module rank, stays fixed. The other papers strengthen the theory around unstructured lattices.

## Why do ML-KEM and ML-DSA still hold?

Three reasons, all from the expert reviews published so far:

1. **The hardware does not exist.** Cloudflare says a straightforward implementation needs "at least billions of logical quantum bits," while today's machines have on the order of thousands of physical qubits. Cloudflare calls it a "galactic algorithm": correct in theory, useless in practice.
2. **The cost is still astronomical.** Cloudflare estimates attacking ML-DSA this way costs on the order of 2 to the power of more than a thousand operations, against a design target of 2 to the 128 for the smallest ML-DSA setting.
3. **The parameters do not line up.** CSO notes that ML-KEM and ML-DSA use a fixed ring degree of 256 and raise security by increasing module rank. A new group of 21 cryptographers that reviewed the work, called CIRG, says the attack remains exponentially costly in that setting.

Cloudflare's bottom line is that the work is "purely theoretical, and does not impact the security of deployed cryptosystems." It adds one honest caveat: AI-assisted cryptanalysis "may shave off a bit of security." CIRG likewise says it is reasonable to expect improvements to the technique.

## How did the industry react?

Fast. 
| Date (2026) | Event |
| --- | --- |
| 30 November | Anthropic publishes four papers; CIRG publishes its assessment |
| 1 December | Cloudflare publishes "post-quantum is still safe" analysis |
| 2 December | NSA, ONCD and CISA issue a joint statement, quoted by Cloudflare, saying the advances "do not present an immediate and widespread threat" but that the government has further accelerated the move to post-quantum cryptography |
| 3 December | [Cloudflare moves its fully post-quantum target](https://blog.cloudflare.com/project-quantum-leap/) from 2029 to 2027 |

Cloudflare says 73% of human traffic to its network is already protected by post-quantum encryption. The new 2027 push is about **authentication**: certificates, tokens and SSH, which still use classical signatures.

## Why does AI-found math matter more than this one attack?

<!-- UNIQUE INSIGHT -->
**Our take:** the attack is not the story. The story is that a language model produced publishable, formally verified research in one of the most heavily studied areas of applied cryptography, and the response was a government statement inside 72 hours.

Security margins in cryptography assume that progress in cryptanalysis is slow and human-paced. If AI makes it faster, the safe move is not panic. It is crypto-agility: building systems where swapping an algorithm is a configuration change, not a rewrite.

It also changes how labs disclose. Anthropic shared the work with outside cryptographers before publishing, and the reviewers were able to put out an assessment the same day. Some researchers, including Scott Aaronson, questioned how the disclosure was handled, which suggests norms for AI-generated security research are still being worked out. Our report on [Anthropic's latest model plans](/articles/anthropic-delays-next-model-openai-superintelligence-limits/) gives more context on how the company is positioning its research models.

## What should you do now?

- **Do not pause your post-quantum migration.** Analysts quoted by CSO advise pressing ahead, and the government statement says the move has been accelerated, not paused.
- **Inventory your cryptography.** Find where RSA and elliptic curve keys are used: TLS, VPNs, code signing, SSH, tokens.
- **Prefer hybrid key exchange,** which combines a classical and a post-quantum algorithm, so a break in either one alone does not expose traffic.
- **Pick higher security levels where you can.** CIRG recommends choosing the highest security level your applications can support.
- **Ask vendors for dates.** IDC's advice, via CSO, is to press vendors for credible migration plans.

For the defensive side of AI in security, see our guide to [AI security risks](/articles/ai-security-risks/). For more on the Claude models behind this kind of research, read our coverage of the [Claude Fable 5.2 launch](/articles/claude-fable-5-2-mythos-5-2-launch/).
