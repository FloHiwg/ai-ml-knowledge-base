# Tree-Based Methods - Bagging and Boosting

**Source:** [[raw/articles/Tree-Based Methods - Bagging and Boosting]]
**Authors:** Gareth James, Daniela Witten, Trevor Hastie and Robert Tibshirani
**Related:** [[summaries/Applying Statistics to LLM Evaluations]] · [[summaries/AI Engineering/Chapter 4]]

---

## Core Idea

A small change to the training set can change a tree’s first split and every decision below it. The [Chapter 8 slides](https://web.stanford.edu/~hastie/ISLR2/Slides/Ch8_Tree_Based_Methods.pdf#page=33) explore two ways to improve on a single tree. Bagging averages across plausible fits. Boosting builds a predictor in stages, using each new tree to address patterns the current model misses.

---

## What changes between trees?

| Method | Training procedure | What to check |
|---|---|---|
| Bagging | Resample rows with replacement and fit the original target each time. | Estimate performance on each row using the trees that omitted it. |
| Random forest | Also draw a fresh set of candidate features at each node. | Test whether less similar trees improve the average. |
| Squared-error boosting | Fit the current residuals and add a fraction of the fitted tree. | Select the number of rounds together with the learning rate and tree size. |

## Two experiments with different targets

In the gene expression example, the authors used 500 features selected by variance on the training set. The two comparisons ask different questions.

- **15 classes, slides 38–40.** A single tree had 45.7% test error. Restricting split candidates gave the forest a small advantage over bagging.
- **Two classes, slides 45–46.** The task changed to distinguishing cancer from normal tissue. A single tree had 24% test error. Boosted stumps had the lowest observed error among the ensembles, but the differences were small relative to standard errors of about two percentage points.

The two single-tree error rates cannot measure an improvement between methods because the labels changed. See [[evaluation/statistical-evaluation]] for how to interpret uncertainty in model comparisons.

---

## Key Takeaways

- The heart data example shows that out-of-bag and test error can differ on a particular split.
- A stump uses one split. Summing stumps gives an additive model, while greater depth allows interactions.
- A forest can summarize how much splits on each feature reduced impurity across trees. This describes the fitted model and gives no causal interpretation.
- See [[concepts/ensemble-learning]] for the arithmetic behind averaging and residual updates, plus AdaBoost and XGBoost.
