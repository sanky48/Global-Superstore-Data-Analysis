# 📊 Global-Superstore-Data-Analysis

## 📌 Project Overview

Analyzed the Global Superstore retail dataset using SQL and created an interactive dashboard in Looker Studio to explore sales, profit, product, customer-segment, and regional performance.

---

## 🔧 Tools Used

- MySQL Workbench
- CSV dataset
- Looker Studio
- GitHub
- PDF documentation containing query outputs and recommendations

---

## 📊 Metrics Demonstrated in the SQL Output

- Total Revenue
- Total Quantity
- Total Profit

---

## 📈 Dashboard

The project includes a Looker Studio dashboard with sales and performance visualizations.

[Open the Looker Studio Dashboard](https://datastudio.google.com/reporting/9db4ac64-1dce-42ca-b9cd-1249cb1e0c0e)

![Dashboard Preview](dashboard.png)

---

## 🧠 Business Questions Answered

1. What are the total revenue, quantity sold, and profit generated?
2. How are sales distributed across customer segments?
3. Which are the top three most profitable products?
4. How many orders were placed after January 2016?
5. Which products are the most and least profitable within each sub-category?
6. Which customer segment contributes the most revenue?
7. How do sales and profit vary year over year?
8. Which countries and cities generate the highest sales?
9. What is the average delivery time across regions?
10. How is profit distributed across order priorities?
11. What business recommendations can be drawn from the analysis?

The first ten questions are represented by the SQL query outputs in `Output.pdf`. The recommendations are documented separately in the PDF.

---

## SQL Concepts Used

- Aggregate functions: `SUM()`, `AVG()`, `COUNT()`
- `GROUP BY` and `ORDER BY`
- Filtering with `WHERE`
- Date functions: `STR_TO_DATE()`, `YEAR()`, `DATEDIFF()`
- Window functions: `RANK() OVER()`
- Subqueries

---

## 📈 Key Highlights

- Used window functions to identify high-performing and low-performing products.
- Analyzed sales, profit, customer segments, geography, and shipping duration.
- Presented query outputs and business recommendations in a separate PDF.

---

## 📄 Files Included

- `Queries.sql` — SQL queries used in the project
- `Output.pdf` — Query outputs, screenshots, and recommendations
- `dashboard.png` — Looker Studio dashboard preview

---

## ▶️ How to Use This Project

1. Import the same dataset used for the original analysis into MySQL.
2. Ensure the imported table is named `store_data` and the columns match those referenced in `Queries.sql`.
3. Run the queries from `Queries.sql`.
4. Refer to `Output.pdf` for the original query outputs and documented recommendations.

**Note:** The source dataset is not included in this repository. The uploaded workbook was not confirmed as the exact dataset used to generate the original PDF outputs.

---

## 👤 Author

Sanket Ainapure
