<div align="center">

<img src="https://img.shields.io/badge/CUSTOMER%20ANALYTICS-CASE%20STUDY-00A8E8?style=for-the-badge&labelColor=051B2E" alt="Customer Analytics Case Study">

# IBM Telco Customer Churn Analysis

**Finding where customers leave, and what it takes to keep them.**

<br>

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas">
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
<img src="https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white" alt="SciPy">
<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
<img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter Notebook">

<br><br>

<img src="https://img.shields.io/badge/Customers-7%2C043-00A8E8?style=flat-square&labelColor=051B2E" alt="Customers: 7,043">
<img src="https://img.shields.io/badge/Churn%20Rate-26.54%25-F47A44?style=flat-square&labelColor=051B2E" alt="Churn Rate: 26.54%">
<img src="https://img.shields.io/badge/Retention%20Rate-73.46%25-00A878?style=flat-square&labelColor=051B2E" alt="Retention Rate: 73.46%">
<img src="https://img.shields.io/badge/Focus-Data%20Analysis%20%26%20BI-0A2942?style=flat-square&labelColor=051B2E" alt="Focus: Data Analysis and BI">

</div>

<br>

An end-to-end data analysis and business intelligence project on the IBM Telco Customer Churn dataset. It combines exploratory analysis, statistical testing, and customer segmentation in Python with an interactive Power BI dashboard and an executive business report, turning raw customer records into retention-focused business insights.

<p align="center">
  <a href="#executive-overview">Overview</a> &bull;
  <a href="#key-performance-indicators">KPIs</a> &bull;
  <a href="#analytical-workflow">Workflow</a> &bull;
  <a href="#business-findings">Findings</a> &bull;
  <a href="#high-priority-customer-segments">Segments</a> &bull;
  <a href="#business-recommendations">Recommendations</a> &bull;
  <a href="#power-bi-dashboard">Dashboard</a> &bull;
  <a href="#getting-started">Getting Started</a>
</p>

---

## Executive Overview

**The business problem.** A telecommunications provider is losing customers, and it does not know which customers are leaving, when, or why. Without that clarity, retention budgets are spread thinly across the entire customer base.

**Why churn matters.** Replacing a lost customer generally costs more than keeping an existing one, and every departure removes recurring revenue. Even a small shift in churn rate has a compounding effect on revenue over time.

**What this analysis sets out to discover.**
- How large the churn problem is across the customer base.
- Which contract types, tenure stages, and pricing levels are associated with higher churn.
- Which customer segments carry the highest historical churn and deserve priority attention.

**How the findings support retention decisions.** The results point the retention team to where churn is concentrated, so interventions such as onboarding programs, contract incentives, and service reviews can be targeted at the customers who most need them rather than applied everywhere.

---

## Key Performance Indicators

| Total Customers | Churn Rate | Retention Rate | Original Features |
| :---: | :---: | :---: | :---: |
| **7,043** | **26.54%** | **73.46%** | **21** |

---

## Analytical Workflow

| Stage | Phase | What happens |
| :---: | :--- | :--- |
| 1 | **Business Understanding** | Define the churn problem, the stakeholders, and the decisions the analysis should support. |
| 2 | **Data Understanding** | Review the dataset structure, the 21 original features, and the churn target. |
| 3 | **Data Quality Assessment** | Check for missing values, inconsistent types, and anomalies. |
| 4 | **Data Cleaning & Preparation** | Correct data types and prepare the data for analysis. |
| 5 | **Exploratory Data Analysis** | Explore churn across contract, tenure, charges, and service attributes. |
| 6 | **Statistical Analysis** | Test whether observed differences are statistically significant. |
| 7 | **Customer Segmentation** | Identify customer groups with the highest observed churn. |
| 8 | **Business Insights & Recommendations** | Translate the findings into practical retention actions. |
| 9 | **Power BI Dashboard** | Present the key results in an interactive business dashboard. |

---

## Business Findings

### 1. Contract Type

| Contract | Churn Rate |
| :--- | ---: |
| Month-to-month | **42.71%** |
| One year | **11.27%** |
| Two year | **2.83%** |

> **Why it matters:** Churn falls sharply as the contract commitment lengthens. Month-to-month customers are far more likely to leave than customers on a one or two-year agreement, which makes contract type one of the clearest levers for retention strategy.

### 2. Customer Tenure

| Segment | Churn Rate |
| :--- | ---: |
| New Customers (0–12 Months) | **47.44%** |
| Long-term Customers (49–72 Months) | **9.51%** |

> **Why it matters:** The first year is the most vulnerable period in the customer lifecycle. Customers who stay long term churn at a fraction of the rate of new customers, so the early relationship deserves the most attention.

### 3. Monthly Charges

| Status | Average Monthly Charges |
| :--- | ---: |
| Churned | **$74.44** |
| Retained | **$61.27** |

The average difference is **$13.18**. Welch's t-test confirmed a statistically significant difference (**p < 0.001**).

> **Why it matters:** Customers who left were paying more per month on average than customers who stayed. This points to price sensitivity or perceived value as a factor worth investigating, particularly for higher-paying customers.

---

## High-Priority Customer Segments

| Segment | Total Customers | Churned | Churn Rate |
| :--- | ---: | ---: | ---: |
| New Customers (0–12 Months) | 2,186 | 1,037 | **47.44%** |
| New + High Monthly Charges | 377 | 278 | **73.74%** |
| New + Month-to-month + Fiber Optic | 916 | 643 | **70.20%** |

> [!IMPORTANT]
> These figures are **historical observed churn rates**, not predictions from a machine learning model. The segments **may overlap**, so a single customer can appear in more than one row and the rows should not be added together.

> **Why it matters:** Combining attributes isolates pockets of very high churn. In the segments above, roughly seven in ten customers left. These are the groups where retention effort is most likely to matter.

---

## Business Recommendations

| Focus Area | Insight | Recommended Action |
| :--- | :--- | :--- |
| **Customer Onboarding** | Nearly half of customers in their first 12 months churned (47.44%). | Strengthen the first-year experience with structured onboarding, early check-ins, and proactive support. |
| **Contract Strategy** | Month-to-month churn (42.71%) is far above two-year churn (2.83%). | Encourage migration to longer contracts through targeted incentives and clear value messaging. |
| **Fiber Optic Experience** | The New + Month-to-month + Fiber Optic segment shows 70.20% observed churn. | Investigate Fiber Optic service quality, pricing perception, and customer experience to understand what drives early exits. |
| **Payment Experience** | Electronic-check payment is a pattern worth examining within the churn analysis. | Review the electronic-check payment experience for friction and explore easier or automated payment options. |
| **KPI Monitoring** | Churn is concentrated in specific segments rather than spread evenly. | Track churn and retention KPIs by contract, tenure, and segment on a recurring basis to measure the impact of retention actions. |

---

## Power BI Dashboard

<p align="center">
  <img src="PowerBI/dashboard_screenshot.png" alt="Power BI Dashboard Preview" width="100%">
</p>

![Power BI Dashboard Preview](PowerBI/dashboard_screenshot.png)

**Download the dashboard file:** [`PowerBI/Telco_Churn_Dashboard.pbix`](PowerBI/Telco_Churn_Dashboard.pbix)

> Open the `.pbix` file in Microsoft Power BI Desktop to explore the dashboard.

---

## Executive Business Report

**[Read the Executive Business Report (PDF)](Business-Report/Executive_Business_Report.pdf)**

A business-facing document that brings the project together for non-technical readers. It contains the executive summary, key findings, customer segments, and recommendations.

---

## Tools and Technologies

| Category | Technologies |
| :--- | :--- |
| **Language** | <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> |
| **Data Manipulation** | <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas"> <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"> |
| **Visualization** | <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=plotly&logoColor=white" alt="Matplotlib"> <img src="https://img.shields.io/badge/Seaborn-4C9BC4?style=flat-square&logoColor=white" alt="Seaborn"> |
| **Statistics** | <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white" alt="SciPy"> |
| **Business Intelligence** | <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Microsoft Power BI"> |
| **Environment** | <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter Notebook"> |

---

## Repository Structure

```text
IBM-Telco-Customer-Churn/
├── Notebook/
│   └── IBM_Telco_Customer_Churn.ipynb
├── PowerBI/
│   ├── Telco_Churn_Dashboard.pbix
│   └── dashboard_screenshot.png
├── Business-Report/
│   └── Executive_Business_Report.pdf
├── Data/
│   └── README.md
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/MOHAMED-TAH00N/IBM-Telco-Customer-Churn.git
cd IBM-Telco-Customer-Churn
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Obtain the dataset**

The original dataset is **not included** in this repository. Follow the instructions in [`Data/README.md`](Data/README.md) to obtain it and place it where the notebook expects it.

**4. Run the notebook**

```bash
jupyter notebook
```

Then open [`Notebook/IBM_Telco_Customer_Churn.ipynb`](Notebook/IBM_Telco_Customer_Churn.ipynb) and run the cells in order.

---

## Scope and Limitations

- This is a **Data Analysis and Business Intelligence** project.
- **No predictive Machine Learning model was developed.**
- Findings represent **historical patterns and statistical associations**.
- **Association does not imply causation.**
- The **11 missing `TotalCharges` values** are associated with customers whose tenure is zero. They were retained in the original dataset and excluded only from analyses requiring valid numeric `TotalCharges`.
- The original CSV dataset is excluded from the repository because redistribution permissions have not been confirmed.

---

<div align="center">

<img src="https://img.shields.io/badge/Data%20Analytics-Business%20Intelligence-00A878?style=flat-square&labelColor=051B2E" alt="Data Analytics and Business Intelligence">

**Built by [MOHAMED-TAH00N](https://github.com/MOHAMED-TAH00N)**

</div>