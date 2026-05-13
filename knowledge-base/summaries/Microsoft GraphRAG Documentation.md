# Microsoft GraphRAG Documentation

**Source:** [[raw/articles/Microsoft GraphRAG Documentation]]
**Author:** Microsoft
**Related:** [[summaries/A Practitioners Guide to Retrieval Augmented Generation (RAG)]] · [[summaries/Graph-Based Prompting and Reasoning with Language Models]] · [[summaries/Agentic Design Patterns/14 Knowledge Retrieval (RAG)]]

---

## Core Idea

Microsoft GraphRAG turns unstructured text into a graph-centered retrieval substrate: entities, relationships, claims, hierarchical communities, community reports, and embeddings. This gives RAG systems retrieval units beyond isolated chunks, enabling corpus-level synthesis through community summaries and entity-level exploration through graph neighborhoods.

---

## Indexing Pipeline

The default pipeline converts source documents into a GraphRAG Knowledge Model:

| Phase | Output | Purpose |
|---|---|---|
| Compose TextUnits | `text_units` | Chunk documents into token-bounded units used for graph extraction and provenance |
| Document processing | `documents` | Link each document to the TextUnits derived from it |
| Graph extraction | `entities`, `relationships`, optional `covariates` | Extract entity and relationship subgraphs per TextUnit, merge duplicate observations, summarize descriptions, and optionally extract time-bound claims |
| Graph augmentation | `communities` | Run hierarchical Leiden community detection over the entity graph |
| Community summarization | `community_reports` | Generate LLM-written reports for each community, from broad corpus-level clusters down to smaller local clusters |
| Text embedding | vector store entries | Embed TextUnits, entity descriptions, and community report content for downstream retrieval |

The default TextUnit size is 1200 tokens. Larger chunks improve throughput but lower reference fidelity and graph quality; FastGraphRAG commonly uses much smaller 50-100 token chunks to make co-occurrence graphs cleaner.

---

## Knowledge Model

GraphRAG's model separates source material, graph structure, and search artifacts:

| Object | Role |
|---|---|
| `Document` | Original input item: a text file, CSV row, JSON object, or user-provided DataFrame row |
| `TextUnit` | Chunk analyzed by the graph extractor and used as a provenance anchor |
| `Entity` | Extracted node with title, type, summary description, frequency, degree, and source TextUnits |
| `Relationship` | Extracted edge with source, target, description, weight, combined degree, and source TextUnits |
| `Covariate` | Optional claim record with type, status, time bounds, subject/object entities, and source text |
| `Community` | Hierarchical Leiden cluster of entities and internal relationships |
| `Community Report` | LLM-generated report for a community, including title, summary, full content, rank, findings, and JSON payload |

Outputs are written as parquet tables by default, while embeddings are written to the configured vector store.

---

## Indexing Methods

| Method | Extraction strategy | Cost/quality trade-off |
|---|---|---|
| Standard GraphRAG | Uses the LLM for entity extraction, relationship extraction, entity/relationship summarization, optional claim extraction, and community report generation | Higher cost, richer entity/relationship descriptions, better for graph exploration and high-fidelity knowledge modeling |
| FastGraphRAG | Uses NLP noun-phrase extraction and entity co-occurrence instead of LLM graph reasoning; skips claim extraction and most summarization | Much cheaper and faster, but noisier and less useful outside GraphRAG's own summarization flow |

Microsoft estimates graph extraction accounts for roughly 75% of indexing cost. Use Standard GraphRAG when the graph itself must be inspected or reused; use FastGraphRAG when the main need is lower-cost Global Search over summaries.

---

## Query Modes

| Mode | Retrieval unit | Best for |
|---|---|---|
| Global Search | Community reports at a selected hierarchy level, processed map-reduce style | Dataset-wide themes, trends, aggregate questions, and "what are the main ideas?" queries |
| Local Search | Semantically matched entities plus adjacent text units, relationships, covariates, community reports, and conversation history | Specific entity questions where the answer depends on connected local evidence |
| DRIFT Search | Relevant community reports plus follow-up local searches | Questions that need both broad context and specific graph traversal |
| Basic Search | Top-k TextUnits from vector search | Baseline comparison against graph-aware search |
| Question Generation | Candidate follow-up questions from prior user queries | Conversational exploration and investigative workflows |

Global Search uses community report batches to produce rated intermediate responses, filters important points, and synthesizes a final answer. Local Search treats entities as entry points into the knowledge graph, then ranks connected graph and text artifacts into a single context window. DRIFT starts from community-level context, generates a primer answer and follow-up questions, then refines through local search.

---

## Inputs, Configuration, and Prompt Tuning

GraphRAG supports plain text, CSV, and JSON files out of the box, all normalized to a `documents` table with `id`, `text`, `title`, `creation_date`, and optional `metadata`. The Python API can accept a pandas DataFrame directly, and custom `InputReader` providers can support other formats.

Chunking is configurable by size, overlap, and metadata handling. `prepend_metadata` copies selected metadata fields into every chunk, which helps when document-level context such as title, tag, author, or source should remain visible after splitting.

Configuration starts with `graphrag init`, which creates `.env`, `settings.yaml`, and `input`. The system supports OpenAI and Azure OpenAI, Azure managed identity, and provider factories for model, input, cache, logger, storage, vector store, pipeline, and workflow customization.

Auto prompt tuning generates domain-adapted prompts for graph extraction, description summarization, and community reports. It samples TextUnits by `random`, `top`, `all`, or centroid-nearest `auto` selection. It is optional but recommended when the corpus domain or entity taxonomy diverges from default assumptions.

---

## Key Takeaways

- GraphRAG is best understood as a RAG indexing and query architecture, not just "RAG plus a graph database."
- Its core artifact is a knowledge model spanning source chunks, graph primitives, optional claims, hierarchical communities, and LLM-written community reports.
- Global Search is for whole-corpus reasoning; Local Search is for entity-grounded detail; DRIFT blends community-level breadth with local graph traversal.
- Standard GraphRAG buys graph fidelity with LLM cost; FastGraphRAG trades fidelity for cheaper NLP-based graph construction.
- Prompt tuning and metadata-aware chunking matter because graph extraction quality depends strongly on domain-specific entity definitions and source context.
