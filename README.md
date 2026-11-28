# Telco Customer Churn Analysis | Saiket Systems Business Analysis Internship

A business analysis project completed as part of the **Saiket Systems Business Analysis Internship** (25 Nov 2026 to 25 Dec 2026). The project explores customer churn in a telecommunications company, identifies which customers are most at risk of leaving, and suggests ways to improve retention.

## Dataset

- **Source:** Telco Customer Churn dataset provided by Saiket Systems
- **Size:** 7,043 customers and 21 columns
- **Target variable:** `churn` (whether the customer left). About 26.5% of customers churned.
- **Key columns:** tenure, contract type, payment method, monthly charges, total charges, demographics (gender, senior citizen) and services subscribed

## Tools Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Plotly
- Google Colab

## Project Tasks

| Task | Description | Status |
|------|-------------|--------|
| Task 1 | Understand the dataset | Done |
| Task 2 | Data cleaning | Done |
| Task 3 | Exploratory data analysis (EDA) | Done |
| Task 4 | Customer segmentation visualization | Done |
| Task 5 | Advanced analysis | Done |

## Key Findings

**Data exploration (Task 1)**
- The dataset contains 7,043 customers and 21 columns, with no duplicate rows.
- Only three columns are numeric (`SeniorCitizen`, `tenure`, `MonthlyCharges`). The rest are text, including `TotalCharges`.
- A standard missing-value check reported 0 missing values, but `TotalCharges` contained 11 blank entries stored as text.

**Data cleaning (Task 2)**
- Standardized all column names to lowercase with underscores.
- Converted `totalcharges` from text to a numeric type, which revealed the 11 hidden missing values.
- All 11 affected customers have a tenure of 0 and none churned, which suggests they are new customers who have not been billed yet. I filled these values with 0 because no charges had been billed, rather than dropping the customers or inventing an average.
- The cleaned dataset has 7,043 rows, 21 columns and 0 missing values.

**Exploratory analysis (Task 3)**
- Average tenure is about 32 months and average monthly charges are about 64.76. Total charges are right-skewed, with a mean of about 2,280 against a median of about 1,395.
- Tenure has many customers at both ends: new customers around 1 month and long-term customers at 72 months.
- No statistical outliers were found in tenure, monthly charges or total charges.
- 1,869 customers (about 26.5%) churned and 5,174 (about 73.5%) stayed.
- Customers who churned have a much shorter average tenure (about 18 months vs about 38) and higher average monthly charges (about 74 vs about 61).

**Customer segmentation (Task 4)**
- Customers by tenure group: 0-12 months 31.0%, 13-36 months 26.4%, 37+ months 42.6%.
- In every tenure group, customers who churned paid more per month than customers who stayed.
- Monthly charges rise with tenure, so longer-term customers tend to be on higher-priced plans.
- Charts were built with both Matplotlib and Plotly (interactive).

**Advanced analysis (Task 5)**
- Churn falls as tenure rises:
## Author

**Bohlokwa Letsoso**
Software Development student and Business Analysis intern
LinkedIn:https://www.linkedin.com/in/bohlokwa-letsoso-0aa64141b/

## Acknowledgement

Project and dataset provided by [Saiket Systems](https://www.saiket.in).
