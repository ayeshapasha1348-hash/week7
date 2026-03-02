# week7-statistical-business-analysis

# Week 7 – Statistical Business Analysis 
## Introduction to Statistics for Data Science

---

## Project Overview
This project is part of **Week 7 of the internship program** and focuses on applying
**statistical techniques** to real business data to support data-driven decision making.

The analysis uses sales data to study:
- Sales distribution and variability
- Relationships between key business metrics
- Statistical significance of observed differences
- Confidence intervals and regression analysis

---

## Project Objectives
- Calculate descriptive statistics (mean,median,mode,standard deviation)
- Analyze data distribution using statistical plots
- Perform correlation analysis between business metrics
- Conduct multiple hypothesis tests (t-tests and ANOVA)
- Calculate confidence intervals for key metrics
- Perform linear regression analysis
- Translate statistical results into business insights

---

## Dataset Used
**sales_data.csv**
- Contains sales transaction data including:
  - Quantity
  - Price
  - Total_Sales
  - Product
  - Region
  - Date

The dataset was validated to ensure:
- No missing values
- No duplicate records
- Correct data types

---

## Setup Instructions

### Step 1: Install Python
Download Python from the official website:  
https://www.python.org/downloads/

Ensure **“Add Python to PATH”** is selected during installation.

---

### Step 2: Install Required Libraries
Run the following command in terminal:

``bash
python -m pip install pandas numpy matplotlib seaborn scipy statsmodels

### Step 3: Run the Analysis
Launch Jupyter Notebook:

jupyter notebook

Open and run:

statistical_analysis.ipynb

## Code Structure
The project follows a clean and organized folder structure:

week7-statistical-business-analysis/
│
├── statistical_analysis.ipynb
├── sales_data.csv
├── statistical_report.pdf
├── hypothesis_tests_results.txt
└── requirements.txt


## File Description
statistical_analysis.ipynb – Complete statistical analysis with code,outputs,and explanations

sales_data.csv – Dataset used for analysis

statistical_report.pdf – Detailed analysis report with methodology,results,screenshots,and insights

hypothesis_tests_results.txt – Plain-text summary of hypothesis test results

requirements.txt – Python libraries required to run the project

## Statistical Methods Used
Descriptive Statistics: Mean,Median,Mode,Standard Deviation

Distribution Analysis: Histogram and density plot

Correlation Analysis: Pearson correlation coefficient

Hypothesis Testing:

- Independent t-tests

- One-way ANOVA

Confidence Intervals: 95% confidence interval using t-distribution

Regression Analysis: Linear regression using Ordinary Least Squares (OLS)

## Summary of Key Findings
- Sales data shows high variability with a right-skewed distribution

- Order quantity has a strong positive impact on total sales

- Price also contributes to total sales but independently of quantity

- Regional and product-wise sales differences were not statistically significant

- Regression analysis confirms quantity as a strong predictor of sales

## Detailed Report
All detailed methodology,statistical results,visual outputs,hypothesis interpretations,confidence intervals, and business recommendations are available in:

statistical_report.pdf

## Testing & Validation
The following checks were performed:

- Missing values check

- Duplicate record check

- Dataset shape and data type verification

- Validation of statistical test results

## What I Learned
- How to apply statistical concepts to real business data

- How to interpret p-values and confidence intervals correctly

- How to perform and explain hypothesis testing

- How to connect statistical findings with business decisions

- How to structure and document a statistical analysis project professionally



