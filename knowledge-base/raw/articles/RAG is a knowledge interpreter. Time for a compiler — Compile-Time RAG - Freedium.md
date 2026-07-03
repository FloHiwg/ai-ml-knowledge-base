#### Compile-Time RAG moves retrieval outside the request path: knowledge compilation builds task-optimized artifacts once, instead of fetching raw chunks at runtime.

Everyone is tuning retrieval — reranking, hybrid search, GraphRAG — **and the most expensive problem in an agent sits somewhere else entirely.** An agent doesn't ask one question. It runs dozens of steps, and at each one it re-embeds the query, searches the vector store, and injects raw chunks — that overhead, not retrieval quality, is what eats the budget of anyone building a long-running agent.

I know a team that built a fraud detection agent. At 50 users, it worked beautifully. At 500, their inference bill tripled, and somewhere around 700 concurrent users, the economics flipped so sharply that the project was shut down. **The model didn't fail. The architecture failed** — every loop iteration rediscovered the same context from scratch.

> #### Compile-Time RAG moves retrieval outside the request path: knowledge compilation builds task-optimized artifacts once, instead of fetching raw chunks at runtime.
>
> _"There is nothing so useless as doing efficiently that which should not be done at all." — Peter Drucker, father of modern management_

Over the next ten minutes, you'll see where the reported 90 percent token reduction comes from, what the compile cost is that offsets it — and which parts of your knowledge base still make sense to retrieve at runtime.

### Quick Win — the core in one paragraph

Compile-Time RAG comes down to one architectural decision: **where in the system's lifecycle you perform the interpretive work on knowledge.** Classic RAG works like an interpreted language — on every request, it re-parses the source: embeds the question, searches the vector store, fetches raw chunks, and stuffs them into the context. Every session starts cold, with no compiled understanding of the data.

Compile-Time RAG works like a compiler — you perform the interpretation of the source once, before any query arrives, and save the result as a **task-optimized artifact**: a typed table, extracted entities, a structured document built for the agent's specific task. Then you just index that artifact and serve it — cheaply, deterministically, N times.

**The practical consequence is straightforward.** For a single-turn chatbot, the retrieval overhead hits once and doesn't matter. For a long-running agent, it hits at every loop step and compounds — which is why the same agent can be economical at 50 users and economically impossible at 700.

If you take one sentence from this: **it's not about better retrieval; it's about moving retrieval outside the request path.** This isn't the end of RAG — it's a shift of work upstream in the pipeline.

Let's start with why classic RAG behaves exactly like an interpreter — and why that's particularly costly for agents.

### Runtime retrieval is a knowledge interpreter

Classic RAG executes a fixed, repeatable five-step sequence on every request. First, it cuts documents into chunks, then converts them to embeddings and loads them into the vector store. At query time, it embeds the user's question, finds the most similar chunks via semantic search, and injects the top-k into the prompt. **That is runtime retrieval** — I call it that deliberately, because all the work of understanding the data happens here, in the request path, over and over again.

Any developer recognizes this shape from another domain. An interpreted language re-parses and re-interprets source code on every run — it carries no understanding forward from the previous one. **Classic RAG does exactly the same thing with the knowledge corpus.** Every query is a fresh interpreter pass over the same data.

The result is what I call a cold start for every session. The system doesn't know which tables relate to which, or which source is authoritative. **Every session rediscovers this from scratch** — with no accumulated knowledge between queries.

This hurts most on questions that join facts. Imagine a question comparing share buybacks across three companies, where the dollar amount and its context sit in different fragments of a report. Semantic search will find semantically similar chunks, but **it won't join the amount to its context**, because those data points aren't adjacent in the text. In an internal Pinecone benchmark over 10-K reports, agentic RAG achieved an accuracy of around 0.41 on such questions — a vendor result, one set of 150 questions; I treat it as a directional signal, not a verified standard.

**Here's the core point. A better reranker doesn't touch this problem.** You can bolt on the best cross-encoder on the market, and the interpretive work on the data still happens at runtime, still from scratch, still on every query. Tuning the reranker optimizes the quality of a step that shouldn't be repeated in the first place. That's doing the wrong thing efficiently.

If that overhead hits once, it's no problem. The question is what happens when it hits at every loop step.

  ![Diagram comparing a knowledge interpreter, where work is repeated on every query, with a knowledge compiler, where work is done once and the artifact is served many times.](RAG%20is%20a%20knowledge%20interpreter.%20Time%20for%20a%20compiler%20%E2%80%94%20Compile-Time%20RAG%20-%20Freedium/1rjBWdxSn3xe-BiPQI3lFQg.jpeg)

### The agentic loop tax

In a single-turn chatbot, runtime retrieval has one good property: its overhead hits exactly once. The user asks, the system fetches the context, the model responds — done. **In a long-running agent, that arithmetic breaks down.** An agent doesn't ask one question — it runs a loop of dozens of steps, and every step is a separate model call with a separate context fetch.

I call this the agentic loop tax, because it behaves exactly like a tax charged on every transaction. The critical point: **the dominant cost driver for an agent by volume is input tokens, not output tokens.** Even though output tokens cost more per token, input tokens accumulate faster with each successive iteration.

**The first turn carries a handful of tokens. The tenth carries everything that came before it.** Every loop iteration feeds the full trajectory so far back into the model — nothing is discarded.

This growth is nonlinear. A reflection-type loop running for ten cycles can consume an order of magnitude more tokens than a single linear pass (industry estimates: 5–30x more tokens than a single-turn chatbot). **Today, inference is 80 to 90 percent of the cost of an agentic system** — it's not a line item you can ignore.

Practitioners recognize three typical failure modes of this loop. **Retrieval thrash** — the agent loops through search without converging on an answer. **Tool storms** — a cascade of redundant tool calls drains the budget. **Context bloat** — the context window fills with low-signal content. Every one of these symptoms has the same root cause: work that is repeated instead of being done once.

Back to the fraud agent from the opening. At 50 users, the re-discovery loop was cheap at system scale. At 500, the same mechanism — unchanged anywhere — was generating cost that grew faster than the user count. **The model pricing didn't kill the project. The architecture killed it**, the one where every step started from scratch.

Since the problem is repeated interpretation, the solution must be something that freezes that interpretation — and that's where the concept of an artifact comes in.

  ![Chart showing the quadratic growth of token consumption in the agentic loop compared to the flat cost of a single-turn chatbot.](RAG%20is%20a%20knowledge%20interpreter.%20Time%20for%20a%20compiler%20%E2%80%94%20Compile-Time%20RAG%20-%20Freedium/1zjdBlt6LKr_cFEVR5ky7ew.jpeg)

### Artifact versus raw chunk

To understand exactly what compile-time RAG freezes, you need to draw a precise distinction between two things that often blur together in conversation: **a chunk and an artifact.** These aren't synonyms. They're two different states of data.

Chunking is a mechanical operation. You cut text into roughly fixed-size pieces without understanding anything — the result is **untyped character strings**, raw text fragments. An artifact is qualitatively different. It's a typed table of company facts, an entity profile built from hundreds of documents, a dependency graph — an object that someone (or something) built by **interpreting data for a specific task.**

The difference is clearest in an example. From the same 10-K report data — a standard annual filing for a public company — a financial analysis agent gets a different artifact than a compliance agent. The first needs a revenue table linked to a payment schedule — the second needs a map of clauses and risks. **An artifact is task-optimized** — built for the recipient's intent, not for blind semantic similarity.

That's why an artifact solves the fact-joining problem. Relationships between documents — a dollar amount and its context — are **resolved in advance, at compile time.** The agent receives a coherent object, not a pile of fragments. In other words: instead of handing the agent a stack of photocopies, you give it a filled-in, structured table.

A warning is warranted here, because enthusiasm can be dangerous. **Blind compilation fails catastrophically.** The WiCER study (arXiv:2605.07068) showed that artifacts built without iterative verification lose facts at a massive scale — in testing, the authors measured 53 to 60 percent of cases with catastrophic quality loss. Only iterative compilation, where the artifact is checked for lost facts and corrected, recovers most of the lost quality — around 80 percent (a score of 3.24 out of 5 versus 3.47 for full context: it approaches the baseline but doesn't reach it). **An artifact without verification is more dangerous than no artifact** — because it looks credible while silently lying.

Since an artifact has to be built, the question is: where and how. That's the compile, index, serve pipeline.

  ![Comparison of raw text fragments with a typed, structured knowledge artifact built for a specific task.](RAG%20is%20a%20knowledge%20interpreter.%20Time%20for%20a%20compiler%20%E2%80%94%20Compile-Time%20RAG%20-%20Freedium/1zh0nEy5br6xxu-sF4vsHfg.jpeg)

### The compile, index, serve pipeline

Compile-Time RAG isn't a single trick. It's the decomposition of one pipeline into three clearly separated phases, with the first phase taking over all interpretive work.

> _"Perfection is achieved not when there is nothing more to add, but when there is nothing left to take away." — Antoine de Saint-Exupéry, pilot and writer_

That sentence captures the essence of the compile phase better than any diagram. **Compile-Time RAG doesn't add another layer to the pipeline — it removes work from the request path.**

#### Compile phase

In the **compile phase**, the component that Pinecone's architecture calls the Context Compiler — an autonomous agent that writes and tunes code for building artifacts — works in a loop with an eval set, a collection of questions with known answers. The Compiler iterates: it builds artifact-construction and artifact-retrieval functions, evaluates them against the task, and corrects them until the output passes evaluation. The analogy is immediate for anyone who works with a compiler — **you iterate until the tests are green.**

#### Index phase

In the **index phase**, finished artifacts go into a hybrid index combining semantic search with full-text search. This is a well-known, mature technology — no revolution, a deliberate choice.

#### Serve phase

In the **serve phase**, the agent no longer receives raw chunks. It sends a declarative query and gets back **a typed result with field-level citations.** In the Pinecone model, this is done via KnowQL — a declarative query language for agents where you specify the intent, filter, expected result shape, and required provenance. The agent receives an object, not material to sift through. Its only reasoning work is comparing what it already received ready-made.

One thing is worth emphasizing to avoid confusing the pattern with the product. **Compile, index, serve is an architectural pattern, not a single vendor feature.** The clearest evidence is Karpathy's LLM Wiki — a concept where a model incrementally builds and maintains a wiki from markdown files — at a moderate scale without a vector store or embeddings, optionally with hybrid search at a larger scale. That's the pure "compile once, maintain up to date" principle.

This move isn't new. **Databases have done it for decades** through materialized views — database objects that store pre-computed query results and serve the cached version instead of recomputing it. Compile-Time RAG is the same pattern applied to LLM knowledge. The boundary remains the core: here compile-time ends; here request-time begins.

The pipeline promises around 90 percent fewer tokens. The next section checks whether that number holds and what offsets it.

  ![Diagram of the three-phase compile, index, serve pipeline with the boundary between compile time and query time marked.](RAG%20is%20a%20knowledge%20interpreter.%20Time%20for%20a%20compiler%20%E2%80%94%20Compile-Time%20RAG%20-%20Freedium/1y1VFUA7WYxUdK0dhLPMY_w.jpeg)

### Where the 90 percent comes from and what offsets it

The headline number — around 90 percent token reduction — demands decomposition. Not because it's false, but because without breaking it down, it's easy to misread.

The savings have three concrete, independent sources. **First: fewer context tokens per query**, because the artifact is pre-shaped and concise, and raw chunks aren't. **Second: one call instead of a loop** — when the artifact carries the ready answer, the agent doesn't need ten steps to assemble it.

**Third: typed output**, which doesn't require the agent to re-parse text. Each of these sources is real. Together, they add up to an order of magnitude.

The numbers from Pinecone's KRAFTBench — an internal benchmark over 10-K reports — show the scale: approximately 6,700 tokens per question for the compiled approach versus approximately 49,000 for agentic RAG. That's nearly a sevenfold difference. **I cite these numbers directly as a self-reported benchmark** — a result measured and published by the vendor themselves, one set of 150 questions, without independent verification. An independent evaluation was announced but, as of writing, hasn't been published.

Now the other side of the equation, the one marketing speaks about more quietly. **The per-query savings don't disappear — they shift to the compile phase.** Building artifacts means LLM calls executed before any queries arrive, in an iterative loop with the eval set. That's a real, non-trivial cost.

**The economics only hold at a high ratio of queries to recompilations** — when the same artifact serves many questions before the underlying data changes. When data changes too quickly, the compile cost starts chasing the cost it was meant to eliminate.

It's also worth separating what's verified from what's promotional. The pattern of shifting computation from query time to index time has support independent of any single product — prompt-caching benchmarks from 2024 and 2025 have long confirmed cost reductions in the range of tens of percent. **The direction is real.** However, the headline "30x faster" doesn't follow consistently from the published KRAFTBench latency table — 22.7 seconds for the compiled approach versus 37.9 seconds for agentic RAG is a 1.7x difference, not 30x — and it appears in Pinecone's marketing materials without a clearly cited source. The term "compile-time RAG" itself is a fresh marketing label with no established academic definition. The bottom line on calibration: trust the pattern, treat vendor numbers as a signal, not as proof.

Since the economics only hold under certain conditions, the last question is: when to compile at all, and when to still retrieve.

  ![Infographic breaking down the reported 90 percent token reduction into three savings sources, alongside the compile cost that offsets it.](RAG%20is%20a%20knowledge%20interpreter.%20Time%20for%20a%20compiler%20%E2%80%94%20Compile-Time%20RAG%20-%20Freedium/1fJ0SWj6Z5b2OoTFa8L8wCQ.jpeg)

### The decision boundary — compile or retrieve

The worst possible reading of this article would be: "compile everything." Compile-Time RAG **is not universally better.** The right unit of decision isn't "RAG or compile-time RAG" — it's "which part of the knowledge" — and the answer depends on three axes.

The first axis is **the rate of data change.** The second is **the predictability of the agent's tasks.** The third is **the cost of a stale artifact** — what happens when the agent answers based on a snapshot from a week ago. These are the three questions I ask before reaching for any tool.

**When to compile.** It pays off when the answers to those questions line up on one side. Stable corpora — contracts, policies, documentation, financial reports — change rarely. Repeatable task shapes let you predict what artifacts to build.

A tight per-step token budget makes the savings a real lever. When these conditions are met, moving work upstream in the pipeline pays off quickly.

**When to retrieve at runtime.** Runtime retrieval remains a requirement, not a choice, in three situations. With operational data — CRM records, tickets, prices — that changes continuously. With permissions that must be enforced at query time, not frozen into an artifact. With unpredictable questions for which no compiled artifact exists.

Freshness deserves its own strong sentence here, because it's the **primary risk of this pattern.** A compiled artifact is a snapshot — fresh at compile time, aging afterward. Without a wired-in recompilation schedule, it ages silently: the source document changes, the old artifact stays indexed, and queries return answers that sound confident, are semantically on target — and are simply wrong. In my experience, it's freshness maintenance, not retrieval quality, that's where RAG deployments most often fall apart after a successful proof of concept.

The default production pattern is therefore a hybrid: compile what's stable, retrieve at runtime what's dynamic and permission-gated. Here, the contrarian turn from the opening comes back around. **"Better retrieval" is a dead end** — not because reranking is bad, but because even a perfect reranker still pays the loop tax. The real lever isn't how well you retrieve. It's what you move out of the request path entirely.

One question remains — what all this means for the future of RAG.

  ![Decision matrix comparing compile-time RAG with runtime retrieval along rate of data change, task predictability, and cost of staleness.](RAG%20is%20a%20knowledge%20interpreter.%20Time%20for%20a%20compiler%20%E2%80%94%20Compile-Time%20RAG%20-%20Freedium/1U--SNro5uXl2tR7g48pE0g.jpeg)

### Summary — RAG moved upstream in the pipeline

All of this analysis leads to one shift in perspective. The bottleneck of a long-running agent isn't retrieval quality — it's **the place in the lifecycle where interpretive work on knowledge happens.**

Four things worth carrying away as concrete actions, not passive observations:

-   **Audit your own agent for the loop tax.** If the bill grows faster than the user count, that's an architecture signal, not a pricing signal.
-   **Split your knowledge into two categories** — stable, which is a candidate for compilation, and dynamic, which must stay in runtime.
-   **Treat the artifact as a snapshot.** Before you compile anything, design a recompilation schedule — without it, the artifact ages silently.
-   **Read headline numbers carefully.** The ~90 percent reduction has three real sources, but it's offset by the compile cost, and vendor results are self-reported.

The compiler analogy stops being a decoration here and becomes a diagnosis. Compile-Time RAG doesn't announce the death of RAG. **RAG didn't die — it moved upstream in the pipeline**, from query time to compile time, exactly the way a compiler once took over the work that an interpreter previously performed on every run.

  ![Summary infographic: from the runtime retrieval problem, through the loop tax and artifacts, to the compile-index-serve pipeline and decision boundary — anchored by the interpreter vs. compiler analogy.](RAG%20is%20a%20knowledge%20interpreter.%20Time%20for%20a%20compiler%20%E2%80%94%20Compile-Time%20RAG%20-%20Freedium/1a-PUjukrTB3JpalmuqXmeA.jpeg)

_Thank you to everyone who made it this far and worked through the full cost math with me. If this article changed how you think about your agent's architecture — pass it to someone who's building a similar system and is still tuning the reranker. I'm curious about one thing: which knowledge layer in your systems is worth compiling today, and which must stay in runtime — share that in the comments._
