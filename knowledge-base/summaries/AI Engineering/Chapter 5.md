# Chapter 5

**Source:** AI Engineering, Chapter 5 (raw source chapter not present in `raw/articles`)  
**Author:** Unknown  
**Related:** [[wiki/inference/prompt-engineering]] · [[wiki/inference/prompting-and-reasoning]] · [[wiki/applications/prompt-injection]] · [[wiki/applications/guardrails]]

---

## Core Idea

Prompt engineering is the cheapest and most accessible way to adapt a model to a task, so it should usually be pushed far before fine-tuning. This chapter covers prompt structure, practical prompting techniques, prompt organization, and the security implications of exposing models to adversarial inputs.

---

## Prompt Foundations

A prompt is the full instruction package given to a model. It can include:

- a task description
- optional examples for in-context learning
- the concrete user request
- contextual material the model should use

### Zero-Shot and Few-Shot Prompting

- **Zero-shot** gives instructions without examples.
- **Few-shot** teaches the task behavior through a handful of examples inside the prompt.

This is a form of in-context learning: the model adapts behavior at inference time without changing its weights.

### System and User Prompts

Many chat APIs separate:

- a **system prompt** for role, constraints, and high-level behavior
- a **user prompt** for the current task

In practice these are usually concatenated into one final model input, so formatting details and chat-template correctness matter more than they first appear.

### Context Length and Positional Effects

Longer context windows expand what prompting can do, but retrieval quality is not uniform across the sequence. Models tend to use the beginning and end of the prompt more reliably than the middle, which creates a "lost in the middle" style risk for long inputs.

---

## Prompt Engineering Best Practices

### Write Explicit Instructions

- State the task clearly.
- Spell out edge cases and ambiguity handling.
- If the task uses scores or labels, define the exact scale.
- Specify the output format when downstream systems depend on it.

### Use Persona, Examples, and Structure

- Personas can steer tone and viewpoint.
- Examples reduce ambiguity, especially for nuanced or sensitive tasks.
- Structural markers and clear delimiters reduce parsing errors.

### Provide Enough Context

Better context reduces hallucinations and makes the model less reliant on hazy parametric memory. When context is not already available, retrieval or tool use may outperform longer hand-written prompts.

### Break Complex Work into Smaller Steps

Prompt chaining improves:

- monitoring
- debugging
- parallelization
- controllability

The trade-off is more latency and coordination overhead.

### Give the Model Time to Think

Techniques such as chain-of-thought prompting, self-critique, or explicit decision explanation can improve reasoning quality on complex tasks.

### Iterate and Version Prompts

Prompting is empirical work. Strong teams version prompts, track experiments, and compare changes against stable evaluation data rather than relying on intuition alone.

### Be Careful with Prompting Tools

Frameworks such as DSPy-style optimizers or automated prompt search tools can help, but they may hide extra model calls, use the wrong template, or change behavior silently. Generated prompts should be inspected rather than blindly trusted.

---

## Organizing Prompts in Real Systems

Prompts age like code and should be managed like code.

- Keep prompts separate from application logic when possible.
- Store them in reusable files or a prompt catalog.
- Version them explicitly.
- Track metadata such as owner, purpose, and evaluation results.

This makes collaboration, rollback, testing, and prompt audits much easier.

---

## Defensive Prompt Engineering

Prompting is also part of the attack surface.

### Attack Classes

- **Prompt extraction:** attempts to recover the system prompt or hidden instructions
- **Jailbreaking / prompt injection:** attempts to override intended behavior
- **Indirect prompt injection:** malicious instructions embedded in external content such as webpages, emails, or documents
- **Information extraction:** attempts to recover memorized or contextual sensitive data

Larger and more capable models can become more useful targets because they may memorize more, follow more complex adversarial instructions, and have access to more tools.

### Defense Layers

- **Evaluation metrics:** track both violation rate and false refusal rate
- **Model-level defense:** train instruction hierarchy and malicious-input recognition
- **Prompt-level defense:** restate constraints and anticipated failure modes
- **System-level defense:** isolate risky actions, require approval for impactful operations, and add input/output guardrails

The main security lesson is that this remains a cat-and-mouse game. Prompt design helps, but structural system defenses matter more as model capabilities increase.

---

## Key Takeaways

- Prompt engineering is usually the highest-leverage adaptation method before fine-tuning.
- Prompt structure, chat templates, and output constraints all materially affect results.
- Prompt decomposition and deliberate reasoning prompts improve complex-task performance.
- Prompt changes should be versioned and evaluated, not treated as throwaway text.
- Prompt security cannot rely on wording alone; system design and guardrails are essential.
