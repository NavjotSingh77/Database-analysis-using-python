# Restaurant Inspection & Ratings Analysis

A Python + SQLite data analysis project that combines restaurant inspection records with restaurant ratings and pricing data to explore food-safety performance across cuisines and restaurants.

## Project Overview

This project demonstrates an end-to-end data analysis workflow:

1. **Collect** restaurant inspection data from an HTML table hosted online.
2. **Clean and transform** the raw inspection dataset with Pandas.
3. **Load** the cleaned data into a local SQLite database.
4. **Query and analyze** the data with SQL through Python.
5. **Join** inspection records with restaurant rating/price information.
6. **Visualize** inspection-score patterns using Matplotlib and Seaborn.

The main analysis is implemented in [`analysis_DB.ipynb`](analysis_DB.ipynb), with the SQLite database stored in [`restaurant_data.db`](restaurant_data.db).

## Dataset

### Restaurant Inspections

The notebook downloads an inspection table from:

`https://dlai-lc-dag.s3.us-east-2.amazonaws.com/restaurant_inspections.html`

The downloaded table contains **26 columns** covering restaurant identity, location, cuisine, inspection dates, violations, scores, grades, and geographic information.

Examples of fields used in the analysis include:

* Restaurant name (DBA)
* Borough
* Street and ZIP code
* Cuisine description
* Inspection date
* Violation information
* Critical flag
* Inspection score
* Inspection grade
* Latitude / Longitude
* Community Board / Council District
* Census Tract
* NTA

### Ratings Data

The SQLite database also contains a **`ratings`** table used to enrich inspection records with restaurant-level information such as:

* Restaurant name
* Address
* Price level
* Rating
* Total reviews
* ZIP code
* Place ID
* Restaurant types

## Data Preparation

The notebook performs several cleaning and standardization steps before loading the data into SQLite:

* Removes special characters from restaurant names.
* Converts inspection and grade dates to Pandas datetime values.
* Splits inspection-type text around `/`.
* Standardizes street suffixes such as `AVENUE → AVE`, `STREET → ST`, `ROAD → RD`, and similar forms.
* Replaces spaces in column names with underscores.
* Checks the resulting data types before database insertion.

The cleaned inspection dataset is written into SQLite as the **`inspections`** table.

## Database Workflow

The project uses Python's built-in `sqlite3` library to create a connection to the local database and load the cleaned inspection data.

The notebook writes **50,102 inspection rows** into the `inspections` table.

Example:

```python
connection = sqlite3.connect("restaurant_data.db")

inspections_clean.to_sql(
    "inspections",
    connection,
    if_exists="replace",
    index=False
)
```

## SQL Analysis

The notebook uses SQL through Pandas to answer analytical questions from the database.

### 1. Inspection Performance by Cuisine

The project groups restaurants by cuisine and calculates:

* Total number of inspections
* Average inspection score

```sql
SELECT
    CUISINE_DESCRIPTION,
    COUNT(INSPECTION_DATE) AS total_inspections,
    AVG(SCORE) AS avg_score
FROM inspections
GROUP BY CUISINE_DESCRIPTION
ORDER BY avg_score ASC;
```

This output is then visualized to compare average inspection scores across cuisine categories.

### 2. Cuisine-Based Inspection Grade Visualization

Average cuisine scores are transformed into a simple grade classification:

* **A:** score < 14
* **B:** score between 14 and 27
* **C:** score > 27

The notebook visualizes the first 15 cuisine categories using a horizontal bar chart and a grade legend.

> Note: these A/B/C bands are the custom thresholds implemented in this notebook for visualization and should not be interpreted as an official inspection grading rule.

### 3. Inspection Scores vs. Restaurant Price Level

The project joins the `inspections` and `ratings` tables using restaurant name and ZIP code:

```sql
SELECT DISTINCT
    inspections.DBA,
    inspections.SCORE,
    inspections.INSPECTION_DATE,
    ratings.price_level,
    ratings.rating
FROM inspections
JOIN ratings
    ON inspections.DBA = ratings.name
   AND inspections.ZIPCODE = ratings.zip_code
WHERE ratings.price_level IS NOT NULL
ORDER BY inspections.SCORE DESC;
```

This creates a combined dataset containing inspection scores alongside restaurant price levels and user ratings.

A Seaborn box plot is then used to visualize the distribution of inspection scores by price level.

### 4. Inspection Pass-Rate Analysis

The notebook also calculates a pass-rate style metric using the condition:

`SCORE <= 13`

and summarizes:

* Number of inspections
* Pass rate
* Average inspection score

The current notebook output contains **48,060 inspections** with non-null scores for this analysis, with a calculated pass-rate value of approximately **35.21%**.

> Important: the notebook's inspection-type transformation causes the grouped result to appear under a `None` inspection type in the current output. This is worth reviewing if the analysis is extended.

## Visualizations

The notebook includes visual analysis for:

* **Average Health Inspection Scores by Cuisine Type**
* **Health Inspection Scores by Price Level**
* Cuisine-level A/B/C score categorization

These plots make it easier to identify differences in inspection-score distributions and compare restaurant characteristics with inspection outcomes.

## Tech Stack

| Category             | Tools                           |
| -------------------- | ------------------------------- |
| Language             | Python                          |
| Data Manipulation    | Pandas                          |
| Database             | SQLite                          |
| SQL Analysis         | SQL + `pandas.read_sql_query()` |
| Visualization        | Matplotlib, Seaborn             |
| Data Ingestion       | `pandas.read_html()`            |
| Notebook             | Jupyter Notebook                |
| Database Integration | `sqlite3`                       |

## Repository Structure

```text
Database-analysis-using-python/
│
├── analysis_DB.ipynb      # Data cleaning, SQL analysis and visualization
├── restaurant_data.db     # SQLite database
└── README.md              # Project documentation
```

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/NavjotSingh77/Database-analysis-using-python.git
cd Database-analysis-using-python
```

### 2. Install dependencies

```bash
pip install pandas matplotlib seaborn requests python-dotenv jupyter
```

### 3. Start Jupyter

```bash
jupyter notebook
```

Open `analysis_DB.ipynb` and execute the notebook cells in order.

## Notes

The notebook currently contains a machine-specific SQLite path in one cell:

```python
sqlite3.connect("E:/github/Database-analysis-using-python/restaurant_data.db")
```

For portability, replace it with a repository-relative path such as:

```python
sqlite3.connect("restaurant_data.db")
```

This allows the notebook to run correctly after cloning the repository on another machine.

## What This Project Demonstrates

This project is a practical example of:

* Extracting tabular data from the web
* Cleaning and standardizing real-world data
* Loading structured data into a relational database
* Writing SQL aggregation and join queries
* Combining SQL and Python workflows
* Performing exploratory data analysis
* Creating business-friendly visualizations
* Working with multiple data sources

## Future Improvements

Possible next steps include:

* Fixing the inspection-type parsing so meaningful inspection categories are preserved.
* Adding data-quality checks for missing values and duplicate restaurant records.
* Separating raw, cleaned, and analytical database tables.
* Adding more SQL questions around boroughs, violations, grades, and cuisine.
* Building a small dashboard with Plotly, Streamlit, or Power BI.
* Adding automated data refresh and analysis scripts.

## Author

**Navjot Singh**

⭐ If you find this project useful, consider starring the repository.
