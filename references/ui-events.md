# UI events and per-frame work

A bottom sheet expands over a feed. The feed keeps its size and scroll offset during expansion.
The product counts a row as read only while it is actually exposed. When the sheet first opens at
keyboard height the feed really does resize. Review those two motions separately.

## Choose the event that explains the work

An [Observer](https://refactoring.guru/design-patterns/observer) can still subscribe too broadly.
A window's [Android pre-draw callback](https://developer.android.com/reference/android/view/ViewTreeObserver.OnPreDrawListener)
tells you that the view tree is about to draw. It says nothing about which feed inputs changed.

```text
onWindowPreDraw()
    rows = collectAndSortExposedRows()
    if rows != lastSent
        publishVisibility(rows)
    selectBodiesToPrefetch()
    placePinnedDate()
```

Scroll inside a fully expanded gallery while the feed is idle. Trace who invokes each function
and whether an early return precedes the expensive part. Check for a second entry point such as
a scroll delegate or a pending task. One emitted event can hide hundreds of local calculations.

Write down the dependencies before changing subscriptions. A possible contract for this example follows.

| Input that changed | Work that can change the result | Work to question |
|---|---|---|
| Gallery scroll offset only | Gallery tiles, its own prefetch window | Feed visibility, message prefetch, date |
| Sheet opacity only | Compositing the dim layer | Measuring either list |
| Sheet edge over stationary rows | Exposure and hit testing | Message layout and body selection based on the unchanged viewport |
| Keyboard changes viewport height | Anchors, row bounds, exposure, possibly prefetch | Rebuilding the message index |
| Header shrinks after feed scrolling stops | Pinned date and upper exposure boundary | Loading the same bodies again |
| Data arrives under a fully covering sheet | Apply the update, keep the correct scroll anchor | Scanning rows for read receipts while fully covered |

Confirm the product's definition of exposure. If it permits pausing receipts during motion, clear
the reported visible set once on entry, then recompute from settled geometry on completion or
cancellation. If partial exposure counts immediately, update as relevant boundaries cross rows.
Holding a finger still halfway can matter. Check simultaneous changes to an ancestor's translation
and the sheet's local bounds in one coordinate system.

## Invalidate only the derived result that went stale

A [Dirty Flag](https://github.com/munificent/game-programming-patterns/blob/master/book/dirty-flag.markdown)
records that a derived value needs work. Coalescing combines compatible requests before the next
update. A small screen can use its existing scheduler. For example, UIKit already batches
[layout requests](https://developer.apple.com/documentation/uikit/uiview/setNeedsLayout%28%29).

```text
onSheetEdgeChanged()
    markPending(exposure)

onHeaderBottomChanged()
    markPending(exposure, date)

onViewportChanged()
    markPending(layout, exposure, prefetch, date)

markPending(kinds...)
    pending.addAll(kinds)
    if scheduled
        return
    scheduled = true
    beforeNextDraw(flush)

flush()
    scheduled = false
    work = takeAndClear(pending)
    if layout in work
        resolveLayout()
    if exposure in work
        updateExposure()
    if prefetch in work
        updatePrefetch()
    if date in work
        updateDate()
```

This sketch assumes serialized callbacks and synchronous layout. If a framework delays layout,
retain dependent work until the final bounds are available. Clear pending work before calling
consumers so a reentrant update survives. Check that the scheduler actually requests a frame
when the window is idle and that a detached view cannot leave a permanent scheduled flag.

- A late subscriber needs current state. Reopen or reattach after the last event and trace the first frame.
- A running animation can require real per-frame work. Identify who requests the next frame and who
  stops it, including interruption, reduced motion, and the final frame. A cheap pre-draw guard can be enough.
- Merge replaceable state such as current bounds. Preserve individually meaningful events such as
  two independent sends. Check whether a change of state was observed even if its final value repeats.
- Drawing, input, and accessibility have different lifetimes. During dismissal, the model may already
  say "closed" while a button is still covered. Trace a second tap and accessibility activation.

## Other ways the same cost hides

**Thumbnail grid.** A height change builds the same list of URIs and checks every cached image.
Compare the requested range before materializing the list. Include pixel dimensions, content version,
and collection identity in the decision. Replacing a photo at the same index must still refresh it.
A cache hit avoids decoding but may leave a full scan. See [optimizing Android views](https://developer.android.com/develop/ui/views/layout/custom-views/optimizing-view).

**React.** A component stores filtered rows in state and refreshes them in an effect after every change.
Trace the render with the old rows and the second render with new rows. Derive a cheap result directly.
Consider memoizing costly derivation with stable inputs. Preserve effects that synchronize with external
systems. See [React on derived state](https://react.dev/learn/you-might-not-need-an-effect).

## A finding worth reporting

> **Scrolling photos repeatedly sorts stationary messages.** In this example the existing pre-draw
> listener collects and sorts rows before comparing IDs. The new gallery exposes this path during
> unrelated scrolling. Track exposure changes separately and leave prefetch tied to the feed viewport
> and data. Keep header motion as a visibility trigger. Compare call counts during gallery-only
> scrolling and a header resize. Frame-time impact remains unmeasured.

This describes an existing cause and a new trigger. If the callback is already gated before collection,
or the rows actually move with the sheet, revisit the finding.
