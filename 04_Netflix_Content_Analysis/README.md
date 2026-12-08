# Streaming Content Strategy and Catalog Analysis (Netflix)

## Project Background and Business Context
Streaming platforms face constant pressure to balance production budgets between feature films and multi-season television series while catering to an increasingly global audience. In this project, I analyzed Netflix's catalog dataset—comprising 8,807 titles—to understand how the platform structures its content library, how quickly titles reach the service after their initial theatrical or broadcast release, and which regional markets and genres drive catalog volume.

## Dataset Structure and Initial Challenges
The raw dataset contained 8,807 rows and 12 columns detailing each title's type, cast, director, country of origin, addition date, release year, maturity rating, duration, and genre classifications. During initial data profiling, I identified several data quality issues that required structured preprocessing before analysis:
* **Significant Missing Metadata:** `director` was missing in 2,634 records (~30%), `country` in 831 records, and `cast` in 825 records.
* **Formatting Inconsistencies:** `date_added` was stored as a string with leading whitespace on several entries, preventing direct time-series analysis.
* **Multi-Value Text Fields:** `country` and `listed_in` contained comma-separated lists of multiple countries and genres within single cells, making direct aggregation misleading.
* **Mixed Units in Duration:** The `duration` column combined minutes for movies (e.g., `90 min`) and seasons for television series (e.g., `2 Seasons`) in the same text field.

## Data Cleaning and Feature Engineering Methodology
To prepare a reliable analytical dataset without discarding valuable catalog entries, I executed the following steps in Python:
1. **Context-Aware Null Handling:** Rather than dropping nearly a third of the dataset due to missing credits, I imputed missing values in `director`, `cast`, and `country` as `'Unknown'`. I only removed the 17 records (~0.2%) missing critical analytical fields (`date_added`, `rating`, and `duration`).
2. **Datetime Standardization:** Stripped leading and trailing spaces from `date_added` using string operations before parsing the column into standard `datetime` format, then extracted `year_added` to track annual catalog expansion.
3. **Text Extraction for Primary Attributes:** Split comma-separated strings in `country` and `listed_in` to isolate the primary production market (`main_country`) and primary genre classification for clean grouping.
4. **Release-to-Streaming Lag Metric:** Created a custom `lag_years` feature (`year_added - release_year`) and filtered out negative anomalies caused by data entry errors to accurately measure acquisition delays.
5. **Movie Runtime Extraction:** Isolated movie records into a dedicated subset, stripped the `' min'` suffix from `duration`, and cast the values to integers to compute runtime statistics.

## Key Analytical Findings
* **Catalog Composition:** Feature films dominate the library at approximately **69.6%**, compared to **30.4%** for TV shows, reflecting a heavy reliance on licensed and original movies to maintain catalog breadth.
* **Acquisition Lag Dynamics:** Movies exhibit a noticeably longer average lag between their original release year and their addition to Netflix compared to TV shows. This highlights the difference between acquiring older theatrical back-catalogs versus releasing serialized content closer to production.
* **Geographic Production Hubs:** After excluding unrecorded origins, the **United States** and **India** stand out as the top two content-producing markets on the platform, underscoring Netflix's dual focus on North American audiences and high-growth international markets.
* **Core Genre Dominance:** **Dramas** and **Comedies** represent the largest primary genre categories across the library, serving as the foundational pillars of viewer engagement.
* **Feature Film Runtimes:** Analyzing cleaned movie durations revealed a consistent standard runtime distribution centered around ~99 minutes, with clear extremes ranging from short films to multi-hour epics.

## Strategic Recommendations
* **Reduce Licensing Delays for High-Demand Films:** Content acquisition teams should prioritize shorter licensing windows for recent theatrical releases to narrow the release-to-streaming lag and improve subscriber retention among movie-focused viewers.
* **Double Down on International Originals:** Given India's strong representation in the catalog, Netflix should continue investing in localized drama and comedy productions in high-growth regions to capture international market share.
* **Balance Series vs. Film Investment:** While movies provide volume, expanding multi-season TV series production can sustain longer-term monthly subscriber engagement between major film releases.

## Tools and Libraries Used
* **Python:** Data manipulation and analysis.
* **Pandas & NumPy:** Data cleaning, string parsing, datetime operations, and group aggregations.
* **Matplotlib:** Visualizing annual content growth trends.
* **Jupyter Notebook:** Interactive code documentation and exploratory workflow.
