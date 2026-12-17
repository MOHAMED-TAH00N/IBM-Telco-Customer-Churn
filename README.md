# IBM Telco Customer Churn Analysis

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-051B2E?style=for-the-badge&logo=python&logoColor=00A8E8](https://img.shields.io/badge/Python-051B2E?style=for-the-badge\&logo=python\&logoColor=00A8E8)" />
&#x20; \<img src="[https://img.shields.io/badge/Pandas-0A2942?style=for-the-badge&logo=pandas&logoColor=FFFFFF](https://img.shields.io/badge/Pandas-0A2942?style=for-the-badge\&logo=pandas\&logoColor=FFFFFF)" />
&#x20; \<img src="[https://img.shields.io/badge/Statistical_Analysis-00A878?style=for-the-badge](https://img.shields.io/badge/Statistical_Analysis-00A878?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Power_BI-F47A44?style=for-the-badge&logo=powerbi&logoColor=FFFFFF](https://img.shields.io/badge/Power_BI-F47A44?style=for-the-badge\&logo=powerbi\&logoColor=FFFFFF)" />
\</p>

\<p align="center">
&#x20; \<b>Turning Customer Data into Business Insights\</b>
&#x20; \<br>
&#x20; A Data Analysis & Business Intelligence project exploring customer churn patterns and supporting data-driven retention decisions.
\</p>

---

## Project Overview

Customer churn is a major challenge for telecommunications companies. Losing customers can reduce recurring revenue and increase customer acquisition costs.

This project analyzes the IBM Telco Customer Churn dataset to explore customer behavior, identify patterns associated with churn, investigate differences between customer groups, and develop actionable business recommendations.

The project combines Python-based data analysis and statistical methods with an interactive Power BI dashboard.

## Business Objectives

- Understand the overall customer churn and retention situation.
- Explore customer demographics, services, contracts, and payment methods.
- Identify customer groups with higher historical churn rates.
- Investigate relationships between customer characteristics and churn.
- Translate analytical findings into practical business recommendations.
- Present key performance indicators through an interactive Power BI dashboard.

## Project KPIs

| KPI               |     Result |
| ----------------- | ---------: |
| Total Customers   |  **7,043** |
| Churn Rate        | **26.54%** |
| Retention Rate    | **73.46%** |
| Original Features |     **21** |

## Analytical Workflow

1. **Business Understanding** – Define the business problem and project objectives.
2. **Data Understanding** – Inspect the dataset structure, variables, and data types.
3. **Data Quality Assessment** – Identify missing values and data quality issues.
4. **Data Cleaning & Preparation** – Prepare variables and handle data quality issues.
5. **Exploratory Data Analysis (EDA)** – Perform univariate and bivariate analysis.
6. **Statistical Analysis** – Apply hypothesis testing and statistical methods.
7. **Customer Segmentation** – Explore churn patterns across relevant customer groups.
8. **Business Insights & Recommendations** – Translate findings into actionable recommendations.
9. **Power BI Dashboard** – Build an interactive dashboard to monitor churn indicators.

## Key Business Findings

### 1. Contract Type

| Contract Type  | Churn Rate |
| -------------- | ---------: |
| Month-to-month | **42.71%** |
| One year       | **11.27%** |
| Two year       |  **2.83%** |

Month-to-month customers show a considerably higher historical churn rate than customers with longer-term contracts.

### 2. Customer Tenure

| Customer Segment                   | Churn Rate |
| ---------------------------------- | ---------: |
| New Customers (0–12 Months)        | **47.44%** |
| Long-term Customers (49–72 Months) |  **9.51%** |

New customers show a higher churn rate, highlighting the importance of early customer engagement and onboarding.

### 3. Monthly Charges

| Customer Status    | Average Monthly Charges |
| ------------------ | ----------------------: |
| Churned Customers  |              **$74.44** |
| Retained Customers |              **$61.27** |

Customers who churned paid an average of **$13.18 more per month** than retained customers.

A Welch's t-test confirmed a statistically significant difference between the two groups (p < 0.001).

## High-Priority Customer Segments

| Customer Segment                   | Total Customers | Churned Customers | Churn Rate |
| ---------------------------------- | --------------: | ----------------: | ---------: |
| New Customers (0–12 Months)        |           2,186 |             1,037 | **47.44%** |
| New + High Monthly Charges         |             377 |               278 | **73.74%** |
| New + Month-to-month + Fiber Optic |             916 |               643 | **70.20%** |

**Note:** These segments represent observed historical churn patterns, not predictive model outputs. Segment definitions may overlap, so their customer counts should not be added together.

## Business Recommendations

Based on the analytical findings:

- **Improve Customer Onboarding:** Introduce a structured 90-day onboarding and follow-up program for new customers.
- **Encourage Long-Term Contracts:** Test targeted incentives to encourage customers to move toward one-year and two-year contracts.
- **Improve Service Experience:** Investigate Fiber Optic service quality, pricing, and technical support.
- **Review Payment Experience:** Examine potential friction among customers using electronic-check payments.
- **Monitor Retention KPIs:** Track overall churn, 90-day customer churn, contract conversion, and customer retention to evaluate the effectiveness of initiatives.

## Power BI Dashboard

The project includes an interactive Power BI dashboard designed to monitor customer churn indicators, compare customer groups, and communicate business insights.



**Dashboard File:** [Telco Churn Dashboard](PowerBI/Telco_Churn_Dashboard.pbix)

## Executive Business Report

A concise executive report summarizes the business problem, analytical workflow, key findings, customer segments, and recommendations.

[View Executive Business Report](Business-Report/Executive_Business_Report.pdf)

## Tools & Technologies

| Category                | Tools               |
| ----------------------- | ------------------- |
| Programming Language    | Python              |
| Data Manipulation       | Pandas, NumPy       |
| Data Visualization      | Matplotlib, Seaborn |
| Statistical Analysis    | SciPy               |
| Business Intelligence   | Microsoft Power BI  |
| Development Environment | Jupyter Notebook    |

## Repository Structure

```text
IBM-Telco-Customer-Churn/
│
├── Notebook/
│   └── IBM_Telco_Customer_Churn.ipynb
│
├── PowerBI/
│   ├── Telco_Churn_Dashboard.pbix
│   └── dashboard_screenshot.png
│
├── Business-Report/
│   └── Executive_Business_Report.pdf
│
├── Data/
│   └── README.md
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/MOHAMED-TAH00N/IBM-Telco-Customer-Churn.git
cd IBM-Telco-Customer-Churn
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Download the Dataset

The original dataset is not included in this repository.

Follow the instructions in [`Data/README.md`](Data/README.md) to obtain the dataset and place the CSV file inside the `Data/` folder.

Expected filename:

```text
Data/WA_Fn-UseC_-Telco-Customer-Churn.csv
```

Make sure the dataset path used in the notebook matches its actual location.

### 4. Run the Notebook

```bash
jupyter notebook
```

Open `Notebook/IBM_Telco_Customer_Churn.ipynb` and run the notebook cells.

## Project Scope & Limitations

- This project focuses on **Data Analysis and Business Intelligence**.
- No predictive Machine Learning model was developed in this phase.
- Findings describe historical patterns and statistical associations.
- Statistical association does not necessarily imply causation.
- The dataset contains 11 missing values in `TotalCharges`, all associated with customers whose tenure is zero. These records were retained in the original dataset and excluded only from analyses requiring valid numeric `TotalCharges` values.
- The dataset file is excluded from this repository because redistribution permissions have not been confirmed.

---

\<p align="center">   \<b>IBM Telco Customer Churn Analysis\</b>   \<br>   Data Analysis | Statistical Analysis | Business Intelligence   \<br>\<br>   \<img src="[https://img.shields.io/badge/Theme-Deep_Navy-051B2E?style=flat-square](https://img.shields.io/badge/Theme-Deep_Navy-051B2E?style=flat-square)" />   \<img src="[https://img.shields.io/badge/Retention-Emerald_Teal-00A878?style=flat-square](https://img.shields.io/badge/Retention-Emerald_Teal-00A878?style=flat-square)" />   \<img src="[https://img.shields.io/badge/Churn-Coral_Orange-F47A44?style=flat-square](https://img.shields.io/badge/Churn-Coral_Orange-F47A44?style=flat-square)" /> \</p>
