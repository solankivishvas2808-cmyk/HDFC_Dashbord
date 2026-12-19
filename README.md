# 🏦 HDFC Banking Analytics Dashboard

<p align="center">
  <strong>📊 An Interactive Banking Performance & Business Intelligence Dashboard</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tool-Microsoft%20Power%20BI-yellow?style=for-the-badge&logo=powerbi" alt="Power BI">
  <img src="https://img.shields.io/badge/Domain-Banking%20Analytics-blue?style=for-the-badge" alt="Banking Analytics">
  <img src="https://img.shields.io/badge/Project-Data%20Analytics-informational?style=for-the-badge" alt="Data Analytics">
</p>

---

## video link :- https://drive.google.com/file/d/15LX5SK-640DR7LOFARjq0aqawzn50H4c/view?usp=share_link


## 📌 Project Overview

The **HDFC Banking Analytics Dashboard** is an interactive business intelligence project developed using **Microsoft Power BI**. It presents banking performance information through KPI cards, charts, tables, maps, and interactive filters.

The report is organized into three pages: **Deposits vs Targets**, **Loan Portfolio**, and **Branch Performance**. Together, these pages help explore deposit performance, loan portfolio metrics, transaction activity, and branch-level performance.

> **Project scope:** This is an academic analytics dashboard. The README describes the report structure and fields found in the supplied PBIX file; it does not claim to represent live or official HDFC Bank data.

## 🎯 Project Objectives

- 💰 Analyze total deposits and compare actual deposits with targets.
- 📈 Track deposit achievement and year-over-year growth measures.
- 🏦 Understand loan book and EMI collection performance.
- 📦 Explore active loans and average loan size by product.
- 🏙️ Compare banking activity across regions, zones, cities, and branches.
- 🔄 Review transaction trends and transaction-type distribution.
- 🎛️ Use interactive filters to explore different slices of the report.

## 📊 Dashboard Pages

The Power BI report contains **three main report pages**.

### 1. 💰 Deposits vs Targets

This page focuses on deposit performance and target achievement.

**Key KPIs and visuals identified in the report:**

- 💵 **Total Deposits Cr** – Total deposits measure displayed in crore units.
- 🎯 **Deposit Target Cr** – Deposit target measure.
- 📊 **Achievement %** – Deposit achievement percentage.
- 📈 **YoY Growth %** – Year-over-year growth measure.
- 🍩 **Deposits by Product Type** – Deposit distribution by product.
- 📉 **Actual Deposits vs Target (Monthly)** – Monthly comparison of actual deposits and targets.
- 🗺️ **Geographic Deposit Distribution (₹ Cr)** – Deposit distribution by city.
- 📋 **Branch Deposit Summary** – Region, zone, city, branch, total deposits, deposit target, and variance.
- 🎛️ **Filters** – Region, branch, zone, financial year, financial-year quarter, month, and product.

### 2. 🏦 Loan Portfolio

This page provides an overview of the loan portfolio and EMI collection.

**Key KPIs and visuals identified in the report:**

- 💳 **Loan Book Cr** – Loan book measure.
- 💰 **EMI Collection Cr** – EMI collection measure.
- 📌 **Active Loans** – Active loans measure.
- 📊 **Avg Loan Size Lakh** – Average loan size measure in lakh units.
- 📈 **EMI Collection Trend** – EMI collection across month, financial year, and quarter.
- 🍩 **Loan Book by Region** – Regional share of the loan book.
- 📊 **Outstanding Loan Amount by Product (₹ Cr)** – Product-wise active-loan analysis.
- 🗺️ **Loan Book by City** – Geographic loan-book view.
- 🌳 **Loan Book by Product** – Product-wise loan-book distribution.
- 📋 **Branch Loan Summary** – Region, zone, branch, loan book, EMI collection, active loans, and average loan size.
- 🎛️ **Filters** – Region, zone, branch, product, financial year, and quarter.

### 3. 🏢 Branch Performance

This page focuses on transaction activity and branch-level performance.

**Key KPIs and visuals identified in the report:**

- 🔢 **Total Transactions** – Total transaction measure.
- 🏬 **Total Branches** – Total branches measure.
- 🏆 **Best Branch** – Best branch indicator.
- 💹 **Avg Transaction Value** – Average transaction value measure.
- 📊 **Transactions by Type** – Transaction distribution by transaction type.
- 📈 **Monthly EMI Collection Trend** – EMI collection trend over time.
- 🏙️ **City-wise Banking Performance** – Comparison of total transactions, loan book, and active loans by city.
- 📊 **Regional Deposit Performance** – Deposit comparison across branch and geographic dimensions.
- 🗺️ **Geographic Deposit Distribution** – City-level deposit view.
- 📋 **Branch Performance Summary** – Region, zone, city, branch, total deposits, loan book, and total transactions.
- 🎛️ **Filters** – Branch, region, zone, city tier, financial year, and quarter.

## 🗂️ Data Model & Tables

The report visuals reference the following model tables:

| Table Name | Purpose in the Report |
|---|---|
| `DimBranch` | Branch and geographic attributes used for region, zone, city, branch, and city-tier analysis. |
| `DimProduct` | Product information, including product name, used in product-wise reporting. |
| `DimDate` | Date dimension used for financial year, quarter, month, and date-based trends. |
| `FactTransactions` | Transaction-level dimension/field source used for transaction-type analysis. |
| `MeasureTable` | Stores the measures referenced by KPI cards, charts, and summary tables. |

### 🔑 Important Fields Identified

| Table | Fields referenced by report visuals |
|---|---|
| `DimBranch` | `Region`, `Zone`, `City`, `BranchName`, `City Tier` |
| `DimProduct` | `ProductName` |
| `DimDate` | `Date`, `FinancialYear`, `FY`, `Quarter`, `FY Quarter`, `Month`, `Month Label`, `Month Sort` |
| `FactTransactions` | `TransactionType` |
| `MeasureTable` | Deposit, target, achievement, growth, loan, EMI, active-loan, branch, and transaction measures |

### 🧮 Measures Referenced in the Report

The following measure names are referenced by report visuals:

**Deposit & Target Measures**
- `Total Deposits Cr`
- `Deposit Target Cr`
- `Achievement %`
- `YoY Growth %`
- `Sub Deposits`
- `Sub Target`
- `Sub Achievement`
- `Sub YoY`

**Loan Portfolio Measures**
- `Loan Book Cr`
- `EMI Collection Cr`
- `Active Loans`
- `Avg Loan Size Lakh`
- `Sub Loan Book`
- `Sub EMI`
- `Sub Active Loans`
- `Sub Avg Loan`

**Branch & Transaction Measures**
- `Total Transactions`
- `Total Branches`
- `Best Branch`
- `Best Branch Info`
- `Avg Transaction Value`
- `Sub Transactions`
- `Sub Branches`
- `Sub Avg Transaction`

*Note: These are names referenced by the report visuals. Their exact DAX formulas and business definitions are not reproduced here because they are not established by the visual metadata alone.*

## 🎛️ Interactivity & Navigation

The report includes interactive slicers and page navigation to help users explore the data.

- Filter by region, zone, branch, and product where available.
- Analyze information by financial year, quarter, and month where available.
- Explore city-level and geographic views.
- Use the **Clear Filters** button to clear slicers on the current page.
- Navigate between the three report pages.

## 🛠️ Tools & Technologies

- **Microsoft Power BI Desktop** – Dashboard development and report visualization.
- **Power Query** – Data preparation and transformation workflow, if used in the project.
- **DAX (Data Analysis Expressions)** – Measures referenced by the report visuals.
- **Data Modeling** – Date, branch, product, transaction, and measure tables.
- **Data Visualization** – KPI cards, line charts, bar charts, donut charts, treemap, maps, and tables.

## 💡 Key Benefits

- ✅ Combines deposit, loan, and branch performance in one report.
- ✅ Makes actual deposits and targets easier to compare.
- ✅ Provides visibility into loan book and EMI collection measures.
- ✅ Supports region-, city-, and branch-level comparisons.
- ✅ Helps explore product-wise and transaction-type information.
- ✅ Presents banking metrics in a clear and interactive format.

## 🚀 How to Open the Project

1. Download or clone this repository.
2. Install **Microsoft Power BI Desktop**.
3. Open `HDFC_Dashboard.pbix`.
4. Navigate through **Deposits vs Targets**, **Loan Portfolio**, and **Branch Performance**.
5. Use the available slicers, visuals, and **Clear Filters** button to explore the report.

## 📁 Project Structure

```text
HDFC-Banking-Analytics-Dashboard/
│
├── HDFC_Dashboard.pbix
└── README.md
```

## 🎓 Academic Project Details

| Detail | Information |
|---|---|
| **Project Title** | HDFC Banking Analytics Dashboard |
| **Developed By** | Solanki Vishvas |
| **Guided By** | Girsh Sir Gondliya |
| **Academic Status** | B.Com FY Student |
| **Project Tool** | Microsoft Power BI |

## 🙏 Acknowledgement

I would like to express my sincere gratitude to **Girsh Sir Gondliya** for valuable guidance, encouragement, and support throughout this project.

This project has provided an opportunity to apply classroom learning to a practical business intelligence dashboard and strengthen my understanding of data analysis, reporting, and visualization using Microsoft Power BI.

## 🏁 Conclusion

The **HDFC Banking Analytics Dashboard** demonstrates how Power BI can organize banking-related information into meaningful visual reports. Its three pages—**Deposits vs Targets**, **Loan Portfolio**, and **Branch Performance**—provide a structured way to explore deposit achievement, loan metrics, EMI collection, transaction activity, and branch performance.

This academic project represents a practical learning experience in data analytics, business intelligence, and interactive dashboard development.

---

<p align="center">
  <strong>✨ Made with dedication by Solanki Vishvas ✨</strong><br>
  <sub>🎓 B.Com FY Student | Guided by Girsh Sir Gondliya</sub>
</p>
