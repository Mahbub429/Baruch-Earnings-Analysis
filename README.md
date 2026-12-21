# Graduate Earnings and Student Debt Analysis

## Project Overview
This academic analytics project examines graduate earnings and
student debt across Baruch College's bachelor's degree programs
to identify financial disparities and support data-driven decisions
regarding career development resources.

## Tools and Methodologies
- Tableau
- Data Cleaning and Validation
- Exploratory Data Analysis (EDA)
- Linear Regression
- Predictive Modeling
- Data Visualization
- Statistical Analysis

## Dataset
Source: U.S. Department of Education — College Scorecard

- 223,587 national academic program records
- 37 Baruch bachelor's degree programs
- 22 programs with reported earnings
- 16 programs with reported earnings and debt

Missing and privacy-suppressed values were handled appropriately
rather than treated as zero.

## Key Findings
- Median graduate earnings ranged from $54,425 to $94,582.
- Communication and Media Studies had the highest reported
  debt-to-earnings ratio at 27.9%.
- Accounting graduates earned $5,148 more than Finance graduates.

## Predictive Modeling
A linear regression model was evaluated against a baseline
to predict median graduate earnings.

| Performance Metric | Baseline | Regression Model |
|---|---:|---:|
| Mean Absolute Error | $12,377 | $10,076 |
| Root Mean Squared Error | $13,731 | $11,275 |
| R-Squared | N/A | 0.32 |

The model reduced mean absolute error by 18.6% on five
held-out test programs. However, the limited sample size
means these results should be interpreted as exploratory.

## Business Recommendation
Proposed a $5,000 career development pilot supporting
approximately 100 students in programs facing higher
financial challenges.

## Project Presentation
[View Full Presentation](Baruch_Graduate_Earnings_and_Student_Debt_Analysis.pdf)

## Project Type
Academic Team Project | Baruch College | 2026
