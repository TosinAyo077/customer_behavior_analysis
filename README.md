# Customer Shopping Behavior Analysis

A full end-to-end data analytics project analyzing retail customer transactions to uncover spending patterns, customer segments, and product trends — using Python, MySQL, Power BI, and more.

---

## Overview

This project walks through the complete data analytics workflow: from raw data ingestion and cleaning in Python, to structured SQL analysis, to an interactive Power BI dashboard and a polished presentation. The goal is to help a retail business make data-driven decisions around subscriptions, discounts, product positioning, and customer loyalty.

---

## Dataset

| Property | Details |
|----------|---------|
| **Rows** | 3,900 customer transactions |
| **Columns** | 18 features (+ 2 engineered) |
| **Source** | Customer Shopping Behavior Dataset (CSV) |

**Key features include:**
- Customer demographics: Age, Gender, Location
- Purchase details: Item, Category, Purchase Amount, Season
- Behavior: Subscription Status, Discount Applied, Shipping Type, Frequency of Purchases, Review Rating

---

## Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Python (pandas)** | Data loading, EDA, cleaning, feature engineering |
| **SQLAlchemy + PyMySQL** | Connecting Python to MySQL and loading data |
| **MySQL** | Structured queries and business analysis |
| **Power BI** | Interactive dashboard and data visualization |
| **Jupyter Notebook** | Development environment for Python workflow |
| **Gamma** | Presentation creation |

---

## Project Steps

### Step 1 — Exploratory Data Analysis (EDA)
- Loaded the raw CSV using `pandas`
- Inspected structure with `df.info()` and summary statistics with `df.describe()`
- Identified **37 missing values** in the `Review Rating` column

### Step 2 — Data Cleaning
- Imputed missing `Review Rating` values using the **median rating per product category** (group-wise imputation)
- Renamed all columns to **snake_case** for consistency and readability
- Verified that `discount_applied` and `promo_code_used` were 100% identical and dropped the redundant column

### Step 3 — Feature Engineering
- Created `age_group` column by bucketing customers into: *Young Adult, Adult, Middle Age, Senior* using quartile-based binning (`pd.qcut`)
- Created `purchase_frequency_days` by mapping categorical frequency labels (e.g. *"Fortnightly"*, *"Quarterly"*) to numeric day values

### Step 4 — Loading to MySQL
- Connected to a local MySQL database using **SQLAlchemy** and **PyMySQL**
- Loaded the cleaned DataFrame into the `customer_behavior` schema using `df.to_sql()`
- Database credentials are managed via environment variables (see [How to Run](#how-to-run))

### Step 5 — SQL Analysis
Ten business questions were answered using structured SQL queries:

| # | Question |
|---|---------|
| 1 | Total revenue by gender |
| 2 | High-spending customers who still spent above average despite using a discount |
| 3 | Top 5 products by average review rating |
| 4 | Average purchase amount: Standard vs. Express shipping |
| 5 | Subscribers vs. non-subscribers — average spend and total revenue |
| 6 | Top 5 discount-dependent products (highest discount usage rate) |
| 7 | Customer segmentation — New / Returning / Loyal (using CTE) |
| 8 | Top 3 most purchased products per category (using `ROW_NUMBER` window function) |
| 9 | Frequent buyers (more than 5 purchases) and their likelihood to subscribe |
| 10 | Total revenue contribution by age group |

### Step 6 — Power BI Dashboard
Built an interactive dashboard to visualize key findings, with filters for category, season, gender, and subscription status.

### Step 7 — Report & Presentation
- A detailed analysis report was written summarizing findings and business recommendations
- A presentation was built using **Gamma** to communicate insights in a clean, visual format

---

## Dashboard

> The Power BI dashboard (`customer_behavior.pbix`) includes interactive visuals covering revenue breakdowns, customer segments, product performance, and discount analysis.

To view the dashboard, open `customer_behavior.pbix` in **Power BI Desktop**.

---

## Key Results & Recommendations

- **Boost Subscriptions** — Subscribers show higher average spend; promoting exclusive subscriber benefits could increase sign-ups
- **Customer Loyalty Programs** — Reward repeat buyers to move them from the "Returning" to "Loyal" segment
- **Review Discount Policy** — Certain products are heavily discount-dependent; balancing discounts with margin control is critical
- **Product Positioning** — Highlight top-rated and best-selling items in marketing campaigns
- **Targeted Marketing** — Focus efforts on high-revenue age groups and customers who prefer express shipping

---

## Repository Structure

```
├── customer_shopping_behavior_cleaned.ipynb  # EDA, cleaning & DB upload
├── customer_behavior.sql                     # SQL analysis queries
├── customer_behavior.pbix                    # Power BI dashboard
├── .env.example                              # Environment variable template
└── README.md
```

---

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/your-username/customer-shopping-behavior.git
cd customer-shopping-behavior
```

### 2. Install Python dependencies
```bash
pip install pandas sqlalchemy pymysql
```

### 3. Set up environment variables
Create a `.env` file in the root directory based on the provided `.env.example`:
```
DB_USERNAME=your_username
DB_PASSWORD=your_password
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=customer_behavior
```

Then update the notebook connection cell to read from environment variables:
```python
import os
from sqlalchemy import create_engine

engine = create_engine(
    f"mysql+pymysql://{os.getenv('DB_USERNAME')}:{os.getenv('DB_PASSWORD')}"
    f"@{os.getenv('DB_HOST')}:{os.getenv('DB_PORT')}/{os.getenv('DB_NAME')}"
)
```

### 4. Run the notebook
Open and run `customer_shopping_behavior_cleaned.ipynb` in Jupyter Notebook or VS Code.

### 5. Run SQL queries
Open `customer_behavior.sql` in MySQL Workbench or any MySQL client connected to your local database.

### 6. View the dashboard
Open `customer_behavior.pbix` in Power BI Desktop.

---

## Author

**Adebayo O. Olusipe**  
https://www.linkedin.com/in/adebayo-olusipe-7a9084346/ 
