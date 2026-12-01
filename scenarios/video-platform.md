---
title: Private Video Platform Candidate Walkthrough
description: Verbatim enterprise video mock questions with sizing, architecture, recovery, and rollout approaches.
---

## Original mock prompt

Source: [Video platform mock runbook](../../video-platform-system-design-mock-runbook.md).
The prompt and quoted interviewer questions below are copied verbatim. The approaches are practice answers, not a
required architecture.

> A global company wants a private video portal for employee training. Teams upload recorded videos, and employees
> in different regions watch them on laptops and mobile devices. Some recordings are restricted to specific groups.
>
> Design the system from upload through playback. Uploaders should know when a video is ready, and viewers should be
> able to watch reliably even when their network speed changes.
>
> Explain how you would scale, secure, and operate the platform. Start by asking questions and defining the scope.

## 1. Clarify and size before drawing

> "What would you clarify before designing?"

I would ask about recorded versus live video, group permissions, upload limits, daily volume, peak concurrency,
retention, regions, identity integration, data residency, and which user operations the availability target covers.
I would confirm a percentile and measurement point for the three-second startup target, and ask how quickly
revoked permissions must stop playback.

Use the source exercise inputs: recorded video only; 10,000 uploads/day averaging 1 GB, up to 10 GB each;
1 million playback starts/day; 10 minutes watched at 2 Mbps; 1.5 GB processed media per upload; 90-day retention;
99.9% monthly availability. Live media, recommendations, comments, and full-text search are out of scope.
Peak traffic and revocation latency are still questions, not supplied guarantees.

Opening answer: "I will cover resumable upload, asynchronous processing, uploader status, and group-authorized
adaptive playback. I will keep the existing identity provider and confirm approved storage regions before rollout."

> "Which parts need an immediate response, and which can run asynchronously?"

Authentication, upload-session creation, playback permission checks, and status reads are synchronous.
Validation, encoding, notifications, and abandoned-upload cleanup are asynchronous. The UI shows processing status
rather than keeping an upload request open until encoding finishes.

> "What are your rough storage and traffic estimates?"

| Estimate | Calculation | Result |
|----------|-------------|--------|
| Original uploads | 10,000 x 1 GB | 10 TB/day |
| Processed media | 10,000 x 1.5 GB | 15 TB/day |
| Retained media | 25 TB/day x 90 | 2.25 PB |
| Playback starts | 1 million / 86,400 | About 11.6/second average |
| Bytes per playback | 2 Mbps x 600 seconds / 8 | 150 MB |
| Viewer delivery | 1 million x 150 MB | 150 TB/day |
| Average viewer bandwidth | 150 TB x 8 / 86,400 seconds | About 13.9 Gbps |

Use decimal units. Exclude replication, backups, temporary files, and indexes from the first estimate, then budget
for them explicitly. Ask for peaks instead of inventing a multiplier. At an illustrative 90% byte cache-hit ratio,
origin fetches are about 15 TB/day, not the full viewer volume. Encoding capacity also depends on video duration,
codecs, rendition count, and measured worker throughput; upload count alone cannot size it.

## 2. Draw and trace both paths

The original walkthrough tasks are:

1. A trainer uploads a large recording and learns when it becomes available.
2. An authorized employee opens the recording and watches it over a variable-speed connection.

```mermaid
flowchart LR
    U[Uploader] --> API[Upload and metadata API]
    API --> ID[Enterprise identity and group policy]
    API --> DB[(Video status and outbox)]
    U -->|Scoped resumable upload| Raw[(Private original storage)]
    Raw --> Q[Durable processing queue]
    Q --> W[Validation and encoding workers]
    W --> Media[(Private renditions and manifests)]
    W --> Gate[Conditional publication gate]
    Gate --> DB
    DB --> N[Outbox relay and notifications]
    V[Viewer] --> P[Playback authorization API]
    P --> ID
    P --> DB
    V -->|Signed manifest and segments| CDN[CDN with edge access checks]
    CDN -->|Restricted origin access| Media
```

I would start with a modular metadata API and separately scalable workers. Media bytes bypass application servers.
The metadata store owns publication state, and private storage is not directly readable by viewers.

Proposed records: `Video(video_id, owner, allowed_groups, version, status)`,
`UploadSession(video_id, object_key, expires_at)`, `ProcessingJob(video_id, version, stage, attempt)`, and outbox events.
Proposed API operations: create or complete an upload session, retrieve video status, and request playback access.
Completion verifies the stored object's identity, size, and integrity; a client assertion is not enough.

> "How do large files get to storage without overwhelming application servers?"

Authenticate the uploader and issue short-lived permission scoped to one object and upload session. The client
uploads multipart data directly to storage. Track completed parts and checksums so it can resume missing parts.
Enforce limits and expire abandoned sessions.

> "What happens between upload completion and publication?"

Verify upload completion and durably record pending work. Use an outbox or a reconciler so a missing storage event
does not strand the upload. Workers validate the file and encode aligned segments into multiple bitrates.
Write outputs under a versioned prefix; publish only after every required validation and output check succeeds.

Proposed state progression: `UPLOADING -> PROCESSING -> READY`, with explicit `FAILED` and `REMOVED` states.
Track validation separately from encoding completion. A conditional transition to `READY` checks the current video
version and all required outcomes. A new processing attempt cannot silently override a terminal validation failure.

> "Where are video bytes served from, and how does the player change quality?"

The player gets a manifest listing encoded renditions and aligned segments. It fetches segments through the CDN,
which retrieves misses from private origin storage. Adaptive bitrate selection uses measured throughput and buffer
health to select a lower or higher rendition at segment boundaries without restarting the video.

> "How does the system prevent an unauthorized employee from watching a restricted recording?"

The playback API checks trusted identity, current group policy, and `READY` state before issuing scoped delivery
credentials. The CDN validates access on manifests and segments, including cache hits. Origin storage accepts only
approved service or CDN access; knowing an object URL must not bypass checks.

## 3. Work through the original deep dives

### Interrupted upload and processing

> "An employee's connection drops near the end of a 10 GB upload. Later, a processing worker crashes. What happens?"

Resume verified parts in the same authorized upload session, renewing credentials only after reauthorization.
Persist processing stages and use worker leases. On a crash, another worker retries with bounded backoff and an
idempotency key such as `(video_id, version, stage)`. Versioned outputs and conditional completion prevent competing
workers from publishing inconsistent artifacts. Exhausted retries enter a visible failed state or dead-letter queue.

> "How do you prevent a failed validation job from publishing the video, even if a message is delivered
> twice?"

The event is a trigger, not the publication authority. A transaction or conditional update checks authoritative
validation state, encoding state, and version. Duplicate success events cannot change `FAILED` into `READY`;
stale events for an older version are ignored with an observable reason. Test failure followed by duplicate or
delayed completion, not only the successful path.

### Playback and network adaptation

> "A popular training video is viewed by employees across three regions, including users on slow connections. How
> does the system deliver it?"

Route viewers to nearby CDN edges. Cache immutable versioned media and protect origin with request coalescing,
bounded concurrent fetches, and an origin shield if supported. Start conservatively and adapt quality using buffer
and throughput measurements. Measure startup and rebuffering by region and device; bandwidth averages do not
describe the worst user experience.

> "What changes if the CDN serves a private video?"

Keep authorization separate from shared cached bytes, while validating every delivery request at the edge.
Short-lived credentials reduce the revocation window but increase refresh requests. Immediate revocation needs a
current-policy or denylist check at delivery time, plus cache controls; credential expiry alone is not immediate.
Already downloaded bytes cannot be recalled.

### Reliability and notifications

> "A video has finished processing, but the notification service is down. What should the uploader see?"

Show `READY` from durable metadata regardless of notification delivery. Commit the status change and notification
outbox event together. A relay retries delivery with a stable event ID; the inbox deduplicates. Status polling or an
in-app history works even if the uploader was disconnected.

> "What happens if a region or the processing queue is unavailable?"

Existing published playback may continue from the CDN while new processing is delayed. Persist pending work before
claiming it is queued, expose delays, and alert on oldest job age. Fail new requests explicitly if their authoritative
store is unavailable. Agree on recovery time and acceptable data loss before adding regional replication; promote
a replica only with a defined ownership and fencing procedure.

### Privacy and operational visibility

> "An employee reports that a restricted video was unexpectedly accessible. How would you investigate and contain it?"

Disable new grants for the affected video and apply edge denial or credential revocation where supported. Trace the
video ID and request IDs across identity decisions, group policy versions, grant issuance, CDN access, and origin logs.
Check expiry, cache-key behavior, origin exposure, and whether edge checks ran on cache hits. Preserve restricted
audit evidence without logging tokens or video contents. Confirm containment with unauthorized-access tests, and
state any residual expiry window rather than claiming instant revocation.

## 4. Operations and customer rollout

> "We already have an identity provider and an internal application. Our security team must approve where videos are
> stored. How would you introduce this without disrupting users?"

1. Discover identity protocols, group-claim freshness, data classification, residency, retention, and approved hosting.
2. Integrate with the internal application behind a flag; pilot one team using representative sizes and access groups.
3. Test interrupted uploads, duplicate jobs, forbidden playback, permission revocation, and regional playback quality.
4. Agree on launch gates for startup percentile, rebuffering, processing age, authorization correctness, and support.
5. Expand gradually. Roll back the integration without deleting uploaded data; define migration and support ownership.

Monitor upload completion and failures, job age and duration, encoding failures, notification lag, CDN byte hit ratio,
origin errors, startup latency, rebuffering, and denied or anomalous access. Correlate upload, job, and playback IDs.
Existing playback should not depend on notification health.

The source also offers an optional AI-summary extension, not a separate quoted question. If selected, I would check
summary accuracy against human-reviewed examples, preserve video permissions in generated summaries, and monitor
unsupported claims, evaluation regressions, processing latency, and cost.

## 5. Close with the original wrap-up

> "Summarize your design, identify its two biggest risks or trade-offs, and tell me what you would validate first
> with the customer."

My closing answer: "Uploaders send resumable media directly to private storage. Durable workers validate and encode
it, and an authoritative gate publishes only complete, approved outputs. Authorized viewers stream adaptive segments
through an access-enforcing CDN. My biggest trade-offs are permission freshness versus edge latency, and rendition
coverage versus processing and storage cost. First I would validate identity and residency requirements, publication
recovery, access revocation, and playback quality in a small customer pilot."
