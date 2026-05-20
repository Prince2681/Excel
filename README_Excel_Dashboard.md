# Retail Sales Excel Dashboard — 2014–2017





> An interactive Excel dashboard built on 4 years of retail sales data, transforming raw transactions into a visual command center for business decision-making — all using Pivot Tables, Pivot Charts, and Excel's native dashboard features.

---

## Project Overview

This project takes raw retail sales data spanning **2014 to 2017** and converts it into a fully interactive, single-screen Excel dashboard. Every chart and KPI on the dashboard is powered by a dedicated Pivot Table sheet — making the model dynamic, refreshable, and easy to maintain.

The goal was to answer questions a business manager would actually ask — *Which products drive revenue? Which states underperform? Are we growing year on year?* — without writing a single line of code.

---

## Dataset Description

### `salesdata` — Raw Transactions Sheet

| Column        | Description                                                         |
| ------------- | ------------------------------------------------------------------- |
| Order Date    | Date of the transaction                                             |
| Year / Month  | Extracted time dimensions                                           |
| Customer Name | Name of the purchasing customer                                     |
| State         | US state where order was placed                                     |
| Category      | Top-level product category (Furniture, Office Supplies, Technology) |
| Sub-Category  | Product sub-type (e.g., Phones, Chairs, Binders)                    |
| Product Name  | Specific product sold                                               |
| Sales         | Revenue generated                                                   |
| Quantity      | Units sold                                                          |
| Profit        | Net profit from the order                                           |

**Dataset Scope:** ~2,500+ transactions across the United States, 2014–2017

---

## Dashboard Architecture

The dashboard follows a clean **source → pivot → visual** workflow:

```
salesdata (Raw Data)
    │
    ├──► Salesbycategory      → Bar Chart: Top Sub-Categories by Sales
    ├──► Gained profit         → Line/Column Chart: Profit by Category & Year
    ├──► Monthly sales         → Line Chart: Sales Seasonality by Month
    ├──► Top 5 customers       → Bar Chart: Highest Profit-Generating Customers
    ├──► Sales by State        → Map / Bar Chart: Geographic Sales Distribution
    └──► Customer count by yr  → Column Chart: Customer Growth Year-over-Year
                │
                ▼
           📊 DashBoard Sheet (Final Visual Output)
```

Each analysis lives in its own dedicated sheet as a **Pivot Table**, feeding directly into the Dashboard.

---

## Dashboard Components & Key Findings

### 1. Sales by Sub-Category

Ranks all product sub-categories from highest to lowest revenue.

| Top Performers | Sales    |
| -------------- | -------- |
| 📱 Phones      | $105,340 |
| 🪑 Chairs      | $95,554  |
| 📁 Binders     | $72,788  |
| 🗄️ Storage    | $69,677  |
| 🖨️ Copiers    | $62,899  |

> **Insight:** Technology sub-categories (Phones, Copiers, Machines) dominate the top performers, while office consumables like Fasteners and Labels are at the bottom.

---

### 2. Profit Growth by Category (2014–2017)

Tracks how each of the 3 categories grew in profitability over 4 years.

| Year | Furniture | Office Supplies | Technology |
| ---- | --------- | --------------- | ---------- |
| 2014 | $5,469    | $22,593         | $21,492    |
| 2015 | $3,015    | $25,099         | $33,503    |
| 2016 | $6,959    | $35,061         | $39,774    |
| 2017 | $3,018    | $39,736         | $50,684    |

> **Insight:** Technology profit nearly **doubled** from 2014 to 2017. Furniture is stagnant and even declined — a warning flag for category investment decisions.

---

### 3. Monthly Sales Trend

Reveals the seasonal sales pattern across the year.

| Peak Month | Sales    | Slowest Month | Sales   |
| ---------- | -------- | ------------- | ------- |
| November   | $118,447 | February      | $20,301 |

> **Insight:** The business follows a classic Q4 retail surge. November is the undisputed peak. Q1 (especially February) is consistently weak — a window for targeted promotions.

---

### 4. Top 5 Profit-Generating Customers

| Customer     | Total Profit |
| ------------ | ------------ |
| Raymond Buch | $6,780       |
| Hunter Lopez | $5,045       |
| Tom Ashbrook | $4,599       |
| Andy Reiter  | $2,607       |
| Jane Waco    | $1,953       |

> **Insight:** A small group of customers drives outsized profit. These VIP accounts deserve priority service and retention strategies.

---

### 5. Sales by State (Geographic View)

Maps revenue contribution across US states.

- **🥇 California** leads by a massive margin (~$457K total sales)
- **🥈 New York, Texas, Florida** are next tier states
- Several states show minimal sales — potential whitespace for expansion

---

### 6. Customer Count by Year

| Year | Unique Customers |
| ---- | ---------------- |
| 2014 | 595              |
| 2015 | 573              |
| 2016 | 638              |
| 2017 | 693              |

> **Insight:** After a dip in 2015, the customer base has grown consistently — a healthy sign of business expansion.

---

## Excel Skills & Features Used

```
✅ Pivot Tables                 ✅ Pivot Charts
✅ Dashboard Sheet Layout       ✅ Data Aggregation (SUM, COUNT)
✅ Slicers (for interactivity)  ✅ Year / Month Grouping in Pivots
✅ Conditional Formatting       ✅ Chart Formatting & Labeling
✅ Multi-sheet Workbook Design  ✅ Named Data Ranges
```

---

## Project Structure

```
📦 excel-sales-dashboard
 ┣ 📊 salesdata_dashboard_project.xlsx
 │    ┣ 📄 salesdata              ← Raw transaction data
 │    ┣ 📄 Salesbycategory        ← Pivot: Revenue by product
 │    ┣ 📄 Gained profit          ← Pivot: Profit by category & year
 │    ┣ 📄 Monthly sales          ← Pivot: Seasonality analysis
 │    ┣ 📄 Top 5 customers        ← Pivot: VIP customer ranking
 │    ┣ 📄 Sales by State         ← Pivot: Geographic distribution
 │    ┣ 📄 Customer count by year ← Pivot: Customer growth
 │    └ 📊 DashBoard              ← Final interactive dashboard
 └ 📄 README.md
```

---

## How to Use

1. Open `salesdata_dashboard_project.xlsx` in **Microsoft Excel 2016 or later**.
2. Navigate to the **DashBoard** sheet to view the full visual summary.
3. Use **Slicers** (if added) to filter by Year, Category, or Region dynamically.
4. To refresh after data updates: `Data → Refresh All` to update all Pivot Tables simultaneously.

> **Note:** For best visual experience, use Excel Desktop (not Excel Online). Some chart formatting may differ in Google Sheets.

---

## About Me

I'm an aspiring Data Analyst passionate about turning raw business data into clear, actionable insights.
This project demonstrates my ability to design end-to-end analytics workflows in Excel — from raw data wrangling to executive-ready dashboards.

📫 Connect with me on [linkedin.com/in/ankit-saini-6aaba781/](#) · [princesaini2681@gmail.com](#)

---

*If you found this project useful, please consider giving it a ⭐*


