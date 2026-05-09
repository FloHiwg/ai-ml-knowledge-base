# AI Models Collapse When Trained on Recursively Generated Data

**Source:** [[raw/books/Collapsing.pdf]]  
**Author:** Ilia Shumailov, Zakhar Shumailov, Yiren Zhao, Nicolas Papernot, Ross Anderson, Yarin Gal  
**Published:** Nature, Vol 631, 25 July 2024. DOI: 10.1038/s41586-024-07566-y  
**Related:** [[summaries/Andrej Karpathy — AGI is still a decade away]] · [[summaries/Language Model Training and Inference From Concept to Code]] · [[summaries/Understanding and Using Supervised Fine-Tuning (SFT) for Language Models]]

---

## Core Idea

When generative models are trained on data produced by previous model generations, a degenerative process called **model collapse** occurs. Tails of the original content distribution progressively disappear, and over successive generations models converge to a narrow, low-variance output space that misrepresents reality. The process is irreversible without access to original human-generated data and is demonstrated across LLMs, variational autoencoders (VAEs), and Gaussian mixture models (GMMs).

---

## What Is Model Collapse?

**Definition (from paper):** Model collapse is a degenerative process affecting generations of learned generative models, in which the data they generate ends up polluting the training set of the next generation.

The feedback loop:
```
Human data → Model₀ → Synthetic data₁ → Model₁ → Synthetic data₂ → Model₂ → ... → Modelₙ
             fit+sample              fit+sample              fit+sample       (collapse)
```

At each step n, data from step n−1 is added to the training mixture. Over time, model-generated data increasingly dominates. The distribution of outputs narrows and drifts from the true underlying distribution.

### Two Phases

| Phase | Description |
|---|---|
| **Early model collapse** | Low-probability (tail) events begin disappearing. The model loses information about rare but real phenomena. |
| **Late model collapse** | The model converges to a distribution with very small variance — often a near-delta function — producing nearly identical outputs regardless of input. Perplexity on real data spikes sharply. |

---

## Three Sources of Error

Three compounding error types drive collapse; each generation adds new instances of all three:

| Error Type | Cause | Notes |
|---|---|---|
| **Statistical approximation error** | Finite sample size — non-zero probability that information is lost at every resampling step | Disappears only as sample size → ∞; the primary error type |
| **Functional expressivity error** | Limited model capacity — neural networks are only universal approximators asymptotically; finite-size models assign non-zero likelihood outside the true support | Can only occur at the first generation if expressivity errors from prior generations are absent |
| **Functional approximation error** | Optimization limitations — stochastic gradient descent, choice of objective, floating-point precision | Secondary; interacts with the other two |

These three errors cascade: each generation inherits the biases introduced by all previous generations and adds new ones. Better expressivity (more powerful models) can counteract statistical noise but equally compound it — the net effect is almost always deterioration over generations.

---

## Theoretical Intuition

### Discrete Distributions (Exact Approximation)

In the idealized setting with no functional approximation or expressivity errors — only statistical error — collapse is still inevitable. At each generation, low-probability states (q ≤ 1/M where M is sample size) have an expected count below 1 and are likely to disappear from the next sample. The Markov chain over distribution parameters contains absorbing states corresponding to delta functions; by standard Markov chain theory it converges to one of them with probability 1.

**Key insight:** Even with perfect fitting (zero functional errors), finite sampling alone guarantees eventual collapse. The only absorbing states are delta functions — the model collapses to outputting a single value.

### Multidimensional Gaussian (Theorem 3.1)

Assume original data is drawn from distribution D₀ with non-zero sample variance. Each generation fits a Gaussian using the unbiased sample mean and variance from the previous generation's samples:

```
X^n_{i,j} ~ N(μₙ, Σₙ),   with fixed sample size
```

Then:

```
E[W₂²(μₙ, D₀)] → ∞    (Wasserstein distance from truth diverges)
Σₙ → 0  (a.s.)         (variance collapses to zero)
```

In words: the nth generation's approximation diverges arbitrarily far from the original data, and the variance shrinks to zero almost surely. The distribution degenerates to a point mass.

---

## Experimental Results (OPT-125m / Wikitext2)

The paper fine-tunes OPT-125m (Meta's open-source causal LM) on the wikitext2 dataset across two settings:

### Setting A: No Original Data Preserved (5 Epochs)

Each generation trains only on data from the previous generation.

- **Generation 0** (trained on real data): 34 mean perplexity on wikitext2 validation set (zero-shot baseline: 115)
- **Generations 1–9:** perplexity rises monotonically to ~55+ by generation 9
- Histogram of generated data perplexities: distribution narrows and shifts dramatically toward high-probability (low-perplexity) sequences
- Models stop generating plausible rare sequences; the long tail disappears

### Setting B: 10% Original Data Preserved (10 Epochs)

A random 10% of original wikitext2 data is resampled into each generation's training set.

- Degradation is much slower and less severe
- Performance degrades only slightly versus the all-human baseline
- **Conclusion:** Preserving even a small fraction of real human data dramatically slows collapse

### Qualitative Example: Generation Outputs (OPT-125m)

Input prompt: *"some started before 1360 — was typically accomplished by a master mason..."*

| Generation | Output sample |
|---|---|
| Gen 0 | Coherent historical text about Perpendicular Revival architecture (St John's Cathedral, London) |
| Gen 1 | Mentions St. Peter's Basilica in Rome — plausible but less specific |
| Gen 5 | "-ism, which had been translated into more than 100 languages including French, German..." (drifting) |
| Gen 9 | "...home to some of the world's largest populations of black @-@ tailed jackrabbits, white @-@ tailed jackrabbits, blue @-@ tailed jackrabbits..." (degenerate repetition) |

### Ablation: Repetition Is Not the Cause

Models were re-run with a repetition penalty of 2.0. Perplexity doubled — models avoided repeating tokens by producing worse continuations. This rules out repetition as the cause; collapse is structural, not a decoding artifact.

---

## Implications for the Internet and LLM Ecosystem

The paper identifies a systemic risk as LLM-generated content floods the web:

1. **Data provenance problem:** It is currently unclear how LLM-generated content can be tracked at scale. Without tracking, web-scraped corpora used to train future models will contain an unknown and growing fraction of synthetic data.

2. **First-mover advantage:** Organizations with access to large human-generated datasets gathered before widespread LLM adoption have a compounding advantage — they can train on clean data while competitors increasingly train on polluted corpora.

3. **Tails matter for fairness:** Low-probability events are not merely statistical curiosities. They are often the data points needed to model marginalized groups and understand complex systems. Their disappearance from training data has equity implications.

4. **Scale of poisoning:** Click farms, content mills, and troll farms already polluted the web at human speed. LLMs automate this at machine scale. Google responded to the human-speed version by downgrading farmed content; the LLM-scale version will be orders of magnitude harder to detect.

5. **Mitigation: preserve human data:** The practical recommendation is to actively maintain access to original human-generated training data and mix it into each training generation — even a 10% mixture dramatically reduces collapse rate.

---

## Relation to Similar Concepts

| Concept | Relation to Model Collapse |
|---|---|
| **Catastrophic forgetting** (continual learning) | Arises from task-free continual learning; different mechanism but similar end state — loss of prior knowledge. Not the same as model collapse. |
| **Data poisoning** | Malicious; causes unintended behavior via injected adversarial examples. Model collapse is unintentional and systemic — no adversary required. |
| **Reward hacking / Goodhart's Law** | Optimizing a proxy diverges from the true goal. Model collapse is analogous: optimizing fit to synthetic data diverges from fit to the true distribution. |
| **Mode collapse** (in GANs) | GAN generator produces only a few modes. A specific instance of the broader collapse phenomenon. |

---

## Key Takeaways

- Model collapse is **inevitable with pure synthetic data training** — even with perfect model capacity and optimization, finite sampling guarantees eventual collapse.
- Collapse is **irreversible without original data** — once lost, the tail distribution cannot be recovered from a collapsed model.
- **Preserving even 10% real human data** dramatically slows collapse — the fraction of preserved data matters more than training regime details.
- The **Wasserstein distance** between the nth-generation model and the true distribution grows without bound; variance collapses to zero almost surely (Theorem 3.1).
- **Perplexity on held-out real data** is the reliable diagnostic signal: it rises monotonically across generations in the no-preservation setting.
- **Repetition is a symptom, not the cause** — enforcing non-repetition worsens perplexity and does not prevent collapse.
- **Human data is an increasingly scarce and valuable resource.** Access to pre-LLM internet data is a durable competitive moat.
- The phenomenon is **universal across model families**: demonstrated in LLMs (OPT-125m), VAEs, and GMMs — and proved theoretically for the Gaussian and discrete distribution cases.
