# Claude Skills

**Related:** [[applications/agent-harness]] · [[applications/loop-engineering]] · [[applications/agentic-patterns]] · [[inference/prompting-and-reasoning]]
**Sources:** [[summaries/Skill authoring best practices - Claude API Docs]] · [[summaries/Skill Issue Harness Engineering for Coding Agents  HumanLayer Blog]] · [[summaries/Loop Engineering]]

---

## What Are Claude Skills?

Claude Skills are filesystem-based instruction bundles for the Claude API. Each Skill consists of a `SKILL.md` file (plus optional sub-files) stored in a directory. At runtime:

1. **Metadata only pre-loaded** — the `name` and `description` from all Skills' YAML frontmatter are injected into the system prompt at startup
2. **SKILL.md read on demand** — loaded via bash Read when the Skill becomes relevant
3. **Sub-files read on demand** — reference files, scripts, and data remain on disk until Claude needs them; no context cost until accessed
4. **Scripts executed, not read** — utility scripts can be run via bash; only their output consumes tokens

This filesystem-based architecture is what enables progressive disclosure: Claude selectively loads exactly what each task requires.

---

## SKILL.md Structure

```yaml
---
name: processing-pdfs        # max 64 chars, lowercase + hyphens only
description: "Processes..."  # max 1024 chars; drives Skill discovery
---

# Skill body (keep under 500 lines)
```

### Naming

Prefer gerund form: `processing-pdfs`, `analyzing-spreadsheets`, `managing-databases`. Avoid vague names (`helper`, `utils`) and reserved words (`anthropic`, `claude`).

### Descriptions

The description is the discovery mechanism — Claude uses it to choose from 100+ available Skills. Always write in **third person** (the description is injected into the system prompt):

- Good: `"Processes Excel files and generates reports when a user needs to analyze spreadsheet data"`
- Avoid: `"I can help you process..."` or `"You can use this to..."`

Include both what the Skill does and the trigger contexts for when to use it.

---

## Degrees of Freedom

Match instruction specificity to task fragility:

| Level | Format | Use when |
|---|---|---|
| **High freedom** | Prose instructions | Multiple valid approaches; context-dependent decisions |
| **Medium freedom** | Pseudocode or parameterised scripts | A preferred pattern exists; some variation acceptable |
| **Low freedom** | Exact scripts, step sequences | Fragile operations; one safe path; consistency critical |

**Analogy:** narrow bridge with cliffs = low freedom (database migrations). Open field = high freedom (code reviews).

---

## Progressive Disclosure Patterns

SKILL.md is a table of contents. It points Claude to sub-files that are loaded only when needed.

### Structural Rules

- **One level deep** — all reference files must link directly from SKILL.md. Nested references (`SKILL.md → overview.md → details.md`) result in partial reads via `head -100` and incomplete information
- **500-line limit** — split content into separate files if SKILL.md approaches this
- **Table of contents** for reference files over 100 lines — ensures Claude can see scope during partial reads

### Common Patterns

| Pattern | Structure |
|---|---|
| High-level guide | `SKILL.md` → `FORMS.md`, `REFERENCE.md`, `EXAMPLES.md` |
| Domain split | `SKILL.md` → `reference/finance.md`, `reference/sales.md` |
| Conditional details | `SKILL.md` → `REDLINING.md` (linked, loaded only when needed) |

---

## Workflows and Feedback Loops

### Checklists for Complex Tasks

Provide sequential step checklists that Claude can tick off. Prevents step-skipping in multi-phase workflows.

### Validation Loops

**Run validator → fix errors → repeat** is the core pattern. Works with code (scripts) or documents (style guides, schemas). Make error messages specific so Claude can self-correct without human intervention.

### Plan-Validate-Execute (for destructive/batch operations)

1. Analyze input
2. Create a plan file (e.g., `changes.json`)
3. Validate the plan with a script
4. Execute
5. Verify

Use for: batch operations, destructive changes, complex validation, high-stakes operations.

---

## Writing Effective Instructions

- **Challenge every token:** "Does Claude already know this?" Only add what it genuinely lacks
- **Consistent terminology:** Pick one term and use it throughout; mixing synonyms degrades comprehension
- **No time-sensitive content:** Avoid version numbers or "current" states — isolate in an "old patterns" section if needed
- **No option explosion:** Commit to one approach; presenting multiple paths forces unnecessary decisions

---

## Utility Scripts

Pre-made scripts are preferred over asking Claude to generate code:
- More reliable; save tokens (only output in context, not source)
- Ensure consistency across invocations

Always specify execution intent:
- `"Run analyze_form.py to extract fields"` → **execute**
- `"See analyze_form.py for the extraction algorithm"` → **read as reference**

MCP tools require fully qualified names: `ServerName:tool_name` (e.g., `BigQuery:bigquery_schema`).

---

## Developing Skills Iteratively

### Claude A/B Pattern

| Instance | Role |
|---|---|
| **Claude A** | Expert helper — designs and refines Skill instructions |
| **Claude B** | Agent consumer — tests the Skill on real tasks |

**Creating a Skill:**
1. Complete a task with Claude A via normal prompting; notice what context you repeatedly provide
2. Ask Claude A to formalize it as a Skill
3. Review for conciseness: "Remove the explanation about X — Claude already knows that"
4. Test with Claude B on similar tasks; observe failures

**Iterating:**
1. Use Claude B on real tasks (not test scenarios)
2. Bring specific observations back to Claude A: "Claude B forgot to filter test accounts"
3. Claude A suggests fixes; apply and retest

### Evaluation-Driven Development

Build evaluations **before** writing extensive documentation:
1. Run Claude without the Skill; document specific failures
2. Create three evaluation scenarios targeting those gaps
3. Establish a baseline
4. Write minimal instructions to pass the evaluations
5. Iterate: eval → compare → refine

### Observing Navigation

Watch for signs the structure isn't working:
- **Unexpected exploration paths** — structure less intuitive than assumed
- **Missed file connections** — links need to be more explicit or prominent
- **Overreliance on one section** — that content should move into SKILL.md
- **Ignored files** — content is unnecessary or poorly signalled

---

## Runtime Environments

| Platform | Network | Package install |
|---|---|---|
| claude.ai | Available | npm, PyPI, GitHub |
| Claude API | None | No runtime install |

List required packages explicitly in SKILL.md; verify availability before shipping.

---

## Relationship to Other Concepts

- The **instruction budget** concept from [[applications/agent-harness]] applies directly: Skills are a key lever for progressive disclosure, loading instructions on demand rather than front-loading
- In [[applications/loop-engineering]], Skills are durable intent shared across recurring runs; they keep scheduled prompts small and prevent every cycle from re-deriving project conventions
- Skills complement **sub-agents as context firewalls** — both prevent instruction budget exhaustion
- The ETH Zurich finding that LLM-generated agentfiles hurt performance applies here: Skills should be written by hand, not auto-generated (see [[summaries/Skill Issue Harness Engineering for Coding Agents  HumanLayer Blog]])
