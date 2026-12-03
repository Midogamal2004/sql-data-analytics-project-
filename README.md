<div align="center">

# 📊 SQL Data Analytics Project

### Turning sales data into actionable business insights with SQL Server

![SQL Server](https://img.shields.io/badge/SQL%20Server-T--SQL-red?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Focus-Data%20Analytics-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

</div>

---

## 📌 Project Overview

This project analyzes sales data to evaluate business performance, understand customer purchasing behavior, and identify product and geographic sales trends.

Using **SQL Server**, I explored and analyzed customer, product, and sales data to uncover meaningful patterns, calculate business KPIs, and support data-driven decision-making.

## 🗂️ Dataset Overview

The analysis is based on three datasets:

| Dataset | Description |
|---|---|
| `fact_sales` | Sales transactions and order details |
| `dim_customers` | Customer attributes and geographic information |
| `dim_products` | Product details and categories |

### 📈 Dataset Statistics

| Metric | Value |
|---|---:|
| Sales records | 60,398 |
| Distinct orders | 27,659 |
| Customers | 18,484 |
| Products | 295 |
| Countries | 6 |
| Sales period | Dec 2010 – Jan 2014 |
| Total sales amount | 29.36M |
| Units sold | 60,423 |

## 💡 Key Business Insights

### 🚲 Product Performance
- Bikes generated approximately **28.32M**, representing **96.46%** of total sales.
- Accessories generated approximately **700.26K**.
- Clothing generated approximately **339.72K**.
- Bikes are the dominant revenue category in this dataset.

### 🌍 Geographic Performance
- The **United States** generated approximately **9.16M** in sales.
- **Australia** generated approximately **9.06M**.
- Together, these two countries contributed approximately **62.1%** of total sales.

### 📅 Time-Based Performance
- **2013** was the strongest sales year, generating approximately **16.34M**.
- This represented approximately **55.7%** of total sales in the analyzed period.

### 👥 Customer Analytics
- Analyzed **18,484 customers** to explore customer distribution and purchasing behavior.
- Used customer attributes to support segmentation and deeper customer analysis.

## 🛠️ Technical Skills & Tools

- **Database:** Microsoft SQL Server
- **Language:** T-SQL
- **Query Techniques:** Joins, CTEs, Subqueries, Window Functions
- **Analysis:** Aggregations, KPIs, Time-Based Analysis, Cumulative Analysis
- **Business Analysis:** Product Performance, Customer Segmentation, Geographic Analysis

## 🔎 Analysis Areas

- Database exploration
- Measures and business KPI calculations
- Product and customer analysis
- Time-based trends
- Cumulative sales analysis
- Performance ranking and segmentation

## 📁 Repository Structure

```text
sql-data-analytics-project/
│
├── datasets/
│   ├── dim_customers.csv
│   ├── dim_products.csv
│   └── fact_sales.csv
│
├── scripts/
│   ├── 00_init_database.sql
│   ├── 01_database_exploration.sql
│   ├── 02_dimensions_exploration.sql
│   ├── 03_date_range_exploration.sql
│   ├── 04_measures_exploration.sql
│   ├── 05_magnitude_analysis.sql
│   ├── 06_ranking_analysis.sql
│   ├── 07_change_over_time_analysis.sql
│   ├── 08_cumulative_analysis.sql
│   ├── 09_performance_analysis.sql
│   ├── 10_data_segmentation.sql
│   ├── 11_part_to_whole_analysis.sql
│   ├── 12_report_customers.sql
│   └── 13_report_products.sql
│
├
└── README.md


