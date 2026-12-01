---
title: Transfer the Method to Video and Messaging
description: Two compact system design examples with requirements, diagrams, failure handling, and trade-offs.
---

The numbers and designs here are practice assumptions, not descriptions of actual products. For both examples,
use the sequence from the [interview method](./interview-method.md): clarify, scope, estimate, draw, trace,
stress-test, operate, and close.

For the original prompts and questions with fuller candidate approaches, use the
[worked scenarios](./scenarios/README.md), including a separate [YouTube-style design](./scenarios/youtube-like.md).

## Example 1: Private video portal

### Prompt and clarification

> "Design a global employee training portal for uploading and watching recorded videos."

Ask: "Recorded or live? Who may watch each video? How large are uploads? What volumes, regions, playback latency,
and retention do we need? When may a video become playable?"

Assume recorded video only, group-restricted access, 10,000 uploads/day at 1 GB each, 1 million plays/day, and
90-day retention. Assume 1.5 GB of processed video per upload. Defer live streaming and recommendations.

### Size and decide

10,000 x (1 GB original + 1.5 GB processed) = 25 TB/day, or about 2.25 PB over 90 days before replicas, temporary
copies, or deletion. Large media should travel directly to object storage, not through the application server.

### Draw and walk the two paths

```mermaid
flowchart LR
    C[Creator] --> API[Upload and metadata API]
    API --> ID[Identity and access policy]
    C -->|Authorized upload| S[(Object storage)]
    S --> Q[Durable processing queue]
    Q --> W[Validation and encoding workers]
    W --> DB[(Video status and metadata)]
    W --> S
    V[Viewer] --> PLAY[Playback authorization]
    PLAY --> ID
    PLAY --> DB
    V -->|Authorized segments| CDN[Content delivery network]
    CDN --> S
```

Upload: authenticate, issue short-lived upload authorization, upload in resumable parts, record completion, validate
and encode through workers, then mark the video playable only after required checks succeed. Persist status so the
creator can check it even if notification delivery fails.

Playback: authenticate and check group membership, issue limited delivery authorization, and let the player fetch a
manifest and video segments through a content delivery network (CDN). Multiple encoded bitrates let the player adapt
to changing network conditions. Define token expiry and revocation behavior for restricted content.

### Failure, metrics, and trade-off

> "If upload drops, resume missing parts. If a worker crashes, retry idempotently and use a conditional state
> transition so duplicate jobs cannot publish a failed video. I'll monitor processing queue age and playback startup.
> More renditions improve adaptability but increase storage and encoding cost."

Pilot with one team after confirming identity, retention, approved storage locations, and rollback. Close:

> "We store media directly, process asynchronously, and authorize playback through the CDN. I would first validate
> upload recovery, publication controls, and private-access revocation."

## Example 2: Messaging application

### Prompt and clarification

> "Design a messaging app with one-to-one and group messages, including offline delivery."

Ask: "How large are groups? Multi-device sync? Do we need end-to-end encryption? What order and delivery guarantees?
How long is history retained? What traffic and peak fanout should we expect?"

Assume groups of up to 150 members, multiple devices, durable history, ordering within a conversation, and
at-least-once delivery with deduplication. Use transport and storage encryption, not end-to-end encryption, for this
practice baseline. If end-to-end encryption is required, discuss key management and multi-device access separately.

### Size and decide

For illustration, assume 10 million daily users send 40 messages each: 400 million messages/day, or about 4,630
sends/second on average. If 80% of messages have one recipient and 20% have ten, the average is 2.8 recipients:
1.12 billion recipient deliveries/day before multiple devices and retries. Ask for actual peak traffic; a full group
can have 149 recipients excluding the sender.

### Draw and trace delivery

```mermaid
flowchart LR
    S[Sender] --> G[Authenticated gateway]
    G --> C[Conversation service]
    C --> DB[(Messages and transactional outbox)]
    DB --> Q[Durable delivery stream]
    Q --> W[Delivery workers]
    W --> G
    G --> R[Connected recipient]
    W --> P[Push notification provider]
    R -->|Reconnect and sync| C
```

The sender provides a stable message ID. The service checks membership, assigns an order within the conversation,
and atomically stores the message and outbox event. Acknowledge acceptance only after the commit. Workers deliver
live events; disconnected devices later fetch missing history using per-device cursors. Push is a best-effort alert,
not the source of truth.

### Failure, metrics, and trade-off

> "If the sender loses the acknowledgment, it retries with the same message ID and gets the original result. If
> delivery repeats, the recipient deduplicates. I'll measure acceptance errors, delivery latency, and queue age.
> Per-conversation ordering simplifies the client but a very active group can become a hot partition."

If the authoritative store or membership check is unavailable, do not claim a message was accepted. Close:

> "Messages are durably committed before acknowledgment; live delivery and push are acceleration paths, while
> history provides recovery. I would validate ordering, group fanout, and offline synchronization first."
