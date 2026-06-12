# Loop Engineering

**Author:** Addy Osmani
**Published:** June 8, 2026
**Source:** https://addyo.substack.com/p/loop-engineering
**Subtitle:** From prompting agents to designing the systems that prompt them.

---

## Source Record

The article defines **loop engineering** as replacing repeated manual prompting with a system that discovers work, delegates it to coding agents, verifies the result, records state, and decides what to do next. A loop is a recursive goal: the operator defines a purpose or stopping condition and the system iterates until it is complete.

Osmani places loop engineering one layer above [[wiki/applications/agent-harness]]. Harness engineering designs the environment in which one agent operates; loop engineering composes harness capabilities into a recurring, stateful workflow that may schedule runs, launch parallel workers, involve external systems, and feed results into subsequent runs.

## The Five Building Blocks

1. **Automations:** scheduled discovery and triage that make the workflow recur without a person initiating each run.
2. **Worktrees:** isolated Git checkouts that prevent parallel agents from editing the same working directory.
3. **Skills:** reusable project knowledge, instructions, scripts, references, and assets loaded when relevant.
4. **Plugins and connectors:** integrations, commonly through MCP, that let the loop inspect and act in issue trackers, databases, CI, chat, and other systems.
5. **Sub-agents:** separate workers for exploration, implementation, and verification, especially to keep the maker distinct from the checker.

A sixth requirement is **external memory**. State must survive outside any one conversation in a repository file, issue tracker, or similar durable store. It records completed work, attempted approaches, pending items, and the next action.

## Automation and Goal-Driven Runs

Time-based automation is the loop's heartbeat. A scheduled task can inspect recent commits, CI failures, open issues, or quality signals and route actionable findings to a triage queue. Reusable skills keep scheduled prompts maintainable instead of embedding large instruction blocks in every automation.

The article distinguishes cadence-based loops from condition-based goals:

- A cadence loop reruns a prompt or command at an interval.
- A goal loop continues until a verifiable stopping condition is true.
- A separate evaluator should check completion so the agent doing the work is not solely responsible for grading it.

## Parallelism Through Worktrees

Multiple agents working in one checkout create mechanical conflicts. Git worktrees give each task or sub-agent a separate working directory and branch while sharing repository history. This removes file-level interference, but it does not remove the human orchestration and review bottleneck: useful parallelism remains bounded by the team's ability to inspect and integrate results.

## Skills, Plugins, and Connectors

Skills externalize intent that would otherwise be repeatedly reconstructed or guessed. Project conventions, build steps, historical constraints, and verification procedures can be written once and reused across runs. Without this durable context, every cycle starts cold.

The article separates the **skill** as an authoring format from the **plugin** as a distribution mechanism. Plugins can package skills and connectors for reuse across repositories or teams. Connectors extend a loop beyond the filesystem, enabling it to open pull requests, update tickets, inspect CI, query services, and notify people.

## Maker-Checker Separation

The article argues that the most useful structural pattern is separating implementation from verification. A second agent, potentially with different instructions or a different model, checks the first agent's work against the specification and tests. A common role split is:

1. Explorer
2. Implementer
3. Verifier

Independent verification is especially important for unattended loops because a completion claim is not proof. Sub-agents also increase token and tool costs, so they should be used where a second opinion has material value.

## Example Loop

A representative loop runs each morning:

1. An automation invokes a triage skill.
2. The skill reads recent CI failures, open issues, and commits.
3. Findings are written to a repository state file or issue board.
4. Actionable findings receive isolated worktrees.
5. One sub-agent drafts a fix.
6. Another reviews it against project skills and tests.
7. Connectors open the pull request, update the ticket, and report status.
8. Unresolved items enter a human triage queue.
9. The external state store lets the next run resume rather than rediscover everything.

## Limits and Risks

- **Verification remains a human responsibility.** Unattended execution can produce unattended mistakes.
- **Comprehension debt grows faster.** Engineers can lose understanding when loops generate code faster than they review it.
- **Cognitive surrender is a failure mode.** Automation can amplify judgment or become a substitute for it.
- **Token costs can vary widely.** Recurrence, parallel agents, and independent verification multiply model and tool usage.
- **The same loop can produce opposite outcomes.** Its value depends on whether the operator uses it to accelerate understood work or avoid understanding.

The leverage point moves from writing each prompt to designing purpose, state, permissions, verification, escalation, and stopping conditions. That makes loop design harder than prompt engineering, not automatically safer or easier.
