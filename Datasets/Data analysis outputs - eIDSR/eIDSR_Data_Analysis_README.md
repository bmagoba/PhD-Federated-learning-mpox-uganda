# eIDSR Data Analysis

## 📊 Dataset Overview

  Item                          Value
  ----------------------------- --------------------
  Total observations            4,169
  Total variables               65
  Variables with missing data   3
  Overall missingness           60.05%
  Duplicate records             1
  Start date                    2021-11-13
  End date                      2026-02-03
  Reporting unit                Health facility
  Data source type              Routine + Outbreak
  Update frequency              Ad hoc

### 📍 Hierarchical Structure

Region → District → Sub-county → Health Facility

### ⚠️ Missing Data

-   Missing date of onset: **1,833**
-   Missing lab results: **3,740 (89.7%)**

------------------------------------------------------------------------

# 📈 Descriptive Statistics

## Continuous Variable

### Age Summary

  Variable   N       Mean   SD     Median
  ---------- ------- ------ ------ --------
  Age        3,797   22.7   15.5   23

------------------------------------------------------------------------

## Categorical Variables

-   Total observations: **4,169**
-   Total categorical variables: **59**

### Age Distribution by Gender

  Gender   Mean Age   SD     Median
  -------- ---------- ------ --------
  Male     21.4       13.2   22
  Female   23.8       17.1   24
  N/A      21.6       11.8   20

------------------------------------------------------------------------

# 📉 Logistic Regression

## Model Specification

-   **Outcome variable:** Lab-test results\
-   **Predictors:** Age (years), Gender

## Model Output

  -------------------------------------------------------------------------------
  Term        Estimate (OR)  Std. Error   Statistic    p-value    95% CI (Lower)
  ----------- -------------- ------------ ------------ ---------- ---------------
  Intercept   0.501          0.232        -2.98        0.00292    0.316

  Age (yrs)   1.02           0.00752      2.56         0.0104     1.01

  Gender      0.767          0.213        -1.24        0.214      0.504
  -------------------------------------------------------------------------------

------------------------------------------------------------------------

## Interpretation

### Age

-   OR = **1.02**
-   p-value = **0.0104**

For every 1-year increase in age, the odds of the outcome increase by
**2%**, holding gender constant.

✔ **Age is statistically significant.**

------------------------------------------------------------------------

### Gender

-   OR = **0.767**
-   p-value = **0.214**

Compared to the reference group, this gender has **23% lower odds** of
the outcome.

✖ **Gender is NOT statistically significant.**

------------------------------------------------------------------------

# ⏳ Survival Analysis

## Method

Kaplan--Meier survival curve

## Limitation

Unable to run survival analysis due to missing: - Date of recovery -
Date of death

------------------------------------------------------------------------

# 🤖 Neural Networks

## Potential Applications

-   Prediction
-   Classification
-   Time-series forecasting
-   Pattern recognition

## Input Variables

-   Symptoms
-   District
-   Sub-county
-   Lab test results

## Outcome Variable (Binary Options)

-   Infected vs Not Infected (1 vs 0)
-   OR
-   Dead vs Alive at time of report (1 vs 0)

------------------------------------------------------------------------

# 📌 Key Limitations

-   High overall missingness (60.05%)
-   89.7% missing lab results
-   Missing outcome dates prevents survival analysis
-   Ad hoc reporting frequency

------------------------------------------------------------------------

# 🧠 Relevance to Federated Learning Research

This dataset reflects a fragmented surveillance system with high
missingness and hierarchical structure, supporting the need for
privacy-preserving federated neural network modeling.
