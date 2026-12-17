# Ownership and design

Pick a plausible next change to a real requirement. Trace where the rule lives, which decisions
must change together, and which details the caller needs to know. Use these examples as probes.
A pattern earns its place through a specific change it simplifies or an invalid state it prevents.

## One change in many places

**[Shotgun Surgery](https://refactoring.guru/smells/shotgun-surgery).** A discount threshold changes.
The checkout, receipt, and export each implement their own eligibility check. Trace one order on the
boundary and compare rounding, dates, currency, and policy version. If all three answer the same
question, centralize that rule and have consumers use its result.

**Reason to keep separation.** A quote uses today's policy. A paid invoice records the amount actually
charged. Recalculating old invoices through a shared live pricing function would rewrite history.
Two platform implementations may also need a shared contract with independent native code.

## Many changes in one place

**[Divergent Change](https://refactoring.guru/smells/divergent-change) and
[Large Class](https://refactoring.guru/smells/large-class).** A preview view owns decoding, retry
timers, cache eviction, and gesture state. Changing eviction policy now changes view teardown.
Trace closing and reopening a preview during a download. If a disappearing view cancels a download
still used by another, let the shared loader own the transfer and each view own its subscription.

**Reason to keep it together.** A long layout routine that computes all sibling positions from one
geometry snapshot may have one responsibility. Splitting it across callbacks can mix old and new sizes.

## One component reaches through another

**[Feature Envy](https://refactoring.guru/smells/feature-envy).** A toolbar reads draft items,
counts pending uploads, filters failed entries, and infers whether send is allowed. Check keyboard
shortcuts and background submission too. Put the authoritative eligibility rule with the draft.
Each control can still choose how to explain a refusal. A read-only adapter that only formats a label
can stay at the presentation boundary.

**[Inappropriate Intimacy](https://refactoring.guru/smells/inappropriate-intimacy).** A panel reaches
through its parent to mutate a list's private scroll flags. The list reads the panel's gesture state
to undo them. Trace who restores the flags after cancellation. A [Mediator](https://refactoring.guru/design-patterns/mediator)
can arbitrate the shared gesture and expose its result to both. Keep local list behavior in the list.
A direct callback is enough when there is one clear owner and one consumer.

## Choose a mechanism by the decision it makes easier

| Evidence | Candidate | What could make it excessive? |
|---|---|---|
| An upload can be both cancelled and committed. A late completion changes a newer attempt. | Enumerate allowed transitions and attempt identity. Consider [State](https://refactoring.guru/design-patterns/state) if behavior differs substantially across states. | A tagged value and one transition function may express all cases. Independent facts such as offline and selected can coexist. |
| Each new shipping provider adds parallel branches to quoting and label creation. | A [Strategy](https://refactoring.guru/design-patterns/strategy) can isolate each algorithm behind the same contract. | Different constants alone can fit a table. Check whether providers genuinely share the same guarantees. |
| Queueing, undo, or retry must preserve what the user intended when they tapped. | A [Command](https://refactoring.guru/design-patterns/command) can capture operation identity and immutable input. | A synchronous button with one handler may only need a function. Replaying a command still needs safe effects. |
| Multiple callers must open storage, check a version, migrate, and register cleanup in a specific order. | A [Facade](https://refactoring.guru/design-patterns/facade) can own the sequence and report failures. | A wrapper forwarding each individual call leaves the ordering problem intact. |
| An interface, registry, and factory serve one fixed implementation. | Look for [Speculative Generality](https://refactoring.guru/smells/speculative-generality). Ask which concrete caller needs each extension point. | A public plugin boundary or a real platform adapter can justify an interface even with one implementation in the tree. |

## Challenge the explanation

A useful design finding predicts an observable failure or a recurring maintenance cost. For example,
"the editor is 2,000 lines" says little. "Both the keyboard shortcut and the toolbar implement save
eligibility, and only the toolbar checks an in-progress migration" gives the owner, the divergent
decision, and the path that bypasses it. Verify the final write path before claiming data loss.
