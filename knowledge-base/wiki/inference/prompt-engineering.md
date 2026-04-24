# Prompt Engineering

**Related:** [[inference/prompting-and-reasoning]] · [[training/fine-tuning]] · [[applications/prompt-injection]] · [[applications/guardrails]] · [[applications/rag]]
**Sources:** [[summaries/AI Engineering/Chapter 5]]

---

## Core Idea

Prompt engineering is the practice of shaping model behavior through instructions, examples, structure, and context at inference time. It is usually the cheapest adaptation lever available, so strong systems push prompting far before moving to heavier interventions such as fine-tuning.

---

## Prompt Anatomy

A prompt can include:

- task instructions
- role or persona framing
- examples for in-context learning
- context or retrieved evidence
- formatting constraints
- the concrete user request

Many chat APIs split this across system, developer, and user messages, but the model ultimately sees one ordered sequence. Small formatting mismatches to the expected chat template can therefore create silent performance regressions.

---

## Core Practices

### Write explicit instructions

- say exactly what the model should do
- define edge-case behavior
- specify the scoring scale if the task uses one
- constrain the output format when machines will parse it

### Use examples where ambiguity is high

Few-shot examples are especially useful for:

- nuanced style transfer
- sensitive refusal boundaries
- structured extraction
- hard-to-describe formatting expectations

### Provide enough context

Supplying the right facts directly is often more effective than hoping the model recalls them parametrically. If the context is large or dynamic, retrieval or tools may be better than a giant static prompt.

### Decompose complex tasks

Break multi-step work into smaller prompts when it improves:

- interpretability
- debugging
- parallelism
- controllability

This trades some simplicity for higher latency and orchestration overhead.

### Give the model time to think

Prompting strategies such as chain-of-thought, self-critique, or deliberate planning can improve performance on reasoning-heavy tasks. See [[inference/prompting-and-reasoning]] for the inference-time reasoning side.

---

## Long Context and Prompt Positioning

Longer context windows increase what can fit into one call, but they do not remove prompt design concerns.

- important instructions are often followed more reliably near the beginning of the prompt
- relevant evidence placed in the middle can be underused
- context bloat increases cost and can dilute the strongest signals

Prompt engineering therefore includes deciding **what not to include**, not only what to add.

---

## Prompt Operations

Prompts should be managed like code:

- keep them in dedicated files or prompt catalogs
- version them explicitly
- track ownership and evaluation results
- compare prompt revisions on stable evaluation datasets

Prompt optimizers and automated prompt-search tools can help, but they may hide expensive extra model calls or generate brittle prompts. Inspect the produced prompts and monitor cost.

---

## Prompt Engineering Versus Fine-Tuning

Prompting is best when:

- the behavior can be taught with clear instructions or examples
- the task changes frequently
- iteration speed matters more than absolute specialization

Fine-tuning becomes more attractive when:

- the prompt is doing too much work repeatedly
- the desired behavior is stable and repetitive
- output style, latency, or robustness needs exceed what prompting can reliably deliver

---

## Defensive Prompt Engineering

Prompt design is also part of the security surface.

### Common attack goals

- extract the hidden system prompt
- override safety or policy instructions
- smuggle instructions through untrusted content
- trigger memorized or sensitive data leakage

### Defensive layers

- prompt wording that clearly states allowed and disallowed behavior
- instruction hierarchy learned through post-training
- input and output guardrails
- human approval for consequential actions
- architectural isolation for untrusted content

Prompt design helps, but it is not sufficient on its own. See [[applications/prompt-injection]] and [[applications/guardrails]].
