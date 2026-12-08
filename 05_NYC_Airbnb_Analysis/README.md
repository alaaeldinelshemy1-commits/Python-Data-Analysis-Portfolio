# Short-Term Rental Pricing and Market Distribution Analysis (NYC Airbnb)

## Project Background and Business Context
Short-term rental platforms operate in highly localized real estate markets where nightly pricing, property types, and host concentrations vary sharply across neighborhoods. In this project, I analyzed the New York City Airbnb dataset—containing 48,895 property listings—to uncover pricing benchmarks across NYC's five boroughs, evaluate the economics of different room types, and identify commercial host concentrations to guide real estate investment and pricing decisions.

## Dataset Structure and Initial Challenges
The raw dataset comprised 48,895 rows and 16 columns detailing listing identifiers, host information, geographic coordinates, neighborhood classifications, room types, nightly prices, minimum stay requirements, review histories, and annual availability. During initial data profiling, I uncovered several critical anomalies that required careful handling before statistical aggregation:
* **Unreviewed Listings Missing Values:** Exactly 10,052 listings (~20.5% of the dataset) had null values in both `last_review` and `reviews_per_month`, corresponding directly to listings with zero total reviews (`number_of_reviews == 0`).
* **Zero-Dollar Price Entries:** Several listings recorded a nightly price of `$0`, which distorts revenue and pricing averages for active commercial rentals.
* **Extreme Minimum Stay Outliers:** `minimum_nights` reached up to 1,250 nights (more than three years), representing long-term residential leases rather than short-term hospitality stays.
* **Skewed Price Distributions:** Nightly rates ranged up to `$10,000`, making the arithmetic mean heavily skewed by ultra-luxury properties compared to the median.

## Data Cleaning and Analytical Methodology
Rather than discarding a fifth of the dataset due to missing review dates, I applied domain-informed cleaning and outlier filtering rules in Python:
1. **Context-Driven Null Imputation:** Because missing `reviews_per_month` values belonged exclusively to unreviewed properties, I imputed them with `0` rather than dropping those rows, preserving full market supply counts across neighborhoods. I also standardized minor missing text entries in `name` and `host_name` as `'Unknown'` and parsed `last_review` into datetime format.
2. **Outlier Filtering:** Removed invalid zero-price entries (`price > 0`) and restricted the analysis to short- and medium-term stays (`minimum_nights <= 365`) to ensure realistic market benchmarks.
3. **Dual-Metric Pricing Aggregation:** Computed both the **mean** and **median** nightly prices across boroughs and neighborhoods to account for right-skewed luxury listings.
4. **Multi-Dimensional Grouping & Visualization:** Grouped listings by `neighbourhood_group`, `neighbourhood`, `room_type`, and host identifiers (`host_id`, `host_name`), and created comparative bar charts to visualize regional and room-type pricing disparities.

## Key Analytical Findings
* **Borough Pricing Benchmarks:** **Manhattan** leads the NYC market with a median nightly price of **$150** (and a mean of ~$197, driven by luxury listings), followed by **Brooklyn** at a median of **$90**. **Queens** and **Staten Island** sit in the mid-tier at **$75**, while the **Bronx** offers the most budget-friendly median rate at **$65/night**.
* **Room Type Economics:** **Entire home/apt** listings command an average rate of approximately **$211/night**, more than double the average price of a **Private room** (~$89/night), while **Shared rooms** average roughly **$70/night**.
* **Neighborhood Supply Concentration:** High-demand neighborhoods within Manhattan and Brooklyn account for the vast majority of active listings, showing strong geographic clustering near transit and commercial hubs.
* **Commercial Host Presence:** Grouping by `host_id` and `host_name` revealed large multi-listing operators managing hundreds of units simultaneously, highlighting significant commercial activity alongside individual home-sharers.

## Strategic Recommendations
* **Use Median Benchmarks for Competitive Pricing:** Property hosts and investors entering Manhattan or Brooklyn should anchor nightly pricing strategies around neighborhood medians ($150 and $90 respectively) rather than averages to avoid overpricing against luxury outliers.
* **Target Private Room Conversions in High-Cost Boroughs:** For budget-conscious travelers in Manhattan, private rooms offer substantial savings (~58% cheaper on average than entire apartments), presenting a strong occupancy opportunity for multi-bedroom property owners.
* **Focus Acquisition in Mid-Tier Growth Markets:** Investors seeking lower entry costs with steady demand should evaluate high-activity neighborhoods in Queens, which balances competitive pricing ($75 median) with strong transit access to Manhattan.

## Tools and Libraries Used
* **Python:** Data cleaning, outlier filtering, and statistical aggregation.
* **Pandas & NumPy:** Multi-column grouping, null imputation, and summary statistics.
* **Matplotlib:** Comparative bar chart visualizations saved at high resolution (`300 DPI`).
* **Jupyter Notebook:** Reproducible analytical workflow and documentation.
