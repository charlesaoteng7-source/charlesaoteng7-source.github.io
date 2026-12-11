---
layout: default
title: Statistics
---


# Statistics: The Retrospective

*Exploratory data analysis, hypothesis testing, and pre-modeling diagnostics in R Markdown*

<p>
  <a class="btn" href="PartD_EDA.html">View the full report →</a>
  <a class="btn plain" href="https://github.com/charlesaoteng7-source/PartD-Capstone-EDA/blob/main/PartD_EDA.Rmd">R Markdown source (.Rmd)</a>
</p>

## Question

Did high-cost drugs drive the growth in Medicare Part D spending from 2019 to 2023, or did market competition (single-source vs. multi-source drugs) matter more? Before building any model, this notebook checks the structure and quality of the data and tests the main hypotheses formally.

## Data

CMS Medicare Part D Spending by Drug, 2019–2023: 1,906 drugs (brand and generic versions combined by generic name), adjusted to 2023 dollars with the CPI-U. The analytic sample is 1,171 drugs present in both 2019 and 2023, grouped into four fixed 2019 cost bands.

## What the notebook covers

1. **Data integrity:** missing beneficiary counts (CMS suppression of counts below 11, so excluded rather than imputed), an unbalanced panel, and outliers (IQR rule, then winsorizing at the 1st and 99th percentiles instead of deleting real price swings).
2. **Descriptive statistics and distributions:** mean, median, SD, and IQR for the outcome and covariates; histograms, density plots, and boxplots; a Spearman correlation matrix.
3. **Hypothesis tests,** each with a non-parametric check.
4. **Multicollinearity:** exact linear dependence (`alias`) and variance inflation factors (VIF).
5. **Treatment imbalance:** single- vs. multi-source balance within cost bands, propensity-score overlap, trimming, and inverse-probability weighting.

## Key results

| Test | Hypothesis (H1) | Result |
|---|---|---|
| Welch t-test (+ Wilcoxon) | Real price growth differs between single- and multi-source drugs | Single-source drugs grew **5.8 points/year faster**; p < 0.001; Cohen's d = 0.73 |
| Welch ANOVA (+ Kruskal-Wallis) | Price growth differs across 2019 cost bands | Significant (p < 0.001), but not "higher cost, faster growth": the jump coincides with the jump in single-source share |
| Chi-square | Market structure is associated with cost band | Strong association (Cramér's V = 0.50): about 90% of drugs in the top two bands are single-source |
| Spearman correlation | 2019 cost is correlated with price growth | ρ = 0.30 overall, but weak and opposite in sign within each market type |

**Diagnostics:** spending, claims, and beneficiaries were nearly redundant (VIF up to 97). Replacing them with one volume measure plus ratios brought every VIF below 2. The number of manufacturers was dropped because single-source status is defined from it. Treatment balance is about 50/50 overall but severely uneven within cost bands, which the modeling stage handles with stratification.

**Takeaway:** the statistics point to competition, not cost tier, as the factor tied to price growth, which set up the machine learning and causal analysis that followed.

**Next:** [Machine Learning: The Prediction →](machine_learning.html)
