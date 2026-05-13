# GraphRAG

**Related:** [[applications/rag]] · [[architecture/graph-neural-networks]] · [[applications/agentic-patterns]]
**Sources:** [[summaries/Microsoft GraphRAG Documentation]]

---

## Core Idea

GraphRAG is a retrieval architecture that builds a graph-structured index from unstructured text before answering questions. Instead of only embedding chunks and retrieving the nearest passages, it extracts entities, relationships, optional claims, hierarchical communities, and community summaries. The result is a retrieval substrate that supports both corpus-wide reasoning and local entity exploration.

This addresses a standard RAG weakness: many questions cannot be answered from one semantically similar chunk. The relevant evidence may be distributed across documents, connected through entities, or visible only after summarizing clusters of related facts.

---

## Knowledge Model

Microsoft's GraphRAG Knowledge Model separates source text, graph structure, and search artifacts:

| Object | Meaning |
|---|---|
| **Document** | Original input item, such as a text file, CSV row, JSON object, or DataFrame row |
| **TextUnit** | Chunk of text used for graph extraction, embeddings, and provenance |
| **Entity** | Extracted node with a title, type, description, frequency, degree, and source TextUnits |
| **Relationship** | Extracted edge with source, target, description, weight, combined degree, and source TextUnits |
| **Covariate** | Optional claim record, often time-bound, with subject/object entities and status |
| **Community** | Hierarchical Leiden cluster of graph entities and internal relationships |
| **Community Report** | LLM-generated report summarizing a community, with findings, rank, full content, and JSON output |

The graph is not merely a storage backend. It is the intermediate representation that lets retrieval choose between local evidence, graph neighborhoods, and precomputed community-level summaries.

---

## Indexing Dataflow

The default pipeline runs six conceptual phases:

1. **Compose TextUnits** - split documents into token-bounded chunks. The default size is 1200 tokens; larger chunks are faster but reduce graph and citation fidelity.
2. **Document processing** - link each document to the TextUnits derived from it so downstream answers can preserve provenance.
3. **Graph extraction** - use the LLM to extract entity and relationship subgraphs per TextUnit, merge duplicate observations, summarize descriptions, and optionally extract claims as covariates.
4. **Graph augmentation** - run hierarchical Leiden community detection over the entity graph.
5. **Community summarization** - generate community reports that summarize broad and narrow graph clusters.
6. **Text embedding** - embed TextUnits, entity descriptions, and community report content into the configured vector store.

The important design move is that GraphRAG precomputes multiple retrieval surfaces: raw text chunks, graph nodes and edges, and community summaries. Query-time retrieval can then choose the right surface for the question.

---

## Standard vs FastGraphRAG

| Method | How it builds the graph | Use when |
|---|---|---|
| **Standard GraphRAG** | Uses the LLM for entity extraction, relationship extraction, summarization, optional claim extraction, and community report generation | Entity/relationship fidelity matters, the graph will be inspected, or answers require high-quality local structure |
| **FastGraphRAG** | Uses NLP noun-phrase extraction and co-occurrence to replace much of the LLM graph reasoning; skips claims and most graph summarization | Cost and throughput matter more than graph cleanliness, especially for Global Search summarization |

Microsoft estimates graph extraction is roughly 75% of indexing cost. FastGraphRAG lowers that cost but produces a noisier graph that is less useful outside the GraphRAG query flow.

---

## Query Modes

### Global Search

Global Search is for questions about the dataset as a whole, such as themes, patterns, or high-level summaries. It searches over community reports rather than raw chunks. The method batches community reports, asks the model for rated intermediate points, filters and ranks those points, then reduces them into a final answer.

This helps with queries where baseline vector RAG has no obvious passage to retrieve because the answer emerges from aggregation across the corpus.

### Local Search

Local Search is for questions about specific entities. It starts by finding entities semantically related to the query, then expands through connected TextUnits, relationships, covariates, community reports, and conversation history. Candidate artifacts are ranked and filtered into one context window for generation.

This is the graph-aware answer to "what does the corpus say about this person, organization, event, or concept?"

### DRIFT Search

DRIFT Search, or Dynamic Reasoning and Inference with Flexible Traversal, blends global and local search. It starts from the top relevant community reports, produces a broad primer answer and follow-up questions, then uses local search to refine the answer with more specific evidence.

Use it when the question needs both a wide starting point and detailed traversal, especially when pure Local Search would start too narrowly.

### Basic Search and Question Generation

Basic Search is a conventional top-k vector baseline over TextUnits, useful for comparison. Question Generation produces follow-up questions from prior user queries, which supports investigative workflows over a private corpus.

---

## Inputs and Configuration

GraphRAG supports plain text, CSV, and JSON inputs. All are normalized into a document schema with `id`, `text`, `title`, `creation_date`, and optional `metadata`. The Python API can also accept a pandas DataFrame directly, and custom input readers can be registered through provider factories.

Chunking controls include size, overlap, and metadata handling. `prepend_metadata` copies selected metadata fields into every chunk, which prevents important source context, such as title or tag, from appearing only in the first chunk.

The default setup flow is:

```bash
python -m pip install graphrag
graphrag init
graphrag index
graphrag query "What are the top themes in this story?"
graphrag query "Who is Scrooge and what are his main relationships?" --method local
```

Initialization creates `.env`, `settings.yaml`, and `input`. Configuration supports OpenAI and Azure OpenAI model providers, Azure managed identity, storage/cache/vector-store providers, custom model providers, custom workflow steps, and custom pipelines.

---

## Prompt Tuning

Auto prompt tuning creates domain-adapted prompts for graph extraction, description summarization, and community report generation. It samples TextUnits with `random`, `top`, `all`, or centroid-nearest `auto` selection, then writes prompt files that can be referenced from `settings.yaml`.

Prompt tuning is optional but high leverage. Entity types, relationship descriptions, and community reports are domain-sensitive; better prompts improve the graph before retrieval ever runs.

---

## When To Use GraphRAG

GraphRAG is strongest when:

- answers depend on relationships between entities rather than one matching passage
- users ask corpus-level questions such as "what are the major themes?"
- source material is large, fragmented, and privately indexed
- provenance matters and answers need breadcrumbs back to TextUnits
- the system needs both broad summaries and drill-down exploration

It is less attractive when the corpus is small, questions are mostly keyword lookup, latency/cost budgets are tight, or a simple hybrid retriever plus reranker already achieves sufficient recall.
