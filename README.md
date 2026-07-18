# 🛍️ Customer Shopping Behavior Analysis

A data analytics project exploring customer shopping behavior using transactional data from **3,900 purchases** across multiple product categories. The project uncovers insights into spending patterns, customer segmentation, product preferences, and subscription behavior to guide strategic business decisions.

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Dataset Summary](#-dataset-summary)
- [Tech Stack](#-tech-stack)
- [Project Workflow](#-project-workflow)
- [Key Business Questions Answered](#-key-business-questions-answered)
- [Key Insights](#-key-insights)
- [Repository Structure](#-repository-structure)
- [Getting Started](#-getting-started)
- [Dashboard](#-dashboard)
- [Business Recommendations](#-business-recommendations)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 🎯 Project Overview

This project analyzes customer shopping behavior using transactional data from 3,900 purchases across various product categories. The goal is to uncover insights into spending patterns, customer segments, product preferences, and subscription behavior to guide strategic business decisions.

The workflow spans the full analytics stack:

1. **Python** for data cleaning, feature engineering, and exploratory analysis
2. **PostgreSQL** for structured business-question queries
3. **Power BI** for an interactive, decision-ready dashboard

---

## 📊 Dataset Summary

| Attribute | Detail |
|---|---|
| **Rows** | 3,900 |
| **Columns** | 18 |
| **Missing Data** | 37 values in `Review Rating` |

**Key feature groups:**

- **Customer Demographics:** Age, Gender, Location, Subscription Status
- **Purchase Details:** Item Purchased, Category, Purchase Amount, Season, Size, Color
- **Shopping Behavior:** Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type

> **Note:** The raw dataset is not included in this repository due to size/licensing considerations. See [Getting Started](#-getting-started) for how to source or plug in your own copy.

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| Data Cleaning & EDA | Python, pandas |
| Database & Queries | PostgreSQL, SQL |
| Visualization | Power BI |
| Version Control | Git & GitHub |

---

## 🔄 Project Workflow

### 1. Data Preparation & Cleaning (Python)

- **Data Loading** — Imported the dataset using `pandas`
- **Initial Exploration** — Used `df.info()` and `.describe()` to check structure and summary statistics
- **Missing Data Handling** — Imputed missing `Review Rating` values using the median rating of each product category
- **Column Standardization** — Renamed columns to `snake_case` for readability and documentation
- **Feature Engineering** — Created `age_group` (binned ages) and `purchase_frequency_days` columns
- **Data Consistency Check** — Verified redundancy between `discount_applied` and `promo_code_used`; dropped `promo_code_used`
- **Database Integration** — Connected the Python script to PostgreSQL and loaded the cleaned DataFrame for SQL analysis

### 2. Structured Analysis (SQL / PostgreSQL)

Ten targeted queries answered key business questions (see below).

### 3. Visualization (Power BI)

An interactive dashboard consolidates KPIs and breakdowns for stakeholders to explore.

---

## ❓ Key Business Questions Answered

| # | Question | Query Focus |
|---|---|---|
| 1 | Revenue by Gender | Total revenue: male vs. female customers |
| 2 | High-Spending Discount Users | Customers using discounts who still spend above average |
| 3 | Top 5 Products by Rating | Highest average review ratings |
| 4 | Shipping Type Comparison | Avg. purchase amount: Standard vs. Express |
| 5 | Subscribers vs. Non-Subscribers | Customer count, avg. spend, total revenue by subscription status |
| 6 | Discount-Dependent Products | Products with the highest % of discounted purchases |
| 7 | Customer Segmentation | New / Returning / Loyal customer classification |
| 8 | Top 3 Products per Category | Best-selling items within each product category |
| 9 | Repeat Buyers & Subscriptions | Do frequent buyers (>5 purchases) subscribe more often? |
| 10 | Revenue by Age Group | Total revenue contribution per age group |

---

## 💡 Key Insights

- **Revenue by Gender:** Male customers generated **$157,890** in revenue vs. **$75,191** from female customers — roughly 2.1x higher.
- **High-Spending Discount Users:** **839 customers** used a discount and still spent above the average purchase amount, indicating a high-value, promotion-responsive segment.
- **Top-Rated Products:** Gloves (3.86), Sandals (3.84), and Boots (3.82) lead in average customer rating.
- **Shipping Type:** Express shipping customers spend only marginally more (**$60.48**) than Standard shipping customers (**$58.46**) — shipping speed has little impact on basket size.
- **Subscribers vs. Non-Subscribers:** Non-subscribers (2,847 customers) generate far more total revenue ($170,436) than subscribers (1,053 customers, $62,645) — driven by volume, not spend per customer ($59.87 vs. $59.49).
- **Discount-Dependent Products:** Hats (50%), Sneakers (49.7%), and Coats (49.1%) show the highest reliance on discounts.
- **Customer Segmentation:** The customer base is overwhelmingly **Loyal** (3,116), with far fewer Returning (701) and New (83) customers.
- **Repeat Buyers & Subscriptions:** Among repeat buyers (>5 purchases), 2,518 are **not** subscribed vs. 958 who are — repeat purchasing doesn't strongly predict subscription.
- **Revenue by Age Group:** Revenue is well-balanced across age groups ($55.8K–$62.1K), with Young Adults contributing slightly more than Seniors.

---

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- PostgreSQL 13+
- Power BI Desktop (for viewing/editing the dashboard)

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/customer-shopping-behavior-analysis.git
   cd customer-shopping-behavior-analysis
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Add the dataset**
   Place your `shopping_behavior.csv` file in the `data/` folder.

4. **Run the cleaning & EDA notebook**
   ```bash
   jupyter notebook notebooks/data_cleaning_eda.ipynb
   ```

5. **Load into PostgreSQL**
   Update the connection credentials in the notebook, then run the database integration cell to push the cleaned DataFrame into PostgreSQL.

6. **Run SQL queries**
   Execute the queries in `sql/business_queries.sql` against your PostgreSQL instance.

7. **Open the dashboard**
   Launch `dashboard/customer_behavior_dashboard.pbix` in Power BI Desktop and refresh the data source.

---

## 📈 Dashboard

The Power BI dashboard provides an interactive view of:

- Number of customers, average purchase amount, and average review rating (KPI cards)
- Subscription status split
- Revenue by category
- Revenue and sales by age group
- Filters for subscription status, gender, category, and shipping type

---

## ✅ Business Recommendations

- **Boost Subscriptions** — Promote exclusive benefits to grow the subscriber base beyond its current ~27% share.
- **Customer Loyalty Programs** — Reward repeat buyers to move them from the Returning segment into the Loyal segment.
- **Review Discount Policy** — Balance promotional sales boosts with margin control on discount-dependent products.
- **Product Positioning** — Highlight top-rated and best-selling products in marketing campaigns.
- **Targeted Marketing** — Focus efforts on high-revenue age groups and express-shipping users.

---

## 🔮 Future Improvements

- Incorporate time-series/seasonal trend analysis
- Build a predictive model for subscription likelihood
- Add cohort analysis for customer retention over time
- Automate the PostgreSQL refresh pipeline with a scheduler (e.g., Airflow)

---

## 👤 Author

**[Prathamesh Sahastrabuddhe]**
📧 prathameshsahastrabuddhe2003@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/prathamesh-sahastrabuddhe2003/)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
