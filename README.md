# Retail Sales & Discount Profitability Analysis (Superstore)

## 📌 Project Overview
This project explores retail sales data from the Superstore dataset to uncover profitability drivers, identify loss-making product sub-categories, and determine the optimal discount threshold to protect net profit margins.

## 🎯 Business Objectives
* Evaluate net profit and total sales performance across all product sub-categories.
* Identify the exact discount rate at which transactions shift from profitable to loss-making.
* Provide actionable pricing and discounting recommendations for management.

## 🛠️ Data Cleaning & Feature Engineering
* **Duplicate & Null Handling:** Verified data integrity and removed duplicate records.
* **Date Parsing:** Converted `Order Date` and `Ship Date` into standard datetime formats.
* **Feature Engineering:**
  * `shipping_days`: Calculated the exact delivery duration (`Ship Date - Order Date`).
  * `profit_margin`: Computed net profit percentage per order (`(Profit / Sales) * 100`).

## 📊 Key Findings & Insights
* **Sub-Category Profitability:** **Tables** generated the highest net loss (~-\$17,725), followed by **Bookcases** and **Supplies**, whereas **Copiers** and **Phones** drove the highest net profits.
* **The 20% Discount Threshold:** Average profit remains positive for discounts up to **20%**. Once discounts exceed ~22%, average profit drops below zero into consistent net losses.

## 💡 Business Recommendations
1. **Cap Promotional Discounts:** Set a strict maximum standard discount limit of **20%** across sales teams to eliminate discount-driven losses.
2. **Restructure Table Pricing:** Review supplier and shipping costs for the **Tables** sub-category, or bundle tables with high-margin office equipment.

## 🧰 Tools Used
* **Python** (`Pandas`, `Matplotlib`)
* **Jupyter Notebook**
