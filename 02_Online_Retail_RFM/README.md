# Customer Segmentation Using RFM Modeling (Online Retail)

##  Project Overview
This project analyzes over half a million e-commerce transactions from the UK-based Online Retail dataset to segment customers based on their purchasing behavior using **RFM (Recency, Frequency, Monetary)** analysis.

##  Business Objectives
* Clean and preprocess raw transactional records containing returns, missing customer IDs, and duplicates.
* Calculate Recency, Frequency, and Monetary metrics for every active customer.
* Classify customers into actionable marketing segments to improve retention and maximize revenue.

##  Data Cleaning & Feature Engineering
* **Dataset Scale:** Cleaned **541,909** raw records down to **392,692** valid transactions across **4,338** unique customers.
* **Data Filtering:** Removed duplicate rows, records missing `CustomerID`, and cancelled/zero-value transactions (`Quantity <= 0` or `UnitPrice <= 0`).
* **Datetime & Revenue Calculation:** Parsed European date formats (`dayfirst=True`) and created a `Total_price` column (`Quantity * UnitPrice`).
* **RFM Scoring:** Applied quartile scoring (`pd.qcut`) from 1 to 4 for each metric and mapped combined scores into five distinct customer segments.

##  Key Findings & Insights
* **Champions (876 customers — ~20%):** Generate over **\$5.89M** (more than **66%** of total revenue), with an average order frequency of 12.1 and a recency of just 13.4 days.
* **Loyal Customers (890 customers):** Contribute **~\$1.55M** with strong repeat purchasing behavior (4.4 orders on average).
* **At Risk (197 customers):** Previously active buyers (3.0 orders on average) who have not purchased in **~149 days**.
* **Lost / Hibernating (1,710 customers):** The largest group by headcount, showing low frequency (1.5) and long inactivity (~167 days).

##  Business Recommendations
1. **VIP Retention for Champions:** Introduce exclusive early-access perks and loyalty rewards to protect the top 20% of customers driving two-thirds of company revenue.
2. **Automated Win-Back Campaigns:** Target the **At Risk** segment with personalized time-limited discount vouchers before they churn permanently.

##  Tools Used
* **Python** (`Pandas`, `NumPy`, `Matplotlib`)
* **Jupyter Notebook**
