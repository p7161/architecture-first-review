# Asynchronous effects and recovery

Draw the timeline for one real operation. Mark when the caller can retry, when an effect becomes
durable, and what the next process or screen sees. At each gap, ask what survives cancellation,
replacement, a timeout, or a restart.

## An event with a required outcome

A checkout publishes `orderSubmitted` and immediately shows a confirmation. Find who actually creates
the order and what the UI promises. If the event describes an already accepted order, independent
analytics and email subscribers can be appropriate. If the screen requires a saved order ID, make
the request and its success or failure explicit. A durable queue can acknowledge acceptance while
fulfillment remains pending. Keep those states visible to callers.

Look for hidden ordering assumptions. If inventory must be reserved before a receipt is issued,
identify the code that enforces that sequence when handlers run concurrently. Introducing a global
event bus for a single caller can make this harder to follow. See [Fowler on event notification](https://martinfowler.com/articles/201701-event-driven.html).

## A retry crosses the commit boundary

```text
1. A worker decrements stock and commits.
2. The worker exits before acknowledging delivery.
3. The same reservation is delivered again.
```

Look for a stable operation ID, its scope, uniqueness enforcement under concurrent delivery, and
its lifetime. A fresh ID per attempt defeats deduplication. A payload hash alone can collapse two
intentional purchases. For effects in the same store, commit the unique reservation record and
stock change atomically. Check what happens on rollback and how a duplicate returns the original
result. A separate "done" flag before the write risks losing it. A flag written after the change
leaves a duplicate window.

For remote effects, trace what the downstream service accepts. A local transaction cannot guarantee
that a timed-out remote call ran exactly once. Consider a stable downstream idempotency key and
reconciliation after ambiguous outcomes. A durable outbox can retain work across a crash but can
still redeliver. Reuse an existing guarantee when the operation is already safe to repeat.
See [Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/).

## A stale result wins

A search for "ca" completes after a search for "cat". Cancelling the first request helps save work.
Follow any completion already queued before cancellation. Does it check the current request identity
and account **at the point of publication**, including errors and loading state? A generation counter
or structured lifetime may be enough. Comparing just the text fails for "ca" → "cat" → "ca" when
the underlying dataset changed.

Latest-wins behavior suits a replaceable preview. Ordered edits, messages, and writes need their own
delivery policy. Coalescing their display must preserve the underlying operations.

## The consumer disappears

A shared transfer has a full-screen viewer and an inline thumbnail. One closes. Trace whether that
cancels the other consumer's work, leaves a subscription behind, or delivers the old result into a
recycled view. Check the last subscriber leaving, reattachment to a completed transfer, and a switch
of account. A transfer owned by a single transient screen may legitimately die with it. An accepted
background upload has a different lifetime.

## An optimization removes a recovery path

A periodic refresh appears redundant after adding push notifications. Trace a write that happens
between the initial snapshot and subscription, and an event lost while disconnected. Find what detects
the gap and repairs state. A revisioned snapshot with replay, or a bounded refresh on reconnect, may
suffice. Keep bounded polling if the upstream source cannot signal changes reliably and freshness
requires it. Name the expected maximum staleness before recommending removal.
