# World Models

**Related:** [[concepts/agi-and-intelligence]] · [[concepts/reinforcement-learning]] · [[training/model-based-reinforcement-learning]] · [[training/pretraining]] · [[architecture/jepa]]
**Sources:** [[summaries/A Path Towards Autonomous Machine Intelligence]] · [[summaries/Reinforcement Learning - Chapter 8 - Models and Planning]]

---

## What is a World Model?

A **world model** is an internal learned representation of how the environment works — an agent's ability to predict the consequences of its actions and of natural world dynamics. It enables prediction, reasoning, planning, counterfactual imagination, and common sense without requiring direct interaction.

**Key insight from animals:** Infants learn enormous amounts of background knowledge by observation alone. They acquire object permanence, intuitive physics, cause-and-effect relationships, and social rules with very few interactions. This accumulated model becomes the basis for rapid skill acquisition later in life.

---

## World Models in AI

| Era | Approach | Status |
|---|---|---|
| 1950s–1970s | Forward models in optimal control (model-predictive control) | Standard procedure, but hand-designed models |
| 1990s | Differentiable world models in RL (Jordan & Rumelhart) | Long neglected but making a comeback |
| 2015–2020 | Learned video prediction (Finn et al., Babaeizadeh et al., etc.) | Low-level predictions, struggled with generative blur/uncertainty |
| 2022+ | **JEPA / H-JEPA** (LeCun) | Non-generative prediction in representation space |

### Why Current LLMs Lack World Models

LLMs learn next-token prediction from text alone. They possess *surprisingly large* background knowledge extracted from writing, but much of human common sense arises from interaction with the physical world — not from reading about it. This makes LLM common sense **shallow and potentially disconnected from physical reality**.

---

## LeCun's Configurable World Model Proposal

The proposed architecture has a **single world model "engine"** that is dynamically configurable by a configurator module for the task at hand. This hypothesis mirrors the idea of a single prefrontal cortex engine in humans, which may explain why humans can only perform one conscious reasoning task at a time.

| Property | Implication |
|---|---|
| **Configurable** | Same knowledge shared across tasks; enables reasoning by analogy |
| **Predictive** | Estimates missing information and plausible future states |
| **Latent-variable** | Captures uncertainty through latent variables, not explicit distributions |
| **Hierarchical** | Multiple timescales via stacked JEPA levels |

---

## Types of Uncertainty in World Models

| Type | Source | Handling mechanism |
|---|---|---|
| **Aleatoric uncertainty** (type 1) | World is intrinsically stochastic | Latent variables sampled from regularizer distribution |
| **Aleatoric uncertainty** (type 2) | Deterministic but chaotic | Same as above; precise prediction infeasible |
| **Aleatoric uncertainty** (type 3) | Deterministic but partially observable | Latent variables encode unobserved state |
| **Epistemic uncertainty** (type 1) | Sensors give partial information | Better perception (learned encoders) |
| **Epistemic uncertainty** (type 2) | Representation lacks sufficient info | Richer, more informative encoder training |
| **Epistemic uncertainty** (type 3) | Model has limited representational power | Architecture scaling / H-JEPA abstraction |
| **Epistemic uncertainty** (type 4) | Model trained on limited data | More SSL training on diverse observations |

---

## Why Generative Models Are Insufficient

The "blurriness" problem: generative models that predict pixels or tokens must represent uncertainty by producing diffuse distributions over the entire high-D output space. This is computationally terrible for video (continuous, high-dimensional).

**JEPA's alternative:** Predict in *representation space*. The encoder decides which aspects of y are predictable and which are noise — discarding the latter. The predictor only needs to model the abstract dependencies, not reconstruct every pixel.

---

## Relation to Planning and Control

The world model sits at the center of **Model-Predictive Control (MPC)** with learned dynamics:

```
Actor proposes action sequence → World Model predicts outcomes → Cost module evaluates → Actor optimizes
```

This is essentially reasoning-by-simulation. All modules are differentiable, so gradient-based optimization can search for optimal actions.

Compare: classical RL (model-free) requires enormous trial counts because each rollout only yields a scalar reward. A learned world model makes learning dramatically more sample-efficient by enabling mental simulation before taking action.

### Classical Model-Based RL Connection

In classical RL, a model is defined operationally by its ability to predict the next state and reward for a state-action pair. [[training/model-based-reinforcement-learning|Model-based RL]] turns those predictions into simulated experience for planning. Dyna-Q shows the minimal loop: real experience updates both values and a model, then model-generated transitions supply extra value updates. Modern world-model research extends the same idea to learned, high-dimensional representations where constructing a useful state and predictive model is itself the central challenge.
