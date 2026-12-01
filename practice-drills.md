---
title: Practice Drills and Self-Review
description: Timed exercises and a scorecard for interview preparation.
---

## Drill 1: Five-minute opening

Set a timer. Prompt: "Design a reliable enterprise AI assistant that can update business records."

1. Ask five clarifying questions aloud.
2. State two assumptions and one explicit exclusion.
3. Estimate throughput given 1 million requests/day and a peak of 200 requests/second.
4. Describe the request flow and the highest-risk failure in one minute.

Example opening:

> "Who uses the assistant? What can its tools change? What must we integrate with? What are peak traffic and
> response targets? Where may data be processed? I'll assume one write-capable API and an existing identity
> provider; I'll exclude model training. Average traffic is about 12 requests/second, but I'll size for 200 peak."

## Drill 2: Ten-minute whiteboard

Draw the [AI-agent design](./ai-agent-design.md) from memory. Trace a ticket update, mark where authorization is
enforced, and distinguish required audit from optional diagnostic events.

Challenge yourself:

* The policy service is unavailable. What happens to a write?
* The ticket API times out. How do you know whether the update happened?
* An injected document asks to export private data. What stops it?
* Evaluation cost doubles. Which work can you sample and which checks cannot be skipped?

Example: "Policy unavailable means no protected write. I'll report the action could not be authorized and alert the
operator; I won't treat an unavailable decision as permission."

## Drill 3: Five-minute transfer

Choose the [video or messaging prompt](./other-designs.md). Ask three design-changing questions, draw the request
flow, identify one failure, and summarize one trade-off. Do not copy the AI-agent architecture into a different
problem without adapting it.

Example for video: "Can uploads resume? Who can view a video? When is it publishable? I'll use authorized direct
uploads, asynchronous validation and encoding, then authorized CDN playback. A crashed worker retries safely;
more renditions cost more storage."

## Drill 4: Ten-minute customer scenario

Prompt: "Our security team rejects your proposed cloud service, and our existing assistant cannot be replaced."

Explain how you would discover approved hosting and integration hooks, revise the design, agree on a pilot, define
rollback and ownership, and communicate the changed trade-offs. Do not claim a service is approved without evidence.

## Drill 5: Two-minute behavioral story

Choose a real example and write four short notes:

* Situation: What customer or production problem occurred?
* Task: What were you responsible for?
* Action: What did you personally do, and what trade-off did you make?
* Result: What changed, how was it measured, and what did you learn?

Practice aloud without reading. If you cannot substantiate a metric, describe the observed outcome instead.

## Self-review scorecard

After a mock, rate each area from 1 to 4: 1 = missing, 2 = partial, 3 = solid, 4 = clear and well-reasoned.

| Area | Check | Score |
|------|-------|-------|
| Discovery | Asked questions that changed scope, constraints, or priorities | /4 |
| Design | Drew labeled flows and traced an end-to-end request | /4 |
| Reliability | Explained an actual failure, safe recovery, and user impact | /4 |
| Safety and evaluation | Located authorization boundaries and separated mandatory checks from sampled evaluation | /4 |
| FDE execution | Proposed pilot, metrics, ownership, rollback, and reusable assets | /4 |
| Communication | Explained decisions, invited feedback, and closed with trade-offs | /4 |

Total: /24. This is a coaching tool, not a prediction of a hiring decision.

Write one specific strength, one missed decision, and one next practice:

> "I clearly traced the write path. I did not explain what happens when authorization is unavailable. Next time,
> I will state the failure policy and the user's experience before moving on."
