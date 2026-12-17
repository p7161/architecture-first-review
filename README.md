# Architecture-First Review

A code review skill for Codex. It follows what a change sets in motion, including work outside the diff.

**A photo gallery opens over a chat. Why is the chat sorting messages every time the photos scroll?**

Imagine a patch that animates a new gallery. It looks right on a phone. An existing window callback
runs this code before each draw.

```kotlin
val visible = rows.filter { it.isExposed() }.sortedBy { it.top }
if (visible != lastVisible) {
    lastVisible = visible
    publish(visible)
}
```

A useful review would trace the new gesture to the existing callback.

> **Gallery scrolling repeatedly sorts an unchanged feed.** The equality check saves duplicate
> notifications after the scan and sort have already run. Schedule visibility work when rows,
> scroll position, or exposure boundaries change. Keep the moving header as a trigger even after
> scrolling stops. The extra work is visible in the code. Its effect on frame time needs a measurement.

The same questions apply to an importer that queues a million tasks behind eight workers, or a retry
that reserves stock twice. What triggers the work? Who owns the result? What should stay idle?
Which guarantee might a simpler implementation lose?

## Use it

This repository is one skill. Place the whole folder under `~/.codex/skills/architecture-first-review/`
or in the `skills` directory of your configured `CODEX_HOME`. For a project-only installation, use
`.agents/skills/architecture-first-review/` in that project. Keep [SKILL.md](SKILL.md) at the root of
the skill folder. A symlink to a local checkout lets you maintain one copy.

In a Codex session with the skill available, try one of these prompts.

> $architecture-first-review Review my local changes. Follow the busiest user action through the system. Separate regressions from older design issues.

> $architecture-first-review Сделай ревью этого PR. Что можно упростить и какие вычисления можно исключить целиком?

> $architecture-first-review Compare these two designs for a retry queue. Which failure cases can each recover from?

The reviewer answers in the language of the request. You can limit the scope, for example to
regressions introduced by a specific commit. Review alone leaves your files untouched.

## Inside the skill

| Guide | Example questions |
|---|---|
| [UI events and per-frame work](references/ui-events.md) | Does an unrelated redraw trigger data work? What still needs to track an animation? |
| [Ownership and design](references/design.md) | Which rule has two owners? Would sharing a calculation change old invoices? |
| [Cost and scale](references/cost-and-scale.md) | Does a concurrency limit also bound memory? Does the cache key cover every input? |
| [Asynchronous effects](references/async-effects.md) | What if the worker exits between committing a write and acknowledging delivery? |

The guides include trade-offs, counterexamples, and links to further reading. The skill itself
requires no scripts, external services, or extra dependencies.
