---
title: YouTube-Style Platform Candidate Walkthrough
description: Verbatim public video mock questions with candidate approaches to scale, publication, search, and failures.
---

## Original mock prompt

Source: [YouTube-style mock runbook](../../youtube-system-design-mock-runbook.md).
The prompt and quoted questions are copied verbatim. The approaches are illustrative, not claims about YouTube's
implementation. Unlike the [private portal](./video-platform.md), this exercise emphasizes public discovery, viral
traffic, and removing content while indexes and caches lag.

> Design a public video-sharing platform similar to YouTube.
>
> Creators can upload recorded videos. The system prepares videos for playback and tells creators when their uploads
> are ready. Viewers around the world can find a video and watch it on different devices and network connections.
>
> Walk through the architecture from upload to playback. Explain how your system handles scale, failures, and
> operational issues. Start by clarifying the scope and requirements.

## 1. Clarify and agree on the first release

> "What would you clarify before drawing the architecture?"

Prioritize recorded versus live media, essential features, upload limits, daily and peak traffic, playback targets,
retention, and publication rules. Use the original clarification bank below as practice, not a script to recite.

### Original high-priority clarification questions

* "Are we designing recorded video, live streaming, or both?"
* "What should creators and viewers be able to do initially?"
* "How many uploads and views should we plan for?"
* "How large are uploads, and should interrupted uploads resume?"
* "Where are viewers, and what playback experience do we target?"
* "How reliable should the service be, and what matters most if part of it fails?"
* "How do videos become available, and what if validation fails?"
* "What should happen when a video finishes processing?"

My approach: agree on recorded upload, validation, processing, basic title search, shared links, global adaptive
playback, and durable in-app success or failure status. Use resumable uploads up to 10 GB, averaging 1 GB.
Publish only when validation and processing succeed. Target 99.9% monthly availability and startup within three
seconds under normal conditions, while confirming covered operations, percentile, and measurement location.

### Original follow-up clarification questions

* "Can viewers watch videos without signing in, and do creators need accounts?"
* "Should viewers find videos by search, shared link, or personalized recommendations?"
* "Do we need private videos, comments, subscriptions, or live streaming?"
* "Which devices and network conditions should playback support?"
* "What are average and peak traffic, and could a video suddenly become popular?"
* "How long are videos watched, and what is the typical delivered bitrate?"
* "How long should originals and processed videos be retained?"
* "Is the three-second startup target an average or a percentile, and where is it measured?"
* "How quickly should processing complete, and is partial availability acceptable?"
* "What validation is required before publication, and who decides the policy?"
* "What should happen when a video is removed or fails validation?"
* "How fresh must search results be after publication or removal?"
* "What happens if processing or notifications fail?"
* "Are there data residency, retention, or cost limits?"

My approach: propose authenticated creators and anonymous public viewers, using laptops and mobile devices.
Defer private modes, live streaming, comments, likes, subscriptions, recommendations, ads, and monetization.
Use the supplied retention and traffic inputs below. Processing-time targets, validation policy, search freshness,
residency, and budgets remain product decisions. Propose measurable targets for confirmation rather than inventing
requirements. Failed or removed content must not remain playable merely because search still lists it.

> "Which requirements matter most for the first release?"

Prioritize resumable uploads, correct publication, reliable playback, basic discovery, and creator status.
Keep discovery and notification delays from breaking playback of already-published content.

## 2. Size the media paths

> "Estimate the daily storage and playback traffic. Which number drives the design?"

Use the source inputs: 100,000 uploads/day, 1 GB originals plus 1.5 GB processed media per upload, 365-day retention,
5 million playback starts/day, 10 minutes watched at 2 Mbps, and peak viewer bandwidth eight times the daily average.

| Estimate | Calculation | Result |
|----------|-------------|--------|
| Original uploads | 100,000 x 1 GB | 100 TB/day |
| Processed media | 100,000 x 1.5 GB | 150 TB/day |
| Retained media | 250 TB/day x 365 | 91.25 PB |
| Playback starts | 5 million / 86,400 | About 58/second average |
| Bytes per playback | 2 Mbps x 600 seconds / 8 | 150 MB |
| Viewer delivery | 5 million x 150 MB | 750 TB/day |
| Average viewer bandwidth | 750 TB x 8 / 86,400 seconds | About 69.4 Gbps |
| Peak viewer bandwidth | 69.4 Gbps x 8 | About 555 Gbps |

These are decimal units before replicas, backups, metadata, and temporary copies. Viewer bandwidth drives CDN
delivery; retained media drives storage cost. At an illustrative 90% byte hit ratio, origin fetches are about
75 TB/day under simplified assumptions. Do not equate viewer bandwidth with origin bandwidth or playback starts
with segment-request volume. Worker sizing requires duration, codec, and measured encoding throughput.

## 3. Draw and walk the original paths

The original walkthrough tasks are:

1. A creator uploads a video, which becomes ready for viewers.
2. A viewer finds the video and starts watching on a changing network connection.

```mermaid
flowchart LR
    C[Creator] --> API[Upload and metadata API]
    API --> DB[(Video state and outbox)]
    C -->|Resumable upload| Raw[(Private originals)]
    Raw --> Q[Durable processing queue]
    Q --> W[Validation and encoding workers]
    W --> Media[(Versioned manifests and segments)]
    W --> Gate[Conditional publication gate]
    Gate --> DB
    DB --> Relay[Outbox relay]
    Relay --> Search[(Search index)]
    Relay --> Inbox[Creator status notifications]
    V[Viewer] --> Discover[Search and metadata API]
    Discover --> Search
    V --> Playback[Playback eligibility API]
    Playback --> DB
    V -->|Delivery grant| CDN[CDN with removal enforcement]
    CDN -->|Restricted origin access| Media
```

Proposed records include `Video(video_id, creator_id, version, status, title)`,
`ProcessingJob(video_id, version, stage, outcome)`, a transactional outbox, and deduplicated inbox entries.
Proposed operations create or complete upload sessions, fetch processing status, search titles, and obtain playback.
The metadata store, not search or a job event, owns publication eligibility.

> "Do the video bytes need to pass through the application server?"

No. Authenticate and authorize upload-session creation, then issue scoped, expiring multipart-upload credentials.
The client sends media directly to storage. Completion verifies object integrity and creates durable work through
an outbox or reconciled storage events. Keep originals and unapproved outputs inaccessible to public viewers.

> "How do you record processing progress and notify the creator?"

Persist stage outcomes and attempts. Workers validate content and create versioned renditions, then conditionally
publish only if all required stages succeeded for the current version. Commit publication and outbox events
together; consumers update search and a durable creator inbox. Status retrieval works without notifications.

> "How can the player switch video quality without restarting playback?"

Encode multiple bitrate renditions with compatible segment boundaries. The manifest maps those alternatives.
The player selects the next segment using throughput and buffer health, switching quality at a boundary instead
of downloading a different full file. Extra renditions improve coverage but increase encoding and storage cost.

> "How does a published video appear in search, and what happens if indexing is delayed?"

An outbox event updates the title index asynchronously. Shared-link playback can work once authoritative state is
published even if search is behind. Expose status to the creator, retry indexing, monitor indexing age, and reconcile
missed updates. Search returns candidates; current metadata and delivery policy determine whether they are playable.

## 4. Answer the original deep dives

### Upload and processing recovery

> "A creator's connection drops near the end of a large upload. A processing worker later crashes halfway through a
> job. How does the platform recover?"

Resume verified multipart data after reauthorizing the creator. Persist processing progress, use expiring worker
leases, and retry with bounded backoff. Key jobs by video, version, and stage; write versioned outputs and conditionally
record completion. Make abandoned uploads and exhausted attempts visible and clean them up under retention policy.

> "A validation job fails, but a delayed success message arrives twice. How do you prevent publication?"

A success event cannot override authoritative failure. Require matching video version, successful validation, and
complete outputs in one conditional publication transition. Old workers cannot publish after removal or a newer
attempt. Record ignored stale events for diagnosis. An authorized reprocessing attempt needs an explicit new version.

### Playback and viral traffic

> "One newly published video becomes popular worldwide within minutes. How does the system keep playback smooth?"

Use nearby CDN edges, immutable media keys, sufficient regional origin capacity, and request coalescing or an origin
shield to absorb simultaneous misses. Scale metadata caches and APIs separately from media delivery.
Monitor edge errors, origin saturation, startup, and buffering by region. Degrade optional discovery features before
sacrificing playback correctness. Consider multi-CDN delivery only when measured resilience or coverage justifies it.

> "A viewer changes from Wi-Fi to a slower mobile connection. What should the player do?"

Reduce the selected bitrate using measured throughput and buffer depletion. Favor uninterrupted playback over
resolution, avoid oscillation with conservative upgrades, and report stalls through player telemetry.

### Search, publication, and removal

> "A creator publishes a video, but search does not show it yet. Later, the video is removed. What should happen?"

Allow indexing delay after publication but not authorization based on stale search state. On removal, commit a
terminal state or tombstone and advance its version; stop new playback grants and emit index-removal and CDN-denial
events. Reject stale publication or indexing events by version.

Private origin access and delivery enforcement apply even to anonymous viewers. With short-lived playback grants,
previous grants remain usable until expiry unless the edge checks current eligibility or a revocation list.
For immediate removal of future requests, require that check on manifests and segments, including cache hits, and
fail closed when it cannot establish eligibility. Purge cached media as well; purging or checking only the manifest
does not stop known segment URLs. Agree on propagation and already-buffered playback limits explicitly.

### Notifications and partial failures

> "The video is ready, but the notification service is unavailable. How will the creator know what happened?"

The durable status endpoint shows readiness. An outbox relay retries notification delivery; inbox writes deduplicate
by event ID. A disconnected creator can read the inbox later. Alert on delivery age and terminal failures, not only
request errors. Do not roll back a published video because a notification is late.

## 5. Scale and operate the design

> "Which components scale independently, and what becomes the bottleneck first?"

Separate storage, connection or API capacity, workers, indexing, and CDN delivery. Transcoding can bottleneck after
upload bursts, while cold viral content can overload origin. Identify the actual bottleneck using queue age, worker
throughput, CPU or accelerator use, CDN misses, and origin saturation rather than naming one universal limit.

> "What would you monitor to catch upload failures, processing delays, and bad playback?"

Track upload completion and resume failures, oldest queued job, processing latency by duration and codec, validation
outcomes, publication conflicts, indexing and notification lag, CDN byte hit ratio, origin errors, playback startup
percentiles, and rebuffering. Correlate video and job IDs without logging credentials or unnecessary media content.

> "What happens if a region, queue, or origin storage service fails?"

Serve cached published media where available, while uncached media may fail explicitly. Persist pending jobs before
claiming acceptance, reconcile them after queue recovery, and expose processing delay. Regional failover requires
replicated media, consistent publication or removal controls, ownership fencing, and agreed recovery objectives.
Do not route around a failed publication authority by treating search as a substitute.

> "What costs grow fastest, and how would you reduce them without harming user experience?"

Estimate delivery egress, storage, and encoding separately. Improve cache hit ratio, expire temporary objects, apply
agreed retention policies, and select renditions using observed devices and networks. Validate codec savings against
encoding cost and device compatibility. Do not cut low-bitrate coverage or validation solely to reduce spend.

### Original service-boundary follow-up questions

> "What requirements or estimates led you to choose separate services?"

Large asynchronous encoding workloads justify separate workers; they should not consume API request capacity.
Start metadata and upload coordination as a modular backend unless team or operational constraints justify more.

> "Which components actually need independent scaling or deployment, and why?"

Workers scale with encoding backlog; API replicas scale with control requests. Indexing and notifications can have
separate consumers so their outages do not block publication or playback. Separate deployment is a further choice,
not an automatic consequence of drawing separate logical boxes.

> "What would a modular backend plus separate processing workers look like? What would you gain or lose?"

Keep upload coordination, metadata, creator status, and publication in one backend with a transactional store,
plus a queue and worker pool. Gain fewer network dependencies and simpler publication transactions; lose some
independent deployment flexibility. Split a module when measurements or ownership make the benefit concrete.

> "How would you handle service failures, communication, and data consistency?"

Use bounded timeouts for synchronous calls, durable events for background work, transactional outboxes, deduplication,
versioned consumers, and reconciliation. Keep authoritative publication checks stronger than eventually consistent
search and inbox updates. Retry only where the operation's semantics make it safe.

## 6. Close with the original wrap-up

> "Summarize your architecture, name two important trade-offs, and identify what you would validate first in a pilot."

My closing answer: "Creators upload directly to storage; durable workers validate and encode before conditional
publication. Search and creator notifications update asynchronously. Viewers obtain eligible adaptive media through
the CDN. Two trade-offs are rendition quality versus encoding and storage cost, and fast cached delivery versus
removal freshness. I would pilot interrupted-upload recovery, stale-event publication prevention, viral cache misses,
and removed-content enforcement, then agree on measurable playback and processing targets."
