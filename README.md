
# ExperimentIQ — Marketing Experimentation & Customer Uplift Analysis

**End-to-End Data Science Project | Python • Statistics • Machine Learning • Tableau**

## Project Overview

ExperimentIQ analyzes the effectiveness of promotional email campaigns using the Hillstrom randomized marketing experiment, containing 64,000 customer records.

The project combines statistical hypothesis testing, A/B experimentation, and machine learning to evaluate whether promotional emails increase customer purchases and whether uplift modeling can improve customer targeting.

### Objectives

- Evaluate the impact of promotional emails on purchase conversions, website visits, and customer spending.
- Determine whether observed conversion improvements are statistically significant.
- Estimate campaign effects using confidence intervals and statistical testing.
- Build and evaluate a customer uplift model.
- Translate experimental results into actionable business recommendations.

## Tools & Technologies

| Technology | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas / NumPy | Data exploration, cleaning, and transformation |
| SciPy | Statistical testing |
| Statsmodels | Hypothesis testing, confidence intervals, and power analysis |
| Scikit-learn | Preprocessing and machine learning |
| Matplotlib | Statistical and model visualizations |
| Tableau Public | Interactive analytics dashboard |
| Jupyter Notebook | Reproducible analysis |

## Dataset

**Source:** Hillstrom Email Marketing Experiment (MineThatData, 2008)

The dataset contains 64,000 customers assigned to three experimental groups:

| Experiment Group | Customers |
|---|---:|
| No E-Mail (Control) | 21,306 |
| Men's E-Mail | 21,307 |
| Women's E-Mail | 21,387 |

Customer attributes include purchase history, recency, product preferences, geographic category, and contact channel.

Experimental outcomes include website visits, purchase conversions, and spending.

A separate dataset containing simulated data-quality problems was generated using ChatGPT for the cleaning exercise. The original experimental observations were retained for statistical analysis and validation.

## Methodology

### 1. Data Exploration & Cleaning

- Examined dataset structure, missing values, categorical distributions, and numerical ranges.
- Investigated duplicate records and inconsistent experiment assignments.
- Developed data-quality checks and cleaning rules.
- Used the untouched original dataset to verify corrections to simulated errors.
- Validated that the cleaned data preserved the original experimental outcomes.

### 2. A/B Testing & Statistical Analysis

- Calculated conversion rates and absolute/relative lift.
- Conducted two-proportion z-tests.
- Applied the Holm correction for multiple comparisons.
- Calculated 95% confidence intervals using the Newcombe method.
- Evaluated website visits and customer spending.
- Used bootstrap resampling for spending confidence intervals.
- Conducted sample ratio mismatch and statistical power analyses.

### 3. Customer Uplift Modeling

Developed a T-learner using two logistic regression models:

- **Control model:** Predicts conversion probability without an email.
- **Treatment model:** Predicts conversion probability after receiving an email.

Estimated uplift was calculated as the difference between predicted treatment and control conversion probabilities.

The model was evaluated using a held-out test set, observed uplift across customer segments, targeting comparisons, and a Qini curve.

## Key Findings

### A/B Testing Results

| Experiment Group | Conversion Rate | Lift vs. Control |
|---|---:|---:|
| No E-Mail | 0.573% | — |
| Men's E-Mail | 1.253% | +0.681 pp |
| Women's E-Mail | 0.884% | +0.311 pp |

Both email campaigns produced statistically significant conversion improvements after applying the Holm correction.

Men's Email had the largest observed improvement in conversions, website visits, and average spending per customer.

### Customer Uplift Modeling

The highest-ranked customer group achieved **+1.211 percentage points** of observed conversion uplift.

The Qini curve suggested potential benefits from uplift-based targeting over random targeting across parts of the test population.

However, the model requires additional validation before it could be used for production campaign targeting.

## Interactive Tableau Dashboard


[View ExperimentIQ Interactive Dashboard](https://public.tableau.com/app/profile/alishba.nosheen/viz/ExperimentIQMarketingExperimentationCustomerUplift/ExperimentIQCampaignPerformance)


The dashboard includes:

- Conversion Lift by Campaign
- Conversion Lift — 95% Confidence Intervals
- Observed Uplift by Customer Group
- Qini Curve — Uplift Model vs. Random Targeting

## Project Structure

```text
ExperimentIQ/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_ab_testing.ipynb
│   └── 04_uplift_modeling.ipynb
├── dashboards/
│   └── ExperimentIQ.twb
├── reports/
│   └── business_insights.md
├── sql/
├── scripts/
├── README.md
└── .gitignore
```

## Business Recommendations

1. **Prioritize further testing of Men's Email:** It generated the largest observed conversion lift, but a direct comparison with Women's Email and campaign costs would be needed before selecting it as the preferred option.

2. **Evaluate financial impact:** Include marketing costs and margins when determining whether increased conversions translate into profitability.

3. **Validate uplift-based targeting:** Run a prospective randomized experiment comparing model-based targeting with a simpler targeting approach.

## Limitations

- The experiment uses historical retail marketing data.
- Purchase conversions are relatively rare, creating uncertainty in customer-level uplift estimates.
- The uplift model combines two distinct email treatments.
- Campaign costs and profit margins were unavailable.
- Model performance was evaluated offline using a single train/test split.
- Data-cleaning challenges were simulated and verified using the original dataset.

## Business Insights Report

For detailed results, statistical interpretations, and recommendations, see the [Business Insights Report](reports/business_insights.md).
