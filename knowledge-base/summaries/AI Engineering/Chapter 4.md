# Chapter 4

**Source:** AI Engineering, Chapter 4 (raw source chapter not present in `raw/articles`)  
**Author:** Unknown  
**Related:** [[wiki/evaluation/benchmarks]] · [[wiki/evaluation/agent-evaluation-and-monitoring]] · [[wiki/evaluation/model-selection]]

---

## Core Idea

This chapter shifts from isolated benchmark scores to practical model selection. It organizes evaluation around capability, instruction-following, cost, latency, and production fit, then proposes a four-step workflow: filter by hard constraints, narrow with public evidence, run your own evals, and keep monitoring after launch.

---

## Capability Dimensions and Metrics

Model quality is multi-dimensional, so evaluation should reflect the actual job the model needs to do.

### Domain-Specific Capability

- Use public and private benchmarks for the domain itself: coding, math, law, biology, and so on.
- **Functional correctness** is ideal when task outputs can be executed or verified directly.
- **Efficiency** matters when the result has runtime or memory implications, such as SQL generation.
- **Accuracy** is the standard metric for close-ended tasks such as multiple choice.
- **Precision, recall, and F1** are appropriate for classification-style tasks.

```text
Precision = TP / (TP + FP)
Recall    = TP / (TP + FN)
F1        = 2 * Precision * Recall / (Precision + Recall)
```

### Generation Capability

Open-ended generation needs richer evaluation than simple overlap metrics.

- Early NLG metrics tracked fluency, coherence, relevance, and faithfulness.
- Modern concerns center on **factual consistency**, both:
  - **Local:** consistent with the supplied context
  - **Global:** consistent with outside world knowledge

Common methods include:

- **LLM-as-a-judge**
- **Self-verification** such as `SelfCheckGPT`
- **Knowledge-augmented verification** such as `SAFE`
- **Textual entailment** with NLI models

Useful benchmarks include **TruthfulQA** for factuality and **RealToxicityPrompts** / **BOLD** for safety and bias-related harms.

### Instruction-Following Capability

Instruction-following covers format, content constraints, style, tone, and persona adherence.

- **IFEval** focuses on automatically checkable constraints such as length, keywords, and JSON format.
- **INFOBench** captures broader instruction adherence, including content and style constraints that often require human or LLM review.
- Roleplay is a special case of instruction-following: the model must consistently emulate a requested persona.

### Cost and Latency

Capability alone is not enough for deployment decisions.

- **Latency metrics:** time to first token, time per token, time between tokens, time per query
- **Cost metrics:** price per token for APIs or full infrastructure cost for self-hosting

---

## Model Selection Workflow

The chapter recommends a four-stage loop:

1. **Filter by hard attributes** such as privacy, licensing, deployment constraints, and control requirements.
2. **Use public information** such as leaderboards and benchmarks to narrow the search space.
3. **Run your own evaluation pipeline** with task-specific data, metrics, and rubrics.
4. **Monitor in production** because real-world behavior, failure modes, and user expectations keep shifting.

This is intentionally iterative: production failures feed back into the next round of model selection and evaluation.

---

## Build Versus Buy

An important practical choice is whether to consume a hosted proprietary API or run an open-weight model yourself.

- **Open-weight models** provide more control but are not automatically "open source" in the software sense. Licenses still determine commercial rights, usage restrictions, and whether outputs can be reused for distillation or downstream training.
- **Hosted APIs** typically offer the best out-of-the-box functionality and operational simplicity, but with less control and more vendor dependence.

### Main Trade-offs

- **Privacy:** self-hosting keeps more data in-house
- **Legal and lineage clarity:** APIs may offer stronger contractual protection, but often with opaque training data
- **Performance:** proprietary models often lead at the frontier, though open-weight models can be good enough for many niches
- **Functionality:** APIs often ship structured outputs, tool calling, and elastic scaling sooner
- **Cost:** APIs are variable-cost; self-hosting has high fixed engineering and compute overhead
- **Control and transparency:** self-hosting gives access to internals such as logprobs, deployment configuration, and update timing
- **On-device requirements:** generally force a self-hosted or locally deployable path

---

## Public Benchmark Caveats

Benchmarks and leaderboards are useful filters, but they are not deployment decisions.

- Aggregation choices matter: average accuracy, win rate, weighted score, and benchmark mix can all change rankings.
- Public scores may not reflect your domain, your prompts, or your latency budget.
- **Data contamination** can inflate results when training data overlaps the evaluation set.

Common contamination checks:

- **n-gram overlap** when training data is available
- **Perplexity-based detection** when training data is unavailable or partially hidden

Best practice is to treat public benchmarks as a narrowing tool, then re-test candidates on private and use-case-specific data.

---

## Designing the Evaluation Pipeline

The chapter frames evaluation as a product system, not a single metric.

### What to Evaluate

- End-to-end outputs
- Intermediate component outputs
- Per-turn behavior
- Full-task completion, which often maps better to user value

### How to Evaluate

- Define criteria for good and bad responses
- Create rubrics with examples
- Mix methods: exact checks, semantic similarity, classifiers, and LLM judges
- Prefer production data when building evaluation sets
- Slice data to expose biases, debug failure clusters, and avoid Simpson's paradox

### How to Keep the Evaluation Honest

- Tie quality metrics to business outcomes
- Track sample size, reliability, cost, and latency of the eval stack itself
- Validate rubrics and automated evaluators with humans
- Use experiment tracking so prompt, model, and pipeline changes remain comparable over time

---

## Key Takeaways

- Model selection should start with hard constraints, not leaderboards.
- Capability, instruction-following, cost, and latency all matter together.
- Public benchmarks are a filter, not a final answer.
- Contamination can make published scores misleading.
- A strong evaluation pipeline measures components, end-to-end behavior, and real production outcomes.
