---
layout: default
title: Machine Learning
---


# Machine Learning: The Prediction

*Feature engineering, model training, and evaluation in R Markdown*

<p>
  <a class="btn" href="PartD_Modeling.html">View the full report →</a>
  <a class="btn plain" href="https://github.com/charlesaoteng7-source/PartD-Capstone-EDA/blob/main/PartD_Modeling.Rmd">R Markdown source (.Rmd)</a>
</p>

## Question

Using only a drug's 2019 characteristics, how well can we predict its real (inflation-adjusted) price growth from 2019 to 2023, and which characteristics drive the prediction? The target is continuous, so this is a **regression** problem evaluated with RMSE and R².

## Workflow

1. **Feature engineering:** one-hot encoding of cost band; a binary single-source indicator; log transforms; numeric features standardized using training-set statistics only.
2. **Leakage control:** a stratified 80/20 train/test split (by single-source status × cost band) made before any step that learns from the data; winsorizing limits computed on the training set only; the test set used once.
3. **Model tournament:** a baseline, linear regression, lasso, random forest, and gradient boosting.
4. **Hyperparameter tuning** with stratified 5-fold cross-validation: lasso λ; random forest `mtry` and `min.node.size`; boosting tree depth, learning rate, and number of trees.
5. **Evaluation and interpretation:** test-set RMSE, R², and MAE; predicted-vs-actual and residual plots; permutation importance, boosting relative influence, and lasso coefficients.

## Results (test set, 234 drugs)

| Model | Test RMSE (pts/year) | Test R² |
|---|---|---|
| Baseline (predict the average) | 6.43 | 0.00 |
| Linear regression | 5.52 | 0.26 |
| Lasso | 5.56 | 0.25 |
| **Random forest** | **5.45** | **0.28** |
| Gradient boosting | 5.46 | 0.28 |

* **The random forest performed best, narrowly.** It cut prediction error by about 15% compared with the baseline, and gradient boosting was essentially tied. The tree models edge out the linear ones because they capture non-linear patterns in how competition and cost interact.
* **Single-source status was the strongest predictor in every model.** The lasso estimates single-source drugs grow about **5 percentage points per year faster**, while it sets cost per beneficiary to zero, and gradient boosting gives the cost bands no influence at all.
* **The ceiling is modest (R² ≈ 0.28).** Much of price growth depends on events not in this data, such as patent expirations and new generic entry. In the capstone, these models serve as building blocks inside double machine learning, which estimates the causal effect of single-source status at **6 to 8 percentage points per year**.

**Next:** [Computational Social Justice: The Impact →](social_justice.html)
