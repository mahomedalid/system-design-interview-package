---
title: Messaging App Candidate Walkthrough
description: The original messaging brief and questions with a candidate approach to durable real-time delivery.
---

## Original scenario brief

Source: [Messaging app system design](../../messaging-app-system-design.md).
Unlike the video sources, this source is a worked design, not a mock-interviewer runbook. Its opening brief and six
clarification bullets are copied verbatim below. Later practice deep dives are added candidate exercises, not
original mock questions.

Design a messaging app inspired by WhatsApp, WeChat, and Messenger. This is an illustrative interview solution, not
a description of those products' internal architectures.

## 1. Use the original clarification questions

* How many daily active users and connected devices do we expect?
* How many messages, how many recipients per group message, and what peak-to-average ratio?
* Are there retention limits, multi-device requirements, or compliance constraints?
* Is end-to-end encryption required? Are message previews allowed in push notifications?
* What availability, message latency, ordering, and delivery guarantees are expected?
* Are online status and read receipts visible to everyone or controlled by privacy settings?

### How I would use the answers

Agree on one-to-one and group text or media messages, offline retrieval, push alerts, and privacy-controlled presence.
Use groups of at most 150 members including the sender, and multiple devices with independent synchronization.
Defer calls, reactions, editing, and deletion. Keep read receipts optional and distinct from device delivery receipts.

Ask for peak connected devices and heartbeat frequency before sizing WebSocket gateways. Daily active users are
not concurrent connections. Confirm message and media retention instead of assuming unlimited history.

The source baseline uses authenticated access, TLS, encryption at rest, and membership checks, not end-to-end
encryption. If end-to-end encryption is required, explicitly revisit device keys, group membership changes, backups,
and server-side media inspection. Do not claim that transport encryption provides the same guarantee.

Use the source's proposed targets: 99.9% monthly availability for authenticated acceptance and history retrieval;
95% of persisted messages delivered to already-connected recipients within 500 ms of server acceptance under normal
regional conditions; and 95% of conversation-list API responses within 300 ms in-region. These are exercise goals,
not measured guarantees. Offline delivery has no fixed deadline; it depends on device reconnection and retention.

Opening answer: "I will persist authorized messages before acknowledging acceptance, order them within each
conversation, and use live delivery for speed plus durable history for recovery. Presence and push are advisory,
not evidence that a message was delivered."

## 2. Size sends, fanout, and media separately

Use the source assumptions: 10 million daily active users, 40 messages per user per day, 10-times peak sends,
80% one-to-one messages, and 20% group messages with 10 recipients on average excluding the sender.

| Estimate | Calculation | Result |
|----------|-------------|--------|
| New messages | 10 million x 40 | 400 million/day |
| Average sends | 400 million / 86,400 | About 4,630/second |
| Peak sends | 4,630 x 10 | About 46,300/second |
| Average recipients | 0.8 x 1 + 0.2 x 10 | 2.8/message |
| Recipient deliveries | 400 million x 2.8 | 1.12 billion/day |
| Average recipient deliveries | 1.12 billion / 86,400 | About 12,960/second |
| Media uploads | 5% x 400 million | 20 million/day |
| Original media volume | 20 million x 2 MB | 40 TB/day |
| One year of original media | 40 TB/day x 365 | 14.6 PB |

Use decimal units. These delivery counts exclude additional devices and retries. A full group has up to 149
recipients, not the average of 10. Only apply the same peak multiplier to fanout if recipient mix holds at peak.
The one-year media number is a sizing illustration, not an agreed retention policy; it excludes previews and replicas.
Ask for text payload size and retention before estimating message-history storage.

Decision: separate durable message writes, connection routing, background fanout, and large media transfers because
their capacity and failure characteristics differ. A fast WebSocket gateway is not a durable message store.

## 3. Draw the minimum useful architecture

```mermaid
flowchart LR
    C[User devices] --> G[Authenticated HTTPS and WebSocket gateways]
    G --> Chat[Conversation and message service]
    Chat --> DB[(Membership, messages, sequence and outbox)]
    DB --> Relay[Outbox relay]
    Relay --> Stream[Durable delivery stream]
    Stream --> Fanout[Bounded fanout workers]
    Fanout --> Sessions[(Expiring device connection registry)]
    Fanout --> G
    Fanout --> Push[Policy-aware push notifications]
    C -->|History and cursor sync| Chat
    G --> Presence[Privacy-aware presence service]
    Presence --> Leases[(Expiring device leases)]
    C --> Media[Media authorization API]
    C -->|Scoped upload or download| Objects[(Private media storage and CDN)]
    Media --> Objects
```

I would begin with a modular conversation backend and independently scalable gateways and delivery workers.
Each box names a responsibility, not necessarily a separate deployed service.

Proposed records:

* `Conversation(conversation_id, membership_version, next_sequence)`
* `Membership(conversation_id, user_id, status, joined_sequence, left_sequence)`
* `Message(conversation_id, sequence, message_id, sender_id, client_message_id, payload_or_media_id)`
* `DeviceCursor(user_id, device_id, conversation_id, last_contiguous_sequence)`
* `Outbox(event_id, conversation_id, message_id, membership_version)`

Partition history by conversation ID. Require uniqueness for `(sender_id, conversation_id, client_message_id)`
in the authoritative write path, with a retention policy covering the supported retry window.
Proposed operations send a message, page history after a cursor, discover changed conversations, manage membership,
and request media upload or download access.

## 4. Trace a send and reconnect

### Connected one-to-one delivery

1. The sender submits a stable client message ID over an authenticated connection.
2. The service validates payload limits and current membership. It serializes concurrent sends within the conversation.
3. A transaction commits the message, authoritative sequence, deduplication key, and outbox event.
4. Only after durable commit does the sender see accepted status. Acceptance is not recipient delivery or reading.
5. The relay publishes the event; workers find recipient device sessions and route live events through gateways.
6. Devices deduplicate by message ID, apply conversation order, and acknowledge receipt. Persist device progress as needed.

Sequence assignment and committed history must agree. Avoid allocating permanent unexplained gaps when a write aborts;
otherwise synchronization needs explicit gap markers rather than waiting forever for a nonexistent message.

### Offline and multi-device recovery

Each device authenticates and requests authorized history after its last contiguous conversation cursor.
Fetch pages in sequence order and advance the cursor only through contiguous applied messages. Buffer live events
or fetch missing ranges if they arrive out of order.

Use independent cursors so a phone's progress cannot hide messages from a laptop. A conversation-discovery index
may lag; reconcile it with durable change tracking or a periodic authoritative membership and history scan.
Transient push events cannot be the only way a device discovers a new conversation.

For a new device or a cursor older than retained history, explicitly return the available-history boundary and
perform a supported resynchronization. Do not silently pretend the device has a complete history.

## 5. Extend to groups, media, and presence

### Group fanout and membership

Enforce the 150-member limit atomically during membership changes. Store one authoritative message per conversation
and fan out delivery references to eligible devices using bounded concurrency and backpressure.

Capture a membership version or recipient snapshot at send time. Then define and enforce the product's membership
policy on live delivery, history, and media. One proposed policy is that removed members lose all subsequent server
access, while new members see only messages from their join boundary. Recheck current membership accordingly;
already-downloaded messages cannot be recalled. Confirm this policy rather than presenting it as a source requirement.

Partition delivery work by conversation where ordering is needed. A hot group can still overwhelm one ordered
partition; apply rate limits and isolate noisy conversations rather than dropping the ordering guarantee silently.

### Media sharing

Authorize a media upload against conversation membership, then transfer bytes directly to private object storage.
Validate size, type, integrity, and policy before marking the media ready. The send transaction checks that the
referenced object is ready and belongs to the authorized sender and conversation.

Recipients request short-lived access after a membership check. Restrict direct origin access and enforce CDN
authorization on cache hits as well as misses. Define cleanup for abandoned uploads, media retention, and the
revocation window of issued credentials. Revisit inspection and previews if end-to-end encryption is introduced.

### Push and presence

Push providers can delay, collapse, or drop alerts. Queue policy-eligible notifications, coalesce duplicates, and
have the client sync durable history after waking. Avoid message previews unless the agreed privacy policy allows them.
Presence can change between a delivery check and a push attempt; tolerate a redundant alert rather than lose history.

Track expiring per-device connection leases. A user is online when any authorized device lease remains active.
Publish aggregate changes only to permitted observers; do not broadcast every heartbeat. Registry entries are
routing hints, not proof of receipt.

## 6. Added practice deep dives and my approaches

These exercises are additions to the source brief, not copied mock-interviewer questions.

### Lost sender acknowledgement

The transaction may already have committed. Retry with the same client message ID. The unique deduplication key
returns the original message ID and sequence; it must not insert a second message. If the same key arrives with a
different payload, return an explicit conflict rather than silently accepting changed content.

### Worker crash after delivery

Replay the durable event. The device deduplicates by message ID, and delivery acknowledgements are repeatable.
Track consumer progress and oldest event age. This provides retryable at-least-once delivery with deduplication,
not a blanket end-to-end exactly-once claim.

### Presence or push provider outage

Continue durable acceptance and history retrieval when their own dependencies remain healthy. Show presence as
unknown or stale, retry push under a bounded policy, and rely on history for recovery. Do not infer receipt from a
provider accepting a push.

### Authoritative store or membership outage

Return an explicit unavailable or retryable result; keep the client message pending with its stable ID.
Do not acknowledge an unpersisted message or bypass authorization. Prefer correctness for acceptance even though
this reduces availability during a partition.

### Regional outage

Reconnect to a healthy region only when data and membership authority support it. Fence the old conversation
writer before promoting a new owner so two regions cannot assign conflicting order. Asynchronous replication may
lose acknowledged data on failover; quantify that risk against the promised recovery point. If no acknowledged loss
is acceptable, synchronous cross-region durability adds latency and can reduce availability.

## 7. Operate, pilot, and close

Measure acceptance latency and errors separately from device delivery latency. Monitor connection count and
reconnect storms, event age, hot partitions, duplicate retries, synchronization gaps, media failures, and push errors.
Measure the 500 ms target only for the agreed connected-recipient population; offline devices have a different contract.
Do not log message bodies, authentication tokens, or sensitive push payloads.

Pilot text delivery first, then multi-device reconnect and groups, followed by media and privacy-controlled presence.
Test lost acknowledgements, out-of-order events, membership changes during fanout, gateway crashes, and delayed
discovery. Agree on retention, residency, abuse controls, support ownership, launch gates, and rollback.

My closing answer: "Authenticated gateways accept messages through a membership-checking service that commits
history and an outbox before acknowledging. Workers accelerate delivery to connected devices; per-device history
sync recovers missed events, while push and presence remain best effort. Media uses authorized object storage.
The main trade-offs are durable acceptance versus partition availability and per-conversation ordering versus
hot-group throughput. I would first validate retry deduplication, offline recovery, membership enforcement, and fanout."
