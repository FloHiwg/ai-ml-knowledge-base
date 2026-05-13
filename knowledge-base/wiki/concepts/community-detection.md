# Community Detection

**Related:** [[architecture/graph-neural-networks]]
**Sources:** [[summaries/From Louvain to Leiden guaranteeing well-connected communities]]

---

## Core Problem

Community detection partitions a graph into groups whose nodes are more densely connected internally than externally. It is used for social networks, citation networks, biological networks, recommender graphs, knowledge graphs, and graph preprocessing.

The central risk is that a partition can score well under a quality function while producing communities that are not meaningful structural units. [[summaries/From Louvain to Leiden guaranteeing well-connected communities]] shows this sharply for Louvain: a community can be weakly connected or even disconnected because the algorithm moves individual nodes and then aggregates communities before it has checked whether a community still holds together.

---

## Quality Functions

Two common quality objectives are modularity and the Constant Potts Model (CPM).

| Quality function | What it rewards | Caveat |
|---|---|---|
| Modularity | More within-community edges than expected under a random graph with the same degree structure | Can suffer from a resolution limit that hides small communities |
| CPM | Communities whose internal density exceeds a threshold `gamma` | Avoids the modularity resolution limit, but still depends on the optimizer |

The resolution parameter `gamma` controls granularity. Higher values favor more communities; lower values favor fewer communities.

---

## Louvain

Louvain alternates local node moves with graph aggregation:

1. Move each node into the community that most improves the quality function.
2. Collapse each community into a node in an aggregate graph.
3. Repeat until no further improvement is available.

This makes Louvain fast and popular, but its guarantees are weak. A normal run guarantees only that no two communities can be profitably merged. If iterated until stable, it also guarantees that no individual node can be profitably moved.

The missing guarantee is internal community connectivity. If a bridge node moves away, the old community can become disconnected. Since Louvain only considers individual node moves and community merges, it may never split that community. Once aggregation happens, the disconnected structure is hidden inside one aggregate node.

---

## Leiden

Leiden keeps Louvain's broad multilevel structure but adds a refinement phase:

1. Perform fast local node moves.
2. Refine each provisional community into well-connected subcommunities.
3. Build the aggregate graph from the refined partition, while using the broader partition as the aggregate graph's starting partition.

This refinement gives Leiden more room to repair fragile communities before aggregation freezes them. Its fast local move procedure also avoids rescanning the full graph when only a small neighborhood changed.

Leiden guarantees after each iteration that communities are connected in a `gamma`-connectivity sense. At stability it guarantees node optimality plus subpartition density. Asymptotically, it guarantees subset optimality: no subset of a community can be profitably split out or moved elsewhere.

---

## Practical Guidance

Use Leiden instead of Louvain when the communities will be interpreted as meaningful units or reused downstream. This matters for:

- citation-topic clustering, where weak communities create misleading topics
- biological and neurological networks, where communities may imply shared function
- graph-based retrieval or knowledge organization, where clusters become retrieval or summarization units
- exploratory network analysis, where disconnected communities can hide important structure

The lesson generalizes beyond one algorithm pair: optimizing a scalar graph objective is not enough. For graph partitions that humans or systems will act on, structural invariants such as connectivity, density, and subset stability should be explicit requirements.
