# A/B Testing: Old vs New Website Performance Analysis

## Project Overview

This project evaluates the performance of an existing website (Old Version) against a redesigned website (New Version) using A/B Testing and statistical hypothesis testing.

The primary objective is to determine whether the redesigned website generates a higher average customer order value and whether the observed difference is statistically significant.

The analysis uses Python for data cleaning, exploratory data analysis (EDA), outlier detection, statistical testing, and business interpretation.

## Business Problem

A business has introduced a redesigned website and wants to understand whether the new version improves customer purchasing performance.

The key business question is:

**Does the New Website generate a significantly higher average order value than the Old Website?**

## Project Objectives

- Compare average order values between two website versions.
- Perform exploratory data analysis to understand customer purchasing patterns.
- Identify potential outliers using the IQR method.
- Validate statistical assumptions before hypothesis testing.
- Conduct an independent two-sample t-test.
- Evaluate statistical significance using p-values and confidence intervals.
- Measure the magnitude of the difference using Cohen's d.
- Provide data-driven business recommendations.

## Dataset Description

The dataset contains 30 customer observations, divided equally between the two website versions.

| Column | Description |
|---|---|
| Customer_ID | Unique customer identifier |
| Website_Version | Website variant (Old / New) |
| Order_Value_INR | Customer order value in Indian Rupees |

**Dataset size:** 30 observations  
**Old Website:** 15 observations  
**New Website:** 15 observations

## Tools & Technologies

- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Statistical Analysis:** SciPy
- **Data Visualization:** Matplotlib, Seaborn
- **Development Environment:** Jupyter Notebook

## Analytical Approach

### 1. Data Inspection & Quality Checks
- Inspected dataset structure and dimensions.
- Checked column names and data types.
- Reviewed missing values and data completeness.
- Validated the dataset before analysis.

### 2. Exploratory Data Analysis (EDA)
Calculated descriptive statistics for both website versions:

- Mean
- Median
- Standard deviation
- Minimum and maximum values
- Quartiles

### 3. Outlier Detection – IQR Method

Used the Interquartile Range (IQR) method to identify potential outliers.

Formulas:

- IQR = Q3 - Q1
- Lower Bound = Q1 - 1.5 × IQR
- Upper Bound = Q3 + 1.5 × IQR

**Result:** No outliers were identified in either website group. All 30 observations were retained.

### 4. Data Visualization

Used Seaborn and Matplotlib to visualize and compare the distribution of order values between the Old and New Website versions using boxplots.

### 5. Hypothesis Testing

Formulated the following hypotheses:

**Null Hypothesis (H0):** There is no significant difference in the average order value between the Old and New Website.

**Alternative Hypothesis (H1):** There is a significant difference in the average order value between the Old and New Website.

Significance level (α): 0.05

#### Statistical Tests Performed

| Test | Purpose |
|---|---|
| Shapiro-Wilk Test | Check normality |
| Levene's Test | Check equality of variances |
| Independent Two-Sample T-Test | Compare group means |
| 95% Confidence Interval | Estimate the population mean difference |
| Cohen's d | Measure effect size |

## Statistical Results & Findings

### Descriptive Statistics

| Metric | Old Website | New Website |
|---|---:|---:|
| Sample Size | 15 | 15 |
| Mean Order Value | ₹491.67 | ₹548.33 |
| Median | ₹495.00 | ₹550.00 |
| Standard Deviation | 31.49 | 32.16 |

### Statistical Test Results

| Statistical Test | Result | Interpretation |
|---|---:|---|
| Shapiro-Wilk (Old) | 0.9090 | No evidence against normality |
| Shapiro-Wilk (New) | 0.9963 | No evidence against normality |
| Levene's Test P-value | 0.8889 | No significant variance difference |
| T-statistic | 4.8757 | Positive mean difference |
| T-test P-value | 0.00003896 | Statistically significant |
| 95% Confidence Interval | ₹32.86 – ₹80.47 | Entire interval above zero |
| Cohen's d | 1.7803 | Large effect size |

### Key Business Findings

- The New Website achieved an average order value of ₹548.33 compared with ₹491.67 for the Old Website.
- The average order value increased by approximately ₹56.67 (11.53%).
- The independent two-sample t-test produced a p-value of 0.00003896, below the 0.05 significance threshold.
- The 95% confidence interval indicates a positive difference in population mean order value.
- Cohen's d of 1.78 indicates a large standardized effect.

## Business Recommendation

The analysis indicates that the New Website has a statistically significantly higher average order value than the Old Website in the observed sample.

The findings support considering the New Website for further rollout, subject to validating experiment randomization, customer representativeness, and other business metrics.

A larger experiment is recommended before making a full-scale business decision.

## Limitations

- The analysis is based on a relatively small sample of 30 observations.
- Only average order value was available for comparison.
- Conversion rate, bounce rate, and revenue per visitor could not be evaluated due to the absence of visitor and session-level data.
- Statistical significance does not independently establish causation; proper randomization and comparable experimental conditions are required.

## Skills Demonstrated

- Python for Data Analysis
- Exploratory Data Analysis (EDA)
- Data Quality Validation
- Descriptive Statistics
- Outlier Detection (IQR)
- Statistical Hypothesis Testing
- A/B Testing
- Shapiro-Wilk Normality Test
- Levene's Test
- Independent Two-Sample T-Test
- P-value Interpretation
- Confidence Interval Analysis
- Effect Size Measurement (Cohen's d)
- Data Visualization
- Business Insights & Recommendations


**Project Focus:** Data Analytics | A/B Testing | Statistical Analysis | Python | Business Decision-Making
