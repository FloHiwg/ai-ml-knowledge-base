# Skill authoring best practices - Claude API Docs

**Source:** [[raw/articles/Skill authoring best practices - Claude API Docs]]
**Author:** Anthropic (Claude API Documentation)
**Related:** [[summaries/Skill Issue Harness Engineering for Coding Agents  HumanLayer Blog]] · [[summaries/Harnessing AI Agents The Design and Evolution of Harness Engineering  Weng Jialin]]

---

## Core Idea

Claude API Skills are SKILL.md files loaded on demand from the filesystem, enabling progressive disclosure of instructions without upfront context cost. Good Skills are concise, appropriately constrained, and developed iteratively using a two-instance Claude A/B pattern. The central tension is between providing enough context for Claude to act correctly and not burning the instruction budget with unnecessary explanations.

---

## Core Principles

### Conciseness

The context window is a shared resource. Only metadata (name + description) from all Skills is pre-loaded at startup; the SKILL.md body is only read when relevant, and sub-files only when accessed. But once loaded, every token competes with conversation history.

**The key test for each piece of content:**
- Does Claude already know this?
- Does this paragraph justify its token cost?

Claude is assumed to be already smart — only add what it genuinely lacks.

### Degrees of Freedom

Match instruction specificity to task fragility:

| Level | Format | Use when |
|---|---|---|
| **High freedom** | Prose/text instructions | Multiple valid approaches, context-dependent decisions, heuristic guidance |
| **Medium freedom** | Pseudocode or parameterised scripts | A preferred pattern exists, some variation acceptable |
| **Low freedom** | Specific scripts, exact sequences | Operations are fragile, consistency is critical, one safe path exists |

**Analogy:** Narrow bridge with cliffs = low freedom (database migrations). Open field = high freedom (code reviews).

### Model-Specific Testing

Skill effectiveness depends on the underlying model. The same Skill may need more detail for Haiku and less for Opus.

| Model | Concern |
|---|---|
| Haiku (fast/economical) | Does the Skill provide enough guidance? |
| Sonnet (balanced) | Is it clear and efficient? |
| Opus (powerful reasoning) | Does it avoid over-explaining? |

---

## Skill Structure

### YAML Frontmatter

```yaml
---
name: processing-pdfs        # max 64 chars, lowercase + hyphens only, no XML tags, no "anthropic"/"claude"
description: "Processes..."  # max 1024 chars, non-empty, no XML tags
---
```

### Naming Conventions

- **Preferred:** gerund form — `processing-pdfs`, `analyzing-spreadsheets`, `managing-databases`
- **Acceptable:** noun phrases (`pdf-processing`) or action-oriented (`process-pdfs`)
- **Avoid:** vague names (`helper`, `utils`), overly generic (`documents`, `data`), reserved words

### Writing Effective Descriptions

The `description` field drives Skill discovery — Claude uses it to select from 100+ available Skills.

- **Always third person** — description is injected into the system prompt; inconsistent POV causes discovery failures
  - Good: "Processes Excel files and generates reports"
  - Avoid: "I can help you..." or "You can use this to..."
- **Specific and trigger-rich** — include both what it does and when to use it

---

## Progressive Disclosure Patterns

SKILL.md is a table of contents — it points Claude to sub-files loaded only when needed. Keep SKILL.md under **500 lines**; split content into separate files beyond that.

### Patterns

| Pattern | Structure | Use when |
|---|---|---|
| **High-level guide** | SKILL.md → FORMS.md, REFERENCE.md, EXAMPLES.md | General-purpose skill with multiple reference domains |
| **Domain split** | SKILL.md → reference/finance.md, reference/sales.md | Multiple distinct domains; prevents loading irrelevant context |
| **Conditional details** | SKILL.md → REDLINING.md (only for advanced users) | Core path vs. optional advanced features |

### Critical Rule: One Level Deep

All reference files must link directly from SKILL.md. Claude may use `head -100` previews for nested references — resulting in incomplete reads. Never chain: `SKILL.md → overview.md → details.md`.

### Long Reference Files

For files over 100 lines, include a table of contents at the top so Claude can see scope during a partial read.

---

## Workflows and Feedback Loops

### Workflows for Complex Tasks

Break operations into clear sequential steps with a checklist Claude can tick off:

```
1. Extract fields from the document
2. Validate against schema
3. Apply transformations
4. Write output
5. Verify result
```

Checklists prevent step-skipping in multi-phase operations.

### Feedback Loops

The **run validator → fix errors → repeat** pattern significantly improves output quality. Works for both code-based validation (scripts) and document-based validation (style guides, schemas). Make error messages specific and actionable so Claude can self-correct.

---

## Content Guidelines

- **Avoid time-sensitive information** — version numbers, "current" states — or isolate in an "old patterns" section
- **Consistent terminology** — pick one term and use it throughout; mixing "API endpoint"/"URL"/"route" or "field"/"box"/"element" degrades comprehension

---

## Evaluation and Iteration

### Evaluation-Driven Development

Build evaluations **before** extensive documentation:

1. Run Claude on representative tasks without a Skill — document specific failures
2. Create three evaluation scenarios testing those gaps
3. Establish a baseline (without Skill)
4. Write minimal instructions to pass evaluations
5. Iterate: run evals → compare vs. baseline → refine

### The Claude A/B Iteration Pattern

The most effective development loop uses two Claude instances:

| Instance | Role |
|---|---|
| **Claude A** | Expert helper — designs and refines the Skill instructions |
| **Claude B** | Agent consumer — tests the Skill on real tasks |

**Creating a Skill:**
1. Complete a task with Claude A via normal prompting — notice what context you repeatedly provide
2. Ask Claude A to formalize it: "Create a Skill that captures this pattern"
3. Review for conciseness: "Remove the explanation about X — Claude already knows that"
4. Improve information architecture: "Put the table schema in a separate reference file"
5. Test with Claude B on similar tasks; observe where it struggles

**Iterating on an existing Skill:**
- Observe Claude B on real tasks (not test scenarios)
- Bring specific observations back to Claude A: "Claude B forgot to filter test accounts on regional reports"
- Claude A suggests fixes (reorganize, stronger language, restructure workflow)
- Apply and retest with Claude B

### Observing Navigation Patterns

Watch for:
- **Unexpected exploration paths** — structure may not be as intuitive as assumed
- **Missed connections** — links need to be more explicit
- **Overreliance on one section** — that content should move to SKILL.md
- **Ignored files** — content is unnecessary or poorly signalled

---

## Anti-Patterns

- **Windows-style paths** — always use forward slashes (`scripts/helper.py`), even on Windows
- **Too many options** — don't present multiple approaches unless truly necessary; commit to one path

---

## Skills with Executable Code

### Solve, Don't Punt

Scripts should handle error conditions explicitly. Never leave error handling to Claude. Document all configuration parameters — "voodoo constants" (unexplained magic numbers) are a code smell.

### Utility Scripts

Pre-made scripts are preferred over asking Claude to generate code:
- More reliable than generated code
- Save tokens (no code in context, only output)
- Ensure consistency across invocations

Always specify intent: **"Run `analyze_form.py`"** (execute) vs. **"See `analyze_form.py` for the algorithm"** (read as reference).

### Plan-Validate-Execute Pattern

For batch or destructive operations:
1. Analyze input
2. Create a plan file (e.g., `changes.json`)
3. Validate the plan with a script before applying
4. Execute
5. Verify

Use when: batch operations, destructive changes, complex validation rules, high-stakes operations. Make validation error messages verbose and specific to enable self-correction.

### Runtime Environment

| Platform | Network | Package install |
|---|---|---|
| claude.ai | Available | npm, PyPI, GitHub |
| Claude API | None | No runtime install |

**How Skills are accessed at runtime:**
1. All Skill metadata (name + description) pre-loaded into system prompt at startup
2. SKILL.md read on demand via bash Read tool
3. Sub-files read on demand — no context cost until accessed
4. Scripts executed via bash — only output consumes tokens, not source code

### MCP Tool References

Always use fully qualified tool names: `ServerName:tool_name` (e.g., `BigQuery:bigquery_schema`). Without the server prefix, Claude may fail to locate the tool when multiple MCP servers are active.

---

## Key Takeaways

- Only metadata is pre-loaded; SKILL.md and sub-files are read on demand — but once loaded, every token competes for reasoning space
- Match degrees of freedom to task fragility: prose for open tasks, exact scripts for fragile ones
- All file references must be one level deep from SKILL.md — nested references get partial reads
- Build evaluations before documentation; iterate using the Claude A/B pattern
- Descriptions drive discovery — write in third person, be specific, include trigger contexts
- Scripts > generated code for deterministic operations; use plan-validate-execute for destructive ones
- SKILL.md body should stay under 500 lines
