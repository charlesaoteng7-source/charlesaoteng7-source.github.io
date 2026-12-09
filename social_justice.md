---
layout: default
title: The Price of No Competition
---


# The Price of No Competition: Who Pays When Drugs Have Only One Maker

*Computational Social Justice Statement · Charles Oteng*

## The Problem: Who Is Harmed and Why

Medicare Part D is meant to protect older and disabled Americans from unaffordable drug costs. For one group it does not serve its purpose: **near-poor older adults, who are disproportionately Black and Hispanic, and who earn too much money to qualify for Low-Income Subsidy (LIS) help but not enough to pay these high drug costs.**

This inequity is due to structural deficiencies. Brand-name manufacturers extend their monopolies through dense "patent thickets." A study of the ten top-selling U.S. drugs found 1,429 patents and applications, almost 75% filed after FDA approval, a pattern that can delay cheaper generic competition for years (Horrow et al., 2024). Meanwhile, Part D plans increasingly charge deductibles and coinsurance, which tie what patients pay to the drug's list price. That list price does not reflect the rebates manufacturers pay to plans (USC Schaeffer Center, 2025). Even before these changes, Part D enrollees without LIS faced annual out-of-pocket costs of $2,622 to $16,551 for a single specialty drug (KFF, 2019).

The burden of these costs is not shared equally. In a national survey of Medicare beneficiaries, 35.1% of Black and 36.5% of Hispanic seniors reported skipping or delaying prescribed medication because of cost, compared with 26.7% of white seniors; once income was accounted for, the racial gap was no longer statistically significant (Gellad et al., 2007). The rationing of medicine follows income, and income follows race. These disparities persisted after Part D began (Bakk, 2015). Most revealing, beneficiaries with incomes of $15,000 to $25,000 had 50% higher odds of cost-related nonadherence than those earning over $50,000, while the poorest beneficiaries, who are more likely to receive LIS, did not (Nekui et al., 2021). The people most exposed are those who fall outside the safety net.

## The Findings: What the Data Show

My capstone project analyzed CMS Part D Spending by Drug data for 1,906 drugs, 2019–2023, adjusted for inflation. Gross spending increased 54%, from $178 billion to $275 billion. The common explanation is that expensive drugs drove this growth. My analysis tells a different story.

**Cost tier was not the cause.** I split the high-cost group's $5.9 billion spending increase into its parts, using a method called log-mean Divisia decomposition. General inflation added $3.6 billion, and enrollment growth added $2.6 billion. Real prices per prescription did not add anything; they fell by $0.2 billion. In other words, Medicare spent more on these drugs because prices rose with inflation and more people used them, not because their makers raised prices faster than inflation. Across all drugs, costlier drugs did see faster price growth (Spearman ρ = 0.30), but that link weakened sharply, and even reversed for multi-source drugs, once I looked at each market type separately. High cost was largely a stand-in for lack of competition.

**Competition was the true cause.** Single-source drugs, those with only one manufacturer, raised real prices 5.8 percentage points per year faster than multi-source drugs (Welch t-test, p < 0.001). After adjusting for drug size, cost, and dosage with double machine learning, the gap remained: 6 to 8 percentage points per year. A causal forest found a positive effect in every cost band, including the cheapest drugs. Over four years, a 6-point annual gap compounds into prices roughly 25% higher than those of comparable competitive drugs.

This is the problem: a policy aimed only at "expensive drugs" would miss the mechanism. The problem is monopoly pricing, and it reaches patients at every cost tier.

**Limitations and bias.** My data cannot see patients. The CMS file reports spending per drug, with no race, income, or LIS status, so I connect my findings to marginalized groups through the literature, not my own regressions. Spending is gross, before confidential rebates, so it overstates what Medicare pays, though it is the price on which much coinsurance is calculated. The file covers only people in Part D, so it misses those who never fill a prescription because they cannot afford it, which is the population at the center of this essay. My sample excludes drugs launched after 2019, and my causal estimates assume no unmeasured confounders, such as patent strength or clinical uniqueness. Any future work linking this data to demographics must also deal with the fact that Medicare's own race and ethnicity data are less accurate for Hispanic, Asian/Pacific Islander, and American Indian/Alaska Native beneficiaries (HHS OIG, 2022).

**How my models account for bias.** I built several safeguards into the analysis. I split the data for training and testing by market type and cost band, so small groups, such as the few multi-source high-cost drugs, are represented in both. My double machine learning models adjust for drug size, cost, and dosage, and I trimmed drugs with no comparable counterpart, so the estimates compare like with like rather than expensive specialty drugs with cheap generics. I capped extreme price swings so that a handful of drugs could not dominate the results. What my models cannot do is check whether their errors fall harder on any group of patients, because the data contain no patient demographics. That fairness audit is the next step, and it depends on the equity data I call for below.

## The Call to Action

The evidence points to competition, so the remedies should restore it or replace it.

1. **Target negotiation at monopoly price growth.** Medicare's Drug Price Negotiation Program now covers 25 Part D drugs, with negotiated prices taking effect in 2026 and 2027 (CMS, 2025). Selection is driven mainly by total spending. CMS and Congress should also weight *real price growth among single-source drugs*, the pattern my models identify, so that negotiation reaches drugs before they become budget-breaking.
2. **Thin the patent thickets.** The Patent and Trademark Office should scrutinize secondary patents filed after FDA approval, and the Federal Trade Commission should keep challenging tactics that delay generic and biosimilar entry.
3. **Base patient cost-sharing on net prices.** Coinsurance tied to list prices charges patients for rebates they never see. Cost-sharing based on net prices would protect them before they reach the $2,000 annual cap.
4. **Close the near-poor gap.** Extend full Low-Income Subsidy protection further up the income scale, where cost-related nonadherence is highest.
5. **Publish equity data.** CMS should release Part D spending and out-of-pocket costs by LIS status, income, and self-reported race, so disparities can be measured directly rather than inferred.

## The Human Cost

Behind each row in my dataset is a prescription someone needed. When a drug has only one maker and its price climbs faster than inflation year after year, the patients who absorb that increase are not abstractions. Skipping medicine because of cost is linked to heart attacks, strokes, and preventable hospital stays (Madden et al., 2008). Every year without action, the price of no competition is paid in avoidable illness by those with the least room to pay it.

---

## References

* Bakk, L. (2015). Racial/ethnic differences in cost-related nonadherence and Medicare Part D: A longitudinal comparison. *Journal of Health Care for the Poor and Underserved, 26*(4), 1132–1148. <https://muse.jhu.edu/article/597751>
* Centers for Medicare & Medicaid Services. (2019–2023). *Medicare Part D Spending by Drug* [Data set]. data.cms.gov
* Centers for Medicare & Medicaid Services. (2025, November 25). *CMS delivers savings for seniors on 15 major drugs for cancer, chronic disease* [Press release]. <https://www.cms.gov/newsroom/press-releases/cms-delivers-savings-seniors-15-major-drugs-cancer-chronic-disease>
* Gellad, W. F., Haas, J. S., & Safran, D. G. (2007). Race/ethnicity and nonadherence to prescription medications among seniors: Results of a national study. *Journal of General Internal Medicine, 22*(11), 1572–1578. <https://doi.org/10.1007/s11606-007-0385-z>
* HHS Office of Inspector General. (2022). *Inaccuracies in Medicare's race and ethnicity data hinder the ability to assess health disparities* (OEI-02-21-00100). <https://oig.hhs.gov/oei/reports/OEI-02-21-00100.asp>
* Horrow, C., Gabriele, S. M. E., Tu, S. S., Sarpatwari, A., & Kesselheim, A. S. (2024). Patent portfolios protecting 10 top-selling prescription drugs. *JAMA Internal Medicine, 184*(7), 810–817. <https://doi.org/10.1001/jamainternmed.2024.0836>
* KFF. (2019). *The out-of-pocket cost burden for specialty drugs in Medicare Part D in 2019.* <https://www.kff.org/medicare/press-release/medicare-part-d-enrollees-with-serious-health-conditions-can-face-thousands-of-dollars-in-out-of-pocket-costs-annually-for-specialty-drugs/>
* Madden, J. M., Graves, A. J., Zhang, F., et al. (2008). Cost-related medication nonadherence and spending on basic needs following Medicare Part D. *JAMA, 299*(16), 1922–1928. <https://doi.org/10.1001/jama.299.16.1922>
* Nekui, F., Galbraith, A. A., Briesacher, B. A., et al. (2021). Cost-related medication nonadherence and its risk factors among Medicare beneficiaries. *Medical Care, 59*(1), 13–21. <https://doi.org/10.1097/MLR.0000000000001458>
* USC Schaeffer Center for Health Policy & Economics. (2025). *The growing cost-sharing burden in Medicare Part D.* <https://schaeffer.usc.edu/research/cost-sharing-burden-medicare-part-d/>

