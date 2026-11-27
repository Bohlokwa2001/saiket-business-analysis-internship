# Telco Customer Churn Analysis | Saiket Systems Business Analysis Internship

A business analysis project completed as part of the **Saiket Systems Business Analysis Internship** (25 Nov 2026 to 25 Dec 2026). The project explores customer churn in a telecommunications company and looks for patterns that could help improve customer retention.

## Dataset

- **Source:** Telco Customer Churn dataset provided by Saiket Systems
- **Size:** 7,043 customers and 21 columns
- **Target variable:** `Churn` (whether the customer left). About 26% of customers churned.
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
| Task 2 | Data cleaning | In progress |
| Task 3 | Exploratory data analysis (EDA) | Not started |
| Task 4 | Customer segmentation visualization | Not started |
| Task 5 | Advanced analysis | Not started |

## Key Findings So Far

- The dataset has no duplicate rows.
- `TotalCharges` is stored as text, and 11 rows contain blank values. These customers all have a tenure of 0, so they appear to be new customers who have not been billed yet.
- Basic missing-value checks report 0 missing values, so the blanks had to be found with a separate check.

*(More findings will be added as the tasks are completed.)*

## Repository Structure

- `Task1_Understand_Dataset.ipynb`: loading and exploring the dataset
- More notebooks will be added as each task is completed

## Author

**Bohlokwa Letsoso**
Software Development student and Business Analysis intern
LinkedIn:https://www.linkedin.com/in/bohlokwa-letsoso-0aa64141b/

## Acknowledgement

Project and dataset provided by [Saiket Systems](https://www.saiket.in).
