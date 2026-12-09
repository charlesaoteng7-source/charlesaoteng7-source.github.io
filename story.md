---
layout: default
title: What Drove Medicare Part D Spending?
---


# Competition, Not Cost: What Really Drove Medicare Part D Spending, 2019–2023

## Executive Summary

Medicare Part D gross drug spending rose 54% between 2019 and 2023, from $178 billion to $275 billion. A common assumption is that the most expensive drugs drove this growth, which would point policy at high-cost drugs. I tested that assumption using CMS Medicare Part D Spending by Drug data for 1,906 drugs, adjusted for inflation with CPI-U. I fixed each drug in its 2019 cost group, split spending growth into inflation, real price, enrollment and use per enrollee with a log-mean Divisia (LMDI) decomposition, and estimated the effect of competition on 1,171 drugs with double machine learning and a causal forest. **The key insight: cost tier was not the driver; competition was.** In the high-cost group, general inflation and enrollment growth explained the increase, while real prices per claim stayed flat. Drugs with only one manufacturer raised real prices about 6–8 percentage points per year faster than comparable multi-source drugs.

## How to Use the Dashboard

* **Move through the story:** click the caption boxes across the top of the dashboard, or use the arrows on either side, to step from one scene to the next.
* **Hover** over any bar, point or line to see the exact values in a tooltip.
* **Click a mark or legend item** to highlight it; click it again (or an empty area) to clear the highlight.
* **Reset or expand:** use the toolbar at the bottom to undo your changes, or the full-screen button for a larger view. On a small screen, [open the dashboard on Tableau Public](https://public.tableau.com/app/profile/charles.oteng/viz/WhatDroveMedicarePartDSpending2019-2023/Story1).

<div style="position:relative; width:100%; max-width:1400px; margin:24px auto;">
  <iframe
    src="https://public.tableau.com/views/WhatDroveMedicarePartDSpending2019-2023/Story1?:showVizHome=no&:embed=true&:toolbar=yes&:display_count=no&:language=en-US"
    title="Interactive Tableau story: What Drove Medicare Part D Spending, 2019–2023"
    width="100%"
    height="900"
    style="border:0; display:block;"
    allowfullscreen>
  </iframe>
</div>

## Data and Methods

* **Data:** Centers for Medicare & Medicaid Services, *Medicare Part D Spending by Drug*, 2019–2023. Spending is gross (before manufacturer rebates). Brand and generic versions are combined under one generic name, and medical supplies are removed.
* **Inflation:** all dollars converted to 2023 values with the CPI-U (+19.2% from 2019 to 2023).
* **Cost groups:** drugs grouped by 2019 spending per beneficiary and kept in that group through 2023. High-cost = 95th to under 99th percentile; low-cost = bottom 25%.
* **Single-source:** exactly one manufacturer with Part D spending in 2019.
* **Methods:** LMDI decomposition of spending growth; double machine learning (DoubleML) and a causal forest (grf) to estimate the effect of single-source status on real price growth.
* **Analysis:** [Statistics](statistics.html) · [Machine Learning](machine_learning.html) · [Code repository](https://github.com/charlesaoteng7-source/PartD-Capstone-EDA)

