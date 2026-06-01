# Layered Explanations

A three-layer framework for explaining any technical concept, library, pattern, or system — in docs, design notes, status updates, or onboarding material. The writer agent uses it by default.

The point: **different readers need different depths, and they should be able to stop at the layer that matches their need** without skimming past content meant for someone else.

## The three layers

### Layer 1 — 30 seconds, PM-readable

What it is and why it matters, in plain language. No code. Passes the 5th-grader rule: if a non-engineer can't follow the structure, simplify it.

> Example: "This service caches the results of expensive reports so the dashboard loads instantly instead of recomputing every time. It saves the user a 10-second wait."

### Layer 2 — 5 minutes, with code

How it works at a working level. One small example. Enough context for a developer to start using it correctly.

> Example: shows the one function call to read from the cache, the cache key shape, and the one gotcha about TTL — nothing more.

### Layer 3 — deep dive

Trade-offs, gotchas, failure modes, performance characteristics, and when **not** to use it. This is where future-debuggers come.

> Example: cache stampede behavior under concurrent misses, the invalidation race, memory ceiling, and the case where bypassing the cache is correct.

## Reader contracts

The layers map to different reader needs:

| Reader | Needs |
|--------|-------|
| Product manager | L1 |
| Developer integrating it | L1 + L2 |
| SRE handling a 3am page | L1 + L3 (not L2 — they don't need the tutorial) |

Do not merge the layers. A reader who only needs L1 should not have to read L2 to find it. Mark each layer with a heading so readers can jump straight to theirs.

## When to skip a layer

- **Skip L3** when the concept is genuinely simple — a boolean flag, a single config value. There are no interesting failure modes to document.
- **Skip L2** when L1 is the whole story — e.g. a feature-flag toggle where "flip it on" is all there is.
- **Default is all three.** Skipping is the exception, taken deliberately, not the lazy default.
