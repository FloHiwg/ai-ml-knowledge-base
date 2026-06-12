# Loop Engineering

**Related:** [[applications/agent-harness]] · [[applications/agentic-patterns]] · [[applications/claude-skills]] · [[evaluation/agent-evaluation-and-monitoring]]
**Sources:** [[summaries/Loop Engineering]] · [[summaries/Harness engineering leveraging Codex in an agent-first world  OpenAI]] · [[summaries/Building Multi-Agent Systems (Part 3) - by Shrivu Shankar]]

---

## Definition

Loop engineering is the design of recurring, goal-directed systems that prompt and coordinate agents on the operator's behalf. Instead of manually issuing each prompt, the engineer defines how work is discovered, assigned, isolated, verified, persisted, and escalated.

It sits one layer above [[applications/agent-harness]]:

| Layer | Primary concern |
|---|---|
| **Agent harness** | How one agent reasons, uses tools, manages context, and executes safely |
| **Loop engineering** | How agent runs recur, coordinate, share durable state, and converge on operational goals |

The loop is best understood as a feedback-control system: observe the environment, update state, select an action, execute it, verify the result, and either stop, continue, or escalate.

---

## Core Components

| Component | Responsibility |
|---|---|
| **Trigger** | Starts work on a schedule, event, or unmet goal |
| **Discovery/triage** | Converts observations such as CI failures or open issues into candidate work |
| **Isolation** | Uses worktrees or sandboxes to prevent concurrent workers from interfering |
| **Skills/context** | Supplies maintained project knowledge and procedures through progressive disclosure |
| **Workers** | Explore and implement changes |
| **Verifier** | Independently checks evidence against the success predicate |
| **Connectors** | Read and update external systems such as GitHub, Linear, CI, databases, or chat |
| **Durable state** | Records progress, attempts, decisions, ownership, and the next action |
| **Escalation** | Routes ambiguity, risk, or repeated failure to a human |

Durable state must live outside any one context window. Repository files and issue trackers are common choices because they are inspectable, versionable, and available to subsequent runs.

---

## Cadence Loops vs. Goal Loops

**Cadence loops** run periodically and are useful for discovery and maintenance: issue triage, CI summaries, regression hunting, documentation gardening, and dependency checks.

**Goal loops** continue until an explicit success predicate is satisfied. Good predicates are externally verifiable:

```text
all tests in test/auth pass
AND lint exits successfully
AND no high-severity security finding remains
```

The predicate should be evaluated independently of the implementing agent. Without this maker-checker separation, the system risks stopping on a persuasive claim rather than evidence.

---

## Parallel Execution

Parallel agents require both **workspace isolation** and **coordination**:

- Git worktrees or sandboxes prevent direct file collisions.
- A task ledger prevents duplicate ownership.
- Narrow scopes reduce merge conflicts.
- Verification and integration capacity determine the useful concurrency limit.

Mechanical isolation does not remove the orchestration tax. If agents produce changes faster than humans or automated gates can understand and integrate them, throughput becomes backlog rather than value.

---

## Skills and Connectors

[[applications/claude-skills|Skills]] preserve intent across runs: project conventions, build procedures, architectural constraints, and validation steps are written once and loaded when relevant. This prevents every iteration from reconstructing the repository's operating model.

Connectors let the loop act beyond the filesystem. They turn findings into operational outcomes such as opening a pull request, updating a ticket, checking deployment health, or notifying a channel. Because connectors create side effects, they require scoped permissions, audit logs, idempotency, and approval boundaries.

---

## Maker-Checker Pattern

A common decomposition is:

```text
Explorer -> Implementer -> Verifier -> Integrator
```

- **Explorer:** locates relevant code and constraints without changing state.
- **Implementer:** works in an isolated checkout.
- **Verifier:** tests the result against the specification and invariant checks.
- **Integrator:** opens or merges the change and updates durable state.

Roles do not require personas; they require distinct contexts, permissions, and success criteria. A separate verifier is most valuable when the loop is unattended or the change has a high blast radius.

---

## Reliability Requirements

Production loops need controls beyond the happy path:

- Bounded iterations, retries, concurrency, and token spend
- Idempotent actions so retries do not duplicate side effects
- Structured state transitions rather than ambiguous prose alone
- Evidence-based completion and context-efficient test output
- Timeouts, dead-letter queues, and human escalation
- Permission boundaries for writes, deployments, and external communication
- Observability for cost, latency, failure rate, and repeated behavior
- Reconciliation when repository state and external trackers disagree

The loop should fail closed on consequential actions and degrade to a reviewable draft when confidence or evidence is insufficient.

---

## Human Responsibility

Loop engineering changes the leverage point rather than removing the engineer. Human ownership remains necessary for:

- Choosing worthwhile goals and defining acceptable outcomes
- Encoding architectural and safety constraints
- Reviewing evidence and high-impact changes
- Controlling cost and concurrency
- Preventing comprehension debt as generated code accumulates
- Revising the loop when its assumptions become stale

Automation amplifies the quality of the system around it. A well-designed loop accelerates understood work; a poorly governed loop accelerates mistakes, drift, and loss of understanding.
