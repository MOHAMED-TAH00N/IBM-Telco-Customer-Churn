<h1 align="center">IBM Telco Customer Churn — Dataset Documentation</h1>

<p align="center">
  Data folder reference for the IBM Telco Customer Churn Analysis project
</p>

<p align="center">
  <img alt="Records" src="https://img.shields.io/badge/Records-7%2C043-051B2E?style=flat-square&labelColor=0A2942">
  <img alt="Features" src="https://img.shields.io/badge/Features-21-2563EB?style=flat-square&labelColor=0A2942">
  <img alt="Target" src="https://img.shields.io/badge/Target-Churn-F47A44?style=flat-square&labelColor=0A2942">
  <img alt="Format" src="https://img.shields.io/badge/Format-CSV-00A878?style=flat-square&labelColor=0A2942">
</p>

<hr>

## <span>&#9632;</span> Dataset Information

| Property | Details |
|---|---|
| **Dataset Name** | IBM Telco Customer Churn |
| **Number of Records** | 7,043 |
| **Number of Features** | 21 (including the target variable) |
| **Target Variable** | `Churn` (`Yes` / `No`) |
| **Problem Type** | Binary classification (dataset description only) |
| **Expected File** | `Data/WA_Fn-UseC_-Telco-Customer-Churn.csv` |

> **Note:** "Binary classification" describes the structure of the target variable. This document does not claim that any model was trained.

<hr>

## <span>&#9632;</span> Dataset Description

The dataset describes customers of a telecommunications company. Each row represents one customer, and the columns cover:

| Category | Content |
|---|---|
| **Customer demographics** | Gender, senior-citizen status, partner and dependents |
| **Account information** | Customer ID, tenure (months), paperless billing, payment method |
| **Contract types** | Month-to-month, one year, two year |
| **Subscribed services** | Phone, multiple lines, internet, online security, online backup, device protection, tech support, streaming TV, streaming movies |
| **Charges** | `MonthlyCharges` and `TotalCharges` |
| **Churn status** | `Churn` — whether the customer left within the last month |

### Column Reference

| Group | Columns |
|---|---|
| Identifier | `customerID` |
| Demographics | `gender`, `SeniorCitizen`, `Partner`, `Dependents` |
| Account | `tenure`, `Contract`, `PaperlessBilling`, `PaymentMethod` |
| Services | `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies` |
| Charges | `MonthlyCharges`, `TotalCharges` |
| Target | `Churn` |

<hr>

## <span>&#9632;</span> Data Source

The data originates from the **IBM Sample Data Sets**, published by the IBM Samples team for a **fictional** telecommunications company.

| Resource | Link |
|---|---|
| IBM Community (original sample description) | [Telco customer churn (11.1.3+)](https://community.ibm.com/community/user/businessanalytics/blogs/steven-macko/2019/07/11/telco-customer-churn-1113) |
| Kaggle (widely used copy with the `WA_Fn-UseC_-Telco-Customer-Churn.csv` file name) | [blastchar/telco-customer-churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) |

**License:** No license for redistribution has been verified for this dataset. Check the terms on the source page you download from before reusing or redistributing it.

<hr>

## <span>&#9632;</span> Local Dataset Setup

The analysis expects the raw CSV at this path, relative to the repository root:

```text
Data/WA_Fn-UseC_-Telco-Customer-Churn.csv
```

The CSV is **not included** in this repository, because redistribution permissions have not been confirmed. Each user must download the file from the source above.

Expected folder layout:

```text
Data/
├── README.md
└── WA_Fn-UseC_-Telco-Customer-Churn.csv   # download separately
```

<hr>

## <span>&#9632;</span> Data Quality Notes

| # | Note |
|---|---|
| 1 | The original dataset contains **7,043 rows** and **21 columns**. |
| 2 | `TotalCharges` is stored as text in the raw file and requires **numeric conversion**. |
| 3 | There are **11 missing values** in `TotalCharges`, all belonging to customers whose `tenure` is **0**. |
| 4 | These records are **retained** in the original dataset and are excluded **only** from analyses that require a valid numeric `TotalCharges`. |

<hr>

## <span>&#9632;</span> Usage

1. Download the CSV from one of the sources listed under [Data Source](#-data-source).
2. Confirm the file is named exactly `WA_Fn-UseC_-Telco-Customer-Churn.csv`.
3. Place it in this `Data/` folder.
4. Install the dependencies from the repository root:

   ```bash
   pip install -r requirements.txt
   ```

5. Launch Jupyter and run the notebook:

   ```bash
   jupyter notebook
   ```

<hr>

<p align="center">
  <sub>Part of the IBM Telco Customer Churn Analysis project.</sub>
</p>
