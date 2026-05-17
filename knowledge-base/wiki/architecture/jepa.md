# Joint Embedding Predictive Architecture (JEPA)

**Related:** [[concepts/world-models]] · [[training/self-supervised-learning]] · [[concepts/agi-and-intelligence]] · [[architecture/vision-transformers]]
**Sources:** [[summaries/A Path Towards Autonomous Machine Intelligence]]

---

## What is JEPA?

**Joint Embedding Predictive Architecture (JEPA)** is a **non-generative** architecture for predictive world models introduced by Yann LeCun (2022). Instead of predicting pixels, tokens, or other raw outputs, JEPA predicts **representations** of the future from representations of the present.

The key advantage: encoders can eliminate unpredictable details, and the predictor only needs to model the dependencies that are actually learnable.

---

## Architecture

```
   x              y
   │              │
   ▼              ▼
Enc_x(x)    Enc_y(y)
   │         = s_y
   │              ▲
   └──→ Predictor(·, z) ─┘
            │
          latent
```

### Components

| Component | Role |
|---|---|
| **Enc_x** | Encodes the observed context x into representation s_x. Can be shared or separate from Enc_y. |
| **Enc_y** | Encodes the target y into representation s_y. This encoder determines what aspects of y are predictable vs. noise. |
| **Predictor** | Predicts s_y from s_x, optionally using latent variable z to capture missing information. |
| **Energy** | D(s_y, Predictor(s_x, z)) — prediction error in representation space. |

### Multi-modality handling

Unlike generative models that must explicitly enumerate possibilities, JEPA handles uncertainty via two mechanisms:

1. **Encoder invariance:** Different y values can map to the same s_y (e.g., all tree textures map to one abstract "tree" concept) — they all have the same low energy.
2. **Latent variable z:** When x genuinely underdetermines y, z captures the missing information. Example: car approaching a fork — z ∈ {left, right}.

---

## Training: Non-Contrastive SSL

LeCun argues that contrastive methods (pulling up on negative samples) suffer from the **curse of dimensionality** — the number of contrastive samples needed explodes in high-D spaces. JEPA uses **regularized (non-contrastive) training** instead.

### Four criteria for non-contrastive JEPA training

| Criterion | What it does | Why it matters |
|---|---|---|
| **1. Max info(s_x about x)** | Push s_x to be maximally informative | Prevents informational collapse (constant representations) |
| **2. Max info(s_y about y)** | Push s_y to be maximally informative | Same; keeps encoders from discarding everything |
| **3. Min prediction error** | Make s_y easily predictable from s_x | The actual SSL objective |
| **4. Min info(z)** | Minimize information content of latent z | Prevents z from "stealing" all the prediction work |

Criteria 1, 2, and 4 together prevent collapse without any contrastive samples.

---

## Concrete Instances

| Method | Type | Key idea |
|---|---|---|
| **VICReg** | Non-contrastive SSL | Variance-Invariance-Covariance regularization |
| **Barlow Twins** | Non-contrastive SSL | Redundancy-reduction via cross-correlation matrix |
| **I-JEPA** (follow-up work) | JEPA for images | Self-supervised image representations without augmentation |

The original JEPA paper is a position piece; the specific JEPA architectures (I-JEPA, V-JEPA) were developed in subsequent Meta FAIR work.

---

## Hierarchical JEPA (H-JEPA)

Multiple JEPA levels stacked for multi-timescale prediction:

```
JEPA-1:  Low-level  → Short-term predictions (e.g., next video frame)
JEPA-2:  Abstract   → Mid-term predictions (e.g., trajectory to destination)
JEPA-n:  Conceptual → Long-term predictions (e.g., "arrive at work")
```

**Key mechanism:** Temporal pooling between levels coarse-grains representations. Higher levels discard details that are unpredictable at longer timescales. This creates natural hierarchy matching the structure of human planning:

```
Commute to work
  → Drive to station
    → Walk to car
      → Stand up, walk to door
        → Muscle activation...
```

Each level instantiates lower levels with local conditions. The learned representations at each level are whatever makes the prediction problem tractable at that timescale.

---

## JEPA vs Other Architectures

| | Generative Models (VAE, GPT, diffusion) | JEPA |
|---|---|---|
| Predicts | Raw output (pixels, tokens, waveforms) | Representations |
| Handles uncertainty | Explicit distribution over outputs | Encoder invariance + latent z |
| Irrelevant details | Must be reconstructed | Discarded by encoder |
| Training | Contrastive or likelihood-based | Non-contrastive regularized SSL |
| Dimensionality | Struggles with high-D continuous (video) | Works in compact latent space |

---

## Relation to Existing Work in Wiki

JEPAs are implemented as **non-generative energy-based models**. The encoders are typically deep neural nets (transformers, convnets, etc.), and the predictor can use transformer-like attention architectures. See [[architecture/transformer]] for the underlying architecture details and [[concepts/world-models]] for the broader context.
