# Loop Engineering

**Source:** [[raw/articles/Loop Engineering]]
**Author:** Addy Osmani
**Related:** [[summaries/Skill Issue Harness Engineering for Coding Agents  HumanLayer Blog]] · [[summaries/Harness engineering leveraging Codex in an agent-first world  OpenAI]] · [[summaries/Building Multi-Agent Systems (Part 3) - by Shrivu Shankar]]

---

## Core Idea

Loop engineering moves the human from repeatedly prompting a coding agent to designing a persistent system that discovers work, delegates it, verifies outcomes, records state, and selects the next action. It sits above [[wiki/applications/agent-harness]]: a harness supports one agent run, while a loop composes harness capabilities into a recurring, goal-directed workflow.

---

## The Loop Architecture

The article identifies five operational components plus durable memory:

| Component | Function | Failure it addresses |
|---|---|---|
| **Automations** | Trigger scheduled discovery, triage, or maintenance | Dependence on a human to initiate every run |
| **Worktrees** | Give parallel agents isolated branches and working directories | File collisions and cross-task interference |
| **Skills** | Store reusable project instructions, scripts, and references | Repeated prompting and guessed project intent |
| **Plugins/connectors** | Connect agents to issue trackers, CI, databases, chat, and other systems | Workflows limited to the local filesystem |
| **Sub-agents** | Separate exploration, implementation, and verification | Self-review bias and overloaded contexts |
| **External memory** | Persist progress, attempts, decisions, and pending work | Conversation state disappearing between runs |

The external state store is the workflow's spine. It may be a Markdown file, issue board, or another durable system, but it must live outside a single model context so future runs can resume rather than rediscover.

---

## Cadence and Stopping Conditions

Two loop types are complementary:

- **Cadence-based:** run a task periodically, such as daily issue triage or CI failure analysis.
- **Goal-based:** continue across turns until an explicit, verifiable condition holds, such as a named test suite passing and lint being clean.

Goal loops require a success predicate, not merely a task description. A separate evaluator should judge completion so the model that produced the work is not its only grader. This applies the maker-checker split to the stop condition itself.

---

## Parallelism and Isolation

Git worktrees provide mechanical isolation for concurrent agents. Each worker receives its own checkout and branch while sharing repository history. This prevents agents from overwriting each other's files, but does not eliminate the **orchestration tax**: review bandwidth, merge conflicts, architectural consistency, and human comprehension still bound useful parallelism.

---

## Skills as Durable Intent

Skills make project knowledge reusable across loop iterations. They can encode conventions, build commands, verification steps, historical constraints, and scripts that an agent would otherwise infer from scratch. This turns repeated prompting into maintained infrastructure and supports progressive disclosure, linking loop engineering to [[wiki/applications/claude-skills]] and context-efficient harness design.

A skill is the instruction format; a plugin is a distribution unit that can bundle skills and connectors for installation across repositories or teams.

---

## Connecting the Loop to Work Systems

MCP-based connectors let a loop observe and act in its real operating environment. This changes the output from a suggested fix into a workflow that can open a pull request, link an issue, inspect CI, update status, and notify a channel. Because integrations introduce side effects, loop design must include permissions, escalation paths, and auditability, not only capability.

---

## Maker-Checker Separation

A robust loop separates the agent that creates a change from the agent that evaluates it. A typical decomposition is:

1. Explorer maps the problem and relevant code.
2. Implementer makes the change in an isolated worktree.
3. Verifier checks the result against the specification, tests, and project rules.

Independent verification is essential for unattended operation, though it increases token and tool costs. It should be allocated where the risk or value justifies a second model run.

---

## Representative Workflow

```text
scheduled trigger
  -> triage skill reads CI, issues, and recent commits
  -> durable state records findings
  -> isolated worktree per actionable item
  -> implementer sub-agent drafts change
  -> verifier sub-agent checks spec and tests
  -> connectors open PR and update ticket
  -> unresolved cases enter human triage
  -> next run resumes from durable state
```

This is a feedback-control system rather than a prompt chain: observations update state, state selects actions, verification determines whether to continue, and escalation handles cases outside the loop's competence.

---

## Human Limits and Failure Modes

| Risk | Why loops amplify it | Mitigation |
|---|---|---|
| **Unverified errors** | Mistakes can recur unattended | Independent checks, executable tests, human approval for consequential changes |
| **Comprehension debt** | Code arrives faster than engineers can understand it | Review generated changes and maintain architectural documentation |
| **Cognitive surrender** | Smooth automation encourages accepting outputs without judgment | Preserve explicit human ownership and escalation points |
| **Runaway cost** | Scheduling and parallel sub-agents multiply usage | Budgets, bounded retries, useful-work filters, cost monitoring |
| **State drift** | External memory can become stale or contradictory | Structured state, idempotent updates, reconciliation |
| **Review bottleneck** | Worktree parallelism outpaces integration capacity | Limit concurrency to available review bandwidth |

---

## Key Takeaways

- Loop engineering is orchestration above the agent harness, not a replacement for harness engineering.
- The minimal architecture is automation, isolation, reusable knowledge, external integrations, role-separated agents, and durable state.
- Verifiable stopping conditions are more important than elaborate prompts.
- The maker and checker should be separate, especially when the loop runs unattended.
- Worktrees solve file collisions, not review capacity or architectural coordination.
- Loops multiply both leverage and failure: token cost, comprehension debt, and unattended mistakes require explicit controls.
- Human responsibility shifts toward purpose, constraints, verification, escalation, and system stewardship.
