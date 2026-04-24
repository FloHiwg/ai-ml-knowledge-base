# microgpt

**Source:** [[raw/articles/microgpt]]
**Author:** Andrej Karpathy
**Related:** [[summaries/Language Model Training and Inference From Concept to Code]] · [[summaries/Language Models GPT and GPT-2 - by Cameron R. Wolfe, Ph.D.]] · [[wiki/architecture/transformer]] · [[wiki/training/pretraining]]

---

## Core Idea

microgpt is a 200-line, dependency-free Python script that implements the **complete algorithmic essence of training and running a GPT** — dataset, character-level tokenizer, scalar autograd engine, GPT-2-like architecture, Adam optimizer, training loop, and temperature-based inference — all in one file. It is deliberately minimal: "I cannot simplify this any further." The gap between microgpt and production LLMs is entirely *efficiency*, not algorithm.

---

## Dataset and Documents

Training data is a list of 32,000 first names (one per line), treated as **documents**. The model learns to generate new, statistically plausible names. The framing is universal: a ChatGPT conversation is just another "document" — the model completes it one token at a time.

---

## Tokenizer

The simplest possible tokenizer: one integer per unique character. All lowercase letters a–z become token IDs 0–25; a special `BOS` (Beginning of Sequence) token gets ID 26.

```python
uchars = sorted(set(''.join(docs)))  # 26 letters
BOS = len(uchars)                    # ID 26
vocab_size = len(uchars) + 1         # 27
```

Every document is wrapped with `BOS` on both sides: `[BOS, e, m, m, a, BOS]`. The model learns that `BOS` initiates and terminates a name. Production tokenizers (BPE / BBPE) merge frequent character sequences into multi-character tokens for efficiency; the algorithm is unchanged.

---

## Autograd — The `Value` Class

Neural network training requires gradients. microgpt reimplements PyTorch's autograd engine from scratch as a `Value` class that wraps a single scalar:

```python
class Value:
    def __init__(self, data, children=(), local_grads=()):
        self.data = data        # scalar value (forward pass)
        self.grad = 0           # dL/d(this), computed in backward pass
        self._children = children
        self._local_grads = local_grads  # local derivatives at this node
```

Every arithmetic operation (`+`, `*`, `**`, `log`, `exp`, `relu`) creates a new `Value` that records its inputs and local derivatives. The `backward()` method performs topological sort + reverse traversal, applying the chain rule at each node:

```
child.grad += local_grad × v.grad
```

Key subtlety: `+=` accumulation, not assignment — when a value appears in multiple branches, gradients from each branch are summed (multivariable chain rule).

| Operation | Forward | Local grads |
|---|---|---|
| `a + b` | a + b | ∂/∂a = 1, ∂/∂b = 1 |
| `a * b` | a·b | ∂/∂a = b, ∂/∂b = a |
| `a ** n` | aⁿ | ∂/∂a = n·aⁿ⁻¹ |
| `log(a)` | ln(a) | ∂/∂a = 1/a |
| `exp(a)` | eᵃ | ∂/∂a = eᵃ |
| `relu(a)` | max(0,a) | ∂/∂a = 1_{a>0} |

This is **algorithmically identical to PyTorch's `.backward()`**, operating on scalars rather than tensors. See also Karpathy's [micrograd video](https://www.youtube.com/watch?v=VMj-3S1tku0) (2.5h).

---

## Parameters

4,192 parameters total, initialized from `N(0, 0.08)`. The `state_dict` mirrors PyTorch naming:

| Key | Shape | Role |
|---|---|---|
| `wte` | `[vocab_size × n_embd]` | Token embedding table |
| `wpe` | `[block_size × n_embd]` | Position embedding table |
| `layer{i}.attn_wq/wk/wv/wo` | `[n_embd × n_embd]` | Attention projections |
| `layer{i}.mlp_fc1` | `[4·n_embd × n_embd]` | MLP up-projection |
| `layer{i}.mlp_fc2` | `[n_embd × 4·n_embd]` | MLP down-projection |
| `lm_head` | `[vocab_size × n_embd]` | Output projection |

Default config: `n_embd=16`, `n_head=4`, `n_layer=1`, `block_size=16`.

---

## Architecture

The `gpt(token_id, pos_id, keys, values)` function processes **one token at a time**, explicitly maintaining a KV cache across calls:

1. **Embeddings:** look up `wte[token_id]` and `wpe[pos_id]`, add them, apply RMSNorm.
2. **Attention block** (per layer):
   - Project `x` → Q, K, V
   - Append K, V to the KV cache
   - For each head: compute scaled dot-product attention over all cached K/V
   - Concatenate head outputs, project through `attn_wo`
   - Add residual connection
3. **MLP block** (per layer): up-project → ReLU → down-project → add residual
4. **Output:** project final state through `lm_head` → 27 logits

**Differences from GPT-2:** RMSNorm instead of LayerNorm, no biases, ReLU instead of GeLU.

### Key insight: KV cache during training

microgpt uses a KV cache during *training*, which is atypical. The insight: **the KV cache is always conceptually present**; production implementations hide it inside parallelized batched attention. Since microgpt processes tokens sequentially, it builds the cache explicitly. Unlike typical inference, the cached K/V nodes are live `Value` nodes in the computation graph — backprop flows through them.

---

## Training Loop

```python
# For each step:
# 1. Pick document, tokenize → [BOS, t1, t2, ..., BOS]
# 2. Forward: run gpt() at each position, compute loss
# 3. loss = -mean(log p(target_t)) across positions  [cross-entropy]
# 4. loss.backward()  [backprop through full graph]
# 5. Adam update, reset grads
```

**Loss** at position t: `−log p(target_id)`. Ranges from 0 (perfect) to ∞ (model completely wrong). Starting loss ≈ 3.3 (= −log(1/27), random guessing); after 1,000 steps ≈ 2.37.

**Adam optimizer** (from scratch):
```python
m[i] = β1·m[i] + (1−β1)·p.grad          # first moment (momentum)
v[i] = β2·v[i] + (1−β2)·p.grad²         # second moment (variance)
m̂ = m[i] / (1−β1^(step+1))              # bias correction
v̂ = v[i] / (1−β2^(step+1))
p.data -= lr · m̂ / (√v̂ + ε)
```
Settings: `lr=0.01`, `β1=0.85`, `β2=0.99`, with linear LR decay. Adam is smarter than plain gradient descent: momentum prevents oscillation; per-parameter adaptive step sizes handle different gradient scales.

---

## Inference

Start with `BOS`, sample one token at a time, feed back as input, stop on `BOS`:

```python
probs = softmax([l / temperature for l in logits])
token_id = random.choices(range(vocab_size), weights=[p.data for p in probs])[0]
```

**Temperature** controls randomness. `T < 1` sharpens the distribution (conservative), `T → 0` = greedy, `T > 1` flattens it (creative). Default: `T = 0.5`.

---

## Progression (train0.py → train5.py)

Karpathy provides a step-by-step build-up through six files:

| File | What it adds |
|---|---|
| `train0.py` | Bigram count table — no neural net, no gradients |
| `train1.py` | MLP + manual gradients (numerical & analytic) + SGD |
| `train2.py` | Autograd (`Value` class) — replaces manual gradients |
| `train3.py` | Position embeddings + single-head attention + RMSNorm + residuals |
| `train4.py` | Multi-head attention + layer loop → full GPT architecture |
| `train5.py` = `train.py` | Adam optimizer |

---

## Production vs. microgpt

| Dimension | microgpt | Production LLM |
|---|---|---|
| Data | 32K names | Trillions of tokens (web, books, code) |
| Tokenizer | Character-level (27 tokens) | BPE/BBPE (~100K tokens) |
| Autograd | Scalar `Value` (Python) | Tensor autograd (PyTorch, CUDA) |
| Parameters | 4,192 | Hundreds of billions |
| Architecture | 1 layer, n_embd=16 | 100+ layers, d_model=10K+ |
| Training | 1 doc/step, pure Python | Millions of tokens/step, bfloat16, multi-GPU |
| Post-training | None | SFT → RL (RLHF/GRPO) to become a chatbot |
| Inference | Token-at-a-time Python | vLLM, speculative decoding, quantization |

---

## Key Takeaways

- The **full algorithmic content** of a GPT is dataset + tokenizer + autograd + architecture + optimizer + training loop + inference. Everything else is efficiency.
- **Autograd** is just the chain rule applied mechanically at each node of the computation graph; `+=` accumulation handles branching graphs.
- **Cross-entropy loss** = `−log p(correct_next_token)`. 0 if the model is certain and right; → ∞ if it assigns zero probability to the truth.
- **Adam** maintains per-parameter momentum and variance estimates to adapt step sizes; bias correction matters most early in training.
- The **KV cache is conceptually always there** during both training and inference; production training hides it inside parallelized attention.
- **Temperature** in inference is a logit divisor before softmax; lower = more conservative, higher = more random.
- Production LLMs are **the same algorithm**, just wider, deeper, and running on specialized hardware with engineering for efficiency and scale.
