---
title: Candidate Interview Preparation Kit
description: A practical study path for a senior forward deployed engineer interview.
---

## Start here

This kit prepares you to discuss system design, AI-agent reliability, customer deployments, and troubleshooting.
Examples are fictional practice scenarios, not actual Cisco interview questions or descriptions of Splunk's architecture.
Use your own experience in behavioral answers; do not present the sample stories as yours.

| Time available | What to do |
|----------------|------------|
| 5 minutes | Read the [cheat sheet](./cheat-sheet.md). |
| 30 minutes | Read the cheat sheet, then the [AI-agent walkthrough](./ai-agent-design.md). |
| 60 minutes | Add the [interview method](./interview-method.md) and review the diagrams in [other designs](./other-designs.md). |
| 1-2 hours | Follow the study plan below and practice aloud. |

## Worked scenarios with original questions

Use the [scenarios folder](./scenarios/README.md) for the original practice prompts and questions alongside
step-by-step candidate approaches:

* [Private video platform](./scenarios/video-platform.md): restricted playback, processing recovery, and customer rollout
* [YouTube-style platform](./scenarios/youtube-like.md): public search, viral traffic, publication, and removal
* [Messaging app](./scenarios/messaging-app.md): durable sends, ordering, group fanout, and multi-device recovery

The video scenarios copy their mock prompts and questions verbatim. The messaging scenario preserves the source
brief and clarification questions because its source is a worked design rather than a separate mock runbook.

## 1-2 hour study plan

1. Spend 5 minutes on the [cheat sheet](./cheat-sheet.md).
2. Spend 15 minutes on the [interview method](./interview-method.md), including the clarifying questions.
3. Spend 25 minutes on the [AI-agent walkthrough](./ai-agent-design.md); redraw the diagram from memory.
4. Spend 20 minutes on [video and messaging examples](./other-designs.md); trace one request in each.
5. Spend 20 minutes on [FDE scenarios and behavioral stories](./fde-practice.md); draft two stories from your experience.
6. Spend 15-30 minutes on the [practice drills](./practice-drills.md), speaking your answers aloud.

If you have only an hour, skip steps 5 and 6 or use their first exercise. Adapt the plan to your weakest area.

## How to use the examples

For each design, first try answering the prompt without looking at the solution. Then compare your assumptions,
diagram, failure handling, and summary with the example. There is no single correct architecture: explain your
choices and change them when requirements change.

Mermaid diagrams render in compatible Markdown viewers. If yours does not render them, follow the labeled arrows in
the code blocks or redraw the flow on paper.
