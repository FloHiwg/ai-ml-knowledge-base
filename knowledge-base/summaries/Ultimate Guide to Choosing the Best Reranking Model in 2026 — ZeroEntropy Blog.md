# Ultimate Guide to Choosing the Best Reranking Model in 2026 — ZeroEntropy Blog

**Source:** [[raw/articles/Ultimate Guide to Choosing the Best Reranking Model in 2026 — ZeroEntropy Blog]]
**Author:** ZeroEntropy
**Related:** [[summaries/A Practitioners Guide to Retrieval Augmented Generation (RAG)]] · [[summaries/Reranking Explained Why It Matters for RAG Systems]] · [[summaries/Evaluating RAG systems with synthetic data and LLM judge - Modulai]]

---

## Core Idea

Reranking is the second-stage refinement process in retrieval pipelines: a broad first-stage candidate set (50–200 docs) is reordered by a more expensive scoring model before being passed to the LLM. Databricks research shows it can improve retrieval quality by up to 48% and reduce hallucinations by 35%; ZeroEntropy's zerank-1 achieves +28% NDCG@10 over baseline retrievers. Choosing the right model type, candidate size, and deployment architecture determines whether this investment pays off.

---

## Model Types and Trade-offs

| Approach | Accuracy | Latency | Cost | Best For |
|---|---|---|---|---|
| **Cross-Encoders** | High (NDCG@10: 0.85+) | Medium (200ms–2s) | Low ($0.025–0.050/M tokens) | Production search, RAG |
| **Pointwise LLM Rerankers** | Medium (NDCG@10: 0.70+) | High (1–3s) | High ($0.50–$5/M tokens) | Prototyping, experimentation |
| **Listwise LLM Rerankers** | Highest for small k (NDCG@10: 0.90+) | Highest (>5s) | High | Research, specialized domains |

Cross-encoders process query and document **jointly**, enabling full token-level interaction — deeper than bi-encoders that encode independently. This interaction is the architectural source of their precision advantage.

### Training Signal Types

- **Pairwise:** compares document pairs to learn relative preference (e.g., ELO-based). Mirrors human judgment patterns ("A > B" is easier to label than absolute scores). Produces well-calibrated probability outputs stable across candidate set sizes.
- **Listwise:** optimizes entire ranking at once. Best accuracy for small k but computationally expensive.
- **Pointwise:** assigns absolute relevance scores to individual documents. Simplest but least calibrated.

---

## Evaluation Metrics

| Metric | What It Measures | When to Prioritize |
|---|---|---|
| **NDCG@10** | Ranking quality of top-10, position-discounted | Search interfaces; retriever quality |
| **MRR** | Position of the first relevant result | Chatbot / Q&A (users act on first result) |
| **Recall** | Coverage of relevant docs in candidate set | Comprehensive discovery tasks |

ZeroEntropy zerank-1 achieves 18% higher NDCG@10 than Cohere rerank-3 on financial document retrieval. In healthcare, it holds 0.89 NDCG@10 while competitors drop to 0.75–0.80.

---

## Candidate Set Sizing by Domain

| Domain | Recommended k | Scoring Emphasis |
|---|---|---|
| LLM chat / Q&A | 25–50 | Speed, answer completeness |
| E-commerce | 50–75 | Conversion-weighted relevance |
| Financial / compliance | 100–150 | Precision, exhaustive coverage |
| Web search | 100–200 | Thoroughness over latency |

Reranking cost scales linearly with k. Diminishing returns typically kick in beyond 100 candidates, making 50–75 the sweet spot for most applications.

---

## Cost Savings Model

Concrete example using zerank-1 + GPT-4o at 10 queries/second, 75 candidates of 500 tokens each:

- **Naive (pass all to GPT-4o):** 37,500 tokens/query × $5/M = **$162,000/day**
- **With zerank-1 (top 20 to GPT-4o):** reranking costs $0.0009/query + 10,000 tokens/query to GPT-4o = **$44,010/day**
- **Saving: 72% cost reduction** at 95% of full-model accuracy

At $0.025 per million tokens, zerank-1 is priced at roughly half the cost of competitive solutions.

---

## Hybrid Retrieval Architecture

The highest-precision pipeline uses three stages:

1. **BM25** — captures exact keyword matches (~200 candidates)
2. **Dense retrieval** — semantic similarity adds ~100 candidates
3. **Reranking** — cross-encoder scores all 300 to surface top 10

Pinecone analysis confirms 48% retrieval quality improvement using this hybrid architecture over single-method approaches. ZeroEntropy zerank-1 excels in this configuration.

See [[applications/rag]] for the full pipeline and chunking strategies.

---

## Leading Providers

| Provider | Notes |
|---|---|
| **ZeroEntropy** | Highest accuracy benchmarks; open-weight (licensable); fastest latency (60ms); compliance-ready |
| **Cohere** | Fast closed-source; strong multilingual |
| **Voyage AI** | Instruction-following; tuned for agent/conversational use |
| **Jina AI** | Open-weight; multimodal (images, PDFs) |
| **Salesforce** | Llama-based; 4B and 8B versions |

---

## Compliance and On-Premises Deployment

ZeroEntropy models are open-weight and available for licensing, enabling VPC isolation and on-prem deployment. Compliance features include: end-to-end encryption, audit logging, RBAC with MFA, and data residency controls. On-prem eliminates all external data transfer at the cost of infrastructure management and slower model updates. Required for HIPAA, SOC 2, GDPR, FedRAMP environments.

---

## Key Takeaways

- Cross-encoders dominate production RAG reranking: higher NDCG than LLM-based approaches at a fraction of the cost and latency
- Pairwise (ELO-based) training produces the best-calibrated scores; listwise wins for small k in research settings
- Optimal candidate set size is domain-specific: 25–50 for Q&A, 50–75 for e-commerce, 100–150 for compliance-sensitive domains
- Reranking enables a 72% reduction in LLM input costs by filtering candidates before expensive model calls
- The three-stage hybrid pipeline (BM25 + dense retrieval + reranking) consistently outperforms any single-method approach by ~48%
- Align your primary metric to user behavior: MRR for chatbots, balanced NDCG@10 + recall for search engines
