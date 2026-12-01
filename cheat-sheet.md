---
title: Five-Minute Interview Cheat Sheet
description: A compact speaking guide for system design and forward deployed engineering interviews.
---

## The approach

1. **Clarify:** "Who uses this, what are the critical actions, and what must we not break?"
2. **Scope:** "I'll cover X and Y first; I'll defer Z. Does that match your priority?"
3. **Size:** "At 1 million requests/day, that's about 12/second average. Is 200/second peak reasonable?"
4. **Draw:** Name the entry point, core components, storage, integrations, and trust boundaries. Label arrows.
5. **Walk through:** Follow one real request end to end; describe what the user sees.
6. **Deep dive:** Pick the riskiest path. Explain authorization, failures, retries, and data handling.
7. **Operate and deploy:** Name metrics, alerts, a limited pilot, owners, and rollback.
8. **Close:** State your recommendation, two trade-offs, and what you would validate first.

For a 60-minute interview, aim for 5 minutes to open, 7 to clarify, 15 to design, 13 to deepen, 10 for deployment,
5 to summarize, and 5 for feedback. Adjust to the interviewer's agenda.

## Questions that change the design

* "Who are the users, and which actions can change data?"
* "What existing systems must we integrate with rather than replace?"
* "What are average and peak traffic, latency targets, and availability expectations?"
* "What data is sensitive, and which hosting, residency, and access restrictions apply?"
* "What should happen if a dependency or authorization check is unavailable?"
* "What does success look like, and who owns operations?"

Ask the most consequential questions first. If an answer is unknown: "I'll assume X for now and revisit it if needed."

## AI-agent essentials

* Treat retrieved documents and model output as untrusted. A model's suggestion is not permission to act.
* Enforce user identity, tenant isolation, tool authorization, and approval where needed before side effects.
* If the authorization decision is unavailable, block the protected action and explain the failure.
* Retry reads cautiously. For writes, use an idempotency key if the downstream system supports it; otherwise
  reconcile uncertain outcomes before retrying.
* Keep mandatory safety and authorization checks on every relevant request. Sample expensive offline evaluation,
  not mandatory checks.
* Correlate redacted traces, metrics, and audit records; define retention and access. Do not log secrets by default.
* Confirm approved hosting and model endpoints, especially for restricted environments; do not assume public cloud.

## Useful numbers and phrases

* 1 million requests/day / 86,400 = approximately 11.6 requests/second average.
* 200 requests/second peak x 10 events/request = approximately 2,000 events/second if the ratios align.
* 10 million events/day x 2 KB x 30 days = approximately 600 GB raw, before indexes, replication, or compression.
* "I chose this because it meets X; the trade-off is Y. I would test Z before scaling."
* "I don't know that detail. I'll state an assumption and verify it with the customer."
* "If this write times out, I won't claim it failed or blindly repeat it until I know whether it took effect."

## Two-minute closing example

> "I'll integrate with the existing assistant and identity system. Authorized retrieval and a tool gateway enforce
> permissions before any business action, while redacted telemetry supports operations and offline evaluation.
> I would pilot a small set of tools, check safety and latency against a baseline, and expand only with customer
> approval. The main trade-offs are synchronous safety checks versus latency, and evaluation coverage versus cost.
> First I would validate integration hooks, data-handling restrictions, and how the business API handles retries."
