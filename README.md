# Zomato Bangalore Restaurant Analysis (SQL)

## Business Problem
Restaurant aggregator platforms and new restaurant owners need to understand what drives customer ratings and order volume in a competitive market like Bangalore. Without this insight, new entrants can't price correctly, choose the right cuisine, or decide whether online ordering is worth enabling.

## Objective
Use SQL (via SQLite) and Python to clean a real-world restaurant dataset and answer specific business questions:
- Which cuisines are most common, and where?
- How does pricing tier relate to customer rating?
- Do restaurants with online ordering enabled perform differently (by rating/votes) than those without?
- Which locations have the highest restaurant density and average cost?

## Dataset Information
- **Source:** Zomato Bangalore Restaurants dataset (Kaggle)
- **Size:** ~50,000+ rows
- **Key fields:** name, location, cuisines, rate, votes, approx_cost(for two people), online_order, book_table, rest_type, listed_in(type/city)

> Note: the raw CSV is not included in this repo due to size/licensing. Download it from Kaggle and place it in a local `Data/` folder before running.

## Tools & Technologies Used
- Python (pandas, sqlite3)
- SQL (SQLite) — including recursive CTEs and window functions
- Jupyter Notebook

## Data Cleaning Steps
1. Loaded raw CSV into a SQLite table (`zomato_raw`)
2. Removed exact duplicate rows (`SELECT DISTINCT`)
3. Trimmed whitespace on text fields (address, name, location, cuisines, etc.)
4. Standardized `online_order` / `book_table` to uppercase Yes/No
5. Cast `rate` to numeric by stripping the `/5` suffix
6. Cast `approx_cost(for two people)` to numeric, removing thousands separators
7. Handled missing `approx_cost` values
8. Exported the cleaned table to `zomato_clean.csv`

## Exploratory Data Analysis
Query-driven exploration covering cuisine frequency, location-wise restaurant counts, rating distribution by cost tier, and top restaurants by votes/rating.

## SQL Analysis
Highlights of the SQL techniques used:
- **Recursive CTE** to split comma-separated `cuisines` values into individual rows for accurate frequency counts
- **Window functions** (`ROW_NUMBER() OVER (PARTITION BY ...)`) to find the top-rated/most-voted restaurant per name, segmented by online-ordering status
- **Conditional aggregation** (`CASE`) to bucket restaurants into Budget/Mid-Range/Premium/Luxury cost tiers and compare average ratings across them

## Key Insights
- North Indian, Chinese, and South Indian are the three most common cuisines in the dataset
- [Add 2–3 more insights here in plain language, e.g., "Restaurants in X location have the highest average cost" or "Online-order-enabled restaurants tend to have higher vote counts but similar average ratings"]

## Business Recommendations
- [Add 2–3 sentences translating the insights above into an actual recommendation, e.g., "New restaurants targeting budget-conscious customers should prioritize X cuisine given its high frequency and consistent ratings."]

]

## Future Improvements
- Add matplotlib/seaborn/plotly visualizations for each key query
- Add descriptive statistics and missing-value analysis as a proper EDA stage
- Build an interactive dashboard (Power BI, Tableau, or Streamlit)
- Use relative file paths and bundle a sample of the dataset for reproducibility

## Author
Yash Ghadling — [add LinkedIn/GitHub profile links]
