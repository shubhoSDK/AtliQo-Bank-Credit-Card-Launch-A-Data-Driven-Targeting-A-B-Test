# AtliQo Bank — Credit Card Launch: A Data-Driven Targeting & A/B Test 

A two-phase analytics project that identifies the best target segment for a new credit card launch, then validates the card's real-world impact with a designed A/B test.

> **TL;DR** — The 18–25 age group was identified as an under-served, high-potential segment. A power-analysis-driven pilot (40 vs. 40 customers) showed the new card increased average daily transaction value from **\$221.18 → \$235.98 (+6.7%)**, a statistically significant result (Z = 2.75, p = 0.003).

---

## 📌 Project Overview

| | |
|---|---|
| **Objective** | Find the best target market for AtliQo Bank's new credit card, then test its impact before a full launch |
| **Phase 1** | Data cleaning, EDA, and customer segmentation across customers, credit profiles, and transactions |
| **Phase 2** | Power analysis, A/B test design, and two-sample Z-test on campaign results |
| **Tools** | Python, Pandas, NumPy, Seaborn, Matplotlib, SciPy, Statsmodels, MySQL, Jupyter |

---

## 🗂️ Repository Structure

```
.
├── phase_1_atliqo_bank.ipynb           # Data cleaning, EDA, segmentation
├── phase_2_atliqo_bank.ipynb           # Power analysis & A/B test (Z-test)
├── data/
│   ├── customers.csv                   # Customer demographics
│   ├── credit_profiles.csv             # Credit score, limit, debt, utilisation
│   ├── transactions.csv                # ~500K card transactions
│   └── avg_transactions_after_campaign.csv  # Daily avg. transactions, control vs test group
├── analysis.png                        # Summary EDA chart (age-group comparison)
└── README.md
```

---

## 🧹 Phase 1 — Data Cleaning & Segmentation

Three raw tables — **customers**, **credit profiles**, and **transactions** — were cleaned and explored to find a target segment.

### Data cleaning highlights
- **Missing annual income** (50 nulls) → filled with **occupation-wise median** (robust to outliers)
- **Invalid ages** (e.g., age = 1, age = 135) → replaced using **median age per occupation**
- **Duplicate credit records** (1,004 rows for 1,000 customers) → de-duplicated
- **Missing credit limits** → filled using the **mode credit limit within each credit-score band**
- **Outstanding debt > credit limit** (data error) → capped at credit limit per business rule
- **Missing transaction platform** → filled with the most frequent platform (Amazon)
- **Zero-value transactions** → replaced with the group-wise median transaction amount

### Key finding: the 18–25 segment is under-served and high-potential

| Metric | 18–25 | 26–48 | 49–65 |
|---|---|---|---|
| Share of customer base | ~26% | ~56% | ~19% |
| Avg. annual income | <\$50K | ~\$157K | ~\$228K |
| Avg. credit limit | Very low | Moderate | High |
| Avg. credit score | Lowest | Mid | Highest |
| Credit card usage | Low | High | Moderate |

**Top spend categories for 18–25:** Electronics, Fashion & Apparel, Beauty & Personal Care.

This combination — large segment, thin credit history, low existing card usage, real spending power — made 18–25 the recommended target for a trial launch.

![EDA Summary](analysis.png)

---

## 🧪 Phase 2 — A/B Test Design & Results

### 1. Determining sample size (power analysis)

Using `statsmodels.stats.api.tt_ind_solve_power` at **α = 0.05** and **power = 0.8**, required sample size per group was calculated across multiple effect sizes:

| Effect Size | Required Sample Size |
|---|---|
| 0.1 | 1,570 |
| 0.2 | 393 |
| 0.3 | 175 |
| **0.4** | **99 → 100 (chosen)** |
| 0.5 | 63 |
| 1.0 | 16 |

**Effect size 0.4** (~100 customers per group) was chosen to balance statistical power with the pilot budget.

### 2. Running the pilot

1. **246** customers in the 18–25 segment were eligible
2. **100** were given the new credit card and tracked for **2 months** (Sep 10 – Nov 10, 2023)
3. **~40%** conversion rate (40 of 100 actively used the card)
4. A matched **control group of 40** customers (fully exclusive of the test group) was selected
5. Daily average transaction amounts were collected for both 40-customer groups for the full campaign window

**KPI:** average transaction amount per customer
**H₁ (alternative hypothesis):** the new card increases average transaction amount vs. the control group (one-tailed, `alternative='larger'`)

### 3. Hypothesis testing — Two-Sample Z-Test

| | Control Group | Test Group |
|---|---|---|
| Mean daily transaction | \$221.18 | \$235.98 |
| Std. deviation | 21.36 | 36.66 |
| n | 40 | 40 |

The test was run three ways for cross-validation — manual Z-score calculation, critical-value rejection region, and `statsmodels.stats.weightstats.ztest()` — all converging on the same conclusion:

| Statistic | Value |
|---|---|
| Z-score | 2.75 |
| Critical Z (α = 0.05, right-tailed) | 1.645 |
| p-value | 0.003 |

**p (0.003) < α (0.05) → reject the null hypothesis.** The new credit card produced a statistically significant **+6.7% lift** in average transaction value over the control group.

---

## ✅ Recommendation

1. **Scale the rollout** to the full 18–25 segment — the pilot gives a statistically defensible case for a wider launch
2. **Position the card as a spend-growth lever** for this segment, not just an acquisition tool
3. **Reuse this framework** (power analysis → matched control/test groups → Z-test) for future segment-targeted campaigns

---

## ⚠️ Note on data

All data in this project is **synthetic / for educational purposes**. If you're adapting this notebook for real banking data, remove any real credentials before reuse — see the note below.

> **Security note:** the original Phase 1 notebook includes a hardcoded MySQL password in the "Option 2: Read from MySQL" cell. This has been excluded from this repo, and you should replace it with an environment variable (e.g. `os.environ["DB_PASSWORD"]`) or a `.env` file (with `.env` added to `.gitignore`) before pushing your own notebook publicly.

---

## 🚀 How to Run

```bash
pip install pandas numpy seaborn matplotlib scipy statsmodels jupyter

jupyter notebook phase_1_atliqo_bank.ipynb   # Data cleaning + segmentation
jupyter notebook phase_2_atliqo_bank.ipynb   # Power analysis + A/B test
```

---

## 📊 Full LinkedIn Carousel

A visual walkthrough of this project is available as a [LinkedIn carousel post](#) — see `AtliQo_Bank_LinkedIn_Carousel.pptx` in this repo for the source slides.

---

## 📬 Feedback

Open an issue or reach out if you spot something worth discussing — especially around the imputation choices in Phase 1 or the test-direction logic in the Z-test (`ztest(test, control, alternative='larger')`).
