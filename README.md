# A/B Testing Statistical Analysis

## Project Overview

This project focuses on analyzing A/B test results using SQL and Python. The main objective is to evaluate the performance of different test variations by comparing conversion metrics and determining whether observed differences are statistically significant.

The analysis includes automated statistical testing for multiple experiments and visualization of the results in Tableau.

## Business Objectives

- Compare conversion rates between control and test groups.
- Identify statistically significant changes in key conversion metrics.
- Evaluate the impact of different A/B test variations.
- Present the results in an accessible and visual format.

## Dataset Description

The dataset was extracted from Google BigQuery using SQL queries.

It contains information about:
- A/B test numbers and groups.
- Sessions and user activity.
- Events and conversion actions.
- Accounts and orders.
- Dates, countries, devices, continents, and traffic channels.

The analysis covers four A/B tests and four conversion metrics.

## Tools & Technologies

- **SQL (Google BigQuery)** — data extraction and preparation.
- **Python** — data processing and statistical analysis.
- **Pandas** — data manipulation and analysis.
- **Statsmodels** — statistical hypothesis testing.
- **Matplotlib** — data visualization.
- **Tableau** — interactive dashboards.

## Analysis Process

### 1. Data Extraction

Extracted and combined data from multiple BigQuery tables using SQL JOINs to prepare a dataset for A/B test analysis.

### 2. Data Validation

Checked the dataset structure, data types, unique values, test groups, and event distribution.

### 3. Conversion Metrics

Calculated conversion rates for four metrics:

- `add_payment_info / session`
- `add_shipping_info / session`
- `begin_checkout / session`
- `new_accounts / session`

### 4. Statistical Significance Analysis

Developed a Python script to automate statistical testing across all experiments and metrics.

The analysis uses:
- Two-proportion Z-test (`proportions_ztest`).
- Significance level (alpha) of 0.05.
- P-value to determine statistical significance.
- Relative conversion change to measure the difference between test and control groups.

The script uses dictionaries and loops to process multiple metrics and experiments without hardcoding the number of calculations.

### 5. Results Preparation and Export

Collected the results, including conversion rates, relative changes, Z-statistics, p-values, and statistical significance.

Exported the final results to a CSV file for further analysis and visualization.

## Key Findings

- **Test 1:** Statistically significant positive changes were observed in `add_payment_info`, `add_shipping_info`, and `begin_checkout`. No statistically significant change was found in `new_accounts`.
- **Test 2:** No statistically significant differences were identified across the four metrics.
- **Test 3:** A statistically significant negative change was observed in `begin_checkout`.
- **Test 4:** Statistically significant negative changes were identified in `begin_checkout` and `new_accounts`.

The results indicate that the impact of test variations differed across experiments and conversion metrics.

## Tableau Dashboards

Two dashboards were created to visualize A/B test results and conversion metrics.

**Dashboard 1: A/B Test Results**

[View Dashboard](https://public.tableau.com/app/profile/danyyl.ponedilok/viz/ABTest_17878585247710/ABtest)

**Dashboard 2: A/B Testing Analysis**

[View Dashboard](https://public.tableau.com/app/profile/danyyl.ponedilok/viz/ABTestAnalysis_17908799604160/ABTestAnalysis)

## Results File

[Download A/B Test Results CSV](https://drive.google.com/file/d/1NqWjpr0hS76qz_2diIF6-xrgC-uW-c8N/view?usp=sharing)

## Project Structure

```text
ab-testing-statistical-analysis/
│
├── ab_testing_statistical_analysis.ipynb
└── README.md
```

## How to Run

1. Open the Jupyter Notebook in Google Colab.
2. Connect to your Google account.
3. Authenticate access to Google BigQuery.
4. Run the notebook cells sequentially.
5. Review the statistical analysis results.
6. Open the Tableau dashboards to explore the visualizations.

**Note:** Access to the source data in BigQuery depends on the user's permissions.
