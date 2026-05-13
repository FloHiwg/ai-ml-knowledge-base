# From Louvain to Leiden guaranteeing well-connected communities

**Source:** [[raw/articles/From Louvain to Leiden guaranteeing well-connected communities]]
**Author:** V.A. Traag, L. Waltman, N.J. van Eck
**Related:** [[wiki/concepts/community-detection]] · [[wiki/architecture/graph-neural-networks]]

---

## Core Idea

The paper shows that the popular Louvain community-detection algorithm can return communities that are badly connected or even internally disconnected. It introduces the Leiden algorithm, which adds a refinement phase and a faster local move procedure, producing connected communities with stronger convergence guarantees while also improving speed and partition quality on benchmark and empirical networks.

---

## Community Detection and Quality Functions

Community detection partitions a graph into groups with dense internal connectivity and sparser external connectivity. The paper focuses on optimizing graph partition quality functions:

| Quality function | Objective | Key parameter |
|---|---|---|
| Modularity | Reward more within-community edges than expected under a configuration-model null graph | Resolution parameter `gamma` |
| Constant Potts Model (CPM) | Reward within-community edges above a density threshold | Resolution parameter `gamma` as direct density threshold |

For modularity, community quality is based on actual internal edges `e_c` minus expected internal edges derived from the community degree sum `K_c`:

```text
H = (1 / 2m) * sum_c [ e_c - gamma * K_c^2 / (2m) ]
```

For CPM, quality is:

```text
H = sum_c [ e_c - gamma * (n_c choose 2) ]
```

Higher `gamma` values produce more, smaller communities; lower values produce fewer, larger communities. CPM avoids modularity's resolution limit, but the paper shows that Louvain's disconnected-community problem appears for both CPM and modularity, so it is an algorithmic issue rather than only a quality-function issue.

---

## Louvain Algorithm and Its Failure Mode

Louvain alternates two phases:

1. **Local moving:** move individual nodes to communities that maximize the increase in the quality function.
2. **Aggregation:** collapse each community into a node in an aggregate graph, then repeat.

This gives Louvain a useful guarantee after each run: no two communities can be profitably merged. If Louvain is iterated until stable, no individual node can be profitably moved.

The defect is that Louvain considers individual node movements, not community splits. A node can act as a bridge between two parts of its current community. If that bridge node moves away, the old community can become disconnected. The remaining nodes may still be individually locally optimal, so Louvain has no reason to repair the damage. After aggregation, the disconnected community becomes a single aggregate node, making the split impossible to recover unless another later merge happens to reconnect it.

This problem is distinct from the modularity resolution limit. The resolution limit can hide small valid communities inside larger ones; Louvain's failure can create communities that are structurally weak or disconnected even when the chosen quality function does not suffer from the same resolution-limit pathology.

---

## Leiden Algorithm

Leiden extends Louvain with three phases:

1. **Fast local moving:** visit nodes whose neighborhoods changed instead of repeatedly scanning all nodes.
2. **Refinement:** split each provisional community into well-connected subcommunities before aggregation.
3. **Aggregation from the refined partition:** create the aggregate graph using the refined partition, while preserving the broader non-refined partition as the initial aggregate partition.

The refinement phase starts from singleton nodes inside each Louvain-like community and locally merges only nodes and groups that are sufficiently well connected to their containing community. Instead of always choosing the greedily best merge, Leiden samples among non-decreasing merges, with larger quality gains more likely. This controlled randomness matters because purely greedy sequences can miss optimal partitions; the appendices prove that non-decreasing move sequences are sufficient to reach an optimal partition, while greedy move sequences are not.

Fast local moving improves runtime by maintaining a queue. When a node moves, only affected neighbors are requeued. This avoids Louvain's repeated full scans over nodes that cannot move.

---

## Guarantees

The paper defines several graph-partition properties in terms of the resolution parameter `gamma`:

| Stage | Louvain guarantee | Leiden guarantee |
|---|---|---|
| Each iteration | Communities are `gamma`-separated: no profitable community merges | `gamma`-separated and `gamma`-connected |
| Stable iteration | Node optimality: no profitable individual node move | Node optimality and subpartition `gamma`-density |
| Asymptotic iteration | No stronger split guarantee | Uniform `gamma`-density and subset optimality |

The strongest result is subset optimality: once Leiden reaches asymptotic stability, no subset of a community can be profitably moved to another community or split into a new community. This implies uniform `gamma`-density, meaning every subset is sufficiently connected to the rest of its community.

The paper also proves an optimality bound: for unweighted graphs, the quality gap between a uniformly `gamma`-dense partition and an optimal partition is bounded by a term proportional to the number of edges between communities. This does not make Leiden exact, but it connects the structural guarantee to an upper bound on remaining improvement.

---

## Empirical Findings

The experiments compare Louvain and Leiden on six empirical networks and synthetic benchmark networks.

For empirical networks, Louvain produces badly connected communities frequently:

| Network pattern | Result |
|---|---|
| First Louvain iteration | Badly connected communities can already be common; examples include roughly 23% for Amazon, 16% for DBLP, and 14% for Web UK |
| Later Louvain iterations | Iteration improves modularity but often worsens disconnectedness |
| Worst observed cases | Up to about 25% badly connected communities and up to about 16% disconnected communities |

Leiden guarantees connected communities after each iteration. It may still produce badly connected communities early, but repeated iterations reduce them and converge toward partitions without such subsets.

On benchmark networks with harder partitions, Leiden is dramatically faster. For large, difficult synthetic graphs, Louvain can become 10-100 times slower, and in one hard case Louvain required almost 2.5 days while Leiden completed in under 10 minutes.

On empirical networks, Leiden is also faster and finds higher-quality partitions:

| Empirical result | Finding |
|---|---|
| First iteration runtime | Leiden is about 2-20x faster than Louvain, with bigger gains on larger networks |
| Partition quality | Leiden finds higher modularity partitions across all six empirical networks |
| Iterative behavior | Louvain quickly stagnates; Leiden keeps improving over more iterations |

The paper reports maximum modularity improvements across all six empirical networks, for example DBLP rising from 0.8262 with Louvain to 0.8387 with Leiden, Amazon from 0.9301 to 0.9341, and Web UK from 0.9796 to 0.9801.

---

## Practical Implications

Badly connected communities can corrupt downstream interpretation. In biological or neurological networks, weakly connected communities may lead analysts to infer shared function where none exists. In citation networks, they may produce misleading topical clusters. The issue is subtle because disconnected communities are only the most visible failure; many Louvain communities remain technically connected while still having weak internal structure.

Leiden should generally replace Louvain when community detection is used for analysis, clustering, graph-based retrieval, bibliometrics, network science, or graph preprocessing. Its refinement phase turns community connectivity into an explicit algorithmic invariant rather than an accidental property of the output.

---

## Key Takeaways

- Louvain can return communities that are arbitrarily badly connected or disconnected.
- Iterating Louvain can improve the objective while worsening disconnectedness.
- The failure is algorithmic and applies beyond modularity; CPM can suffer from it too when optimized by Louvain.
- Leiden adds refinement plus fast local moves, using refined communities for aggregation while preserving the broader partition structure.
- Leiden guarantees connected communities after every iteration and stronger subset-optimality guarantees asymptotically.
- Empirically, Leiden is usually faster and finds better partitions, with especially large runtime gains on large or difficult networks.
- For practical graph clustering, Leiden is strongly preferable to Louvain when communities will be interpreted or reused downstream.
