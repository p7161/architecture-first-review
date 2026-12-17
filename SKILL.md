---
name: architecture-first-review
description: >-
  Use when asked to review code, a PR, a diff, or a proposed design, or give a second opinion
  on an implementation. Includes ordinary requests like "review this" or "сделай ревью". Trace the flow
  beyond the patch. Assess design, unnecessary work, scalability, and correctness, including
  relevant pre-existing problems. Respect explicit limits such as regressions only.
---

# Architecture-First Review

Start with two questions. **What must happen for this feature to work? What should be able to stay idle?**
A successful demonstration establishes the happy path. It leaves the cost of getting there open.

Review only unless the user also asked for edits. Respect the project's inspection, execution, and
verification boundaries. Answer in the user's language. Scale the depth to the change.

## Reconstruct the path

1. Recover the intended outcome and the behavior that must survive. Check the request, corrections,
   relevant contracts, and existing behavior. Treat the author's summary as claims to verify.
2. Identify the baseline and scope. For local work include staged, unstaged, and relevant new files.
   For a design without code, label assumptions. Never attribute old behavior to the patch without a comparison.
3. Follow a representative action from its trigger through state owners, scheduling, and actual work
   to the observable result. Inspect callers and consumers across the diff boundary. Look for an
   indirect path through a framework callback, shared store, timer, or queue.
4. Trace a **control case** in which a nearby action changes none of the relevant inputs.
   What still runs? Trace a second path that changes an input through a less obvious route.
   What would fail to update if that work disappeared? Stop expanding once the cause and affected
   consumers are established.

For example, scrolling a gallery can trigger a window callback that sorts messages in a stationary
feed. Redrawing the gallery is expected. Sorting messages needs a separate reason. A moving header
can supply one if it changes which rows count as visible.

## Challenge the design before the line edits

- **Ownership.** Who can decide the rule, who stores the authoritative value, and who repeats it?
  Follow a write, a late subscriber, and an update arriving out of order when applicable.
- **Cost.** Estimate trigger frequency × fan-out × work per consumer. Count rows visited, allocations,
  round trips, concurrent tasks, or retained bytes. Identify the earliest safe place to skip work.
  Deduplicating an emitted result can still leave all the computation intact.
- **Simpler alternative.** Given the same constraints, what could be removed? Compare keeping the
  current design, a local change, and a change to the owner or trigger when the evidence warrants it.
  Include the cost and failure mode of the proposed fix. Explain when the current design is reasonable.
- **Correctness.** Walk the likely failure path too. Look for data loss, broken access boundaries,
  duplicate effects, missing updates, cancellation, stale state, and regressions in adjacent behavior.
  Check equivalent implementations when the product promises parity.

Read the relevant guides when a signal appears. Use their counterexamples to challenge the finding.

- [UI events and per-frame work](references/ui-events.md) for observers, invalidation, layout, animation, and rendering.
- [Ownership and design](references/design.md) for coupling, responsibilities, state transitions, and pattern selection.
- [Cost and scale](references/cost-and-scale.md) for queries, caching, incremental work, memory, and bounded queues.
- [Asynchronous effects](references/async-effects.md) for retries, ordering, cancellation, durable state, and recovery.

Use a pattern name only when it clarifies a mechanism. A long file, an observer, or a loop alone is
weak evidence. Trace a concrete consequence. Keep unrelated debt outside the review.

## Deliver the review

Lead with the most consequential finding. Rank by harm, reachability, frequency, and reversibility.
Put credible data loss, security failures, or crashes first. A frequent structural cost can outrank a
rare cosmetic edge case. Keep confidence separate from severity.

For each material finding, give a concrete trigger, the causal path with file and line or symbol,
the consequence, and the smallest credible remedy. Name what the remedy must preserve. Group symptoms
that share a cause. Distinguish **introduced**, **amplified**, **pre-existing**, and **uncertain origin**.
Surface a serious existing issue on the affected path even when every changed line looks reasonable.
Respect narrower review formats, especially tools that accept only inline findings on changed lines.

Separate facts visible in source from runtime hypotheses. If timing or prevalence changes the decision,
name the measurement and comparison that would settle it. Report only checks actually performed.
End with a brief judgment on the design if useful. If there are no material issues, say so and identify
any meaningful gap in coverage. Omit filler and avoid a mandatory quota of findings.
