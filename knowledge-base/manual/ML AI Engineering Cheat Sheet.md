# Models

## Linear Regression

Model to come up with a polynomial formula that maps input features to a continuous output. The model learns weights $w$ and a bias $b$ such that $\hat{y} = w^T x + b$. Training minimizes mean squared error (MSE) between predictions and ground truth via gradient descent. Works well when the relationship between inputs and output is approximately linear; polynomial features can extend it to non-linear relationships.

## SVM (90s - 10s)

Finding a hyperplane, which is a boundary between different categories. Feature engineering was mostly done manually.

## Deep Learning and Neural Networks

With increase in computing power the reliance on humans engineering the features got lower and it was possible to let the model discover the features by it self.

Sputnik moment was 2012 with ImageNet Challenge. SVMs plateaued at a error rate of 25%. AlexNet based on CNNs moved this to 15%.

Mostly possible because of the data set size that Fei Fei Li at Stanford build up. Furthermore they realized that GPUs are perfectly suited for training the model.

ReLU and Dropout got added as further tricks that simplified and improved the performance.

### CNN

While famous for image recognition, CNNs were used in NLP to find local patterns. Think of a CNN as a sliding window looking at 3–5 words at a time to identify key phrases. They were fast but struggled with long-distance relationships between words at the beginning and end of a paragraph.

### RNN

RNNs were designed specifically for sequences. They process words one by one, maintaining a "hidden state" (a memory) of what they’ve seen before.

- **The Flaw:** They suffer from **vanishing gradients**. By the time an RNN reaches the end of a long sentence, it often "forgets" the beginning.

**LSTM - Long Short-Term Memory (1997)**

Introduced in 1997, the LSTM was the first real solution to the "vanishing gradient" problem (where AI would "forget" the beginning of a long sentence).

The "Cell State": Think of this as a long-term memory highway that runs through the entire sequence.

The Three Gates:

- Forget Gate: Decides what information from the past is no longer relevant and should be deleted.
- Input Gate: Decides which new information is worth adding to the long-term memory.
- Output Gate: Decides what part of the current memory should be used as the output for this specific step.

**GRU - Gated Recurrent Unit (2014)**

Introduced in 2014, the GRU is a "lite" version of the LSTM. It achieves almost identical results but with a simpler, faster design.

Simplified Memory: It combines the long-term and short-term memory into a single "hidden state."

**The Two Gates:**

- Reset Gate: Decides how much of the past information to forget (similar to the LSTM's forget gate).
- Update Gate: Decides how much of the previous state to keep and how much new information to mix in.

### GANs - Generative Adversarial Networks

Introduced by Ian Goodfellow in 2014, a GAN isn't just one model; it’s two neural networks locked in a game of cat-and-mouse.

The magic is in the adversarial loop.

- The Generator tries to fool the Detective.
- The Detective gets better at spotting the flaws.
- Because the Detective got better, the Generator is forced to get even better to keep fooling it.
- Eventually, the Generator becomes so good that the "fakes" are indistinguishable from reality.

## Transformers

With the paper “Attention Is All You Need” the world has changed and in favor of the one word at a time sequential systems and models a parallelizable system got introduced.

Secret sauce is self attention

The "Query, Key, Value" (QKV) Framework

To do this, the Transformer uses a mathematical trick similar to a retrieval system:

- Query ($Q$): What am I looking for? (e.g., "I am the word 'it', what do I refer to?")
- Key ($K$): What do I offer? (e.g., "I am 'animal', I am a noun that can be tired.")
- Value ($V$): What is my actual content?

There are three reasons why Transformers killed off almost every other architecture:

- Parallelization: Because they don't process words sequentially, we can train them on thousands of GPUs simultaneously. This allowed us to train on the entire internet instead of just small datasets.
- No Recurrence: They don't have "memory" that fades over time. A Transformer can see the first word and the millionth word of a document with equal clarity.
- Positional Encodings: Since the model sees the whole sentence at once, it doesn't naturally know the order of words. Researchers solved this by "tagging" each word with a mathematical signal (a wave function) that tells the model exactly where that word sits in the sequence.

### BERT - Bidirectional Encoder Representations

Reading from left to right and right to left and filling in blanks.

Architecture: Encoder-Only

BERT is designed to understand language. It reads a sentence in both directions simultaneously (left-to-right and right-to-left). This allows it to understand the deep context of a word based on everything that comes before and after it.

How it "Studies":
- It uses Masked Language Modeling (MLM). It hides random words in a sentence (like a fill-in-the-blank test) and tries to guess them.
- Best For: Search engines (Google uses BERT), sentiment analysis, and "understanding" if a word like "bank" refers to a river or a building.
- Vibe: The high-speed researcher who reads a whole page at once to find the one fact you need.

Usage:
- Still used at Google to understand the meaning of a query for their DeepRank algorithm
- Also used in RAG use cases to find the right content in a data realm

### GPT - Generative Pre-trained Transformer

Architecture: Decoder-Only

GPT is designed to generate language. Unlike BERT, it reads strictly from left-to-right. This "one-way" constraint is actually its superpower because it mimics how humans write: one word at a time.

- How it "Studies": It uses Causal Language Modeling (CLM). It looks at a string of words and tries to predict the single most likely next word.
- Best For: Chatbots (ChatGPT), writing essays, coding, and creative brainstorming.
- Vibe: The eloquent novelist who can start with a single sentence and spin an entire universe out of it.

### Why GPT and not BERT for generation? 

The task that was used to train BERT was not as much as GPT related to generating new text and new content.

### GPT History 
 
 - GPT-1 used just a foundational model and performed already better on text-bound tasks than specialized models without the architecture being specialized for the task at hand 
 -  GPT-2 increased only the size of the training data, so more data in the training corpus to outperform GPT-1 and a lot of other models on downstream tasks.
	 - Tasks that require text understanding but not in particular the generation of text 

### Mixture of Experts (MoE)

Instead of activating every parameter for every token, an MoE model routes each token to only a subset of specialized sub-networks called **experts**.

- A **router** (small learned network) picks the top-K experts for each token (usually K=2)
- Only the selected experts compute; the rest sit idle
- **Active parameters << Total parameters** — GPT-4 reportedly has ~1.8T total parameters but activates ~220B per token

Why it matters:
- Train a large model cheaply by keeping active compute constant
- Inference cost tied to active params, not total params
- Used by: GPT-4, Mixtral 8x7B, DeepSeek-V2/V3, Gemini

Downside: higher memory footprint (all experts must fit in GPU RAM), expert load balancing is tricky.

### Diffusion Models

An alternative generative approach that dominates image synthesis (Stable Diffusion, DALL-E 3, Midjourney).

**Forward process:** Gradually add Gaussian noise to training data over T steps until it becomes pure noise.

**Reverse process:** Train a neural network (U-Net or Transformer) to predict and remove the noise step by step — effectively learning to generate data from noise.

Why they beat GANs for images:
- Training is stable (no adversarial collapse)
- Cover the full data distribution (no mode collapse)
- Can be conditioned on text via cross-attention (text-to-image)

## Scaling Laws

**Kaplan et al. (OpenAI, 2020):** Model performance (loss) follows a power law with respect to model size (N), dataset size (D), and compute (C). Doubling compute yields predictable improvement. This justified the GPT scaling trajectory.

**Chinchilla (DeepMind, 2022):** Kaplan's models were undertrained. The compute-optimal ratio is roughly **20 tokens per parameter** — a 70B model should train on ~1.4T tokens. Models like GPT-3 were trained on too few tokens for their size.

Implications:
- LLaMA / Mistral trained smaller models on more data → matched or beat much larger undertrained models
- Inference cost matters as much as training cost — a smaller well-trained model is cheaper to serve
- The "bitter" version of the bitter lesson: just scale data and compute, the recipe is known

## Bitter lesson (Rich Sutton)

**Core Thesis:** In the long run, the only thing that matters in AI is leveraging **computation**. Human-designed "tricks," rules, and specialized knowledge (heuristics) consistently lose to general-purpose methods that scale with Moore's Law.

**Key Takeaways:**

- **The Failure of Human Intuition:** Researchers often try to "help" AI by hard-coding how humans think (e.g., grammar rules or edge detection). This provides a short-term boost but creates a long-term performance ceiling.
- **The Power of General Methods:** Two types of methods consistently win as compute increases:
    - 1. **Search** (e.g., Deep Blue in Chess).
    - 2. **Learning** (e.g., Deep Learning and Transformers).
- **Historical Evidence:**
    - _Computer Vision:_ Hand-coded features were crushed by Deep Learning (ImageNet 2012).
    - _NLP:_ Rule-based translation and RNNs were crushed by Transformers and Scaling.
- **The "Bitter" Reality:** Progress in AI is rarely driven by a "smarter" human design, but by the relentless application of more data and more compute to simple, scalable algorithms.

## Regularization Function

### Dropout

Dropout is a regularization method. Preventing the model from memorizing the test answers (overfitting).

The Logic: During training, Dropout randomly "kills" a certain percentage of neurons (usually 20% to 50%) in each layer for a single pass.

The Benefit: Since a neuron can't rely on its "neighbors" to be there, it is forced to learn useful features on its own. It prevents a few "star" neurons from doing all the work, making the whole network more robust and better at handling new, unseen data.

## Activation Function

### ReLU

ReLU (Rectified Linear Unit) is the mathematical gatekeeper of a neuron. Before ReLU, we used functions like Sigmoid or Tanh, which were "curvy" and caused gradients to disappear (the vanishing gradient problem).

The Math: $f(x) = \max(0, x)$

How it works: If the input is negative, the output is 0 (the neuron stays dark). If the input is positive, the output is the exact same value as the input.

Why we love it: It is computationally "cheap" (fast) and allows the model to learn complex, non-linear relationships without getting "stuck" during training.

### Tanh

Maps any input to a value between -1 and 1: $f(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}}$

Zero-centered (unlike Sigmoid), which helps gradient flow. Still suffers from vanishing gradients for very large or small inputs. Used in LSTMs for the cell state update and in RNNs before ReLU became dominant.

### Sigmoid

Maps any input to a value between 0 and 1: $f(x) = \frac{1}{1 + e^{-x}}$

Useful for binary classification output layers where the result should be interpreted as a probability. Not used in hidden layers anymore because: (1) it is not zero-centered and (2) it causes severe vanishing gradients for large positive or negative inputs, making training very slow.

# Tokenization

Before any text is processed by an LLM it must be converted into tokens — the atomic units the model operates on.

**Key idea:** A token is not a word. It is a subword unit. "unhappiness" might become ["un", "happi", "ness"] — 3 tokens. This matters for cost (APIs charge per token) and context length.

## Byte-Pair Encoding (BPE)

The dominant algorithm used by GPT models. Starts from individual characters and iteratively merges the most frequent adjacent pair into a new token until a target vocabulary size is reached (e.g. 50k or 100k tokens).

- Used by: GPT-2, GPT-4, LLaMA, Mistral
- Efficient at representing rare words by breaking them into known subwords

## WordPiece

Similar to BPE but merges based on likelihood rather than raw frequency.

- Used by: BERT, DistilBERT
- Tokens start with `##` to signal continuation (e.g. `play`, `##ing`)

## SentencePiece

Language-agnostic tokenizer that works directly on raw text without pre-tokenization. Handles non-Latin scripts well.

- Used by: T5, LLaMA (with a BPE variant), multilingual models

## Why it matters for engineers

- Longer words and non-English text use more tokens — affects cost and context budget
- Code uses tokens differently than prose (operators, whitespace)
- Prompt optimization sometimes means finding shorter token-equivalent phrasings

---

# Embeddings

An embedding is a dense vector representation of a token, word, sentence, or document in a high-dimensional space (e.g. 768 or 1536 dimensions). Points that are semantically similar are close together in this space.

## Token Embeddings (inside a model)

Every token in the vocabulary has a learned embedding vector. These are the first layer of any Transformer — the model looks up the vector for each input token and that becomes the initial representation.

## Sentence / Document Embeddings

Models trained specifically to produce meaningful embeddings for entire sentences or documents (not just tokens):

- **sentence-transformers** (SBERT) — bi-encoder approach, widely used for semantic search
- **OpenAI text-embedding-3** — proprietary, high quality, popular for RAG pipelines
- **Cohere Embed** — strong multilingual support
- **BGE / E5** — open-weight alternatives, competitive with commercial options

## Why chunking is needed in RAG (answering the TODO in this doc)

A single embedding vector must compress all meaning of the text into a fixed-size vector. Longer texts lose more information through this compression. Short, focused chunks (e.g. 256–512 tokens) preserve semantic meaning better and make retrieval more precise. The trade-off: too small loses context, too large loses precision.

---

# Agentic Patterns

## Prompt Chaining

- Breaking down complex tasks into smaller chunks
- Frameworks can help to enable this multistep sequence

## Routing

- Implementation of routers
    - LLM based
    - Embedding based
    - Rule based
    - ML model based

## Parallelization

- starting multiple agents off and collecting them like threads
- Improved performance and reduced waiting

## Reflection

- execution → critique → reflection → iteration
- separation of concerns can fundamentally improve the output

## Tool use

- Process
    1. Tool definitions gets to the model
    2. LLM decides to call the tool
    3. Generates the function call
    4. Tool gets executed from a third party service
    5. Output is returned to the agent
    6. The LLM uses this to generate a final response
- When?
    - Whenever the LLM needs to break out of the internal knowledge

## Planning

- When the request is too complex to be handled by a single action or tool
- Plan multiple steps and use things like a todo list or similar
- Prompting to plan first can help as well to trigger a internal processing part

## Multi Agent Collaboration

- Pattern of interaction
    - Sequential hand off
    - Parallel processing
    - Debate and consensus → different sources and view points and come up with one reply
    - Hierarchical structures → one supervisor
    - Expert team → Collaboration of different specialists
    - Critic reviewer → one group produces and second critics it
- Communication structures
    - Single agent
    - Network → Everyone can talk to everyone
    - Supervisor → One coordinates and delegates like a star
    - Supervisor as tool → Providing resources guidance
    - Hierarchical → Multi layer hierarchy that has multiple supervisors
    - Custom → Tailored for the given situation

## Memory

Short term → within the context window

Long term → across multiple sessions (memory bank)

## Learning and Adapting

Agents can update their behavior over time through several mechanisms:

- **In-context learning** — few-shot examples injected into the prompt shift behavior without any weight update
- **Fine-tuning** — updating model weights on domain-specific data (see SFT section)
- **Memory-augmented adaptation** — storing past interactions in long-term memory and retrieving relevant history at inference time
- **Tool-driven learning** — agents that write to external stores (databases, files) effectively learn by externalizing state

## Model Context Protocol

- Especially relevant when there a lot of third party MCP providers and tools or tools are handled and provided by different teams
- Concepts
    - Tools - Methods that can be used
    - Resources - A shared state across client and server these can be referenced in the prompt
    - Prompt templates
    - Catalog - List of tools and descriptions with meta information about parameters etc.

## A2A - Agent to Agent Protocol

- Core actors
    - User - Initiates request
    - A2A Client
    - A2A Server
- Agent card
    - JSON description of the agent with metadata information like
        - authentication
        - capabilities
        - skills
- Agent discovery
    - Registries with the agents listed
    - Well known endpoints to access the agent card
    - Or direct configuration for closed and private systems
- Communication and Tasks
    - Organized around asynchronous tasks
    - Using JSON-RPC 2.0 and sending artifacts as soon as they become available
- Interaction mechanism
    - Requests Response (Polling)
    - SSEs
- Security
    - TLS Transport Layer Security by design to secure the communication between two agents

## Goal setting and monitoring

- Let the LLM agent review its own code against metrics and goal it gets
- It needs clear and defined objectives SMART goals
    - specific, measurable, achievable, relevant, time bound

## Exception Handling & Recovery

- Detecting errors, handling them gracefully and recover into a uncorrupted state
- Monitoring of errors and logging them and doing retries but also having feedback to recover is important

## Human in the loop

- Either at fixed break points or based on the models call a human is involved for reviewing results or intermediate states or to simply execute some more actions that cannot be done by the LLM it self

## RAG

→ Link

## Skills

Skills are like building functions and meaningful to not clutter the context of the model by let the model decide when to load the full skill and the instructions based on the description and the task at hand.

## Resource Aware Optimization

Agents operating within compute or cost budgets need to adapt their behavior dynamically:

- **Model routing** — use a small/cheap model for simple sub-tasks, escalate to a large model only when needed
- **Early stopping** — detect when enough information has been gathered and skip further tool calls
- **Caching** — cache tool results and LLM completions for repeated sub-queries
- **Context pruning** — summarize or drop older turns to stay within the context window without losing critical state
- **Prompt caching** — for APIs that support it (e.g. Anthropic), structure prompts so the static prefix is cached and only the dynamic suffix is billed at full price

## Prompt Engineering

How you structure the input to a model has a large effect on output quality without changing any weights.

### Zero-shot

Describe the task in the prompt with no examples. Works well for capable models on common tasks.

### Few-shot

Include 2–10 input/output examples in the prompt before the actual query. Shifts the model toward the demonstrated format and style.

### Chain-of-Thought (CoT)

Add "Let's think step by step" or show reasoning traces in few-shot examples. Forces the model to produce intermediate reasoning before the answer — dramatically improves performance on math and logic tasks.

### ReAct (Reason + Act)

Interleave reasoning steps with tool calls: *think → act → observe → think → act*. The model narrates its reasoning in free text, decides to call a tool, gets the result, then continues reasoning. Foundation of most modern agent loops.

### System Prompts

A privileged message (processed before user turns) that sets the model's role, constraints, and persona. At inference time, the system prompt is typically cached and does not count toward per-request latency costs.

# Post Training

# RAG

Retrieve Augmented Generation is a technique to preselect a knowledge or content from a corpus of content and inject it into the context during inference. This can help to introduce proprietary content and information to the model or to give information more importance and higher the chances that the model prioritizes this content over the content in pre-training to reduce noice, incorporation of unnecessary content or hallucination because it cannot recall the right information from its pre-training.

## Information representation

### Vector Database
Saves data as preprocessed vectors usually in chunks to reduce the information loss on transforming the data into a vector. 

TODO: What is the reason for chunking and the max text size when the text gets anyway transformed in a uniform vector? 

### RAG Graph

Instead of saving the data in a flat structure it retains some more relational information how the different information are related and interconnected.

## Chunking Strategies

How you split documents before embedding has a large effect on retrieval quality.

| Strategy | Description | Best for |
|---|---|---|
| **Fixed-size** | Split every N tokens with M token overlap | Simple baseline |
| **Sliding window** | Overlapping windows to prevent context loss at chunk boundaries | Dense prose |
| **Semantic** | Split at sentence/paragraph boundaries detected by an embedding similarity drop | Structured documents |
| **Parent-document** | Embed small child chunks for precision, retrieve the larger parent for context | Long documents with varied topics |
| **Recursive** | Try paragraph → sentence → word boundaries in order until chunk is small enough | Code, markdown |

## Hybrid Search

Combine dense retrieval (vector similarity) and sparse retrieval (BM25 keyword matching) and merge results with a score fusion algorithm like **Reciprocal Rank Fusion (RRF)**.

- Dense search finds semantically similar chunks even with different wording
- Sparse search catches exact keyword matches that semantic search misses (product codes, names, rare terms)
- Together they reliably outperform either approach alone

## HyDE — Hypothetical Document Embeddings

Instead of embedding the user's query directly, use an LLM to generate a hypothetical answer first, then embed that answer and use it as the search vector.

- Queries are often short and information-sparse; hypothetical answers are longer and denser
- Bridges the vocabulary gap between short queries and long document chunks
- Works well when the query style differs significantly from the corpus style

## Retrieval techniques

### Cosine Similarity / Distance

This is basically KNN (K nearest neighbors) and calculates the distance between the different vectors and comes up with the K elements in the database that are closest to the search vector.

### BM25 (Best Match)

TF-IDF is the foundation of the BM25 algorithm. This can also be replaced by a different way to generate keywords for documents.

**F-IDF** is the classic way to rank documents. It combines two simple ideas:

- **TF (Term Frequency):** The more a word appears in a document, the more relevant that document probably is.
- **IDF (Inverse Document Frequency):** Common words (like "the" or "is") are less important than rare words (like "quantum" or "espresso"). Rare words get a higher weight.

BM25 is extending this by taking the document length into account so the frequency of a word is put into relation of the document length.

### Reranking

Additional step to curate the results coming from the database and filter not relevant results before injecting it to the context. 

#### Bi Encoder

Uses two towers (Usually BERT models) to process both query and document independently and compares the similarity based on the output vectors and uses just simple Cosine similarity.

Problem:
- Information loss when the document gets moved into the vector

#### Cross encoder 

Instead of feeding query and document into an encoder separately the Cross Encoder feeds both into a Cross Encoder together. 
- It looks for deep interactions between every word in the query and every word in the document
- Cons: Slow and not feasible to filter 1 mio documents but can be used to rerank the top 50 

Examples: BGE Reranker, BERT based cross encoders

#### Late Interaction (CoIBERT)

Contextualized Late Interaction over BERT which is faster than Cross encoding (processing each document with a lot of effort) and more accurate then Bi Encoders.

Colbert is storing query and document as multi vectors to retain the information of each word and the interaction of the query and document vectors happening in the last second based on MaxSim (max similarity). 

This is looking for the best matching vector in the document for the input query vectors and simply sums them up. 

Index like PLAID is used to narrow down the vectors that are relevant for this comparison. 

#### LLM as a ranker (Brutforce method)

For this the system is using e.g. an agent as a gatekeeper to analysis and reason about the sources that should be included and changes the ranking in terms of relevance or sorts out some all together.

With the speed of modern LLMs this is not a bottle neck anymore. It doesn't need any training or optimization on your own besides optimizing the prompt. 
But expensive at scale and the context window limits the potential candidates that are taken into account.

#### Commercial ReRanking APIs
Jina Reranker, Cohere Rerank, Voyage AI

# Training of DL 
## Supervised Learning

The data set used is labeled. 
Process: 
- Sampling from the data set, predicting labels, computing loss (prediction vs ground truth), Back propagating the changes through the weights and update the weights accordingly

## Unsupervised Learning

it's easier to scale because you don't need a huge data set of labeled information that usually needed to be labeled by hand initially. Unsupervised learning is mostly used and only usable in cases where the algorithm or model should analyze the dataset to find particular patterns, categories, or segmentations inside the dataset. 
## Self Supervised Learning 

- The dataset is just text and the model is predicting the next token or missing tokens from the dataset

# Learning of LLMs 

3 step process
Pre training -> SFT -> RLHF  and step 2 and 3 are usually called Alignment 

## Pre Training

Massive unstructured and unsorted corpus of data is used to learn the model to predict the next token on a specific task. The model gets the sequence of tokens from t0 to tn and needs to predict the tn+1 token.

## Alignment 

SFT and RLHF are used to align the model to human preferences.

### SFT - Supervised Fine Tuning

- Contains of a data set of high quality LLM prompts and outputs to train against a standard language modeling objective
- Decoder only transfomers 
	- Originally encoder processes input and decoder generates outputs 
	- -> Used by nearly any LLM nowadays
- Downstream tasks like fine tuning or zero shot inference are used for training to make it more usable in practice
- Improvement of the model by increasing the overall amount of data

### Reinforcement Learning 

Usually this is done based on Human Feedback (RLHF) 
- Model produces some text and gets feedback as a score or reward from a human co-notator
- For RLHF usually a reward model is trained which is based on sampled outputs from the model that got labeled by humans to train a reward model to predict the quality of the output for a bigger scale training 

### PEFT - Parameter Efficient Fine Tuning

Part of the weights are frozen when doing the post training. Prevents catastrophically forgetting.

#### LoRA — Low-Rank Adaptation

The dominant PEFT method. Instead of updating the full weight matrix $W$, LoRA injects two small trainable matrices $A$ and $B$ (with $r \ll d$) such that the update is $\Delta W = AB$. Only $A$ and $B$ are trained; $W$ is frozen.

- Reduces trainable parameters by 100–10000x
- At inference the adapter can be merged back into $W$ with zero overhead
- **QLoRA** — same idea but the frozen base model is quantized to 4-bit, allowing fine-tuning of 70B models on a single GPU

#### Adapter Layers

Insert small bottleneck networks between Transformer layers. Only the adapters are trained. Slightly less efficient than LoRA but was the original PEFT approach (Houlsby et al., 2019).

### Imitation Learning 

- using a proprietary model to generate a dataset to train a open weight model
- SFT + Imitation learning seem to have decent results 
- But using a smaller and highly curated data set to train results also in very good results

### Reinforcement Learning with verifiable results 

- Relative policy optimization
- Designed algorithm for math and coding problems 
- It doesn't use a value function but a generates multiple answers and scores them against each other with a reward model and takes the average to decide for better answers
- It is a variant of PPO proximal policy optimization

### GRPO — Group Relative Policy Optimization

The RL algorithm used by DeepSeek-R1. Alternative to PPO:

- **No critic model** (PPO uses a value network the same size as the policy — expensive)
- Generate a group of K responses → compare them relative to each other → reward the better ones
- Cheaper and simpler than PPO with competitive performance

The trend: RL algorithms for LLMs are simplifying (PPO → GRPO → REINFORCE variants) while RL training scale increases.

### Constitutional AI (RLAIF)

Anthropic's alternative to human-labeled RLHF. Instead of human annotators scoring outputs, a model critiques its own outputs against a written set of principles (the "constitution") and generates revised versions. A preference dataset is then built from these AI-generated critiques to train the reward model.

- Scales better than human annotation
- The constitution makes alignment decisions explicit and auditable
- Used to train Claude models

### Knowledge Distillation

A technique to transfer the "knowledge" of a large **teacher** model into a smaller **student** model. The student is trained to match the teacher's output distribution (soft labels / logits), not just the hard ground-truth labels.

- Soft targets carry more information than one-hot labels (e.g. the teacher's confidence across wrong classes)
- Produces small models that punch above their parameter count
- Distinct from imitation learning: distillation uses the teacher's logits; imitation learning uses the teacher's generated text as SFT data

# Inference

## Sampling Strategies

At inference time the model produces a probability distribution over the vocabulary at each step. How you sample from that distribution controls creativity vs. determinism.

| Strategy | How it works | Use case |
|---|---|---|
| **Greedy** | Always pick the highest probability token | Fast, deterministic, often repetitive |
| **Beam search** | Keep top-K candidate sequences at each step | Translation, summarization (structured output) |
| **Temperature** | Divide logits by T before softmax. T<1 sharpens, T>1 flattens the distribution | Creative writing (T~0.9), factual Q&A (T~0.1) |
| **Top-K** | Sample only from the K most likely tokens | Reduces tail risk |
| **Top-P (nucleus)** | Sample from the smallest set of tokens whose cumulative probability ≥ P | Adaptive K; more principled than fixed K |

In practice: temperature + top-p together (e.g. T=0.8, p=0.95) is the default for most open-weight serving.

## Quantization

Reducing the numerical precision of model weights to save memory and speed up inference with acceptable quality loss.

| Format | Bits per weight | Memory saving vs FP16 | Notes |
|---|---|---|---|
| FP16 / BF16 | 16 | baseline | Standard training precision |
| INT8 | 8 | 2x | Near-lossless for most models |
| INT4 / GPTQ | 4 | 4x | Some quality loss, large models hold up better |
| GGUF (llama.cpp) | 2–8 | varies | CPU-friendly format for local inference |

**QLoRA** fine-tuning uses INT4 quantization of the base model during training.

## KV Cache

During autoregressive generation, the model recomputes attention for all past tokens at every new step — wasteful. The KV cache stores the Key and Value matrices from previous steps so only the new token needs to be processed.

- Makes inference much faster (linear instead of quadratic cost per step)
- The main memory bottleneck at inference — limits effective batch size
- **Paged Attention** (vLLM) manages KV cache in pages like OS virtual memory, dramatically improving GPU utilization

## Speculative Decoding

Use a small fast **draft model** to generate K tokens in one shot, then verify all K with the large model in a single forward pass. If the large model agrees with the draft, K tokens are accepted at the cost of one step.

- Speeds up large model inference without changing output distribution
- Requires a compatible smaller model (same tokenizer, similar distribution)

# Evaluation

## Perplexity

The standard metric for language model quality during pre-training. Measures how "surprised" the model is by a held-out text corpus. Lower is better.

$PPL = \exp\left(-\frac{1}{N}\sum_{i=1}^{N} \log P(w_i | w_{<i})\right)$

Limitation: perplexity does not correlate well with task performance or instruction-following quality.

## Key Benchmarks

| Benchmark            | What it tests                                      |
| -------------------- | -------------------------------------------------- |
| **MMLU**             | 57-subject academic knowledge (high school → PhD)  |
| **HumanEval / MBPP** | Code generation correctness (unit tests)           |
| **MATH / GSM8K**     | Mathematical reasoning                             |
| **GPQA**             | Graduate-level science Q&A, hard for non-experts   |
| **MT-Bench / Arena** | Multi-turn instruction following; human preference |
| **BLEU / ROUGE**     | N-gram overlap for translation and summarization   |

Benchmark saturation is a real problem — models trained on benchmark data inflate scores without improving real-world capability.

# Further concepts, ideas and terms 

## Collapsing

 This is when LLMs start to reproduce over and over the same content even though they are trained on an immense variety of different content. They have a tendency at one point to collapse to the same. When you ask 50 something questions, it could happen that you get the same answer over and over again and there is not that much diversity in the answer 

## Catastrophical forgetting 

Phenomena that a model forgets how to do task 1 after trained on task 2.
## Data efficiency

How much data does a model need to learn a specific task? A human need fairly few data points to learn a specific task in comparison with a model.

## Scaling 

AI scaling was at first limited by the amount of data used for pretraining especially GPT 1 and 2 were heavily scaled and limited by this factor. Afterwards it is about fine tuning and the fine tuning data in terms of SFT where humans need to collect and curate a data set that contains specified the way how the LLM should behave.

## Hallucination

When a model generates confident-sounding but factually incorrect or fabricated content. Root causes:

- **Knowledge gap** — the fact wasn't in the training data or was seen rarely
- **Memorization vs. generalization** — the model pattern-matches to plausible-sounding continuations rather than retrieving facts
- **Sycophancy** — RLHF trains models to produce responses users rate highly; users often prefer confident answers

Mitigations: RAG (grounding in retrieved facts), citation requirements, sampling at low temperature, chain-of-thought for reasoning tasks, constitutional AI to reduce sycophancy.

## Positional Encodings

Transformers see all tokens in parallel and have no inherent sense of order. Positional encodings inject position information.

**Absolute (original Transformer):** Fixed sinusoidal signals added to token embeddings. Works but doesn't generalize well beyond the training sequence length.

**RoPE — Rotary Position Embedding:** Encodes position by rotating the Query and Key vectors in the attention computation. Relative positions are naturally captured. Generalizes better to longer sequences. Used by LLaMA, Mistral, GPT-NeoX.

**ALiBi — Attention with Linear Biases:** Adds a linear penalty to attention scores based on distance between tokens. No learned position parameters. Strong length generalization. Used by MPT, BLOOM.

**Why it matters for engineers:** Models have a maximum context length determined partly by their positional scheme. Techniques like RoPE scaling and YaRN can extend context beyond the training length with fine-tuning.