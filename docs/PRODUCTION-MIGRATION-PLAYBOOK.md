# Production Migration Playbook

A six-phase structure for any production migration: a new system replacing an old one, a schema cutover, a vendor switch, a route deprecation, or a data backfill. The devops agent follows this proactively — before cutover begins, not improvised when something breaks.

Do not skip phases. Each one produces an artifact you can point at later.

## 1. Pre-migration verification

Establish the baseline. What is currently working, against what version, with what data shape?

- Snapshot or back up anything irreversible.
- Document the rollback baseline as **literal queries / commands** that prove "we were here" — row counts, checksums, a `mysqldump` to a file, a tagged commit. A baseline you can't re-run is not a baseline.

## 2. Rollout strategy

Pick one and name it: feature flag, canary slice, dual writes, or big-bang cutover. Justify why it fits the blast radius.

> Bigger blast radius requires more progressive rollout. A big-bang cutover is only acceptable when the change is trivially reversible and the affected surface is small.

## 3. Mid-flight validation

Decide *before* you start what you will check during rollout to confirm it is working. Not just "no errors" — specific assertions:

- Row counts match between old and new.
- Latency stays within a stated bound.
- A business invariant holds (e.g. balances reconcile, totals agree).
- No spike in failed jobs / dead-letter queue.

Write the checks as runnable commands. If you can't express "it's working" as an assertion, you don't yet know what success looks like.

## 4. Rollback plan

- **Trigger.** A named symptom or threshold that calls the rollback — not a vibe.
- **Authority.** Who is allowed to make the call.
- **Commands.** The literal steps to execute the rollback.

> Untested rollbacks are theater. The rollback path gets a smoke test **before** the forward path runs. If you've never run the rollback, you don't have one.

## 5. Communication

One message per audience, not the same memo to everyone:

- **Operators / on-call** — what to watch, what the rollback trigger is.
- **Downstream consumers** — what changes for them and when.
- **Stakeholders** — outcome and timing, not mechanics.

Send the relevant message before, during, and after as appropriate to each audience.

## 6. Catastrophic failure mode

Name the worst plausible outcome and the response.

> If "permanent data loss" or "irreversible data corruption" is on the table, the design is wrong — go back to phase 2 and pick a more progressive rollout (dual writes, shadow reads, a reversible cutover).

## Why six phases

Most botched migrations skip a phase and only discover which one after the incident. The cost of writing all six down up front is minutes; the cost of discovering the missing rollback plan at 2am is an outage. The playbook trades a small fixed cost for a large variable one.
