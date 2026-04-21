# Chapter 3

**Source:** AI Engineering, Chapter 3 (raw source chapter not present in `raw/articles`)  
**Author:** Unknown  
**Related:** [[wiki/training/pretraining]] · [[wiki/evaluation/benchmarks]] · [[wiki/evaluation/llm-as-a-judge]]

---

## Core Idea

This chapter lays out the main ways language models are evaluated, from intrinsic language-modeling metrics such as cross-entropy and perplexity to task-level evaluation, LLM-as-a-judge systems, and pairwise ranking methods. The key message is that no single score is sufficient: different evaluation setups answer different questions about capability, usefulness, and deployment readiness.

---

## Language Modeling Metrics

Language-modeling metrics measure how well a model predicts the next token distribution of real text.

```text
H(P) = -sum_x P(x) log P(x)
H(P, Q) = H(P) + D_KL(P || Q)
PPL = exp(H(P, Q))    or    2^H
```

- **Entropy** measures the average information content of tokens in a language or dataset.
- **Cross-entropy** measures how hard the true data distribution `P` is for a learned model distribution `Q` to predict. Lower is better.
- **BPC / BPB** normalize cross-entropy to characters or bytes so results are more comparable across tokenizers and encodings.
- **Perplexity** exponentiates entropy or cross-entropy, turning prediction difficulty into an interpretable "branching factor" style score.

Perplexity is useful for tracking pretraining progress, flagging potential memorization or contamination when it becomes suspiciously low, and spotting abnormal text when it becomes unusually high. Its main limitation is that post-training methods such as SFT or RLHF can worsen perplexity while still improving practical task performance.

---

## Exact and Reference-Based Evaluation

When a task has a clear target behavior or a reference answer, evaluation can become more exact.

- **Functional correctness** is the strongest metric whenever it can be measured directly.
  - For code generation, this often means execution accuracy such as `pass@k`.
  - For interactive systems such as game agents, it can be direct task score or win rate.
- **Exact match** works for narrow tasks with only one acceptable answer, such as trivia, short-form QA, or some math problems.
- **Lexical similarity** compares word or n-gram overlap using metrics such as BLEU, ROUGE, METEOR, TER, and CIDEr.
  - These metrics are easy to compute but can underrate valid paraphrases and overrate fluent-but-wrong text.
- **Semantic similarity** uses embeddings to compare meaning rather than wording.
  - This is more robust for open-ended tasks, but it depends heavily on the embedding model and can be computationally expensive.
- **Multimodal embeddings** such as CLIP-style joint spaces extend semantic comparison across text, image, and audio.

The recurring trade-off is automation versus fidelity: the easiest metrics are often the least aligned with actual task success.

---

## AI as a Judge

LLM judges are useful when tasks are open-ended and no gold references exist. A judge model can score one response, compare two responses, or evaluate a candidate against a reference answer.

### Strengths

- Fast and relatively cheap compared with human review
- Flexible enough to score arbitrary criteria
- Often highly correlated with human judgments on open-ended tasks
- Can provide natural-language rationales for why a response passed or failed

### Limitations

- **Inconsistency:** prompts, examples, and repeated runs can change scores
- **Criteria ambiguity:** the same label such as "faithfulness" can mean different things across tools and prompts
- **Cost and latency:** strong judges can materially increase serving costs
- **Biases:** self-bias, position bias, and verbosity bias all distort results
- **Privacy risks:** proprietary judges require sending data to a third party

For numeric scoring, small discrete scales such as `1-5` tend to work better than wide or continuous scales. In practice, LLM judges are often more reliable at classification-like decisions than fine-grained numeric calibration.

### Judge Types

- **Strong general judges** are the most flexible but also the most expensive.
- **Self-evaluation** can be useful for revision loops and sanity checks, but it is especially bias-prone.
- **Specialized judges** can be cheaper and more reliable for narrow tasks:
  - **Reward models** score a `(prompt, response)` pair.
  - **Reference-based judges** compare a candidate against one or more ground-truth answers.
  - **Preference models** decide which of two responses is better.

---

## Comparative Evaluation and Ranking

Pairwise evaluation often works better than absolute scoring for subjective quality judgments.

- Two or more models answer the same prompt.
- A human or AI evaluator chooses the preferred response.
- The resulting match outcomes are fed into rating systems such as **Elo**, **Bradley-Terry**, or **TrueSkill**.

This setup is practical because it is easier to say "A is better than B" than to assign an absolute quality score. It also creates data directly aligned with user preference.

### Main Challenges

- **Quadratic scaling:** pair counts explode as the number of models grows
- **Weak standardization:** crowdsourced comparisons can be noisy or manipulable
- **Preference is not absolute quality:** pairwise wins do not say whether a model is actually good enough for a real use case
- **Non-transitivity:** human preferences do not always produce a clean total ordering

Comparative evaluation is therefore best used as a complement to exact metrics, benchmarks, and production A/B tests rather than as a full replacement for them.

---

## Key Takeaways

- Cross-entropy and perplexity are useful intrinsic metrics, but they are not the whole story for post-trained models.
- Functional correctness is the gold standard when it can be measured directly.
- Lexical and semantic similarity metrics are convenient but imperfect proxies for real quality.
- LLM-as-a-judge is powerful for open-ended evaluation, but only if its biases and instability are managed carefully.
- Pairwise rankings capture preference well, yet they still need calibration against absolute utility and production constraints.
