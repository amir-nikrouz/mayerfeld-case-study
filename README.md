# Mayerfeld Consulting – Data Analyst Case Study

Work I completed during my **Data Analyst apprenticeship at Mayerfeld Consulting** (October 2026).

**Tools:** Python (pandas, SciPy) · Jupyter · Tableau
**Methods:** Welch t-tests, paired t-test, chi-square tests with Cramér's V, Pearson correlation, data cleaning and validation, dashboard design

| Part | What it is | File |
|---|---|---|
| 1 | Statistical testing on e-commerce data (ShopNow) | [`shopnow_statistical_testing.ipynb`](shopnow_statistical_testing.ipynb) |
| 2 | Household spending dashboard (UK Living Costs and Food survey) | [`household_expenditure_dashboard.twb`](household_expenditure_dashboard.twb) |

---

## 1. ShopNow: which customer and session factors relate to spending and conversion?

**Business question:** ShopNow wanted to know whether country, discounts, gender, acquisition channel, device and browsing behaviour relate to purchase value or conversion, and so whether they should guide marketing decisions.

**Data:** about 10,000 customers, about 70,000 web sessions and their transactions.

### Data preparation
- Found repeated session IDs with conflicting information and removed all 200 affected rows, leaving 69,900 sessions.
- Standardised channel labels (for example `Email`/`email`, `paid_Search`/`paid_search`).
- Avoided counting the same customer many times: used each customer's first usable session for the session tests, and one random purchase per customer for the category test.
- Re-ran the transaction-level tests at customer level as a robustness check.
- Aggregated to customer level where sessions and transactions could not be linked directly, instead of joining every purchase to every session.

### Key results (5% significance level)

| Question | Test | Result |
|---|---|---|
| UK vs Germany spend per transaction | Welch t-test (one-sided) | p = 0.81: no evidence that UK customers spend more |
| Discounted vs full-price purchase value | Welch + paired t-test | Difference of 1.04, p = 0.69: no clear difference |
| Male vs female purchase value | Welch t-test | p = 0.70: no clear difference |
| Email vs social customers, total spend | Welch t-test (one-sided) | 1,076.89 vs 1,045.15, p = 0.08: not significant |
| Device type vs conversion | Chi-square | Mobile 14.2% vs desktop 12.8% vs tablet 12.4%, p = 0.07, V = 0.02 |
| Acquisition channel vs conversion | Chi-square | 12.4% to 13.6%, p = 0.82: no association |
| Product category vs discount use | Chi-square | 28.4% to 30.6%, p = 0.69: no association |
| Time on site / pages viewed vs purchase value | Pearson | r ≈ 0.01 and −0.02: no meaningful relationship |
| **Pages viewed: converted vs non-converted sessions** | Welch t-test | **5.72 vs 4.91 pages (+16.6%), p < 0.001** |
| Time on site: converted vs non-converted sessions | Welch t-test | Significant (p < 0.001) but small: 0.11 SD |

### Takeaways for the business
- Most of the factors management might target (country, gender, channel, device) show **no reliable difference** in spending or conversion. Budget decisions should rest on acquisition cost and margin, not on these splits.
- **Browsing depth is the strongest lead:** converting sessions view more pages. This is a reason to test product information and navigation in an experiment, not proof that more pages cause purchases.
- **Statistically significant does not mean important:** with a large sample, a 4% difference in time on site reaches p < 0.001 but is too small to act on.

---

## 2. UK household spending dashboard (Tableau)

An interactive dashboard on the UK **Living Costs and Food (LCF)** survey, exploring how a household's characteristics relate to its **average weekly spending**:

- **Job vs money:** average weekly spending by occupation type
- **More adults = more spending?** average weekly spending by number of adults
- **Spending by house type:** average weekly spending by housing tenure
- **Kids:** breakdown by number of children

Open `household_expenditure_dashboard.twb` in Tableau Desktop or Tableau Public. It expects the prepared file `LCF_for_Tableau.csv` in the same folder.

---

### Data availability
The datasets were provided for the apprenticeship and are not redistributed here. The LCF is UK official survey data that is distributed under licence.

---
**Amir Nikrouz** · [LinkedIn](https://www.linkedin.com/in/amir-nikrouz) · Apeldoorn, Netherlands
