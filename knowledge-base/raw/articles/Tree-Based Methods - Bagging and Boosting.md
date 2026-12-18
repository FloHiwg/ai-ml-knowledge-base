# Tree-Based Methods - Bagging and Boosting

**Primary source** · [An Introduction to Statistical Learning, Chapter 8 slides (PDF)](https://web.stanford.edu/~hastie/ISLR2/Slides/Ch8_Tree_Based_Methods.pdf#page=33)
**Authors** · Gareth James, Daniela Witten, Trevor Hastie and Robert Tibshirani
**Scope** · Slides 31–51 of *Tree-based Methods*, numbered in the slide footer. The [authors’ resource page](https://www.statlearning.com/resources-python) includes the complete deck and links to the lab notebooks.

## Reading guide

| Slides | Question to follow |
|---|---|
| 31–36 | Which training observations can evaluate a tree that was fitted on a bootstrap sample? |
| 37–40 | How does restricting split candidates affect the similarity of trees? |
| 41–44 | What target does the next regression tree see after an update? |
| 45–49 | How do tree size, learning rate and the number of rounds affect the comparison? |
| 50–51 | What can we learn about individual features once we lose the simplicity of a single tree? |

## Implementation references

- [scikit-learn User Guide — Ensembles](https://scikit-learn.org/stable/modules/ensemble.html) covers probability averaging in random forests, the loss gradient in boosting and sample weights in AdaBoost.
- [XGBoost — Introduction to Boosted Trees](https://xgboost.readthedocs.io/en/stable/tutorials/model.html) derives the score for a proposed tree from the training objective and its complexity penalty.

See [[summaries/Tree-Based Methods - Bagging and Boosting]] for the findings and [[concepts/ensemble-learning]] for a worked example.
