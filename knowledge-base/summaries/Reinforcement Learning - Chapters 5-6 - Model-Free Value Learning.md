# Reinforcement Learning - Chapters 5-6 - Model-Free Value Learning

**Source:** [[raw/books/Reinforcement Learning - Chapters 5-6 - Model-Free Value Learning.pdf]]
**Original:** [Reinforcement Learning: An Introduction (2nd ed.)](http://incompleteideas.net/book/RLbook2020.pdf)
**Author:** Richard S. Sutton and Andrew G. Barto
**Coverage:** Chapters 5-6, book pages 91-140 (source PDF pages 113-162)
**Related:** [[summaries/Reinforcement Learning - Chapters 3-4 - Foundations]] · [[summaries/Reinforcement Learning - Chapter 8 - Models and Planning]] · [[summaries/Reinforcement Learning - Chapter 13 - Policy Learning]] · [[training/value-based-reinforcement-learning]]

---

## Core Idea

Monte Carlo (MC) and temporal-difference (TD) methods learn values directly from experience without requiring transition probabilities. MC uses complete sampled returns and does not bootstrap; TD combines sampled experience with bootstrapping from a current value estimate. SARSA and Q-learning extend one-step TD to on-policy and off-policy control. *(Chapter 5 introduction; Chapter 6 introduction)*

---

## Three Ways to Update Values

| Method | Target | Model required? | Bootstraps? | Update timing | Source |
|---|---|---:|---:|---|---|
| Dynamic programming | Expected `R + gamma V(S')` over all successors | Yes, distribution model | Yes | Sweeps/planning updates | Ch. 6 introduction; §6.1 |
| Monte Carlo | Complete sampled return `G_t` | No | No | After episode termination | §§5.1, 5.10 |
| TD(0) | Sampled `R_{t+1} + gamma V(S_{t+1})` | No | Yes | Every transition | §§6.1-6.2 |

MC estimates a value by averaging returns observed after visits to a state or state-action pair. First-visit MC uses only the first occurrence per episode; every-visit MC uses all occurrences. Because action values expose alternatives without a model, MC control estimates `q_pi(s,a)` and maintains exploration while alternating evaluation and improvement through GPI. *(§§5.1-5.4)*

## On-Policy and Off-Policy Learning

An **on-policy** method evaluates or improves the same policy that generates behavior. An **off-policy** method separates the **target policy** being learned from the more exploratory **behavior policy** producing data. Off-policy learning requires coverage: every action possible under the target policy must have nonzero probability under the behavior policy. *(§5.5)*

MC corrects the policy mismatch with importance-sampling ratios. Ordinary importance sampling is unbiased in the first-visit case but can have unbounded or infinite variance; weighted importance sampling is biased initially but its bias vanishes asymptotically and its variance is usually much lower. This illustrates the extra statistical difficulty of off-policy learning. *(§§5.5-5.7)*

## Temporal-Difference Learning

TD(0) updates immediately after one transition:

```text
delta_t = R_{t+1} + gamma V(S_{t+1}) - V(S_t)
V(S_t) <- V(S_t) + alpha delta_t
```

The TD error `delta_t` measures inconsistency between the current estimate and the one-step bootstrapped target. TD is online, works for continuing tasks, and can learn before an episode ends. In tabular prediction it converges to `v_pi` under standard step-size conditions; empirically it often learns faster than constant-step-size MC on stochastic tasks. *(§§6.1-6.3)*

## SARSA and Q-Learning

Both algorithms learn action values online, but their targets encode different policies:

```text
SARSA:
Q(S,A) <- Q(S,A) + alpha [R + gamma Q(S',A') - Q(S,A)]

Q-learning:
Q(S,A) <- Q(S,A) + alpha [R + gamma max_a Q(S',a) - Q(S,A)]
```

| | SARSA | Q-learning |
|---|---|---|
| Policy relation | On-policy | Off-policy |
| Target | Value of the action actually selected next | Value of the greedy next action |
| Learns | Value of its exploratory behavior policy | Optimal action-value function, independent of behavior policy |
| Practical consequence | Accounts for exploration risk | Can learn a risky greedy optimum while behaving exploratorily |
| Source | §6.4 | §6.5 |

The cliff-walking example makes the distinction concrete: with persistent epsilon-greedy exploration, SARSA learns a longer, safer route because exploratory actions are part of the policy it evaluates. Q-learning learns values for the shortest greedy route along the cliff, even though exploratory deviations make its online return worse. If exploration decays, both can converge to the optimal policy. *(Example 6.6)*

**Expected SARSA** replaces the sampled next action with its expectation under a target policy. It reduces variance relative to SARSA and includes Q-learning as the special case where the target is greedy. *(§6.6)*

## A Key Estimation Failure

Maximizing over noisy action-value estimates produces positive **maximization bias**. Double learning reduces it by using one estimate to choose the maximizing action and another independent estimate to evaluate that choice; Double Q-learning alternates which estimator plays each role. *(§6.7)*

---

## Key Takeaways

- MC learns from complete episodes; TD learns one step at a time by combining sampling with bootstrapping. *(§§5.1, 6.1)*
- Model-free control needs action values because no model is available for one-step lookahead. *(§5.2)*
- On-policy methods learn about the behavior they execute; off-policy methods learn about a distinct target policy and need coverage or correction. *(§5.5)*
- SARSA's target includes exploratory behavior; Q-learning's target is greedy regardless of behavior. *(§§6.4-6.5)*
- Off-policy flexibility brings variance and stability challenges, while maximization itself can bias value targets. *(§§5.5, 6.7)*
