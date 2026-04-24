# Model Collapse

**Related:** [[concepts/agi-and-intelligence]] · [[training/pretraining]] · [[training/fine-tuning]] · [[training/continual-learning]] · [[concepts/scaling-and-the-bitter-lesson]]  
**Sources:** [[summaries/Collapsing]] · [[summaries/Andrej Karpathy — AGI is still a decade away]]

---

## Definition

**Model collapse** is a degenerative process affecting successive generations of learned generative models, in which the data one generation produces pollutes the training set of the next. Over generations, tails of the original content distribution disappear; the model eventually converges to a near-delta function that misrepresents reality with high perplexity on real data.

Formally proven by Shumailov et al. (Nature, 2024) and demonstrated empirically in LLMs, VAEs, and Gaussian mixture models.

---

## The Feedback Loop

```
Human data → Model₀ → Synthetic data₁ → Model₁ → Synthetic data₂ → ... → Modelₙ (collapsed)
```

At each step the new model is fit to a mixture of real and synthetic data. As the synthetic fraction grows, errors from prior generations compound. There is no self-correcting mechanism — the process drifts monotonically away from the true distribution.

---

## Two Phases

| Phase | What Happens |
|---|---|
| **Early collapse** | Low-probability tail events begin disappearing. Rare but real phenomena stop being represented. |
| **Late collapse** | The model converges to a near-delta function: very small variance, highly repetitive outputs, and sharply higher perplexity on real held-out data. |

---

## Three Compounding Error Sources

| Error Type | Mechanism |
|---|---|
| **Statistical approximation** | Finite sampling — any state with probability q ≤ 1/M (sample size) has an expected count < 1 and may vanish from the next generation |
| **Functional expressivity** | Model capacity limits — finite networks assign non-zero likelihood outside the true support, or zero likelihood inside it |
| **Functional approximation** | Optimization artifacts — SGD noise, objective choice, floating-point precision |

Each generation adds new instances of all three. Better model expressivity can counteract statistical noise but equally amplifies it — the net effect is almost always deterioration.

---

## Theoretical Results

### Discrete Distributions (Exact Approximation)

With only statistical errors (no expressivity or approximation errors): the Markov chain over distribution parameters converges to one of its absorbing states — all of which are delta functions — with probability 1. Collapse is inevitable regardless of model capacity.

### Gaussian Case (Theorem 3.1, Shumailov et al.)

Original data drawn from D₀ with non-zero variance. Each generation fits a Gaussian from the previous generation's samples:

```
X^n_{i,j} ~ N(μₙ, Σₙ),   fixed sample size each generation

Result:
  E[W₂²(μₙ, D₀)] → ∞       Wasserstein distance from truth diverges
  Σₙ →^{a.s.} 0             Variance collapses to zero almost surely
```

The nth-generation model diverges arbitrarily far from the original distribution, and its variance vanishes. The model degenerates to a point mass.

---

## Empirical Evidence (OPT-125m / Wikitext2)

OPT-125m fine-tuned sequentially on wikitext2; each generation trains on data produced by the previous.

| Setting | Outcome |
|---|---|
| **No original data preserved (5 epochs)** | Perplexity: 34 (gen 0, real data) → 55+ (gen 9). Long-tail tokens vanish from outputs. |
| **10% original data preserved (10 epochs)** | Perplexity degrades only slightly. Human data acts as a stabilizing anchor. |

### Qualitative Output Degradation

Same input prompt across generations:

| Gen | Output character |
|---|---|
| 0 | Coherent historical text about Perpendicular Revival architecture |
| 1–3 | Plausible but drifting — less specific, wrong continent |
| 5 | Off-topic language list: 100+ translation languages |
| 9 | Degenerate repetition: "blue @-@ tailed jackrabbits, red @-@ tailed jackrabbits..." |

**Repetition is a symptom, not the cause:** enforcing a repetition penalty of 2.0 doubles perplexity while doing nothing to prevent structural collapse.

---

## Distinction from Related Concepts

| Concept | Relation |
|---|---|
| **Catastrophic forgetting** | Different mechanism (sequential task training, not generational data poisoning). Different setting. Neither explains the other. |
| **Data poisoning** | Requires a malicious adversary. Model collapse is unintentional and systemic — no adversary needed. |
| **Mode collapse (GANs)** | A specific instance: GAN generators output only a few modes. Model collapse is the general phenomenon. |
| **Reward hacking / Goodhart's Law** | Optimizing a proxy diverges from the true goal. Analogous in structure: the proxy is prior-generation data instead of a reward signal. |
| **Output diversity collapse** | Karpathy's informal observation that any individual LLM sample looks plausible but the output distribution is narrow. Related in spirit; generational collapse is the formalized, multi-generation version. |

---

## Mitigations

| Mitigation | Effect |
|---|---|
| **Preserve real human data** | Even 10% real data per generation dramatically slows collapse. The most effective intervention. |
| **Data provenance tracking** | Label synthetic vs. human content at crawl time; down-weight or filter synthetic content |
| **Watermarking / AI detection** | Detect AI-generated content before it enters training pipelines |
| **Oversample tail content** | Actively seek out rare, niche, underrepresented content to counteract tail erosion |
| **Data diversity audits** | Monitor perplexity and distribution statistics across training generations as early-warning signals |

---

## Strategic Implications

1. **First-mover advantage:** Organizations with large pre-LLM human-generated datasets have a compounding moat. This advantage grows as synthetic content floods the web.

2. **Fairness:** Tail distributions encode marginalized groups and low-frequency phenomena. Their erosion is not merely a capability loss — it is an equity problem.

3. **Scale of the risk:** Human content farms already polluted the web; LLMs automate this at machine speed. Google's response to human content farms (downranking) is orders of magnitude harder to apply at LLM scale.

4. **Human data provenance:** The ability to distinguish human-generated from AI-generated training data is increasingly critical infrastructure — comparable in importance to data labeling.
