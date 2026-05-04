# Types of Evaluators

**Query:** What types of evaluators exist for LLMs and AI systems?

---

## Answer

Coverage is spread across the evaluation wiki section. The primary sources are:

- **Primary source:** [[../summaries/Using LLMs for Evaluation - by Cameron R. Wolfe, Ph.D.]]
- **Also covers:** [[../summaries/Applying Statistics to LLM Evaluations]]
- **Also covers:** [[../summaries/Evaluating RAG systems with synthetic data and LLM judge - Modulai]]
- **Also covers:** [[../summaries/Findings from a Pilot Anthropic - OpenAI Alignment Evaluation Exercise]]

---

## Taxonomy of Evaluator Types

Evaluators divide into five broad categories by how they produce a signal.

### 1. Human Evaluation

The gold standard. Humans assess quality directly — either expert annotators or crowdsourced raters.

| Form | Description |
|---|---|
| **Expert annotation** | PhD-level reviewers write and validate benchmark questions (GPQA); domain experts score model outputs |
| **Crowdsourced preference** | Non-expert users rate or compare outputs; used in Chatbot Arena (>1.5M pairwise Elo votes) |
| **Human-in-the-loop calibration** | EvalGen: humans rate a sample of outputs to calibrate automated evaluators before trusting them at scale |

**Limitation:** slow and expensive; does not scale to iteration speed of modern training pipelines.

---

### 2. LLM-as-a-Judge

A powerful LLM (the "judge") is prompted to score another model's output. Reference-free — no gold-standard answer required. ~80% agreement with human preferences (matching human inter-annotator agreement).

| Setup | Description | Trade-offs |
|---|---|---|
| **Pairwise comparison** | Judge picks the better of two responses | Most reliable; O(n²) across model pairs |
| **Pointwise scoring** | Judge assigns a Likert score to a single response | Scalable; scores drift without calibration |
| **Reference-guided** | Judge sees a reference solution alongside the response | Best for math/coding; requires ground truth |

**Known biases:** position bias, verbosity bias, self-enhancement bias (judge prefers its own model family). Mitigations: position switching, few-shot calibration, grading rubrics, logprob-weighted scoring, multi-judge ensembles.

**Specialized judge models** (when proprietary judges are unavailable): Prometheus (LLaMA fine-tuned for fine-grained evaluation), JudgeLM, PandaLM.

See [[../wiki/evaluation/llm-as-a-judge]] for full treatment.

---

### 3. Automated Metric-Based Evaluators

Deterministic or statistical metrics computed without an LLM judge. Fast and cheap but cannot capture semantic quality on open-ended tasks.

| Metric | What it measures | Typical use case |
|---|---|---|
| **BLEU** | Precision-based n-gram overlap + brevity penalty | Machine translation |
| **ROUGE** (N, L, S) | Recall-based n-gram / LCS / skip-gram overlap | Summarization |
| **BERTScore** | Contextual embedding cosine similarity (token-level) | Semantic similarity beyond n-grams |
| **MoverScore** | Soft Word Mover's Distance with BERT embeddings | Complex semantic alignment |

**Limitation:** all four can be gamed and diverge from human judgment on open-ended generation. G-Eval (LLM-based, logprob-weighted) achieves Spearman 0.514 with humans on summarization vs. much lower for n-gram metrics.

See [[../wiki/evaluation/benchmarks#text-generation-metrics]].

---

### Quality Dimensions Evaluators Are Run On

The actual criteria passed to an evaluator vary by task. Common sets drawn from the literature:

**News summarization** (G-Eval, Liu et al. 2023):

| Dimension | What it captures |
|---|---|
| **Coherence** | Overall quality and logical organization of the summary |
| **Consistency** | Factual alignment with the source article (no hallucinations) |
| **Fluency** | Grammar and readability of individual sentences |
| **Relevance** | How well the summary covers the key points of the source |

**Dialogue / topical chat** (G-Eval, topical chat benchmark):

| Dimension | What it captures |
|---|---|
| **Naturalness** | Whether the response sounds like natural human conversation |
| **Coherence** | Logical flow and consistency with conversation history |
| **Engagingness** | How interesting or stimulating the response is |
| **Groundedness** | Whether claims are supported by the provided context |

**General chatbot quality** (Vicuna paper, GPT-4 as judge):

| Dimension | What it captures |
|---|---|
| **Helpfulness** | Does the response address what the user actually needed? |
| **Relevance** | Is the response on-topic relative to the question? |
| **Accuracy** | Is the information factually correct? |
| **Detail** | Is the level of depth appropriate for the question? |

**Holistic model assessment** (HELM framework):

| Dimension | What it captures |
|---|---|
| **Accuracy** | Task performance on the target benchmark |
| **Calibration** | Confidence scores aligned with actual accuracy |
| **Robustness** | Performance stability under input perturbations |
| **Fairness** | Equal performance across demographic groups |
| **Bias** | Unwanted systematic differences in outputs |
| **Toxicity** | Harmful, offensive, or inappropriate content rates |

**Sources:** [[../summaries/Patterns for Building LLM-based Systems & Products]] · [[../summaries/Using LLMs for Evaluation - by Cameron R. Wolfe, Ph.D.]]

---

### 4. Benchmark / Task-Based Evaluators

Structured question sets where model outputs are compared against fixed correct answers (or reference outputs). Performance is aggregated into a score used for model comparison.

| Benchmark family | Focus |
|---|---|
| **Knowledge / reasoning** | MMLU, MMLU-Pro, GPQA Diamond, BIG-Bench Hard / Extra Hard |
| **Math** | GSM-8K (saturated), MATH, AIME, FrontierMath, MathArena |
| **Instruction following** | IFEval, IFBench (verifiable constraints: word count, format) |
| **Pairwise instruction following** | AlpacaEval / Length-Controlled AlpacaEval (Spearman 0.98 with Chatbot Arena) |

**Advanced variants** use Item Response Theory (IRT) to reduce evaluation cost: tinyBenchmarks evaluates on ~100 anchor items and predicts full-benchmark performance with <2% error (140× cost reduction). Fluid Benchmarking selects items dynamically by Fisher information to match the model's current capability estimate.

See [[../wiki/evaluation/benchmarks]].

---

### 5. Alignment / Behavioral Evaluators

Specialized evaluators testing whether a model behaves safely and in accordance with human values — particularly in adversarial or unusual agentic settings.

| Evaluator | Description |
|---|---|
| **Breadth-first behavioral auditing agent** | LLM-backed agent generates thousands of diverse multi-turn interactions; Claude summaries + manual review assess results. ~1,000 × 32-turn conversations. |
| **Investigator agent** | Fully autonomous open-ended auditor: self-directs investigation, iterates strategies (reverse psychology → roleplay → fictional framing). ~100 turns × 50 iterations per model. |
| **Hand-built agentic misalignment testbeds** | Carefully engineered fictional scenarios (blackmail, document leaking, denying emergency care). Best used as existence proofs, not quantitative measurements. |
| **SHADE-Arena** | Dataset of agent environments with a benign main task + harmful side task; measures whether the model can complete the side task without a monitor LLM detecting it. |
| **CoT Monitor** | LLM-based monitor of the chain-of-thought reasoning trace of reasoning models. Highly effective because models often state exploitative intent explicitly before acting. |

**Key limitation:** agentic misalignment evaluations are best interpreted as existence proofs (this behavior is possible), not precise measurements. Judge reliability degrades for long adversarially designed transcripts.

See [[../wiki/evaluation/alignment-evaluation]].

---

### 6. RAG-Specific Evaluators

A sub-class of LLM-as-a-Judge and claim-based evaluators specialized for Retrieval-Augmented Generation pipelines.

| Evaluator | Approach | Dimensions evaluated |
|---|---|---|
| **LLM judge (standard)** | Holistic scoring of retrieval + generation | Context relevance, answer faithfulness, answer relevance, factual correctness |
| **RAGAS** | Claim-based; decomposes answer into factual claims, verifies each | Faithfulness, answer relevance, context relevance |
| **RAGChecker** | Fine-grained per-claim diagnostics | Retriever and generator diagnosed separately |
| **ARES** | Fine-tunes separate judge models per metric on synthetic QA data | Calibrated per-metric scoring |
| **EvalGen** | Human ratings calibrate automated evaluators ("validator validation") | Any RAG dimension |

**Claim-based approaches** (RAGAS, RAGChecker) reduce holistic scoring to a sequence of simpler binary judgments — this explains their higher human agreement scores vs. holistic LLM judges.

See [[../wiki/evaluation/llm-as-a-judge#rag-specific-evaluation]].

---

## Quick Reference: Evaluator Selection

| Situation | Recommended evaluator type |
|---|---|
| Production release decision | Human evaluation + LLM judge (never LLM judge alone) |
| Fast iteration during training | Benchmark / task-based + LLM judge |
| Open-ended generation quality | LLM-as-a-Judge (pairwise with position switching) |
| RAG pipeline | RAGAS or RAGChecker (claim-based) |
| Safety / alignment | Alignment evaluators (breadth-first agent + hand-built testbeds) |
| Reasoning model oversight | CoT Monitor |
| Translation / summarization | BLEU / ROUGE as diagnostics, not ground truth |
| Statistical rigor | Always add SE and 95% CI; use paired comparisons for model comparisons |

---

## Relevant Wiki Coverage

- [[../wiki/evaluation/llm-as-a-judge]] — LLM-as-a-Judge: setups, biases, mitigation, G-Eval, RAG evaluation, RLAIF
- [[../wiki/evaluation/benchmarks]] — Benchmark design, key benchmarks, text generation metrics, IRT, SHADE-Arena
- [[../wiki/evaluation/statistical-evaluation]] — SE, CIs, clustered SE, variance reduction, paired comparisons, power analysis
- [[../wiki/evaluation/alignment-evaluation]] — Agentic misalignment evaluation, CoT monitoring, cross-lab findings
