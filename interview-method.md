---
title: A Repeatable Interview Method
description: Step-by-step system design interviewing with example questions and responses.
---

## 1. Understand the problem

Restate the goal and ask what outcome matters. Avoid opening with a vendor or architecture.

> "It sounds like employees need a reliable assistant that can use business tools safely. Is the priority preventing
> harmful actions, improving answer quality, or both?"

Ask only the highest-impact questions first:

| Topic | Question | Why it matters |
|-------|----------|----------------|
| Users | "Who uses it and who operates it?" | Shapes identity, support, and workflows |
| Actions | "Which tools read data and which can change it?" | Sets the risk and approval boundary |
| Integration | "What must remain in place?" | Avoids proposing an impractical rewrite |
| Scale | "What are daily volume and peak requests per second?" | Drives capacity and backpressure |
| Experience | "Is the latency goal time to first content or full completion, and at which percentile?" | Makes the target measurable |
| Reliability | "Which operation does the availability target cover?" | Defines what must remain operational |
| Data | "What data is sensitive, and where may it be processed or stored?" | Limits deployment and telemetry choices |
| Success | "How will we measure improvement, and who approves rollout?" | Connects the design to customer outcomes |

If a detail is missing, distinguish an assumption from an agreed requirement:

> "Until we know otherwise, I'll assume the assistant supports hooks around retrieval and tool calls. If it does
> not, we'll need a proxy or a smaller integration scope."

## 2. Agree on scope and priorities

Name what you will build, defer, and protect.

> "I'll cover an existing assistant, authorized retrieval, one write-capable tool, observability, and offline
> evaluation. I'll defer a new assistant UI and model training. Safety and tenant isolation are mandatory."

If the interviewer changes direction, acknowledge it and re-prioritize:

> "Given the time, I'll focus on the tool-action path rather than design every evaluation service."

## 3. Estimate and connect numbers to decisions

Use the provided units. Ask for peaks; do not silently multiply daily averages by an invented factor.

> "At 1 million requests per day, average throughput is 1,000,000 / 86,400, or about 11.6 requests per second.
> The stated peak is 200 per second. With 10 events per request, that's roughly 2,000 events per second at peak
> if event production follows request traffic. I'll size the ingestion path for bursts, not only the average."

Also estimate storage if it affects the design: 10 million events/day x 2 KB x 30 days is about 600 GB raw.
Indexes, copies, buffering, and compression change the actual capacity. Ask what must be retained and for how long.

## 4. Draw the simplest useful architecture

Start with users, entry points, core logic, data stores, and external dependencies. Label request and event arrows.
Describe logical components first; each box does not need its own microservice.

> "I'll keep the existing assistant, add a tool gateway for action authorization, and send redacted events to an
> asynchronous telemetry pipeline. This isolates expensive evaluation from the user-facing request path."

## 5. Walk one request end to end

Use one concrete example and identify what happens before and after each important decision:

> "An employee asks to update a ticket. We authenticate the employee, retrieve only authorized context, and let the
> assistant propose the update. The gateway checks the user's permission and any approval requirement before the
> ticket API is called. We report the outcome and record a redacted audit event."

Ask yourself: who makes the decision, where is the source of truth, and what does the user see on failure?

## 6. Deep dive into risks and trade-offs

Pick a path with the interviewer. Use the sequence: failure, impact, response, detection, trade-off.

> "If the ticket API times out, the update may already have succeeded. I'll show 'outcome pending,' check status
> using a stable operation ID, and retry only if it is safe. That increases complexity and may delay the answer,
> but avoids creating duplicate updates."

Compare alternatives instead of naming a favorite:

* Synchronous checks reduce unsafe actions but add latency; mandatory authorization still cannot be sampled away.
* Offline evaluation lowers request-path cost but detects some quality regressions later.
* More detailed traces aid diagnosis but raise privacy, retention, and storage costs.

## 7. Deploy, measure, and transfer ownership

> "I'd run a discovery workshop, agree on data boundaries and an evaluation baseline, and pilot one low-risk tool.
> We'd review failures and latency with the customer, then expand behind a feature flag. The customer owns business
> policy; we agree on support ownership, alerts, and a rollback to the existing assistant."

Example metrics: time to first response, tool-action error rate, blocked actions, evaluation pass rate, queue age,
and user-reported quality. Define each denominator, time window, and target with the customer.

## 8. Close clearly

> "My design preserves the assistant, gates tool actions, and separates operations from offline evaluation.
> The main trade-offs are safety-check latency and evaluation cost. First I'll validate the integration points,
> downstream retry behavior, and approved data boundaries in a small pilot."

## When you are stuck or challenged

* Pause: "Let me organize this into the request path and the failure path."
* Clarify: "Is the priority avoiding duplicate writes or always completing the action?"
* Acknowledge a correction: "You're right; that retry could duplicate a write. I'll add status reconciliation."
* If you lack a product detail: "I don't know its exact behavior; I'd verify the API contract before committing."
* Invite direction: "Would you prefer a deeper discussion of security or capacity?"
