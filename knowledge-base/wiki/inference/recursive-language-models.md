# Recursive Language Models

**Related:** [[inference/prompting-and-reasoning]] · [[applications/agentic-patterns]] · [[concepts/scaling-and-the-bitter-lesson]] · [[training/reasoning-models]]
**Sources:** [[summaries/Recursive Language Models]]

---

## Definition

A **Recursive Language Model (RLM)** is an inference-time scaffold around a base LLM that treats the user prompt as part of an external environment rather than feeding it directly into the neural network. The prompt is stored as a variable in a persistent REPL. The model writes code to peek, decompose, and recursively invoke itself over snippets of that variable, enabling unbounded input length, unbounded output length, and unbounded semantic work (Ω(|P|) or Ω(|P|²)).

---

## Core Mechanism

```
┌─────────────────────────────────────┐
│  User Prompt P (arbitrary length)   │
└──────────────┬──────────────────────┘
               │ stored as variable
               ▼
┌─────────────────────────────────────┐
│  REPL Environment E                 │
│  - context variable = P             │
│  - llm_query(prompt) function       │
│  - rlm_query(context, query) fn     │
│  - variables persist across turns   │
└──────────────┬──────────────────────┘
               │ root LM sees only metadata
               ▼
┌─────────────────────────────────────┐
│  Root LLM M (context window K)      │
│  Generates code → REPL executes     │
│  stdout/variables → metadata → next │
│  turn; Final variable → return      │
└─────────────────────────────────────┘
```

Key insight: only constant-size metadata about the REPL state (lengths, short prefixes) is appended to the root LM's history per turn. Arbitrary numbers of sub-LLM calls can be launched programmatically inside loops.

---

## Three Design Choices vs. Standard Scaffolds

RLMs solve three limitations of typical agent scaffolds (CodeAct, Claude Code, OpenCode):

| Design choice | What standard scaffolds do | What RLMs do |
|---|---|---|
| **Prompt placement** | Load P into model context window → inherits length limits | Symbolic handle to P in REPL; root never sees full prompt |
| **Output generation** | Autoregressive `Finish` action → bounded by K | Build final answer in REPL variables; unbounded output |
| **Recursion** | Verbalized sub-LLM calls as text → bounded by output length | Programmatic `llm_query()` in REPL code → Ω(\|P\|) or Ω(\|P\|²) calls inside loops |

---

## Key Capabilities

### Long-context scaling
RLMs process inputs **>10M tokens** — two orders of magnitude beyond base model context windows. On S-NIAH, OOLONG (linear), and OOLONG-Pairs (quadratic), RLM(GPT-5) maintains strong performance where base GPT-5 degrades catastrophically.

### Dense-access tasks
Tasks requiring semantic transformation over nearly every line (OOLONG) or every pair of lines (OOLONG-Pairs) are impossible with compaction/summarization. RLMs solve OOLONG-Pairs at **58.0% F1** (GPT-5 base: ≤0.1%).

### Long reasoning
On LongCoT-mini (compositional problems with interdependent sub-problems), RLM(GPT-5.2, depth=1) reaches **65.6%** with decomposition hints (base: 38.7%). The RLM generates a problem DAG, solves nodes via parallel `llm_batch` sub-calls, and assembles the answer by dict lookup.

---

## Practical Usage Patterns

RLMs are useful when the bottleneck is not "the model cannot think" but "the model cannot inspect enough material, in enough combinations, without losing detail." The practical move is to give the model a **handle** to the full input plus tools for slice access, sub-calls, and persistent intermediate state.

### Example 1: Long-document analysis

Instead of pasting a 500-page paper, contract, or transcript into the prompt, store it in `context` and ask the root model to inspect chunks:

```python
context = load_text("long_document.md")

sections = split_by_heading(context)
section_notes = {}

for title, text in sections.items():
    section_notes[title] = llm_query(f"""
    Extract the claims, definitions, evidence, and unresolved questions.

    Section: {title}
    Text:
    {text}
    """)

Final = llm_query(f"""
Synthesize the document from these section notes.
Preserve disagreements, caveats, and exact terminology.

Notes:
{section_notes}
""")
```

This works better than one-shot summarization when the final answer needs details from many distant sections.

### Example 2: Codebase review

For a codebase question, the root model can first filter files, then deeply inspect only relevant files:

```python
question = "Where is authentication handled, and what security risks exist?"
files = list_repo_files()

candidates = []
for path in files:
    preview = read_file(path, max_chars=12000)
    relevance = llm_query(f"""
    Is this file relevant to authentication? Return YES/NO and why.

    File: {path}
    Content:
    {preview}
    """)
    if relevance.startswith("YES"):
        candidates.append((path, relevance))

reviews = {}
for path, reason in candidates:
    reviews[path] = llm_query(f"""
    Review this file for authentication behavior and security risks.

    User question: {question}
    Selection reason: {reason}
    Full file:
    {read_file(path)}
    """)

Final = llm_query(f"""
Answer the user question using these file reviews.
Group risks by severity and cite file paths.

Reviews:
{reviews}
""")
```

The RLM pattern separates **search**, **local analysis**, and **global synthesis**, which makes the workflow more robust than asking one model call to reason over every file at once.

### Example 3: Dense consistency checks

RLMs become especially valuable when every item must be compared against many other items, such as checking duplicated claims across a knowledge base:

```python
pages = load_wiki_pages()
claims_by_page = {
    page: llm_query(f"Extract atomic claims from this page:\n\n{text}")
    for page, text in pages.items()
}

conflicts = []
for page_a, claims_a in claims_by_page.items():
    for page_b, claims_b in claims_by_page.items():
        if page_a >= page_b:
            continue
        result = llm_query(f"""
        Compare these claims for contradictions, stale facts, or mismatched definitions.

        {page_a}:
        {claims_a}

        {page_b}:
        {claims_b}
        """)
        if "NO_CONFLICTS" not in result:
            conflicts.append((page_a, page_b, result))

Final = conflicts
```

This is the kind of O(|P|²) semantic work that ordinary long-context prompting cannot express cleanly: the model is not merely reading more tokens, it is orchestrating many structured comparisons.

### Minimal scaffold template

In practice, an RLM-style system needs four ingredients:

| Ingredient | Purpose |
|---|---|
| `context` | Full user input stored outside the model context |
| `peek` / `read` functions | Controlled access to slices, files, sections, or records |
| `llm_query` / `rlm_query` | Programmatic sub-calls for local analysis or recursive decomposition |
| persistent variables | Intermediate notes, indexes, candidate lists, proofs, and final answer state |

The root prompt should emphasize process over answer generation:

```text
The full input is stored in `context`. Do not ask to see it all at once.
Write code to inspect relevant slices, call `llm_query` on bounded snippets,
store intermediate results in variables, and set `Final` when the answer is ready.
Prefer structured passes: index -> filter -> analyze -> synthesize -> verify.
```

Use an RLM when:
- The input is too large for direct context.
- The answer depends on details spread across many places.
- The task requires repeated local judgments, pairwise comparisons, or verification loops.
- Losing detail through summarization would change the answer.

Avoid an RLM when a single retrieval query, a short prompt, or a direct deterministic script is enough. The scaffold adds overhead, so it should buy either scale, fidelity, or structured reasoning.

---

## Training Native RLMs

The paper demonstrates that small models can be quickly trained to act as RLMs:

- **RLM-Qwen3-8B:** Distilled from 1,000 filtered RLM(Qwen3-Coder-480B-A35B) trajectories on LongBenchPro (unrelated domain)
- **Training focus:** Root model's ability to interact with REPL and discern when sub-calls are useful (leaf sub-calls are general-purpose reasoning)
- **Result:** +28.3% median across tasks; >3× faster/cheaper trajectories
- **Length generalization:** Training on 64k sequences with RLVR generalizes to 1M-token splits (MRCRv2)

The authors hypothesize that RLM trajectories are a form of **reasoning** (like CoT), trainable by bootstrapping existing models, and that training native RLMs could become a new axis of scale for next-generation LM systems.

---

## Cost Characteristics

- **Median cost:** Cheaper than base model
- **Average cost:** Comparable or slightly higher due to outlier trajectories with long sub-call chains
- **Scaling:** Cost scales log-linearly with input size for sparse-access tasks; scales with semantic complexity for dense tasks (linearly for OOLONG, quadratically for OOLONG-Pairs)
- **Compared to compaction:** RLM(GPT-5, depth=1) on BrowseComp-Plus costs $0.99 vs. $1.50–$2.75 for base model at 6–11M tokens

---

## Limitations

- **Syntax errors propagate:** Qwen3-Coder makes more syntax errors than GPT-5; these propagate to sub-calls at higher recursion depths
- **Non-optimal choices in trajectories:** Even correct trajectories often contain suboptimal decomposition patterns or redundant verification loops
- **Slow without async:** All sub-calls implemented as blocking/sequential; runtimes can be high without async implementation
- **FINAL() tag brittleness:** Distinguishing final answers from intermediate steps via `FINAL()` / `FINAL_VAR()` tags is error-prone for untrained models
- **Safety unexplored:** Guardrails, cost explosions from runaway sub-calls, and sandboxing remain underexplored

---

## Relationship to Other Paradigms

### vs. Sub-agent delegation (Anthropic, Sentient AI, ReDel)
Sub-agent delegation verbalizes self-calls autoregressively, bounding the number of sub-calls by the model's output length. RLMs invoke sub-calls **programmatically** inside REPL loops, removing this bound.

### vs. CodeAct / ReAct with retrieval
CodeAct loads the user prompt directly into the model context. Even with retrieval, the prompt itself is bounded by K. RLMs offload the prompt to the REPL entirely.

### vs. Context compaction (MemAgent, ReSum)
Compaction presumes some details can be forgotten. RLMs preserve all detail by keeping the full prompt in a REPL variable and accessing it on demand.

### vs. Reasoning models (o1, DeepSeek-R1)
Reasoning models scale inference-time compute through longer internal CoT chains. RLMs scale compute through **external, programmatic recursion** over the input. The two are complementary — the paper shows RLM + reasoning model (GPT-5.2) outperforms either alone.

---

## Reference Implementation

The canonical instantiation uses a Python REPL where:
- The initial prompt is stored as `context` variable
- `llm_query(prompt)` queries a sub-LLM
- `rlm_query(context, query)` spawns a full RLM_REPL loop (depth > 1)
- Code is wrapped in ` ```repl ` blocks
- Final answer via `FINAL(answer)` or `FINAL_VAR(variable_name)`

See the full system prompts in Appendix C of the paper (also referenced in [[summaries/Recursive Language Models]]).
