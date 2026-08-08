# Reinforcement Learning

**Related:** [[training/value-based-reinforcement-learning]] · [[training/model-based-reinforcement-learning]] · [[training/policy-gradients-and-actor-critic]] · [[concepts/world-models]] · [[training/continual-learning]]
**Sources:** [[summaries/Reinforcement Learning - Chapters 3-4 - Foundations]] · [[summaries/Reinforcement Learning - Chapters 5-6 - Model-Free Value Learning]] · [[summaries/Reinforcement Learning - Chapter 8 - Models and Planning]] · [[summaries/Reinforcement Learning - Chapter 13 - Policy Learning]]

---

## What Reinforcement Learning Solves

Reinforcement learning (RL) learns how to act through interaction so as to maximize expected cumulative reward. Unlike supervised learning, feedback evaluates consequences rather than prescribing the correct action. The central difficulty is that actions affect not only immediate reward but also later states and future opportunities.

## Markov Decision Processes

A finite MDP specifies:

- states `S`: the information used to make decisions
- actions `A(s)`: choices available in each state
- rewards `R`: scalar feedback defining the objective
- dynamics `p(s',r|s,a)`: the distribution of the next state and reward
- discount `gamma`: how strongly later rewards contribute to return

The state is Markov when it contains everything from the past that matters for predicting future rewards and transitions. A policy `pi(a|s)` maps a state to action probabilities.

## Returns and Value Functions

The discounted return is:

```text
G_t = R_{t+1} + gamma G_{t+1}
```

Value functions summarize expected long-term return:

```text
v_pi(s)   = E_pi[G_t | S_t=s]
q_pi(s,a) = E_pi[G_t | S_t=s, A_t=a]
```

State values require either a model or a separate policy mechanism to choose actions. Action values make choices local: select an action with a high `q(s,a)` without explicitly simulating its successors.

## Bellman Structure

Bellman equations say that a value must be consistent with immediate reward plus successor value. The expectation equation evaluates a fixed policy; the optimality equation chooses the best action:

```text
v_pi(s) = sum_a pi(a|s) sum_{s',r} p(s',r|s,a) [r + gamma v_pi(s')]

q_*(s,a) = sum_{s',r} p(s',r|s,a) [r + gamma max_{a'} q_*(s',a')]
```

Most classical RL methods differ in how they approximate these backups: exact expectations or samples, complete returns or bootstrapped estimates, real or simulated experience.

## The Main Method Families

| Family | What it learns/uses | Representative methods |
|---|---|---|
| Model-based value planning | Environment model plus values/policy | Dynamic programming, Dyna-Q, prioritized sweeping |
| Model-free value learning | Values directly from experience | Monte Carlo, TD, SARSA, Q-learning |
| Direct policy learning | Parameterized action distribution | REINFORCE, policy gradients |
| Actor-critic | Explicit policy plus learned value critic | One-step and multi-step actor-critic |

The categories are not mutually exclusive. Dyna combines model-free Q-learning updates with a learned model; actor-critic combines a policy-based actor with a value-based critic.

## Generalized Policy Iteration

Generalized policy iteration (GPI) is the shared control pattern:

```text
evaluate current policy -> improve policy from values -> repeat
```

Evaluation and improvement can be complete, partial, alternating, or interleaved at each time step. Dynamic programming, Monte Carlo control, SARSA, Q-learning, and many planning methods can all be understood as variants of this interaction.

## Core Distinctions

- **Model-based vs model-free:** whether updates can use predicted transitions from a model or only experienced transitions.
- **Value-based vs policy-based:** whether behavior is derived from learned values or represented by an explicit learned policy.
- **On-policy vs off-policy:** whether the learned target is the same policy that generated the data.
- **Monte Carlo vs bootstrapping:** whether an update waits for a complete return or uses a current successor estimate.
- **Expected vs sample update:** whether a backup averages all modeled outcomes or uses one transition.

These are independent axes, not a single ladder of algorithms. See the related training pages for the mechanics and trade-offs of each family.
