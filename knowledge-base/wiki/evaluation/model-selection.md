# Model Selection

**Related:** [[evaluation/benchmarks]] · [[evaluation/llm-as-a-judge]] · [[evaluation/agent-evaluation-and-monitoring]] · [[concepts/foundation-models]] · [[inference/prompt-engineering]] · [[concepts/ensemble-learning]]
**Sources:** [[summaries/AI Engineering/Chapter 4]] · [[summaries/Tree-Based Methods - Bagging and Boosting]]

---

## Core Idea

Model selection is not "pick the top model on a leaderboard." It is a staged decision process that balances hard constraints, public evidence, private evaluation, and post-deployment monitoring. A model is only "best" relative to a concrete task, risk profile, latency budget, and operating environment.

---

## Four-Step Workflow

| Step | Goal | Typical questions |
|---|---|---|
| **1. Filter by hard attributes** | Remove impossible candidates early | Does the license allow this? Can data leave our boundary? Do we need on-device or self-hosted deployment? |
| **2. Narrow with public info** | Reduce the search space quickly | Which models look promising on public benchmarks, cost, and latency? |
| **3. Run private evaluations** | Measure fit for the actual use case | How does the model perform on our prompts, data, constraints, and failure modes? |
| **4. Monitor in production** | Catch drift and hidden regressions | Does real-world performance stay inside the acceptable envelope over time? |

The process is iterative: production failures often send you back to step 3 or even step 1.

---

## Hard Attributes Come First

Before looking at benchmark quality, filter for non-negotiables:

- licensing and commercial-use rights
- privacy and data residency requirements
- self-hosting versus hosted API constraints
- need for structured outputs, tool use, or logprobs
- rate limits, reliability commitments, and vendor lock-in tolerance
- on-device deployment requirements

This avoids wasting time benchmarking models that could never be shipped.

---

## Build Versus Buy

One of the most important early decisions is whether to consume a hosted proprietary model or operate an open-weight model yourself.

### Hosted proprietary APIs

Strengths:
- fastest path to a working system
- frontier quality and features often arrive first
- built-in scaling, tool calling, and operational maturity

Weaknesses:
- less control over updates and internals
- data leaves your environment
- rate limits and provider dependency
- opaque training data and evaluation changes

### Self-hosted open-weight models

Strengths:
- maximum control over deployment and observability
- stronger privacy posture
- access to internals such as logprobs and custom routing
- viable for on-device or air-gapped settings

Weaknesses:
- higher engineering burden
- infrastructure and optimization work become your problem
- frontier quality may lag
- licensing details can still restrict commercial use or downstream training

---

## How to Use Public Benchmarks

Public benchmarks are good for narrowing the field, not for making the final decision.

- prefer benchmarks that resemble your workload
- check whether the reported harness, prompt format, and chat template match your use case
- compare quality together with latency and price
- beware of benchmark aggregation tricks that hide important trade-offs

### Contamination risk

Published scores can be inflated when the model has seen benchmark data during training.

- use **n-gram overlap** checks when training data is available
- use **perplexity-based checks** when it is not
- favor fresh, private, or cleaned subsets whenever possible

See [[evaluation/benchmarks]] for more on benchmark design and contamination.

---

## Private Evaluation Pipeline

The final choice should be driven by your own eval stack.

- test both end-to-end outputs and intermediate components
- define clear rubrics for quality, safety, and instruction-following
- include exact checks where possible and LLM judges where necessary
- slice data by task type and failure mode
- connect evaluation scores to business or product outcomes

For a tabular prediction task, compare a random forest and boosted trees on the same validation rows. A forest’s out-of-bag error can guide tuning, but comparing it with a boosting score on a different split makes the gap hard to interpret. See [[concepts/ensemble-learning]] for a worked example.

See [[evaluation/agent-evaluation-and-monitoring]] for the operational side of designing that pipeline.

---

## Production Monitoring Completes the Loop

A model that wins offline can still fail in production.

Track:

- answer quality
- refusal behavior
- latency and cost
- tool-use errors
- drift in user mix or task mix
- escalation and fallback rates

Real model selection is continuous re-selection as environments, models, and requirements change.
