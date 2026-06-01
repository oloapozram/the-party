# the-party

A multi-agent orchestration starter kit for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Eight specialized subagent templates plus the discipline that makes them work together: **compose a team from the questions a task raises, not from a fixed recipe.**

The two ideas worth stealing here, even if you never use the templates:

1. **Recruitment-plan-first orchestration** — the architect's first output is always *who should work on this*, derived from the unknowns, before any design.
2. **The RECEIPT / INFERENCE protocol** — every root-cause claim is labeled as either literal evidence or reasoning, so a confident-sounding guess never gets mistaken for a verified fact.

## Why

A fixed "always spin up architect + dev + QA" pipeline is wrong most of the time — it over-staffs trivial work and under-staffs work with hidden research or deployment risk. And the failure mode that quietly costs the most is shipping a fix built on an *inferred* root cause that turns out to be wrong. These templates encode the habits that prevent both: size the team to the task, and never let inference masquerade as evidence.

## The roster

| Agent | Model | Role |
|-----------|--------|------|
| architect | opus | Designs solutions, breaks down work, **and recruits the team** |
| dev | sonnet | Implements features with surgical, scope-bounded edits |
| qa | sonnet | Runtime verification — runs things, doesn't just read diffs |
| reviewer | opus | Static code review — correctness, security, scope |
| researcher | sonnet | Gathers context, labels findings RECEIPT vs INFERENCE |
| devops | sonnet | Deploys, CI/CD, the 6-phase migration playbook |
| designer | sonnet | Interfaces, design systems, all-states UX |
| writer | sonnet | Docs in three layers (PM / dev / SRE) |

Each is a self-contained Markdown file with YAML frontmatter (`name`, `description`, `model`, `tools`, `memory`). Drop them in, edit freely.

## Core ideas

### 1. Recruitment-plan-first

The architect's **first deliverable on every dispatch** — before any design — is a recruitment plan:

1. **Questions raised** — what's unknown, risky, undesigned, untested, unshipped, uncommunicated?
2. **Recruits** — for each "yes", name a role. Each yes = one recruit.
3. **Order** — the dependency chain (e.g. researcher → architect → dev, reviewer in parallel).
4. **Coordination mode** — shared-state team, sequential pipeline, or parallel dispatch.

If the architect is the only recruit needed, it collapses to one line and proceeds. The plan **supersedes any default team recipe** — you compose from the questions, not from a lookup.

### 2. RECEIPT / INFERENCE evidence protocol

When investigating *why* something failed, every claim is labeled:

- **`[RECEIPT]`** — literal evidence quoted verbatim: SQL output, a decoded payload, a `file:line` code excerpt, a log line, a schema definition.
- **`[INFERENCE]`** — reasoning derived from receipts: "the error says X, therefore Y."

The rules that make it bite:
- **Any claim about a runtime value** (a variable's contents, a payload field, a column value at the moment of failure) requires a `[RECEIPT]` — the literal value, quoted. No inference allowed on runtime state.
- The **architect refuses to spec a fix** on an inference-only root cause and sends it back for receipts.
- The **reviewer blocks** a change justified by reasoning alone.

This exists because a fluent, well-cited report is easy to mistake for a rigorous one. The labels force the distinction into the open.

### 3. Two-pass QA

QA runs in two distinct modes — the dispatch must say which:

- **Pre-merge (symptom reproduction).** Reproduce the *exact* failure: decode the payload, query the failing state, read the code/data that crashed. Prove the proposed fix breaks *that specific chain*. "Tests pass" verifies the artifact, not the bug — this pass verifies the bug. Non-negotiable for any bug-fix PR.
- **Post-merge (deployment validation).** Confirm the deployed version matches, workers are fresh, and the symptom doesn't reproduce live.

The reviewer is engineering-quality review; it does **not** substitute for QA exercising the system.

### 4. Surgical edits

Every changed line must trace to the task. No drive-by refactors, no reformatting untouched code, no deleting pre-existing dead code the task didn't require. The reviewer requests changes on any edit that can't be traced to the stated task. dev and reviewer share a refactor checklist (map callers, side-effects, before/after surface, failure modes, migration path).

## Install

These are standard Claude Code subagents. Drop them where Claude Code looks for agents:

```bash
# User-level (available in every project)
mkdir -p ~/.claude/agents
cp agents/*.md ~/.claude/agents/

# OR project-level (scoped to one repo, checked into the repo)
mkdir -p .claude/agents
cp agents/*.md .claude/agents/
```

Restart Claude Code (or start a new session) so it picks up the new agents.

## Quick start

1. Copy the agents in (above).
2. Ask Claude Code to dispatch the **architect** first on any non-trivial task:

   > "Use the architect agent to plan this. I want the recruitment plan before any design."

3. The architect returns a recruitment plan (who, in what order, coordinated how) plus its spec.
4. Execute the plan — dispatch the named recruits in the named order. The architect names *pre-merge QA explicitly* for bug-fix work.
5. For bug fixes, hold the line on receipts: if the researcher's diagnosis is inference-only, send it back before anyone writes a fix.

See [`examples/fan-out-then-verify.md`](examples/fan-out-then-verify.md) for a generic orchestration workflow, and [`docs/`](docs/) for the migration playbook and layered-explanation framework as standalone references.

## Customizing

- **Models.** `opus` for the reasoning-heavy roles (architect, reviewer), `sonnet` for the rest. Adjust to your budget — these are just defaults.
- **Tools.** Each template declares a least-privilege `tools` list (the reviewer can't write files, etc.). Widen or narrow per your trust level.
- **Memory.** All templates use `memory: project` so per-project context persists. Switch to `memory: user` for cross-project agents.
- **Incident rationale.** A few non-negotiable rules carry a one-line "why this exists" — keep them; they're the cheapest way to stop a rule from being argued away in the moment.

## License

MIT — see [LICENSE](LICENSE).
