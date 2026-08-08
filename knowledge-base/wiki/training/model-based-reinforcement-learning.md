# Model-Based Reinforcement Learning

**Related:** [[concepts/reinforcement-learning]] · [[concepts/world-models]] · [[training/value-based-reinforcement-learning]] · [[training/policy-gradients-and-actor-critic]]
**Sources:** [[summaries/Reinforcement Learning - Chapters 3-4 - Foundations]] · [[summaries/Reinforcement Learning - Chapter 8 - Models and Planning]] · [[summaries/A Path Towards Autonomous Machine Intelligence]]

---

## What Makes RL Model-Based?

Model-based RL uses a model that predicts the next state and reward from a state-action pair. The model may return a full probability distribution or generate one sampled transition. Planning uses those predictions to improve a value function or policy before additional real interaction.

```text
real experience -> model learning -> simulated experience -> value/policy updates
       \---------------------------------------------------> direct updates
```

Model-free methods update only from actual experience. Model-based methods can reuse each real transition indirectly through many simulated planning updates, improving sample efficiency at the cost of computation and exposure to model error.

## Dynamic Programming

Dynamic programming is the idealized model-based baseline: given exact transition probabilities, it evaluates and improves policies with expected Bellman updates. Policy iteration alternates full evaluation and improvement; value iteration interleaves them through optimality updates. Exact DP becomes impractical when the model is unknown or the state space is too large.

## Dyna-Q

Dyna-Q integrates four processes:

1. act in the environment
2. update `Q` from the real transition
3. update a learned transition/reward model
4. sample the model and apply extra Q-learning updates

The same update rule is the final common path for learning and planning; only the source of the transition differs. More planning steps per real step trade compute for fewer environmental interactions.

## Model Error and Exploration

Planning compounds whatever the model predicts. An optimistic error often causes the agent to test and correct it; a pessimistic stale model may prevent the agent from discovering that an action has improved. Dyna-Q+ adds a recency-based exploration bonus during planning so that long-untried actions are reconsidered.

## Prioritized Sweeping

Random model samples often produce negligible updates. Prioritized sweeping focuses the planning budget:

- rank state-action pairs by the magnitude of their pending Bellman update
- update the largest error first
- use the model's predecessor links to propagate the change backward
- stop when changes fall below a threshold or the compute budget ends

This can spread newly discovered reward information through the relevant state space far faster than uniform Dyna planning.

## Planning Choices

| Dimension | Options |
|---|---|
| Model output | Full distribution vs sampled transition |
| Backup | Expected vs sample update |
| Search focus | Uniform, predecessor priority, or on-policy trajectory |
| Timing | Background planning vs planning for the current decision |
| Memory | Persistent global values vs temporary search-tree values |

Sample updates are noisy but cheap; expected updates are exact under the model but cost roughly in proportion to the branching factor. On large problems, many cheap focused updates can be more useful than a few exhaustive ones.

## Relationship to World Models

In classical tabular RL, a model is operationally anything that predicts `(next state, reward)` well enough to generate planning updates. [[concepts/world-models|World-model research]] addresses the harder representation problem: learning predictive state abstractions and dynamics from high-dimensional observations. A learned world model becomes useful for control when its predictions are connected to action-conditioned planning, values, or costs.
