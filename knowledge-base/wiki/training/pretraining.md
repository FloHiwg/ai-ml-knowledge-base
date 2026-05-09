# Pretraining

**Related:** [[training/tokenization]] · [[training/fine-tuning]] · [[training/distributed-training]] · [[concepts/foundation-models]] · [[concepts/scaling-and-the-bitter-lesson]] · [[concepts/agi-and-intelligence]]  
**Sources:** [[summaries/Language Model Training and Inference From Concept to Code]] · [[summaries/Language Models GPT and GPT-2 - by Cameron R. Wolfe, Ph.D.]] · [[summaries/Andrej Karpathy — AGI is still a decade away]] · [[summaries/Mixture-of-Experts (MoE) LLMs - by Cameron R. Wolfe, Ph.D.]] · [[summaries/AI Engineering/Chapter 3]] · [[summaries/AI Engineering/Chapter 4]] · [[summaries/Collapsing]] · [[summaries/microgpt]]

---

## Core Objective: Next Token Prediction

A language model is trained to predict the next token given preceding context. The training signal is **self-supervised** — no labels needed; the ground truth is the input text itself.

**Objective:** Maximize log-likelihood of the correct next token at every position:
```
L = -∑_t log P(x_{t+1} | x_1, ..., x_t)
```

The same forward pass computes the loss **at all positions simultaneously** via causal masking — the model predicts position `t+1` from positions `1..t` for every `t` in one pass.

**Cross-entropy loss per position:** `loss_t = −log p(target_t)`. This is 0 when the model assigns probability 1.0 to the correct token, and → ∞ when it assigns probability ~0. For a random model over a 27-token vocabulary, starting loss ≈ −log(1/27) ≈ 3.3. microgpt reaches ~2.37 after 1,000 steps. Gradients from this loss flow back through the model via [[concepts/autograd]].

---

## Entropy, Cross-Entropy, and Perplexity

The training loss for language modeling is a cross-entropy objective, so evaluation often reuses the same family of metrics:

```
H(P)      = -sum_x P(x) log P(x)
H(P, Q)   = H(P) + D_KL(P || Q)
PPL       = exp(H(P, Q))
```

- **Entropy** measures the average information content of the data distribution itself.
- **Cross-entropy** measures how difficult the true distribution `P` is for the model distribution `Q` to predict.
- **Perplexity** converts that uncertainty into an easier-to-read scale: lower perplexity means the model is less surprised by the next token.

Two normalized variants are common when tokenization differs across models:

- **BPC** (bits per character)
- **BPB** (bits per byte)

These are better than raw token-level perplexity when comparing systems with different vocabularies or tokenizers.

### What Perplexity Is Good For

- tracking pretraining progress
- comparing language-model fit on a fixed dataset
- flagging possible contamination or memorization when scores become suspiciously low
- spotting abnormal or out-of-distribution text when scores become unusually high

### Where Perplexity Breaks Down

Perplexity is an intrinsic next-token metric, not a full capability metric. After post-training, especially with [[training/fine-tuning]], a model can become more useful for users while its perplexity worsens. That is why deployment decisions need task-based evaluation in addition to language-model loss.

---

## Forward Pass (Training)

```
Input tensor  idx     [batch × seq_len]   — token IDs
Target tensor targets [batch × seq_len]   — shifted-right input (idx[:, 1:])

1. Lookup token embeddings + positional embeddings  → [batch × seq_len × d_model]
2. Dropout
3. 12 × TransformerBlock (causal self-attention + FFN)
4. LayerNorm
5. lm_head (linear projection)                      → [batch × seq_len × vocab_size]
6. CrossEntropy loss across all positions
```

The key insight: one forward pass + causal masking = next-token prediction for every token in the batch at once.

---

## Perplexity

Perplexity (PPL) is the standard quality metric for language models during pretraining. It measures how "surprised" the model is by a held-out corpus — lower is better.

Formally, it is the exponentiated average negative log-likelihood over N tokens:

```
PPL = exp( -1/N · ∑_{t=1}^{N} log P(x_t | x_1, ..., x_{t-1}) )
```

This is equivalent to `exp(cross-entropy loss)`. A model that assigns uniform probability over a vocabulary of size V has PPL = V. A perfect model has PPL = 1.

**Intuition:** PPL ≈ the effective branching factor — on average, how many equally likely next tokens does the model consider? A PPL of 20 means the model is as uncertain as if choosing uniformly among 20 options at each step.

**Limitation:** Perplexity does not correlate well with downstream task performance or instruction-following quality. A model with lower PPL is not necessarily better at reasoning or following instructions. It is most useful for comparing models trained on the same tokenizer and data distribution.

---

## What the Model Learns

GPT-2 showed that **with sufficient capacity, a language model implicitly learns to perform downstream tasks** without any explicit training signal for those tasks — because being good at next-token prediction requires understanding syntax, semantics, world knowledge, and reasoning.

> *"A language model with sufficient capacity will begin to learn to infer and perform the tasks demonstrated in natural language sequences in order to better predict them."* — GPT-2 paper

This is the foundation of [[concepts/foundation-models]].

---

## Data Loading

Training data is stored as a flat array of token IDs. Batches are constructed by sampling random contiguous chunks of `context_length` tokens. Targets = input shifted by one position.

```python
# pseudo-code
idx     = data[offset : offset + block_size]     # input
targets = data[offset + 1 : offset + block_size + 1]  # next token for each position
```

---

## Training Data

| Model | Data | Notes |
|---|---|---|
| GPT | BooksCorpus | Long-form books; good for long-range dependencies |
| GPT-2 | WebText (Reddit outbound links) | Higher quality than raw web crawl |
| GPT-3 | Common Crawl + Books + Wikipedia + more | ~570GB of filtered text |

Quality of training data matters as much as quantity. Long, coherent documents are preferred over shuffled sentences — the model needs to learn long-range dependencies.

### Synthetic Data Contamination and Model Collapse

As LLM-generated content floods the web, future models trained on scraped corpora face a structural risk: training on data produced by previous model generations causes **model collapse** — a degenerative process in which tails of the original distribution disappear over successive generations. Perplexity on real held-out data rises monotonically; outputs become repetitive and degenerate.

Empirically (Shumailov et al., Nature 2024, OPT-125m on wikitext2):
- **No original data preserved:** perplexity rises from 34 → 55+ by generation 9
- **10% real data preserved:** collapse is dramatically slowed — human data is a stabilizing anchor

**Practical implication:** Pre-LLM internet data is a compounding strategic moat. When curating training corpora, filtering or down-weighting AI-generated content is essential to prevent generational degradation. See [[concepts/model-collapse]] for the full treatment.

---

## Pretraining vs Fine-tuning

Pretraining is the expensive, one-time investment:
- Weeks to months on thousands of GPUs
- Learns general language understanding and world knowledge

Fine-tuning is cheap by comparison:
- Hours to days, much smaller data
- Specializes the model for a particular use case or aligns it to human preferences

See [[training/fine-tuning]] for SFT, RLHF, and DPO.

---

## Self-Supervised vs Supervised Learning

| | Supervised | Self-supervised (pretraining) |
|---|---|---|
| Labels | Human-annotated | Generated from data itself |
| Scale | Limited by labeling cost | Unlimited (all text on the internet) |
| Coverage | Task-specific | General |

Self-supervised pretraining is what enables the [[concepts/scaling-and-the-bitter-lesson|Bitter Lesson]] dynamic in NLP: scale data + compute → performance improves without bound.

---

## Multi-Token Prediction (MTP)

An extension of the standard next-token prediction objective introduced by DeepSeek-v3. Instead of predicting only x_{t+1} from context x_{1..t}, MTP predicts D future tokens sequentially:

```
standard NTP:  predict x_{t+1}
MTP (D=2):     predict x_{t+1}, then x_{t+2}, using the same context x_{1..t}
```

Additional lightweight modules attached to the model produce the extra predictions. Cross-entropy loss is applied across all D predictions. Richer training signal → improved efficiency (more learning per token seen) and better final performance.

**Post-training:** the MTP modules are discarded; only the main model is kept. MTP modules can also enable speculative decoding at inference time.

---

## Pre-Training as "Crappy Evolution"

Pre-training and biological evolution are imperfect analogs. Both produce a starting point with broad knowledge and embedded cognitive algorithms. The key difference: evolution runs an outer loop over generations and encodes priors into DNA/brain wiring; pre-training runs gradient descent on internet text in a single lifetime.

Pre-training does two things simultaneously:
1. **Knowledge encoding** — compresses world knowledge from the training corpus
2. **Cognitive algorithm formation** — bootstraps in-context learning, reasoning circuits, pattern-completion strategies

The knowledge component may actually be a liability: models memorize encyclopedic facts that can distract from generalization. See [[concepts/agi-and-intelligence]] for the **cognitive core** concept — the vision of a model stripped of encyclopedic memory that retains only reasoning algorithms (~1B params).

**Data quality as the binding constraint:** Current large models are big partly because they compress enormous amounts of low-quality internet noise alongside signal. Better curated pre-training data would allow much smaller models with equivalent cognitive capability.
