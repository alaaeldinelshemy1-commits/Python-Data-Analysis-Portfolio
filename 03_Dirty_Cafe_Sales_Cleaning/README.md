# Cafe Sales Data Cleaning & Financial Imputation (Dirty Cafe Sales)

##  Project Overview
This project focuses on cleaning and restoring a heavily corrupted 10,000-row cafe transaction dataset. The raw data contained invalid string entries (`ERROR`, `UNKNOWN`), incorrect data types, and missing financial values that prevented direct reporting.

##  Business Objectives
* Diagnose and standardize corrupted string values across numeric and date columns.
* Recover missing financial values (`Quantity`, `Price Per Unit`, `Total Spent`) using mathematical imputation rather than dropping valid records.
* Analyze top-performing menu items, customer payment preferences, ordering locations, and monthly revenue trends.

##  Data Cleaning & Mathematical Imputation
* **Error Standardization:** Replaced all occurrences of `'ERROR'` and `'UNKNOWN'` across the dataset with `np.nan`.
* **Type Casting:** Converted `Quantity`, `Price Per Unit`, and `Total Spent` into `float`, and parsed `Transaction Date` into standard `datetime` format.
* **Mathematical Recovery:**
  * Recovered missing `Total Spent` values using `Quantity * Price Per Unit`.
  * Recovered missing `Quantity` values using `Total Spent / Price Per Unit`.
  * Recovered missing `Price Per Unit` values using `Total Spent / Quantity`.
  * Dropped only the ~0.4% of rows missing multiple financial inputs simultaneously, preserving over **99.5%** of the dataset.
* **Categorical Imputation:** Standardized missing values in `Item`, `Payment Method`, and `Location` as `'Unknown'`.

##  Key Findings & Insights
* **Top Menu Items:** Identified the top 3 revenue-generating products after filtering out unrecorded items.
* **Customer Preferences:** Determined the dominant payment method and preferred ordering channel (`In-store` vs. `Takeaway`).
* **Chronological Sales Trend:** Extracted numeric and named months (`Month_Num`, `Month`) to evaluate monthly revenue performance in proper calendar order.

##  Business Recommendations
1. **POS Input Validation:** Enforce numeric and date validation rules at the Point-of-Sale (POS) system to eliminate `'ERROR'` entries at the source.
2. **Inventory & Staffing Alignment:** Align inventory procurement and peak-hour staffing with top-selling items and high-revenue months.

##  Tools Used
* **Python** (`Pandas`, `NumPy`)
* **Jupyter Notebook**

