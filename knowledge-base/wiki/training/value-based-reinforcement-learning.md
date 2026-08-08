# Value-Based Reinforcement Learning

**Related:** [[concepts/reinforcement-learning]] · [[training/model-based-reinforcement-learning]] · [[training/policy-gradients-and-actor-critic]] · [[training/continual-learning]]
**Sources:** [[summaries/Reinforcement Learning - Chapters 3-4 - Foundations]] · [[summaries/Reinforcement Learning - Chapters 5-6 - Model-Free Value Learning]]

---

## Model-Free Value Learning

Value-based methods learn how much long-term return to expect from states or state-action pairs, then derive behavior from those estimates. Without a model, action values `Q(s,a)` are especially useful because the agent cannot look ahead through known transition dynamics to compare actions.

## Monte Carlo vs Temporal Difference

| | Monte Carlo | TD(0) |
|---|---|---|
| Target | Complete sampled return `G_t` | `R + gamma V(S')` |
| Bootstraps | No | Yes |
| Update | After episode | Every transition |
| Continuing tasks | Not in the basic form | Natural |
| Main trade-off | Unbiased return sample, often high variance | Biased current target, usually lower variance and online |

The one-step TD error is:

```text
delta = R + gamma V(S') - V(S)
V(S) <- V(S) + alpha delta
```

TD combines Monte Carlo's use of sampled experience with dynamic programming's bootstrapping.

## SARSA: On-Policy Control

SARSA updates from the next action actually selected by the current behavior policy:

```text
Q(S,A) <- Q(S,A) + alpha [R + gamma Q(S',A') - Q(S,A)]
```

Because its target includes exploratory actions, SARSA learns the value of acting with that exploration. Persistent exploration can therefore make it prefer a safer route over a fragile greedy route.

## Q-Learning: Off-Policy Control

Q-learning uses the greedy next action in its target regardless of the action the behavior policy will take:

```text
Q(S,A) <- Q(S,A) + alpha [R + gamma max_a Q(S',a) - Q(S,A)]
```

It directly approximates `q_*` while a separate exploratory behavior policy determines which pairs receive updates. This is why Q-learning is off-policy. It can learn an optimal greedy policy from non-greedy behavior, provided all relevant state-action pairs continue to be visited and step sizes satisfy convergence conditions.

## On-Policy vs Off-Policy

| | On-policy | Off-policy |
|---|---|---|
| Policy learned | Behavior policy | Target policy distinct from behavior |
| Exploration | Part of what is evaluated | Can remain in behavior while target becomes greedy |
| Data reuse | Primarily current-policy data | Can learn from another controller or older data with coverage/correction |
| Difficulty | Simpler and often lower variance | More general but can have high variance or instability |

Off-policy Monte Carlo uses importance sampling to correct the mismatch between target and behavior trajectories. Coverage is essential: the behavior policy must sometimes take every action the target might take.

## Expected SARSA and Double Learning

Expected SARSA backs up the expected next value under a chosen target policy. It reduces action-sampling variance and spans SARSA (target equals behavior) to Q-learning (target is greedy).

Maximizing noisy estimates systematically overestimates action quality. Double Q-learning reduces this maximization bias by using separate estimators for action selection and action evaluation.

## Relationship to Policy Learning

Value-based methods derive a policy from `Q`. [[training/policy-gradients-and-actor-critic|Policy-gradient methods]] instead learn an explicit policy. Actor-critic combines both: the actor selects actions directly, while a value function supplies the learning signal.
