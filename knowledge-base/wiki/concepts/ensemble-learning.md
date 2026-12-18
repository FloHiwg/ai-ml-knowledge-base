# Ensemble Learning — Bagging and Boosting

**Related:** [[evaluation/model-selection]] · [[evaluation/statistical-evaluation]]
**Sources:** [[summaries/Tree-Based Methods - Bagging and Boosting]] · [scikit-learn ensemble guide](https://scikit-learn.org/stable/modules/ensemble.html) · [XGBoost tutorial](https://xgboost.readthedocs.io/en/stable/tutorials/model.html)

---

## What does the next tree learn?

Imagine predicting how many minutes a delivery will take. In **bagging**, every tree predicts the full delivery time. In **gradient boosting** with squared error, the next tree predicts how many minutes to add to or subtract from the current estimate.

| | Bagging | Boosting |
|---|---|---|
| What changes at each step? | A new bootstrap sample of training rows | The training signal depends on earlier predictions |
| How do predictions combine? | Average predictions or vote | Add corrections or take a weighted vote, depending on the algorithm |
| Can trees train in parallel? | Yes | Each round needs the previous round’s result |
| Typical benefit | Lower variance for unstable trees | Lower bias by combining simple learners |
| Examples | Bagged trees, random forests | AdaBoost, gradient-boosted trees, XGBoost |

## One dataset, two ways to predict

Suppose we observed four deliveries. The only feature is distance category. Each tree can split once, separating nearby and distant deliveries. Each leaf predicts the mean of the values it was trained on.

| Distance | Observed times (minutes) | Mean |
|---|---|---|
| Nearby | 10, 14 | 12 |
| Distant | 22, 26 | 24 |

What should we predict for a new **distant** delivery?

### Bagging averages complete predictions

For each tree, draw four rows **with replacement**. A row can appear twice or be left out entirely. Here are three possible draws, shown by delivery time.

| Tree | Bootstrap sample | Distant leaf |
|---|---|---|
| 1 | 10, 14, 22, 22 | 22 |
| 2 | 10, 14, 26, 26 | 26 |
| 3 | 10, 14, 22, 26 | 24 |

The bagged prediction is **(22 + 26 + 24) / 3 = 24 minutes**. Each tree could make a prediction on its own. For classification, trees can vote for a class. A scikit-learn random forest averages their class probabilities and picks the class with the highest average.

### Gradient boosting adds corrections

Start with the overall mean of **18 minutes**. Use a learning rate of 0.5, so the model takes half of each proposed correction. At every round, compute the residual for every training row as observed time minus current prediction. The table follows the distant leaf.

| Round | Current estimate | Residuals for 22 and 26 | Mean correction | Updated estimate |
|---|---|---|---|---|
| 1 | 18 | 4, 8 | 6 | 18 + 0.5 × 6 = 21 |
| 2 | 21 | 1, 5 | 3 | 21 + 0.5 × 3 = 22.5 |
| 3 | 22.5 | −0.5, 3.5 | 1.5 | 22.5 + 0.5 × 1.5 = 23.25 |

The third tree outputs **1.5 minutes**. Its contribution is **0.75 minutes**. The ensemble predicts **23.25 minutes**. With this fixed split, each round halves the remaining distance to the group mean. These four training rows illustrate the arithmetic. We would need unseen deliveries to compare accuracy.

---

## Why random forests help

A deep tree can change substantially when a few training rows change. Averaging reduces this **variance** most when the trees make different errors. If one strong predictor wins the first split in almost every tree, bootstrapping alone may leave the trees quite similar.

A **random forest** also samples candidate features at each split. In a real delivery dataset, some trees might split first on traffic or time of day when distance is unavailable. Our one-feature example has no alternative split, so this extra randomization cannot help there.

### Out-of-bag evaluation

With $n$ draws from $n$ rows, a particular row has probability $(1 - 1/n)^n$ of being omitted, approaching **36.8%** for large datasets. To score that row, combine only trees that omitted it. In the example, only tree 2 omitted the 22-minute delivery. Its out-of-bag prediction is 26, an absolute error of four minutes.

If the task is to predict future deliveries, validate on a later time period. Randomly omitting rows can still leave future observations in a tree’s training sample.

## How boosting variants differ

- **AdaBoost for classification** increases the relative weight of misclassified examples before fitting the next learner. The final vote gives more influence to more accurate learners. Persistently mislabeled rows can attract a lot of weight.
- **Gradient boosting** fits a tree to the negative gradient of the loss with respect to the current score. For half squared error this is the residual $y-F(x)$. For binary log loss it is $y-p$, where $p$ is the predicted probability. The update changes the log-odds score before converting it back to a probability.
- **XGBoost** implements gradient boosting. Its tree booster uses both the slope and curvature of the loss to score candidate splits and determine leaf values. Penalties on leaf count and leaf weights can make a small training improvement too costly to justify a split.

## Choosing a model

1. **Start with a random forest** when a single tree’s predictions vary widely across training samples. Tune the minimum leaf size and the number of candidate features per split. Add trees until the validation score stabilizes.
2. **Try gradient boosting** when simple trees consistently miss patterns. Tune tree depth and learning rate together with the number of rounds. A smaller learning rate usually needs more rounds. Use early stopping if validation performance stops improving.
3. **Compare on the same held-out cases.** For deliveries, mean absolute error reports the average size of a miss in minutes. Compare the models’ errors on the same routes and dates, then confirm the choice on an untouched test period.

Bias measures systematic error across training samples. Variance measures how much the prediction changes across those samples. Both methods can affect both quantities. See [[evaluation/model-selection]] for the broader evaluation workflow and [Chapter 8, slides 31–51](https://web.stanford.edu/~hastie/ISLR2/Slides/Ch8_Tree_Based_Methods.pdf#page=33) for empirical comparisons.
