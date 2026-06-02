# Marketing ROI Analysis Using Simple Linear Regression

# Project Overview

Marketing teams often invest in multiple advertising channels such as TV, Radio, and Social Media, but budgets are limited. This project uses Simple Linear Regression to determine which marketing channel delivers the strongest return on investment (ROI) by analyzing how advertising spend impacts sales.

## Using Python and statistical modeling, we:

- Explore and clean real marketing data
- Visualize relationships between advertising channels and sales
- Identify the strongest predictor of sales
- Build and evaluate a Simple Linear Regression model
- Validate key statistical assumptions
- Translate results into clear business recommendations

The final outcome is a data-driven recommendation on how marketing budgets should be allocated to maximize sales impact.

**Project Objectives**

By the end of this project, we aim to:

- Load and clean a real-world marketing dataset
- Perform Exploratory Data Analysis (EDA) using visualizations
- Identify the marketing channel most correlated with sales
- Build a statistically valid Simple Linear Regression model
- Validate regression assumptions (linearity, normality, homoscedasticity)
- Interpret statistical results in plain business language
- Recommend the marketing channel with the strongest ROI

**Dataset Description**

The dataset contains historical advertising spend and corresponding sales figures.

Columns:

- TV – TV advertising budget
- Radio – Radio advertising budget
- Social_Media – Social media advertising budget
- Sales – Revenue generated

Each row represents a single observation of marketing spend and resulting sales.

## Environment Setup

**Requirements**

Ensure Python 3.8+ is installed.

Install the required libraries using:

pip install pandas matplotlib seaborn statsmodels

**Libraries Used**

- pandas – Data loading and manipulation
- matplotlib & seaborn – Data visualization
- statsmodels – Statistical modeling and regression analysis

## Repository Structure

Marketing-ROI-Linear-Regression/
│
├── data/
│ └── marketing_and_sales_data_evaluate_r.csv
│
├── notebooks/
│ └── marketing_roi_regression.ipynb
│
├── README.md
│
├── requirements.txt
│
└── .gitignore

## Key Findings (Executive Summary)

TV advertising has the strongest relationship with sales
Correlation with Sales:

- TV: 0.999
- Radio: 0.869
- Social Media: 0.527

The regression model explains nearly all variation in sales using TV spend alone
Statistical tests confirm the relationship is strong, reliable, and significant

## Business Recommendation

To maximize return on advertising investment, the company should prioritize TV advertising. TV spending demonstrates the strongest and most reliable impact on sales. Radio may be considered a secondary channel, while Social Media has a comparatively lower influence on sales in this dataset.
