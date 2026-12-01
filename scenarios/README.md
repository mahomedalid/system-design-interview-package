---
title: Worked Interview Scenarios
description: Original practice questions with candidate approaches for private video, public video, and messaging.
---

## Choose a scenario

Practice the original questions before reading the approaches. The examples are fictional exercises, not actual
Cisco interview questions or descriptions of the named products' architectures.

| Scenario | Main design challenge | Candidate walkthrough |
|----------|-----------------------|-----------------------|
| Private video platform | Enterprise identity, restricted playback, and customer rollout | [Video platform](./video-platform.md) |
| YouTube-style platform | Public discovery, viral delivery, and publication or removal consistency | [YouTube-style platform](./youtube-like.md) |
| Messaging application | Durable acceptance, ordering, group fanout, and offline synchronization | [Messaging system](./messaging-app.md) |

The video walkthroughs reproduce their source candidate prompts and mock questions verbatim. The messaging source
has no separate mock-interviewer script, so its opening brief and clarification questions are copied verbatim instead.
Candidate approaches, proposed API contracts, and additional assumptions are labeled separately from those originals.

## Practice in one hour

1. Spend 5 minutes reading the original prompt and restating the user outcome.
2. Spend 7 minutes clarifying scope, scale, and guarantees.
3. Spend 15 minutes drawing the design and tracing its main paths.
4. Spend 16 minutes answering two deep dives, including failures.
5. Spend 7 minutes discussing operations, costs, and rollout.
6. Spend 5 minutes summarizing trade-offs and first validation steps.
7. Spend 5 minutes comparing your answer with the approach and choosing one improvement.

Use the [interview method](../interview-method.md) for the speaking structure and the
[compact examples](../other-designs.md) for a quick review. You do not need a separate microservice for every box:
explain independent scaling and failure boundaries before choosing deployment boundaries.
