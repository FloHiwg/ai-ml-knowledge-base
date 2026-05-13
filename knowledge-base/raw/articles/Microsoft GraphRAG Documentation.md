# Microsoft GraphRAG Documentation

Source pages consulted:

- https://microsoft.github.io/graphrag/get_started/
- https://microsoft.github.io/graphrag/index/overview/
- https://microsoft.github.io/graphrag/index/architecture/
- https://microsoft.github.io/graphrag/index/default_dataflow/
- https://microsoft.github.io/graphrag/index/methods/
- https://microsoft.github.io/graphrag/index/inputs/
- https://microsoft.github.io/graphrag/index/outputs/
- https://microsoft.github.io/graphrag/query/overview/
- https://microsoft.github.io/graphrag/query/global_search/
- https://microsoft.github.io/graphrag/query/local_search/
- https://microsoft.github.io/graphrag/query/drift_search/
- https://microsoft.github.io/graphrag/prompt_tuning/auto_prompt_tuning/
- https://microsoft.github.io/graphrag/config/overview/

Microsoft GraphRAG is a library and research platform for retrieval-augmented generation over private text corpora. Its distinguishing move is to index text into a graph-oriented knowledge model rather than relying only on flat chunk vectors. The indexing pipeline extracts entities, relationships, optional claims, community structure, community reports, and embeddings. The query layer then offers global, local, DRIFT, basic vector search, and question-generation modes.

The default workflow transforms documents into TextUnits, extracts graph primitives from each TextUnit, merges duplicate entity and relationship observations, summarizes descriptions, optionally extracts claims, runs hierarchical Leiden community detection, generates LLM-written community reports, and embeds text units, entity descriptions, and community report content into a vector store. Outputs are written as parquet tables by default.

The knowledge model includes Documents, TextUnits, Entities, Relationships, Covariates, Communities, and Community Reports. Documents preserve provenance to chunks; TextUnits are the basic text-analysis unit; Entities and Relationships form the graph; Covariates hold optional claim records; Communities are hierarchical clusters; Community Reports summarize each cluster for downstream search and human inspection.

GraphRAG has two indexing methods. Standard GraphRAG uses the language model for entity extraction, relationship extraction, summarization, optional claim extraction, and community report generation. FastGraphRAG replaces much of that LLM reasoning with NLP: noun-phrase extraction and co-occurrence define a cheaper graph, usually with smaller 50-100 token chunks. Microsoft estimates graph extraction is roughly 75% of indexing cost, so FastGraphRAG is cheaper but noisier and less useful for high-fidelity graph exploration.

Query modes are chosen by question shape. Global Search uses community reports in a map-reduce process and is good for corpus-wide themes, patterns, and aggregate questions. Local Search begins with semantically relevant entities and expands to connected text units, relationships, covariates, and community reports, making it suitable for entity-specific questions. DRIFT Search combines global and local behavior: it starts from relevant community reports, generates a broad primer answer and follow-up questions, then uses local search to refine the answer with more specific evidence.

GraphRAG can be installed as a Python package and initialized with `graphrag init`, which creates `.env`, `settings.yaml`, and `input`. Indexing runs with `graphrag index`; querying runs with `graphrag query`, optionally selecting `--method local`. Configuration supports OpenAI and Azure OpenAI model providers, managed identity on Azure, configurable storage/cache/vector-store providers, custom input readers, and custom workflow steps through provider factories.

GraphRAG supports plain text, CSV, and JSON inputs. The indexer loads them into a shared document schema with `id`, `text`, `title`, `creation_date`, and optional `metadata`. Users can bypass file loading by passing a pandas DataFrame through the Python API. Chunking has configurable size and overlap, and metadata can be prepended to every chunk so source-level context such as titles or tags survives chunk splitting.

Auto prompt tuning can create domain-adapted prompts for graph generation. It samples input TextUnits by random, top, all, or centroid-nearest auto selection, then writes prompts for graph extraction, description summarization, and community report generation. Prompt tuning is optional but recommended for better indexing quality, especially when entity types or domain vocabulary differ from the default assumptions.
