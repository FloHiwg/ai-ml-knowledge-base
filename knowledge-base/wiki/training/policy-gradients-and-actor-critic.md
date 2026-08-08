# Policy Gradients and Actor-Critic

**Related:** [[concepts/reinforcement-learning]] · [[training/value-based-reinforcement-learning]] · [[training/model-based-reinforcement-learning]] · [[training/fine-tuning]] · [[training/reasoning-models]]
**Sources:** [[summaries/Reinforcement Learning - Chapter 13 - Policy Learning]]

---

## Direct Policy Learning

Policy-gradient methods learn a differentiable policy `pi(a|s,theta)` directly. This contrasts with value-based methods, which learn `Q(s,a)` and derive action selection from it.

Direct policies naturally represent stochastic behavior, can approach deterministic choices without a fixed epsilon exploration floor, and handle continuous actions by learning distribution parameters such as a Gaussian mean and variance.

## Policy-Gradient Theorem

The theorem expresses the performance gradient without differentiating the policy-induced state distribution:

```text
grad J(theta) proportional to
E_pi[q_pi(S,A) grad log pi(A|S,theta)]
```

This turns sampled states, actions, and action-quality estimates into a stochastic gradient-ascent direction.

## REINFORCE

REINFORCE substitutes the complete sampled return for the unknown action value:

```text
theta <- theta + alpha G_t grad log pi(A_t|S_t,theta)
```

Actions followed by above-zero return are made more likely in proportion to that return. The estimator follows the policy gradient in expectation, but complete episodic returns create high variance and delayed updates.

## Baselines and Advantages

Subtracting an action-independent baseline preserves the expected gradient:

```text
theta <- theta + alpha [G_t - b(S_t)] grad log pi(A_t|S_t,theta)
```

A learned state value is the common baseline. The residual `G_t - V(S_t)` is an advantage-like signal: positive when the action's outcome was better than expected from that state and negative when worse. The baseline changes variance, not the expected update.

## Actor-Critic

Actor-critic replaces the full Monte Carlo return with a learned critic's TD error:

```text
delta = R + gamma V(S') - V(S)

critic: update V to reduce delta
actor:  theta <- theta + alpha delta grad log pi(A|S,theta)
```

The actor is the policy; the critic is the value function assessing its action. This makes learning online and substantially lowers variance, but critic approximation and bootstrapping can bias the policy-gradient estimate. Multi-step critics interpolate between one-step TD and full-return REINFORCE.

## Method Map

| Method | Policy representation | Learning signal | Bias/variance profile |
|---|---|---|---|
| Q-learning | Derived greedy policy | Bootstrapped optimal action value | Off-policy, low-cost update, maximization bias possible |
| REINFORCE | Explicit policy | Complete return | Unbiased gradient direction, high variance |
| REINFORCE + baseline | Explicit policy + state value | Return minus baseline | Same expected gradient, reduced variance |
| Actor-critic | Explicit actor + value critic | TD error or multi-step advantage | Lower variance and online; critic can introduce bias |

## Connection to LLM Post-Training

The actor-critic vocabulary clarifies why removing a critic is a meaningful simplification in methods such as GRPO. More broadly, PPO-style RLHF is policy optimization with value estimation and a KL constraint, while REINFORCE-style methods estimate policy gradients without a learned critic. The classical distinction is about the source of the policy update, not whether the policy happens to be a language model.
