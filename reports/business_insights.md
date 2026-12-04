
# ExperimentIQ — Business Insights Report

## 1. Executive Summary

This project analyzes the effectiveness of promotional email campaigns using the Hillstrom randomized marketing experiment. The dataset contains 64,000 customer records divided into three groups: Men's Email, Women's Email, and No Email.

I evaluated the campaigns based on purchase conversions, website visits, and customer spending. I also developed a customer uplift model to investigate whether machine learning could help identify customers who would benefit most from receiving promotional emails.

Both email campaigns produced statistically significant improvements in conversion rates compared to the control group. Men's Email had the highest observed conversion lift at **0.681 percentage points**, compared to **0.311 percentage points** for Women's Email.

The uplift model also showed encouraging results, with the highest-ranked customer group achieving **1.211 percentage points** of observed conversion lift. However, further testing would be required before using the model for real-world campaign targeting.

## 2. Experiment Overview

**Dataset:** Hillstrom Email Marketing Dataset

**Total customers:** 64,000

The experiment consists of three groups:

| Experiment Group | Customers | Role |
|---|---:|---|
| No E-Mail | 21,306 | Control |
| Mens E-Mail | 21,307 | Treatment A |
| Womens E-Mail | 21,387 | Treatment B |

The main metrics used to evaluate the campaigns were:

- Purchase conversion rate
- Website visit rate
- Average spending per customer
- Absolute conversion lift
- Statistical significance
- Customer-level predicted uplift

The goal was to determine whether promotional emails improved customer engagement and purchasing behavior, and whether targeting could be improved using machine learning.

## 3. A/B Testing Results

### 3.1 Conversion Rate Analysis

| Experiment Group | Conversions | Conversion Rate | Lift vs. Control |
|---|---:|---:|---:|
| No E-Mail | 122 | 0.573% | — |
| Mens E-Mail | 267 | 1.253% | +0.681 pp |
| Womens E-Mail | 189 | 0.884% | +0.311 pp |

Both email campaigns had higher conversion rates than the control group.

Men's Email had the strongest observed performance, increasing conversion rates by approximately **0.681 percentage points** compared to customers who received no email.

Women's Email also showed a positive improvement, although its observed lift was smaller.

These results suggest that promotional emails were effective at increasing customer purchases within this experiment.

### 3.2 Statistical Significance

I used one-sided two-proportion z-tests to determine whether the observed conversion improvements were statistically significant.

Since both email campaigns were compared against the same control group, I applied the Holm correction to account for multiple comparisons.

| Campaign Comparison | Holm-Adjusted P-Value | Significant at 0.05? |
|---|---:|---|
| Mens E-Mail vs. No E-Mail | 1.52 × 10^-13 | Yes |
| Womens E-Mail vs. No E-Mail | 0.0000786 | Yes |

Both adjusted p-values were below the significance threshold of 0.05.

I also calculated 95% confidence intervals for the absolute difference in conversion rates.

| Campaign | Absolute Conversion Lift | 95% Confidence Interval |
|---|---:|---|
| Mens E-Mail | +0.681 pp | +0.501 to +0.864 pp |
| Womens E-Mail | +0.311 pp | +0.150 to +0.475 pp |

Both confidence intervals were entirely above zero, supporting the finding that the email campaigns increased conversions.

The confidence intervals shown are individual, unadjusted 95% intervals. The Holm correction was applied to the hypothesis tests.

Although Men's Email had a larger observed improvement, I did not conduct a separate hypothesis test directly comparing the two email variants.

### 3.3 Website Visit Analysis

I also compared website visit rates to determine whether promotional emails increased customer engagement.

| Experiment Group | Website Visits | Visit Rate | Lift vs. Control |
|---|---:|---:|---:|
| No E-Mail | 2,262 | 10.617% | — |
| Mens E-Mail | 3,894 | 18.276% | +7.659 pp |
| Womens E-Mail | 3,238 | 15.140% | +4.523 pp |

Both promotional email campaigns increased website visits compared to the control group.

Men's Email produced the largest improvement, with an increase of approximately **7.659 percentage points**.

The visit-rate differences were also statistically significant after the Holm correction.

This suggests that promotional emails encouraged more customers to visit the website, in addition to increasing purchases.

### 3.4 Customer Spending Analysis

Conversion rates alone do not capture the full business impact of a marketing campaign. I also evaluated spending across all assigned customers, including those who did not make a purchase.

| Experiment Group | Total Spending | Average Spending per Customer |
|---|---:|---:|
| No E-Mail | $13,908.33 | $0.653 |
| Mens E-Mail | $30,311.69 | $1.423 |
| Womens E-Mail | $23,038.11 | $1.077 |

Compared with the control group:

- Men's Email increased average recorded spending by approximately **$0.770 per customer**.
- Women's Email increased average recorded spending by approximately **$0.424 per customer**.

Because most customers did not make a purchase, spending was highly skewed toward zero.

I used 2,000 bootstrap resamples to estimate uncertainty around the spending differences without assuming that individual customer spending followed a normal distribution.

The results suggest that both campaigns had a positive effect on average spending.

However, the dataset does not include campaign costs or profit margins, so these findings do not establish whether either campaign was profitable.

### 3.5 Sample Ratio Mismatch

I performed a chi-square goodness-of-fit test to check whether customers were distributed across the experiment groups approximately equally.

Assuming a planned allocation of 1:1:1, the test produced:

- **Chi-square statistic:** 0.203
- **P-value:** 0.904

The results did not indicate a significant sample ratio mismatch.

This suggests that the observed group sizes are consistent with equal allocation, although the test alone cannot confirm that the randomization process was implemented correctly.

## 4. Customer Uplift Modeling

### 4.1 Modeling Approach

In addition to evaluating the overall effectiveness of the campaigns, I developed a customer uplift model to investigate whether certain customers were more responsive to promotional emails.

Unlike traditional conversion prediction, uplift modeling attempts to estimate how much a customer's probability of purchasing changes because of a treatment.

I implemented a **T-learner** using two logistic regression models:

- A control model trained on customers who received no email.
- A treatment model trained on customers who received either promotional email.

The predicted uplift was calculated as the difference between the treatment and control models' predicted conversion probabilities.

The models used customer characteristics such as:

- Purchase recency
- Previous purchase history
- Product preferences
- Customer type
- Geographic category
- Contact channel

I split the dataset into:

- **Training set:** 51,200 customers (80%)
- **Testing set:** 12,800 customers (20%)

Preprocessing included missing-value imputation, numerical scaling, and one-hot encoding of categorical variables.

The preprocessing pipeline was fitted using training data to avoid introducing information from the test set.

### 4.2 Uplift Model Evaluation

To evaluate the model, I ranked customers in the test set by predicted uplift and divided them into five approximately equal groups.

I then compared the observed treatment and control conversion rates within each group.

| Predicted Uplift Group | Observed Conversion Lift |
|---|---:|
| Group 1 (Lowest) | +0.456 pp |
| Group 2 | -0.232 pp |
| Group 3 | +0.581 pp |
| Group 4 | +0.503 pp |
| Group 5 (Highest) | +1.211 pp |

Group 5 had the highest observed uplift at **1.211 percentage points**, suggesting that the model may have identified customers who responded more strongly to promotional emails.

However, the observed uplift was not consistently increasing across every group.

Group 2 had negative observed uplift, and Groups 3 and 4 had relatively similar results.

Because conversions were relatively rare, some variation between groups is expected. The model's performance should therefore be interpreted cautiously.

### 4.3 Qini Curve Analysis

I created a Qini curve to evaluate the model's ability to rank customers based on their estimated incremental response to receiving an email.

The curve compared the T-learner against a random-targeting baseline across different percentages of customers targeted.

The model's curve was above the random-targeting baseline for much of the targeting range, especially through the middle of the ranking.

However, the curves converged and crossed in some areas.

This provides preliminary evidence that uplift-based targeting could be useful, but it does not establish that the model would consistently outperform random targeting on new customers.

Additional out-of-sample evaluation and a live randomized experiment would be needed before recommending deployment.

## 5. Business Recommendations

### 5.1 Prioritize Further Testing of Men's Email

Men's Email produced the strongest observed performance across conversion rates, website visits, and average spending per customer.

It would be a reasonable candidate for further campaign testing.

However, before choosing it over Women's Email, I would recommend directly comparing the two campaigns and considering their delivery costs and profitability.

### 5.2 Evaluate Revenue Impact Alongside Conversion Rates

A higher conversion rate does not necessarily mean a campaign generates more profit.

Future analyses should incorporate:

- Email delivery costs
- Profit margins
- Customer acquisition and retention costs
- Long-term customer value

This would allow campaign performance to be evaluated based on financial outcomes rather than conversion rates alone.

### 5.3 Test Uplift-Based Customer Targeting

The uplift model showed encouraging results for the highest-ranked customers.

A potential next step would be to run another randomized experiment comparing model-based targeting against a simpler or random-targeting approach.

This would help determine whether the predicted uplift translates into consistent improvements in actual marketing performance.

### 5.4 Continue Monitoring Experiment Quality

Future experiments should include regular checks for:

- Sample ratio mismatch
- Missing or inconsistent data
- Correct experiment assignments
- Valid conversion and spending records

Maintaining reliable experimental data is necessary for producing meaningful statistical conclusions.

## 6. Limitations

Several limitations should be considered when interpreting the results.

**Historical dataset:** The Hillstrom experiment is historical, so the findings may not reflect current consumer behavior or modern email marketing practices.

**Rare conversions:** Only 578 of the 64,000 customers converted. This creates additional uncertainty when estimating customer-level treatment effects.

**Combined treatment groups:** The uplift model combined Men's Email and Women's Email into a single treatment group. As a result, it estimates the effect of the email campaign mixture rather than either individual email variant.

**Limited model validation:** The uplift model was evaluated using one held-out test set. Further validation would be needed before making claims about future targeting performance.

**Missing financial information:** Campaign costs, profit margins, and long-term customer value were unavailable, preventing a complete profitability analysis.

**Simulated data-cleaning exercise:** ChatGPT was used to generate a separate dataset containing simulated data-quality issues. The original Hillstrom dataset served as a trusted reference for verifying corrections. This exercise demonstrates data-quality investigation and validation techniques but is not equivalent to independently recovering unknown values in a production environment.

## 7. Conclusion

The A/B testing analysis found that both promotional email campaigns increased customer conversions and website visits compared to the no-email control group.

Men's Email had the strongest observed performance, producing a **0.681 percentage-point increase in conversions**, compared with **0.311 percentage points** for Women's Email.

Both results were statistically significant after adjusting for multiple comparisons.

The customer uplift model also showed potential for improving marketing targeting. The highest-ranked group had **1.211 percentage points** of observed uplift, and the Qini curve generally performed above the random-targeting baseline over much of the test population.

However, additional evaluation would be required to determine whether uplift-based targeting consistently improves campaign performance.

Overall, ExperimentIQ demonstrates how data cleaning, statistical hypothesis testing, A/B experimentation, and machine learning can be combined to analyze marketing effectiveness and support data-driven business decisions.
