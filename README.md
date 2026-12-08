# Python Data Analysis and Visualization Portfolio

**Author:** Alaa Eldin Ali Hassan  
**Core Stack:** Python, Pandas, NumPy, Matplotlib, Jupyter Notebook  

## About This Repository
This repository brings together five end-to-end data analysis projects built in Python. Each project reflects a practical approach to solving real business problems—starting from raw, messy datasets with missing values, formatting errors, and outliers, through structured data cleaning and feature engineering, to clear statistical insights and actionable recommendations.

Rather than focusing solely on writing code, every notebook in this portfolio emphasizes **business logic**: preserving valid records through mathematical imputation, choosing the right statistical benchmarks (such as median vs. mean in skewed markets), and translating numbers into concrete operational decisions.

---

## Portfolio Projects

### 1. Retail Sales and Discount Profitability Analysis (Superstore)
* **Folder:** `01_Superstore_EDA`
* **Focus:** Evaluating sub-category profitability and identifying the exact discount threshold where orders turn unprofitable.
* **Methods:** Date parsing, feature engineering (`shipping_days`, `profit_margin`), multi-level grouping, and profit-vs-discount visualization with break-even reference lines.
* **Core Outcome:** Identified **Tables** (~\$17,725 net loss) as the primary profit drain and established **20%** as the maximum safe discount threshold before net margins turn consistently negative.

---

### 2. Customer Segmentation Using RFM Modeling (Online Retail)
* **Folder:** `02_Online_Retail_RFM`
* **Focus:** Segmenting 4,338 unique customers across 541,909 raw e-commerce transactions to guide retention and marketing budgets.
* **Methods:** Filtering returns and invalid records (retaining 392,692 clean rows), European date parsing (`dayfirst=True`), custom `lambda` aggregations, quartile scoring (`pd.qcut`), and behavioral segment mapping.
* **Core Outcome:** Revealed that the **Champions** segment (~20% of customers) drives over **66% of total revenue** (~\$5.89M), while pinpointing 197 **At Risk** high-value buyers inactive for ~149 days for targeted win-back campaigns.

---

### 3. Cafe Sales Data Cleaning and Financial Imputation (Dirty Cafe Sales)
* **Folder:** `03_Dirty_Cafe_Sales_Cleaning`
* **Focus:** Restoring a heavily corrupted 10,000-row transactional dataset containing text errors (`ERROR`, `UNKNOWN`) and missing financial entries.
* **Methods:** Error standardization (`np.nan`), numeric type casting, mathematical back-calculation of missing `Total Spent`, `Quantity`, and `Price Per Unit` fields, and chronological monthly aggregation.
* **Core Outcome:** Recovered over **99.5%** of financial records without losing valid sales history, uncovering top-performing menu items, dominant payment channels, and monthly revenue trends.

---

### 4. Streaming Content Strategy and Catalog Analysis (Netflix)
* **Folder:** `04_Netflix_Content_Analysis`
* **Focus:** Analyzing 8,807 movies and TV shows to evaluate catalog balance, acquisition lag times, and regional production hubs.
* **Methods:** Context-aware null imputation, string parsing for comma-separated countries and genres, release-to-platform lag modeling (`lag_years`), and movie runtime extraction.
* **Core Outcome:** Quantified the catalog split (~69.6% Movies vs. ~30.4% TV Shows), demonstrated longer acquisition lag times for feature films compared to serialized shows, and highlighted the United States, India, Dramas, and Comedies as core catalog drivers.

---

### 5. Short-Term Rental Pricing and Market Distribution Analysis (NYC Airbnb)
* **Folder:** `05_NYC_Airbnb_Analysis`
* **Focus:** Analyzing 48,895 property listings across New York City to establish realistic pricing benchmarks and evaluate room-type economics.
* **Methods:** Zero-imputation for unreviewed properties (preserving 10,052 valid listings), outlier filtering (`price > 0`, `minimum_nights <= 365`), mean-vs-median comparison, and comparative bar visualizations.
* **Core Outcome:** Established borough pricing benchmarks led by **Manhattan** (\$150/night median) and **Brooklyn** (\$90/night median), and showed that **Entire home/apt** listings average ~\$211/night—more than double the rate of **Private rooms** (~\$89/night).

---

## Repository Structure
```text
Python-Data-Analysis-Portfolio/
├── 01_Superstore_EDA/
│   ├── superstore_analysis.ipynb
│   └── README.md
├── 02_Online_Retail_RFM/
│   ├── rfm_segmentation.ipynb
│   └── README.md
├── 03_Dirty_Cafe_Sales_Cleaning/
│   ├── dirty_cafe_sales_cleaning.ipynb
│   └── README.md
├── 04_Netflix_Content_Analysis/
│   ├── netflix_eda_analysis.ipynb
│   └── README.md
├── 05_NYC_Airbnb_Analysis/
│   ├── airbnb_nyc_analysis.ipynb
│   └── README.md
└── README.md
```

## Connect
* **GitHub:** [[alaaeldinelshemy1-commits](https://github.com)](https://github.com/alaaeldinelshemy1-commits/Python-Data-Analysis-Portfolio)
* **LinkedIn:** https://www.linkedin.com/in/alaa-elshemy-759801394/overlay/contact-info/?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base%3BOeA1MFXuQ36q5vhuQPSb1A%3D%3D
