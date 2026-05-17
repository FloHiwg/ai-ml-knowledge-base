---
source_url: https://arxiv.org/pdf/2512.24601
ingested: 2026-05-13
sha256: 3861d2ad5632919cc91ce174f8c4782df7e9c2b7be2d70e719d4e965b95aa68f
---

# Recursive Language Models

**Authors:** Alex L. Zhang (MIT CSAIL), Tim Kraska (MIT CSAIL), Omar Khattab (MIT CSAIL)

**Correspondence:** altzhang@mit.edu, okhattab@mit.edu

**Code:** https://github.com/alexzhang13/rlm

**arXiv:** arXiv:2512.24601v2 [cs.AI]

---

## Abstract

We study allowing large language models (LLMs) to process arbitrarily long prompts through the lens of inference-time scaling. We propose Recursive Language Models (RLMs), a general inference paradigm that treats long prompts as part of an external environment and allows the LLM to programmatically examine, decompose, and recursively call itself over snippets of the prompt. We find that RLMs can successfully process inputs more than an order of magnitude beyond model context window limits and, even for shorter prompts, dramatically outperform the quality of vanilla frontier LLMs and common long-context and coding scaffolds (e.g., on GPT-5 by a median across the evaluated benchmarks of 26% against compaction, 130% against CodeAct with sub-calls, and 13% against Claude Code) across four diverse long-context tasks while having comparable cost. At a small scale, we post-train the first model around the RLM. Our model, RLM-Qwen3-8B, outperforms the underlying Qwen3-8B model by a median of 28% and even approaches the quality of vanilla GPT-5 on three long-context tasks.

---

[Full paper text follows — see original PDF for complete content]

