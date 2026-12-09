---
layout: default
---

<style>
  .hero-name { font-family:"Archivo Black",sans-serif; color:var(--navy); font-size:clamp(34px,6vw,52px); line-height:1.05; margin:0 0 6px; }
  .hero-role { font-size:clamp(17px,2.4vw,20px); color:var(--muted); margin:0 0 18px; }
  .pills { display:flex; flex-wrap:wrap; gap:10px; margin:0 0 20px; padding:0; list-style:none; }
  .pills a { display:inline-block; background:#fff; border:1px solid var(--line); border-radius:999px; padding:6px 14px; font-size:14px; color:var(--navy); font-weight:500; }
  .pills a:hover { border-color:var(--accent); text-decoration:none; }
  .pillars { display:grid; grid-template-columns:repeat(auto-fit,minmax(300px,1fr)); gap:14px; margin:18px 0 8px; }
  .pillar { display:block; border:1px solid var(--line); border-left:6px solid; border-radius:12px; padding:16px 18px; color:inherit; }
  .pillar:hover { text-decoration:none; box-shadow:0 4px 14px rgba(23,34,59,.10); }
  .pillar span { display:block; }
  .kicker { font-size:12px; letter-spacing:1.2px; text-transform:uppercase; color:var(--muted); }
  .ptitle { font-size:18px; font-weight:700; color:var(--navy); margin:4px 0 6px; }
  .pdesc { font-size:15px; color:#374151; }
  .plink { margin-top:8px; font-weight:600; }
</style>

<div class="hero-name">Charles Oteng</div>
<p class="hero-role">Healthcare Data Analyst · M.S. Candidate, Applied Data Science &amp; Analytics, Howard University</p>
<ul class="pills">
  <li><a href="mailto:coteng7@outlook.com">coteng7@outlook.com</a></li>
  <li><a href="https://www.linkedin.com/in/charlesa-oteng" target="_blank" rel="noopener">LinkedIn</a></li>
  <li><a href="https://github.com/charlesaoteng7-source" target="_blank" rel="noopener">GitHub</a></li>
  <li><a href="https://public.tableau.com/app/profile/charles.oteng" target="_blank" rel="noopener">Tableau Public</a></li>
</ul>
<p>
  <a class="btn purple" href="resume.html">View my Resume →</a>
  <a class="btn outline" href="resume.pdf" download>Download PDF</a>
</p>

## About Me

I am a data scientist completing an M.S. in Applied Data Science and Analytics, with 6+ years of experience as a Medical Laboratory Scientist turning clinical and operational data into decisions. I work in Python, R, SQL, and Tableau, and I have applied these skills to Medicare and Medicaid analysis, public health visualization, and geospatial analysis. My goal is to practice applied data science in the medical field to advance the shared goal of better human health.

## Capstone Portfolio: What Drove Medicare Part D Spending, 2019–2023?

Medicare Part D gross drug spending rose 54% between 2019 and 2023, from $178 billion to $275 billion. My capstone asks whether high-cost drugs drove that growth, or whether lack of competition did. Using CMS data on 1,906 drugs, I found that **competition, not cost tier, explains price growth**: drugs with only one manufacturer raised real prices 6 to 8 percentage points per year faster than comparable multi-source drugs.

<div class="pillars">
<a class="pillar" href="statistics.html" style="border-left-color:#4682B4;">
<span class="kicker">1 · The Retrospective</span>
<span class="ptitle">Statistics</span>
<span class="pdesc">Exploratory analysis, hypothesis tests (t-test, ANOVA, chi-square, Spearman), and data diagnostics: missing values, outliers, multicollinearity, and treatment imbalance.</span>
<span class="plink" style="color:#4682B4;">View the analysis →</span>
</a>
<a class="pillar" href="machine_learning.html" style="border-left-color:#1B9E77;">
<span class="kicker">2 · The Prediction</span>
<span class="ptitle">Machine Learning</span>
<span class="pdesc">Feature engineering, a stratified train/test split, and a model tournament (linear regression, lasso, random forest, gradient boosting) evaluated with RMSE and R².</span>
<span class="plink" style="color:#1B9E77;">View the models →</span>
</a>
<a class="pillar" href="social_justice.html" style="border-left-color:#7B4EA3;">
<span class="kicker">3 · The Impact</span>
<span class="ptitle">Computational Social Justice</span>
<span class="pdesc">Who pays when drugs have only one maker: how monopoly pricing reaches near-poor older adults, and what should change.</span>
<span class="plink" style="color:#7B4EA3;">Read the essay →</span>
</a>
<a class="pillar" href="story.html" style="border-left-color:#E69F00;">
<span class="kicker">4 · The Visual</span>
<span class="ptitle">Data Storytelling</span>
<span class="pdesc">An interactive Tableau story that walks through the findings for a non-technical audience.</span>
<span class="plink" style="color:#E69F00;">Explore the dashboard →</span>
</a>
</div>

**Code repository:** [github.com/charlesaoteng7-source/PartD-Capstone-EDA](https://github.com/charlesaoteng7-source/PartD-Capstone-EDA)

## Contact

* **Email:** [coteng7@outlook.com](mailto:coteng7@outlook.com)
* **LinkedIn:** [linkedin.com/in/charlesa-oteng](https://www.linkedin.com/in/charlesa-oteng/)
* **GitHub:** [github.com/charlesaoteng7-source](https://github.com/charlesaoteng7-source)
