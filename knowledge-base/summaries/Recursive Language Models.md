# Recursive Language Models

**Source:** [[raw/papers/Recursive Language Models]]  
**Authors:** Alex L. Zhang, Tim Kraska, Omar Khattab (MIT CSAIL)  
**Related:** [[summaries/AI Agents from First Principles]] · [[summaries/Scaling Managed Agents Decoupling the brain from the hands Anthropic]] · [[summaries/Harnessing AI Agents The Design and Evolution of Harness Engineering Weng Jialin]] · [[wiki/inference/recursive-language-models]] · [[wiki/applications/agentic-patterns]] · [[wiki/inference/prompting-and-reasoning]]

---

## Core Idea

Recursive Language Models (RLMs) are a general inference paradigm that treats arbitrarily long user prompts as part of an external environment rather than feeding them directly into the neural network. An RLM initializes a persistent REPL programming environment where the prompt is stored as a variable. The model writes code to peek, decompose, and recursively invoke itself over snippets of that variable. This enables unbounded input tokens, unbounded output tokens, and an unbounded semantic horizon (Ω(|P|) or Ω(|P|²) work) while keeping each individual LLM call within its native context window.

---

## Motivation: Context Rot

Frontier models exhibit **context rot** — quality degrades steeply as prompts get longer, even within nominal context limits. While training can extend context windows, RLMs ask whether inference-time scaling can multiply effective context size by orders of magnitude. Existing approaches are inadequate:

- **Context compaction/summarization** loses fine-grained detail required for dense access.
- **Coding/retrieval agents** treat external data (filesystems, search docs) as environments, but still fill the LLM’s context window with snippets until they break.
- **Sub-agent delegation** (verbalized self-calls) is limited by the base LLM’s **output length** because sub-calls are generated autoregressively rather than programmatically.

---

## RLM Architecture (Algorithm 1)

An RLM wraps a base LLM `M` (max context size `K`) with a scaffold achieving three unbounded properties:

1. **Symbolic handle to the prompt:** The full prompt `P` is stored as a variable in a persistent REPL environment `E`. The root model receives only **constant-size metadata** (length, short prefix, access instructions).
2. **Programmatic recursion:** Code running in `E` can call a `sub_RLM` / `llm_query` function inside loops to process slices of `P`.
3. **Intermediate state in variables:** stdout and variables persist across turns. Only constant-size metadata about stdout is appended to the model’s history.
4. **Termination:** When the variable `Final` is set in `E`, its value is returned.

Only `c` tokens of history are added per root turn, yielding at most `K/c` root iterations, each capable of launching arbitrarily many sub-calls.

---

## Contrast with Standard Scaffolds (Algorithm 2)

The paper highlights three design flaws in typical agents:

| Flaw | Description |
|------|-------------|
| **Flaw #1** | P is copied into the model’s context window, inheriting `M`’s length limits. |
| **Flaw #2** | Output is generated autoregressively via `Finish`, bounding response length to `K`. |
| **Flaw #3** | Sub-calls cannot be invoked **programmatically** inside loops, preventing Ω(\|P\|) or Ω(\|P\|²) processing. |

---

## Evaluation Tasks

Tasks are chosen to scale in **complexity** with prompt length:

| Task | Complexity | Description |
|------|------------|-------------|
| **S-NIAH** | O(1) | Single needle-in-a-haystack (RULER). Find one phrase in unrelated text. |
| **BrowseComp-Plus (1K docs)** | O(1) | Multi-hop QA requiring 3–5 documents from a corpus of 1,000. |
| **OOLONG** | O(\|P\|) | Semantic transformation + aggregation over nearly all entries in a dataset. |
| **OOLONG-Pairs** | O(\|P\|²) | Modified to require aggregating *pairs* of chunks; forces quadratic work. |
| **LongBench-v2 CodeQA** | O(1) | Multi-choice code repository understanding. |

---

## Results: Six Key Observations

### Observation 1: RLMs scale to 10M+ tokens and outperform baselines
Across all tasks, RLMs outperform base models and common long-context scaffolds by up to **2× performance** while maintaining comparable or cheaper average token costs. On BrowseComp-Plus (1K), RLM(GPT-5, depth=1) averages **$0.99** vs. $1.50–$2.75 linear extrapolation for base GPT-5-mini ingesting 6–11M tokens.

### Observation 2: REPL is necessary for long inputs; recursive sub-calling helps dense inputs
- **RLM(depth=0)** (no sub-calls, just REPL offloading) already scales beyond context limits and beats most baselines.
- On information-dense tasks like OOLONG or OOLONG-Pairs, programmatic recursive sub-calling is necessary. On OOLONG-Pairs, base GPT-5/Qwen3 score ≤0.1% F1, while RLM(depth=1) achieves **58.0%** and **23.1%** respectively.

### Observation 3: LM performance degrades with length and complexity; RLM scales better
On S-NIAH (constant), OOLONG (linear), and OOLONG-Pairs (quadratic), GPT-5 degrades significantly faster for more complex tasks, while RLM performance degrades at a slower rate. Beyond 2^14 tokens, RLM consistently outperforms GPT-5.

### Observation 4: Inference cost of RLMs remains comparable to other methods
Median RLM run is cheaper than median base model run, though average cost is higher due to outlier trajectories where the RLM struggles to find an answer.

### Observation 5: RLMs enable longer reasoning capabilities
On LongCoT-mini (compositional problems with interdependent sub-problems), RLM(GPT-5.2, depth=1) achieves **50.6%** vs. base **38.7%**. With decomposition hints, it reaches **65.6%** — a **69.5%** overall improvement — by generating a problem graph and solving each node via sub-calls while programmatically traversing it.

### Observation 6: Training RLMs on one domain improves general downstream performance
RLM-Qwen3-8B, fine-tuned on 1,000 filtered trajectories from RLM(Qwen3-Coder-480B-A35B) on LongBenchPro tasks, outperforms base Qwen3-8B as an RLM across all tasks. Inference costs are **>3× lower** and faster due to better decision-making. Length generalization is also observed: training on 64k sequences generalizes to 1M-token splits.

---

## Training RLM-Qwen3-8B

The training insight: the leaf sub-calls are essentially general-purpose reasoning requests; the major hurdle is learning to operate as the **root model** — interacting with the REPL and discerning when sub-calls are useful. The recipe:

1. Sample RLM trajectories from Qwen3-Coder-480B-A35B on 750 LongBenchPro tasks (2,250 trajectories).
2. Filter out trajectories scoring 0.0 or with only one turn → 1,072 candidates.
3. Separate each root RLM turn as an SFT sample (input = full history, output = root LM’s code/action).
4. Remove turns beyond ~100k characters.
5. Apply programmatic correction for common template mistakes (e.g., mixing `FINAL(answer)` with `FINAL_VAR(variable)`).
6. Fine-tune with prime-rl library: batch size 64, 300 steps, 48 H100 hours.

Result: median **+28.3%** across four evaluation tasks.

---

## Key Takeaways

- **Offloading > Compaction:** Moving the prompt into a symbolic REPL environment is fundamentally more expressive than summarization/compaction for dense-access tasks.
- **Programmatic recursion > Verbalized delegation:** Generating sub-calls as code inside loops enables Ω(|P|) and Ω(|P|²) processing, not possible with autoregressive verbalized sub-agents.
- **Small training investment, large gains:** Only 1,000 unrelated-domain trajectories distilled from a larger model yielded +28% on an 8B model — suggesting native RLM training is a promising new axis of scale.
- **Cost is competitive:** RLMs are not prohibitively expensive; median runs are cheaper than base models, with comparable average costs.
- **Generalizes beyond long-context:** RLMs also improve on general reasoning (LongCoT-mini) by enabling programmatic decomposition and verification.
- **Future direction:** The authors hypothesize that RLM trajectories can be viewed as a form of **reasoning** (like CoT), trainable by bootstrapping existing models, and that training native RLMs could become a new axis of scale for next-generation LM systems.
