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
* **Reset or expand:** use the toolbar at the bottom to undo your changes, or the full-screen button for a larger view. On a small screen the story shrinks to fit; use the button below it to open it full screen on Tableau Public.

<style>
  /* Let the story use more width than the text column, then shrink it to fit smaller screens */
  .viz-bleed { position:relative; left:50%; transform:translateX(-50%);
               margin:28px 0; overflow:hidden;
               border:1px solid #000000; background:#FAF9F6; }
  #viz-scaler { transform-origin:0 0; }
  #viz-scaler iframe { border:0; display:block; }
</style>

<div class="viz-bleed" id="viz-box">
  <div id="viz-scaler">
    <iframe id="viz-frame"
      src="https://public.tableau.com/views/WhatDroveMedicarePartDSpending2019-2023/Story1?:showVizHome=no&:embed=y&:toolbar=yes&:display_count=no&:device=desktop&:language=en-US"
      title="Interactive Tableau story: What Drove Medicare Part D Spending, 2019–2023"
      allowfullscreen></iframe>
  </div>
</div>

<script>
  (function () {
    // The story's full size in Tableau (Story pane > Size). Change these two numbers if yours differs.
    var VIZ_W = 1400, VIZ_H = 957;  // story is 1400 x 930, plus the Tableau toolbar
    var box = document.getElementById("viz-box");
    var scaler = document.getElementById("viz-scaler");
    var frame = document.getElementById("viz-frame");
    frame.width = VIZ_W; frame.height = VIZ_H;
    scaler.style.width = VIZ_W + "px"; scaler.style.height = VIZ_H + "px";
    function fit() {
      // Shrink to fit both the page width and the height of the window
      var avail = Math.min(window.innerWidth - 32, 1400);
      var scale = Math.min(1, avail / VIZ_W, (window.innerHeight - 40) / VIZ_H);
      scaler.style.transform = "scale(" + scale + ")";
      box.style.width = Math.floor(VIZ_W * scale) + "px";
      box.style.height = Math.ceil(VIZ_H * scale) + "px";
    }
    window.addEventListener("resize", fit);
    fit();
  })();
</script>

<p><a class="btn" href="https://public.tableau.com/app/profile/charles.oteng/viz/WhatDroveMedicarePartDSpending2019-2023/Story1" target="_blank" rel="noopener">Open full screen on Tableau Public</a></p>

## Data and Methods

* **Data:** Centers for Medicare & Medicaid Services, *Medicare Part D Spending by Drug*, 2019–2023. Spending is gross (before manufacturer rebates). Brand and generic versions are combined under one generic name, and medical supplies are removed.
* **Inflation:** all dollars converted to 2023 values with the CPI-U (+19.2% from 2019 to 2023).
* **Cost groups:** drugs grouped by 2019 spending per beneficiary and kept in that group through 2023. High-cost = 95th to under 99th percentile; low-cost = bottom 25%.
* **Single-source:** exactly one manufacturer with Part D spending in 2019.
* **Methods:** LMDI decomposition of spending growth; double machine learning (DoubleML) and a causal forest (grf) to estimate the effect of single-source status on real price growth.
* **Analysis:** [Statistics](statistics.html) · [Machine Learning](machine_learning.html) · [Code repository](https://github.com/charlesaoteng7-source/PartD-Capstone-EDA)

