# Example workflow: fan-out, then verify

A generic orchestration pattern for work with many **independent, read-only** sub-questions — e.g. "audit all 40 API endpoints for missing auth checks", "find every component that imports the deprecated util", "review each migration file for a missing rollback".

The shape: **fan out discovery across parallel agents, then converge verification in one place.**

## The principle

Per-agent cost is roughly neutral, but the **count** of agents is the lever. Two anti-patterns to avoid:

1. **One agent per finding.** If discovery surfaces 50 findings, do *not* spawn 50 verifier agents. The orchestrator already holds the context to verify objective claims cheaply — absorb that work instead of fanning it out.
2. **Fanning out verification at all when it's objective.** "Does this string appear in this file" is an objective check the orchestrator can batch. Reserve fan-out for *discovery* (open-ended search across disjoint areas), not for *verification* (confirming a specific claim).

Rule of thumb: **fan out discovery, converge verification.**

## The pattern

```
                    ┌─────────────────┐
                    │   orchestrator   │   1. split the space into N disjoint slices
                    └────────┬─────────┘
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
        ┌──────────┐  ┌──────────┐  ┌──────────┐
        │researcher│  │researcher│  │researcher│   2. fan out: one per slice,
        │  slice 1 │  │  slice 2 │  │  slice 3 │      read-only, parallel
        └────┬─────┘  └────┬─────┘  └────┬─────┘
             └─────────────┼─────────────┘
                           ▼
                    ┌─────────────────┐
                    │   orchestrator   │   3. converge: dedupe, verify objective
                    │  (verify + gate) │      claims in-context, escalate the rest
                    └─────────────────┘
```

## Worked sketch

Task: *"Find every place in the codebase that still calls the old `auth_v1` token validator, so we can plan its removal."*

**Step 1 — orchestrator splits the space.** The repo has four top-level source areas. Slice by area so the searches don't overlap:
- slice 1: `services/`
- slice 2: `workers/`
- slice 3: `web/`
- slice 4: `scripts/` + `migrations/`

**Step 2 — fan out four researchers in parallel.** Each gets a read-only brief:

> Search your assigned directory for any call to `auth_v1` token validation. Report each as `file:line` with the surrounding call. Label each hit `[RECEIPT]` (you quoted the literal line) — no inferred "probably uses it" hits. If you find zero, say so explicitly.

**Step 3 — orchestrator converges.** Collect the four reports, dedupe, and *verify the objective claims directly* — the orchestrator re-greps the union of reported paths in one pass rather than spawning a verifier per hit. Anything ambiguous (a dynamic dispatch, a string-built call) gets escalated to the architect to decide whether it counts.

**Step 4 — hand to the architect** for the removal plan (recruitment-plan-first): the architect decides whether removal needs a dev + pre-merge QA, or whether it's a mechanical delete that only needs a reviewer.

## When NOT to use this

- **Sequential dependencies.** If slice 2 needs slice 1's output, you don't have independent work — run it as a pipeline, not a fan-out.
- **Few items.** Under a handful of slices, the orchestrator just does it directly. Fan-out has coordination overhead; it pays off at scale, not for three files.
- **The work mutates shared state.** Fan-out is for read-only discovery. Concurrent writers to the same files/DB/branch is how you get conflicts — serialize writes.

## Pseudocode

This is illustrative orchestration logic, not a runnable program — adapt it to your dispatch mechanism.

```python
def fan_out_then_verify(task, slices):
    # 1. fan out read-only discovery, one agent per disjoint slice
    reports = dispatch_parallel(
        agent="researcher",
        briefs=[discovery_brief(task, s) for s in slices],
    )

    # 2. converge: dedupe + verify objective claims in-context (no per-finding agents)
    hits = dedupe(flatten(r.hits for r in reports))
    receipts = [h for h in hits if h.label == "RECEIPT"]
    ambiguous = [h for h in hits if h.label != "RECEIPT"]

    verified = orchestrator_recheck(receipts)   # one batched pass, not N agents
    escalated = architect_decide(ambiguous)      # judgment calls only

    # 3. hand the verified set to the architect for the plan
    return architect_plan(task, verified + escalated)
```
