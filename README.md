# Marketing and Sales ROI Analysis Project

## Overview
This project evaluates the relationship between various marketing channels (TV, Radio, and Social Media) and Sales performance using Simple Linear Regression. The goal is to identify the most reliable channel for budget allocation and calculate the expected return on investment (ROI).

## Project Structure
1.  **Data Cleaning:** Handled missing values in the dataset using median imputation to maintain data integrity.
2.  **Exploratory Data Analysis (EDA):** Visualized relationships using pairplots to identify linear trends and potential outliers.
3.  **Model Construction:** Developed Ordinary Least Squares (OLS) regression models for each marketing channel.
4.  **Assumption Testing:** Verified linear regression assumptions (Linearity, Normality, and Homoscedasticity) using diagnostic plots (Residual Histograms, Q-Q plots, and Residual vs. Fitted scatter plots).
5.  **Evaluation:** Interpreted R-squared values and coefficients to determine the predictability and impact of each channel.

## Key Findings
| Channel | R-squared | Sales Increase per $1k Spent |
| :--- | :--- | :--- |
| **TV** | **0.993** | **$3,554** |
| **Radio** | 0.752 | $8,346 |
| **Social Media** | 0.279 | $22,229 |

## Executive Summary
- **Primary Recommendation:** Prioritize **TV Advertising**. With an R-squared of 0.993, it provides near-perfect predictability for sales growth.
- **Secondary Growth:** Utilize **Radio** for high-efficiency scaling, as it offers a higher marginal return than TV but with slightly more volatility.
- **Risk Note:** Social Media shows high potential returns but lacks predictability (low R-squared), making it a higher-risk investment.

## How to Use
- Load the `marketing_and_sales_data_evaluate_lr.csv` file.
- Run the preprocessing cells to handle nulls.
- Execute the OLS sections to see the statistical summaries and diagnostic plots.
