# Autograd and Backpropagation

**Related:** [[architecture/transformer]] · [[training/pretraining]] · [[training/optimization]]
**Sources:** [[summaries/microgpt]]

---

## What It Is

Autograd is the mechanism that computes gradients automatically through an arbitrary computation graph. Every differentiable function applied to model parameters builds a graph of operations; backpropagation traverses this graph in reverse to compute `∂L/∂p` for every parameter `p`. This is what `loss.backward()` does in PyTorch.

---

## The `Value` Class (microgpt)

Andrej Karpathy's microgpt implements a complete scalar autograd engine in ~30 lines:

```python
class Value:
    def __init__(self, data, children=(), local_grads=()):
        self.data = data         # scalar (forward pass result)
        self.grad = 0            # dL/d(this), computed by backward()
        self._children = children
        self._local_grads = local_grads  # d(this)/d(child) for each child
```

Every operation creates a new `Value` recording its inputs (`_children`) and the local derivative at that operation (`_local_grads`). For example, multiplication:

```python
def __mul__(self, other):
    return Value(self.data * other.data, (self, other), (other.data, self.data))
    #                                      children       local grads:  ∂/∂a=b, ∂/∂b=a
```

---

## Local Gradients Table

| Operation | Forward | Local gradients |
|---|---|---|
| `a + b` | a + b | ∂/∂a = 1, ∂/∂b = 1 |
| `a * b` | a·b | ∂/∂a = b, ∂/∂b = a |
| `a ** n` | aⁿ | ∂/∂a = n·aⁿ⁻¹ |
| `log(a)` | ln(a) | ∂/∂a = 1/a |
| `exp(a)` | eᵃ | ∂/∂a = eᵃ |
| `relu(a)` | max(0, a) | ∂/∂a = 1_{a>0} |

---

## Backward Pass

`backward()` applies the chain rule across the entire graph:

```python
def backward(self):
    # topological sort (leaves first, root last)
    topo = []
    visited = set()
    def build_topo(v):
        if v not in visited:
            visited.add(v)
            for child in v._children:
                build_topo(child)
            topo.append(v)
    build_topo(self)

    self.grad = 1  # dL/dL = 1 at the root (loss node)
    for v in reversed(topo):
        for child, local_grad in zip(v._children, v._local_grads):
            child.grad += local_grad * v.grad  # chain rule
```

The chain rule step: if `L` is the loss and `v` has a child `c` with local gradient `∂v/∂c`, then:

```
∂L/∂c += (∂v/∂c) · (∂L/∂v)
```

**Why `+=` not `=`?** When a value appears in multiple branches of the graph, gradients flow back along each branch independently and are summed. This follows the multivariable chain rule.

---

## Analogy

"If a car travels twice as fast as a bicycle and the bicycle is four times as fast as a walking man, the car travels 2 × 4 = 8 times as fast as the man." The chain rule multiplies local rates of change along each path back to the parameters.

---

## From Scalars to Tensors

PyTorch runs the identical algorithm on tensors (multi-dimensional arrays) rather than individual scalars — `a.grad` becomes a tensor of the same shape as `a`. CUDA kernels fuse operations for speed. The math is unchanged.

microgpt is algorithmically identical to PyTorch's `.backward()`:

```python
# microgpt (scalar)        # PyTorch (tensor)
a = Value(2.0)             a = torch.tensor(2.0, requires_grad=True)
b = Value(3.0)             b = torch.tensor(3.0, requires_grad=True)
L = a * b + a              L = a * b + a
L.backward()               L.backward()
print(a.grad)  # 4.0       print(a.grad)  # tensor(4.)
```

---

## Why It Matters

Autograd is the foundation of all neural network training. Without it, every new architecture would require manually deriving and implementing gradient formulas — error-prone and inflexible. With autograd, any differentiable function composed from the primitive operations above is automatically trainable.

The only constraints: all operations must be differentiable, and the computational graph must be retained until `.backward()` is called.
