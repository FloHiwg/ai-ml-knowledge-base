# Reinforcement Learning - Chapters 3-4 - Foundations

**Source:** [[raw/books/Reinforcement Learning - Chapters 3-4 - Foundations.pdf]]
**Original:** [Reinforcement Learning: An Introduction (2nd ed.)](http://incompleteideas.net/book/RLbook2020.pdf)
**Author:** Richard S. Sutton and Andrew G. Barto
**Coverage:** Chapters 3-4, book pages 47-90 (source PDF pages 69-112)
**Related:** [[summaries/Reinforcement Learning - Chapters 5-6 - Model-Free Value Learning]] · [[summaries/Reinforcement Learning - Chapter 8 - Models and Planning]] · [[summaries/Reinforcement Learning - Chapter 13 - Policy Learning]] · [[concepts/reinforcement-learning]]

---

## Core Idea

A finite Markov decision process (MDP) formalizes sequential decision-making through states, actions, rewards, and transition dynamics. Policies determine behavior; value functions turn delayed consequences into local estimates; Bellman equations express the recursive consistency those estimates must satisfy. Dynamic programming (DP) converts the Bellman equations into model-based planning algorithms. *(Chapter 3 introduction; Chapter 4 introduction)*

---

## The MDP Interface

At time step `t`, the agent observes `S_t`, selects `A_t`, and receives the next reward and state, `R_{t+1}, S_{t+1}`. A finite MDP is characterized by the joint dynamics:

```text
p(s', r | s, a) = Pr{S_{t+1}=s', R_{t+1}=r | S_t=s, A_t=a}
```

The state has the **Markov property** when it contains all information from the interaction history that matters for predicting the future. The agent-environment boundary marks the limit of the agent's direct control, not the limit of its knowledge. *(§3.1, eqs. 3.1-3.6)*

Rewards specify **what** is desired, not **how** to achieve it. The reward hypothesis frames a goal as maximizing expected cumulative scalar reward; encoding preferred intermediate behavior as reward can create unintended solutions. *(§3.2)*

## Returns, Policies, and Values

For discounted tasks, the return is the recursively defined sum:

```text
G_t = R_{t+1} + gamma R_{t+2} + ... = R_{t+1} + gamma G_{t+1}
```

Episodic tasks end in a terminal state; continuing tasks do not. Discounting (`0 <= gamma <= 1`) keeps continuing returns finite and controls how strongly later rewards matter. An absorbing terminal state with zero subsequent rewards gives one notation for both settings. *(§§3.3-3.4, eqs. 3.7-3.11)*

A policy `pi(a|s)` maps each state to a probability distribution over actions. Its two main value functions are:

```text
v_pi(s)    = E_pi[G_t | S_t=s]
q_pi(s,a)  = E_pi[G_t | S_t=s, A_t=a]
```

`v_pi` evaluates states under the policy; `q_pi` evaluates taking a particular action and then following the policy. Action values can support action selection without a model because they cache the result of a one-step lookahead. *(§§3.5-3.6, eqs. 3.12-3.16)*

## Bellman Equations

The Bellman expectation equation decomposes a state's value into expected immediate reward plus discounted successor value:

```text
v_pi(s) = sum_a pi(a|s) sum_{s',r} p(s',r|s,a) [r + gamma v_pi(s')]
```

The Bellman optimality equation replaces the policy-weighted average over actions with a maximum:

```text
v_*(s)   = max_a sum_{s',r} p(s',r|s,a) [r + gamma v_*(s')]
q_*(s,a) = sum_{s',r} p(s',r|s,a) [r + gamma max_{a'} q_*(s',a')]
```

For a finite MDP, the optimal value functions are unique, although multiple optimal policies may exist. A policy greedy with respect to `v_*` or `q_*` is optimal because the values already incorporate long-term consequences. *(§§3.5-3.6, eqs. 3.14 and 3.18-3.20)*

## Dynamic Programming as Planning

DP assumes a complete model `p(s',r|s,a)` and repeatedly applies **expected updates** over all possible one-step outcomes. It is therefore model-based planning, and a theoretical template for later methods that approximate the same effect with samples or incomplete models. *(Chapter 4 introduction; §4.1)*

| Method | Repeated operation | Result | Source |
|---|---|---|---|
| Policy evaluation | Apply the Bellman expectation update for a fixed policy | `V -> v_pi` | §4.1 |
| Policy improvement | Make the policy greedy with respect to its current value function | A policy at least as good as the old one | §4.2 |
| Policy iteration | Alternate complete evaluation and improvement | Optimal policy and value function | §4.3 |
| Value iteration | Apply one optimality update per state, combining truncated evaluation and improvement | `V -> v_*`, then extract a greedy policy | §4.4 |
| Asynchronous DP | Update states in a flexible order rather than full sweeps | Focus computation where it matters | §4.5 |

## Generalized Policy Iteration

**Generalized policy iteration (GPI)** abstracts the common loop: one process makes the value function more consistent with the current policy, while another makes the policy greedier with respect to the current value function. The processes can alternate at any granularity; when both stabilize, the Bellman optimality condition holds. This pattern also organizes Monte Carlo, TD, and planning methods. *(§4.6)*

DP's limitations are the need for an accurate model and computation that scales with the state space. Its strengths are conceptual clarity and reliable convergence for finite MDPs. Even when exact optimality is infeasible, Bellman updates and GPI define what later RL algorithms approximate. *(§§3.7, 4.7-4.8)*

---

## Key Takeaways

- An MDP makes delayed decision consequences explicit through transition dynamics and returns. *(§§3.1-3.4)*
- Values translate long-term expected return into state-local or state-action-local quantities. *(§3.5)*
- Bellman equations are recursive consistency conditions; optimality equations replace policy averaging with maximization. *(§§3.5-3.6)*
- DP is model-based planning through expected Bellman updates. *(Chapter 4)*
- GPI - evaluation and improvement interacting at any granularity - is the shared control pattern across much of RL. *(§4.6)*
