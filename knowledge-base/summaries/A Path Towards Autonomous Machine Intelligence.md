# A Path Towards Autonomous Machine Intelligence

**Source:** [[raw/books/path_towards_autonomous_mach.pdf]]
**Author:** Yann LeCun (Courant NYU / Meta)  
**Year:** 2022 (version 0.9.2)  
**Type:** Position paper / Cognitive architecture proposal  
**Related:** [[concepts/agi-and-intelligence]] · [[architecture/jepa]] · [[concepts/world-models]] · [[training/model-based-reinforcement-learning]] · [[summaries/Reinforcement Learning - Chapter 8 - Models and Planning]] · [[training/pretraining]]

---

## Core Thesis

Current ML systems require enormous supervised data and RL trials to match human reliability in real-world tasks. Humans and animals learn hierarchies of predictive **world models** through observation, enabling fast skill acquisition, reasoning, planning, and common sense. This paper proposes a cognitive architecture and training paradigm where an agent learns a **configurable predictive world model** via **self-supervised learning**, drives behavior through **intrinsic motivation**, and builds hierarchical abstractions through **non-contrastive JEPA training**.

---

## The Three Main Challenges

| Challenge | What it asks | Proposed solution |
|---|---|---|
| **1. Learning from observation** | How can machines learn to represent, predict, and act mostly by observation? | Self-supervised learning of predictive world models without interaction |
| **2. Differentiable reasoning** | How to reason and plan in ways compatible with gradient-based learning? | Energy-minimization / model-predictive control with learned cost & world model |
| **3. Hierarchical abstraction** | How to represent percepts and action plans at multiple timescales? | Hierarchical JEPA (H-JEPA) stack with temporal pooling |

---

## Proposed Cognitive Architecture

All modules are differentiable and most are trainable. The **configurator** primes all other modules for a given task.

```
Inputs → Perception → World Model → Cost Module → Actor → Actions
              ↕           ↕           ↕
        Short-term Memory (associative: stores state/cost triplets)
```

| Module | Function | Brain analog (speculative) |
|---|---|---|
| **Perception** | Extracts hierarchical state representation from sensors | Sensory + association cortex |
| **World Model** | Estimates missing state info; predicts future states under imagined action sequences | Prefrontal cortex |
| **Cost Module** | <= Intrinsic Cost (IC) + Trainable Critic (TC) | Amygdala (IC), PFC reward prediction (TC) |
| **Actor** | Proposes and optimizes action sequences (Mode-2) or produces reactive actions (Mode-1) | Premotor cortex |
| **Short-term Memory** | Associative key-value store of (time, state, energy) triplets | Hippocampus |
| **Configurator** | Modulates parameters/attention of all modules for the current task | Executive control / attention |

### Mode-1 vs Mode-2 Behavior

| Mode | Description | Properties |
|---|---|---|
| **Mode-1** | Reactive — single forward pass through a policy module | Fast, no world model; multiple modules can run in parallel |
| **Mode-2** | Deliberative — world model predicts outcomes under imagined action sequences; actor optimizes via energy minimization | Onerous; agent can only do one complex task at a time; MPC-style planning with receding horizon |

**Learning from deliberation to reaction:** Policy modules (Mode-1) are trained to approximate the output of Mode-2 planning via minimizing divergence `D(a_optimal, A(s[t]))` — a form of amortized inference.

---

## The Cost Module

```
C(s) = IC(s) + TC(s)
IC(s) = Σ u_i · IC_i(s)        (immutable, defines basic drives)
TC(s) = Σ v_j · TC_j(s)        (trainable, predicts future intrinsic cost)
```

**Four ways to specify agent behavior:**
1. Hard-wire specific behaviors (brittle)
2. Design objective function → agent finds optimal policy (preferred for robustness)
3. Imitation learning / direct supervision (Mode-1)
4. Inverse RL — infer objective from expert behavior (builds TC submodule for Mode-2)

The intrinsic cost module is **immutable** (not trainable) to prevent uncontrolled behavioral drift. Includes: pain/pleasure signals, drives to learn, curiosity, social drives (empathy analogs).

---

## Energy-Based Models (EBM) & Self-Supervised Learning

Training the world model is prototypical **SSL**. LeCun argues for **non-contrastive, regularized EBMs** over contrastive methods due to the **curse of dimensionality** — the number of contrastive samples needed grows exponentially with representation dimension.

### Contrastive vs Regularized Methods

| Approach | Mechanism | Key limitation |
|---|---|---|
| **Contrastive** | Push down energy on data; pull up on hallucinated negative samples | Expensive in high-D; relies on contrastive sample generation quality |
| **Regularized** | Push down on data; minimize volume of low-energy regions | Regularizer design is critical; avoids exponential negatives |

Examples: contrastive (InfoNCE, SimCLR, MoCo); regularized (VICReg, Barlow Twins, VAE).

---

## Joint Embedding Predictive Architecture (JEPA)

The **centerpiece** of the paper. A **non-generative** architecture that predicts representations instead of pixels/tokens.

```
x → Enc_x → s_x
                  → Predictor(s_x, z) → ŝ_y
y → Enc_y → s_y           ↑
                       latent variable
Energy: D(s_y, Predictor(s_x, z))
```

**Advantage over generative models:** Predicts in representation space, so encoders can eliminate irrelevant details. Generative models must reconstruct everything, including unpredictable noise.

### Multi-modality via two mechanisms
1. **Encoder invariance:** Multiple y's map to same s_y → same energy
2. **Latent variable z:** Captures information missing from x that is needed to predict y (e.g., which branch a car takes at a fork)

### Non-Contrastive JEPA Training (4 criteria)
1. Maximize information content of s_x about x
2. Maximize information content of s_y about y
3. Make s_y predictable from s_x (prediction loss)
4. Minimize information content of latent z

Criteria 1, 2, 4 together prevent collapse (no contrastive samples needed).

**Concrete examples:** VICReg and Barlow Twins are non-contrastive JEPA variants.

---

## Hierarchical JEPA (H-JEPA)

JEPA stacks for multi-timescale prediction:

| Level | Timescale | Representation | Example |
|---|---|---|---|
| JEPA-1 | Short | Low-level details | Trajectory details over next seconds |
| JEPA-2 | Long | High-level abstractions | "Arrive at work within 30 min" (ignores trajectory details) |
| JEPA-n | Very long | Coarse-grained | Multi-day plans |

Irrelevant details for long-term prediction are eliminated by encoder invariance at higher levels. Enables **hierarchical planning**: commute → drive to station → walk to door → muscle control, each level instantiating lower levels with local conditions.

### Hierarchical Planning in Uncertainty

Real environments require handling uncertainty via latent variables sampled from distributions (regularizers). With k discrete latent values at each step, trajectories grow as k^t — requiring directed search and pruning. Multiple trajectories allow minimizing expected cost or risk-sensitive objectives.

---

## Why Scaling Is Not Enough

LeCun takes a clear position against three common hypotheses:

### 1. Scaling is not enough
LLMs are generative latent-free models trained via contrastive masking (denoising autoencoders). They represent uncertainty as probability distributions over discrete tokens — fine for text, but **unsuitable for continuous high-D signals like video**. They also lack abstract latent variables required for exploring multiple interpretations of a percept.

### 2. Reward is not enough
Reinforcement learning is extremely sample-inefficient because scalar rewards provide low-information feedback. Model-based RL is better but most parameters are trained to predict world observations, not reward. The reward plays a relatively minor role in learning the world model itself.

### 3. Symbols may not be needed
Reasoning as energy minimization / constraint satisfaction can approximate symbolic manipulation. Gradient-based methods work when world model training discovers continuous relaxations of discrete choices. Discontinuous action spaces may still require gradient-free search (MCTS, DP, etc.).

---

## Common Sense as a Byproduct of World Models

Common sense = collection of world models from low to high abstraction. It emerges from learning the self-consistency and mutual dependencies of observations, allowing agents to:
- Fill in missing information (temporal/spatial)
- Dismiss inconsistent interpretations of ambiguous percepts
- Predict consequences of actions without trial-and-error

LeCun speculates that H-JEPA trained on sensory data could eventually exhibit common sense at the level of a house cat — far beyond current LLMs, which learn from text alone and lack grounded physical experience.

---

## Key Takeaways

- **World models are the missing ingredient** for human-level AI; most learning should happen through observation (SSL), not reward
- **JEPA is non-generative** — predicts representations, not pixels/tokens, allowing irrelevant details to be discarded
- **Non-contrastive SSL** (VICReg, Barlow Twins) scales better than contrastive methods for high-D continuous signals
- **Hierarchical JEPA** enables multi-timescale planning and abstraction, matching animal/human cognitive capabilities
- **The configurator** gives the agent a single, dynamically configurable world model "engine" for any task — sharing knowledge across domains
- **LLMs and pure RL are insufficient** — one lacks grounded world models, the other is too sample-inefficient
- **Emotion analogs will emerge** in such agents because cost-driven optimization creates "emotions" as intrinsic cost or anticipated critic outcomes
