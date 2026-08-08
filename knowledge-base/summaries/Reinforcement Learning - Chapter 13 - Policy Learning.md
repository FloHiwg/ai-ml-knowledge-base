# Reinforcement Learning - Chapter 13 - Policy Learning

**Source:** [[raw/books/Reinforcement Learning - Chapter 13 - Policy Learning.pdf]]
**Original:** [Reinforcement Learning: An Introduction (2nd ed.)](http://incompleteideas.net/book/RLbook2020.pdf)
**Author:** Richard S. Sutton and Andrew G. Barto
**Coverage:** Chapter 13, book pages 321-338 (source PDF pages 343-360)
**Related:** [[summaries/Reinforcement Learning - Chapters 3-4 - Foundations]] · [[summaries/Reinforcement Learning - Chapters 5-6 - Model-Free Value Learning]] · [[training/policy-gradients-and-actor-critic]] · [[training/reasoning-models]]

---

## Core Idea

Policy-gradient methods learn a differentiable parameterized policy directly, ascending an estimate of how policy parameters affect expected return. REINFORCE supplies a Monte Carlo gradient estimator; a state-dependent baseline reduces its variance without changing its expectation; actor-critic methods replace the full return with a bootstrapped critic estimate for online, lower-variance learning. *(Chapter 13 introduction; §§13.2-13.5)*

---

## Why Learn the Policy Directly?

A policy `pi(a|s, theta)` assigns action probabilities without requiring action values at decision time. For discrete actions, a common parameterization applies softmax to learned action preferences; for continuous actions, the policy can learn the parameters of a distribution such as a Gaussian. *(§§13.1, 13.7)*

Direct policy parameterization can represent an optimal stochastic policy, approach determinism without a fixed epsilon exploration floor, encode useful prior structure, and be simpler than approximating the corresponding action-value function. Its smooth dependence on parameters also supports gradient-based convergence arguments that discontinuous epsilon-greedy action selection does not. *(§§13.1-13.2)*

## Policy-Gradient Theorem

For episodic performance `J(theta) = v_pi(s_0)`, the policy-gradient theorem gives a gradient proportional to:

```text
grad J(theta)
  proportional to sum_s mu(s) sum_a q_pi(s,a) grad pi(a|s,theta)
```

Equivalently, using the log-derivative identity:

```text
grad J(theta)
  proportional to E_pi[q_pi(S,A) grad log pi(A|S,theta)]
```

The crucial result is that the expression does **not** require differentiating the state-visitation distribution, even though that distribution changes with the policy. A corresponding theorem holds for continuing tasks under the steady-state distribution. *(§§13.2, 13.6; eqs. 13.5-13.6)*

## REINFORCE

Replacing the unknown action value with the sampled complete return produces the episodic Monte Carlo update:

```text
theta <- theta + alpha G_t grad log pi(A_t | S_t, theta)
```

The update increases the probability of sampled actions in proportion to their return. It is an unbiased stochastic policy-gradient direction under the chapter's assumptions and has good convergence properties for suitable step sizes, but complete returns make it high variance and restrict the basic form to episodic, retrospective updates. *(§13.3, eq. 13.8)*

## Baselines Reduce Variance

Any state-dependent baseline `b(s)` that does not depend on the action can be subtracted without changing the expected policy gradient:

```text
theta <- theta + alpha [G_t - b(S_t)] grad log pi(A_t | S_t, theta)
```

The natural baseline is a learned state value `v_hat(S_t,w)`. The difference `G_t - v_hat(S_t,w)` says whether the sampled action did better or worse than expected from that state. It preserves the gradient expectation while often reducing variance enough to learn much faster. *(§13.4, eqs. 13.10-13.11)*

## Actor-Critic

REINFORCE with a value baseline still waits for the complete return. A one-step actor-critic instead uses the TD error:

```text
delta_t = R_{t+1} + gamma v_hat(S_{t+1},w) - v_hat(S_t,w)

critic: w     <- w + alpha_w delta_t grad v_hat(S_t,w)
actor:  theta <- theta + alpha_theta delta_t grad log pi(A_t|S_t,theta)
```

The **actor** is the learned policy; the **critic** is the learned value function that assesses the actor's action. Bootstrapping introduces bias into the gradient estimate but reduces variance and makes learning fully online and incremental. Multi-step returns and eligibility traces provide intermediate bias-variance choices. *(§13.5, eqs. 13.12-13.14)*

## Value-Based vs Policy-Based Learning

| | Value-based | Policy-gradient | Actor-critic |
|---|---|---|---|
| Learned object | `Q(s,a)` (or `V` plus a model) | Explicit `pi(a|s,theta)` | Policy plus value function |
| Action selection | Derived from values | Directly from policy | Directly from actor |
| Stochastic policies | Awkward with greedy value selection | Natural | Natural |
| Main estimate | Bellman/return target for value | Return-weighted score-function gradient | Critic-weighted policy gradient |
| Typical trade-off | Simple low-cost decisions after learning | Unbiased MC gradient can be high variance | Lower variance and online updates, but critic can introduce bias |
| Source | Chs. 3, 5-6 context | §§13.1-13.4 | §13.5 |

---

## Key Takeaways

- Policy-gradient methods optimize a parameterized policy rather than deriving behavior from action values. *(§13.1)*
- The policy-gradient theorem removes the need to differentiate the policy-induced state distribution. *(§13.2)*
- REINFORCE is a direct Monte Carlo policy-gradient estimator and is correspondingly high variance. *(§13.3)*
- A state-dependent, action-independent baseline reduces variance without biasing the expected gradient. *(§13.4)*
- Actor-critic uses a learned value function to provide online TD assessments of the policy's actions, trading some bias for much lower variance. *(§13.5)*
