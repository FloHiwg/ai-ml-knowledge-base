# Reinforcement Learning Reading List: SLAP, Q-Learning, Models, and Policies

**Query:** I want to add some more documents about slap, q learning with model and policy. Find good articles and papers as resources for my wiki

---

## Answer

The strongest addition is not a set of isolated algorithm pages, but a small collection that makes two independent RL distinctions clear:

| Uses an environment model? | What the agent learns | Representative resources |
|---|---|---|
| Model-free | Action values / Q-function | Watkins & Dayan; DQN |
| Model-free | Explicit policy | Policy Gradient Theorem |
| Model-free | Policy and Q-function | Soft Actor-Critic |
| Model-based | Model plus values and/or policy | Dyna; MuZero; DreamerV3 |
| Hybrid planning + RL | Abstract planner plus learned shortcut policies | SLAP |

This taxonomy was external research used to identify a knowledge-base gap. The wiki already covered learned world models and model-predictive control in [[../wiki/concepts/world-models]], on-policy RL in [[../wiki/training/continual-learning]], and PPO/GRPO in LLM post-training in [[../wiki/training/fine-tuning]] and [[../wiki/training/reasoning-models]]. The selected Sutton & Barto chapters have now supplied the classical foundation connecting MDPs, Bellman equations, value learning, planning, and direct policy learning.

### Processing status

Sutton & Barto Chapters 3-6, 8, and 13 are processed as four source bundles and integrated into:

- [[../wiki/concepts/reinforcement-learning]]
- [[../wiki/training/value-based-reinforcement-learning]]
- [[../wiki/training/model-based-reinforcement-learning]]
- [[../wiki/training/policy-gradients-and-actor-critic]]

The remaining papers below are still useful as deeper primary sources and modern extensions; they no longer need to carry the introductory taxonomy by themselves.

### Recommended core sources

#### 1. OpenAI Spinning Up — “Kinds of RL Algorithms”

- **Type:** Explanatory article / taxonomy
- **Link:** [Part 2: Kinds of RL Algorithms](https://spinningup.openai.com/en/latest/spinningup/rl_intro2.html)
- **Why add it:** The clearest single bridge between model-free vs model-based and policy optimization vs Q-learning. It also shows why actor-critic methods sit between the value-based and policy-based families.
- **Best wiki contribution:** A new overview page such as `training/reinforcement-learning.md`.
- **Priority:** Highest; process this first.

#### 2. Sutton & Barto — *Reinforcement Learning: An Introduction*

- **Type:** Textbook / reference
- **Link:** [Official author-hosted second edition](http://incompleteideas.net/book/RLbook2020.pdf)
- **Why add it:** The canonical foundation for MDPs, policies, returns, value functions, Bellman equations, temporal-difference learning, Q-learning, planning, Dyna, and policy gradients.
- **Best wiki contribution:** Ground-truth definitions and notation shared across all RL pages.
- **Priority:** Highest, but process selected chapters rather than the entire book at once: Chapters 3–6, 8, and 13.

#### 3. Watkins & Dayan (1992) — “Q-learning”

- **Type:** Foundational paper
- **Link:** [Publisher page and DOI](https://doi.org/10.1007/BF00992698)
- **Why add it:** The original concise source for tabular Q-learning and its convergence conditions. It anchors the distinction between an action-value function and the greedy policy derived from it.
- **Best wiki contribution:** A dedicated `training/q-learning.md` page.
- **Priority:** Highest.

#### 4. Sutton (1990) — “Integrated Architectures for Learning, Planning, and Reacting Based on Approximating Dynamic Programming”

- **Type:** Foundational paper
- **Link:** [Paper PDF](https://www.derongliu.org/adp/adp-cdrom/refs/sutton19900216.pdf)
- **Why add it:** Introduces Dyna, the cleanest conceptual bridge between Q-learning and a learned environment model: real experience updates both model and value estimates, while simulated model experience supplies extra planning updates.
- **Best wiki contribution:** The missing connection between [[../wiki/concepts/world-models]] and classical Q-learning.
- **Priority:** Highest.

#### 5. Sutton, McAllester, Singh & Mansour (2000) — “Policy Gradient Methods for Reinforcement Learning with Function Approximation”

- **Type:** Foundational paper
- **Link:** [NeurIPS proceedings](https://papers.nips.cc/paper/1999/hash/464d828b85b0bed98e80ade0a5c43b0f-Abstract.html)
- **Why add it:** Establishes the policy-gradient theorem and places REINFORCE and actor-critic methods in a shared theoretical framework.
- **Best wiki contribution:** A dedicated `training/policy-gradient-and-actor-critic.md` page; it would give the existing PPO/GRPO material its classical foundation.
- **Priority:** High.

#### 6. Haarnoja et al. (2018) — “Soft Actor-Critic”

- **Type:** Modern algorithm paper
- **Link:** [PMLR paper page](https://proceedings.mlr.press/v80/haarnoja18b.html)
- **Why add it:** A particularly useful bridge because SAC learns both an explicit stochastic policy (actor) and Q-functions (critics), uses off-policy data, and adds an entropy objective.
- **Best wiki contribution:** Explain why “Q-learning” and “policy learning” are not mutually exclusive categories.
- **Priority:** High.

#### 7. Moerland et al. (2023) — “Model-based Reinforcement Learning: A Survey”

- **Type:** Survey paper
- **Link:** [University publication page](https://research.vu.nl/en/publications/model-based-reinforcement-learning-a-survey/)
- **Why add it:** A broad, systematic treatment of learning dynamics models and integrating planning with learning and acting. It covers stochasticity, uncertainty, partial observability, temporal abstraction, and planning budgets.
- **Best wiki contribution:** Expand [[../wiki/concepts/world-models]] from its current JEPA-centric treatment into a general model-based RL page.
- **Priority:** Highest for model-based RL.

#### 8. Liu et al. (2026) — “SLAP: Shortcut Learning for Abstract Planning”

- **Type:** ICLR 2026 paper
- **Link:** [OpenReview paper page](https://openreview.net/forum?id=enprG5H9aD)
- **Why add it:** Assuming this is the intended “SLAP,” it is an excellent capstone example. SLAP combines a model-based task-and-motion planner with model-free RL that learns new shortcut options in the planner’s abstract graph.
- **Best wiki contribution:** A case study connecting hierarchical RL, options, task-and-motion planning, and hybrid model-based/model-free systems.
- **Priority:** High after the foundations, because it is easier to understand once Dyna, policies, and hierarchical planning are established.

### Strong follow-up sources

#### 9. Mnih et al. (2015) — “Human-level control through deep reinforcement learning”

- **Type:** Landmark paper
- **Link:** [Nature paper](https://www.nature.com/articles/nature14236)
- **Contribution:** Shows how Q-learning was extended to high-dimensional observations with a deep Q-network. Useful for explaining experience replay, target networks, and the move from tabular to deep Q-learning.

#### 10. Schrittwieser et al. (2020) — “Mastering Atari, Go, chess and shogi by planning with a learned model”

- **Type:** Landmark model-based RL paper
- **Link:** [Nature paper](https://www.nature.com/articles/s41586-020-03051-4)
- **Contribution:** MuZero learns a planning model whose outputs are reward, value, and policy rather than reconstructing full environment dynamics. This contrasts well with the representation-prediction emphasis already present in the wiki’s JEPA coverage.

#### 11. Hafner et al. (2023) — “Mastering Diverse Domains through World Models”

- **Type:** Modern world-model paper
- **Link:** [DreamerV3 on arXiv](https://arxiv.org/abs/2301.04104)
- **Contribution:** DreamerV3 learns a latent world model and improves behavior using imagined futures. It is a strong practical complement to the wiki’s more conceptual world-model material.

#### 12. UC Berkeley CS 285 — Deep Reinforcement Learning

- **Type:** Course notes, slides, and exercises
- **Link:** [Current course page](https://rail.eecs.berkeley.edu/deeprlcourse/)
- **Contribution:** A coherent instructional sequence covering RL basics, policy gradients, actor-critic, value methods, Q-learning, planning, and model-based RL. The associated homework sequence is useful if the wiki should include implementation-level explanations.

## Suggested ingestion order

1. Spinning Up taxonomy
2. Sutton & Barto selected chapters
3. Watkins & Dayan Q-learning
4. Sutton’s Dyna paper
5. Policy Gradient Theorem
6. Soft Actor-Critic
7. Model-based RL survey
8. SLAP
9. DQN, MuZero, and DreamerV3 as application/modernization pages

This order builds the conceptual map first, then the value-based and policy-based foundations, then model-based and hybrid systems. It avoids making SLAP an isolated robotics page whose relationship to the rest of RL is unclear.

---

## Sources

### Existing knowledge-base sources consulted

- **Primary:** [[../summaries/A Path Towards Autonomous Machine Intelligence]] — existing treatment of predictive world models, MPC-style planning, and reactive policies distilled from deliberation.
- **Primary:** [[../summaries/Continual Learning with RL for LLMs]] — existing treatment of on-policy RL, GRPO/REINFORCE, and policy-distribution shift.
- **Supporting:** [[../summaries/Demystifying Reasoning Models - by Cameron R. Wolfe, Ph.D.]] — existing treatment of RLVR, PPO/GRPO, and LLM reasoning policies.
- **Supporting:** [[../summaries/Direct Preference Optimization (DPO)]] — existing treatment of reference policies, PPO-based RLHF, and offline preference optimization.

### External sources recommended for ingestion

- [OpenAI Spinning Up: Kinds of RL Algorithms](https://spinningup.openai.com/en/latest/spinningup/rl_intro2.html)
- [Sutton & Barto: Reinforcement Learning—An Introduction](http://incompleteideas.net/book/RLbook2020.pdf)
- [Watkins & Dayan: Q-learning](https://doi.org/10.1007/BF00992698)
- [Sutton: Dyna](https://www.derongliu.org/adp/adp-cdrom/refs/sutton19900216.pdf)
- [Sutton et al.: Policy Gradient Methods](https://papers.nips.cc/paper/1999/hash/464d828b85b0bed98e80ade0a5c43b0f-Abstract.html)
- [Haarnoja et al.: Soft Actor-Critic](https://proceedings.mlr.press/v80/haarnoja18b.html)
- [Moerland et al.: Model-based Reinforcement Learning—A Survey](https://research.vu.nl/en/publications/model-based-reinforcement-learning-a-survey/)
- [Liu et al.: SLAP](https://openreview.net/forum?id=enprG5H9aD)
- [Mnih et al.: DQN](https://www.nature.com/articles/nature14236)
- [Schrittwieser et al.: MuZero](https://www.nature.com/articles/s41586-020-03051-4)
- [Hafner et al.: DreamerV3](https://arxiv.org/abs/2301.04104)
- [UC Berkeley CS 285](https://rail.eecs.berkeley.edu/deeprlcourse/)

---

## Relevant Wiki Coverage

- [[../wiki/concepts/world-models]] — predictive world models, uncertainty, model-predictive control, and sample-efficiency motivation.
- [[../wiki/training/continual-learning]] — on-policy data, GRPO/REINFORCE, and KL behavior.
- [[../wiki/training/fine-tuning]] — policies in the context of RLHF, PPO, DPO, and reference-policy regularization.
- [[../wiki/training/reasoning-models]] — RLVR and GRPO for LLM reasoning.

---

## Gaps and Caveats

- “SLAP” is ambiguous. The recommendation assumes **Shortcut Learning for Abstract Planning** because it directly connects planning, model-free RL, and learned policies. Other unrelated methods use the same acronym, including Spatial-Language Attention Policies.
- The present knowledge base is strong on LLM post-training and JEPA-style world models but thin on classical RL. It lacks dedicated coverage of MDPs, Bellman equations, temporal-difference learning, Q-learning, policy gradients, actor-critic, exploration, and the “deadly triad.”
- The descriptions of recommended sources are based on external primary sources and official educational material; they are not yet part of the knowledge base. They should be processed before their claims are treated as internal source-of-truth material.
