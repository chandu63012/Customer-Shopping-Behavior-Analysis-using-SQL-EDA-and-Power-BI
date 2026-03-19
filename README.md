# 🛍️ Customer Shopping Behavior Analysis

## 📌 Project Overview

This project analyzes customer shopping behavior using transactional data from **3,900 purchases** across multiple product categories.

The main goal is to extract meaningful insights about:

* Customer spending patterns
* Product preferences
* Customer segmentation
* Subscription behavior

These insights help businesses make **data-driven decisions**.

---

## 📊 Dataset Summary

* **Total Records:** 3,900
* **Total Columns:** 18

### 🔑 Key Features:

* **Customer Details:** Age, Gender, Location, Subscription Status

* **Purchase Information:** Item Purchased, Category, Purchase Amount, Season, Size, Color

* **Behavioral Data:**

  * Discount Applied
  * Promo Code Used
  * Previous Purchases
  * Frequency of Purchases
  * Review Rating
  * Shipping Type

* **Missing Values:**

  * 37 missing values in `Review Rating`

---

## 🐍 Exploratory Data Analysis (Python)

### ✔️ Steps Performed:

* **Data Loading**

  ```python
  import pandas as pd
  df = pd.read_csv("data.csv")
  ```

* **Initial Exploration**

  * `df.info()`
  * `df.describe()`

* **Handling Missing Data**

  * Filled missing `Review Rating` values using **median per category**

* **Column Standardization**

  * Converted column names to **snake_case**

* **Feature Engineering**

  * Created `age_group` column
  * Created `purchase_frequency_days`

* **Data Cleaning**

  * Removed redundant column `promo_code_used`

* **Database Integration**

  * Connected to **PostgreSQL**
  * Loaded cleaned data into database

---

## 🗄️ SQL Analysis (Business Insights)

Performed analysis using SQL to answer key business questions:

1. **Revenue by Gender**
2. **High-Spending Discount Users**
3. **Top 5 Products by Rating**
4. **Shipping Type Comparison**
5. **Subscribers vs Non-Subscribers**
6. **Discount-Dependent Products**
7. **Customer Segmentation**

   * New
   * Returning
   * Loyal
8. **Top 3 Products per Category**
9. **Repeat Buyers & Subscription Trends**
10. **Revenue by Age Group**

---

## 📈 Power BI Dashboard

Created an interactive dashboard to visualize:

* Sales trends
* Customer segments
* Product performance
* Revenue distribution

### 📊 Key Visuals:

* Revenue by category
* Customer segmentation charts
* Subscription analysis
* Shipping insights

---

## 💡 Business Recommendations

* ✅ **Boost Subscriptions**

  * Offer exclusive benefits for subscribers

* 🎯 **Customer Loyalty Programs**

  * Reward repeat buyers

* 💰 **Optimize Discount Strategy**

  * Balance sales growth and profit margins

* ⭐ **Product Positioning**

  * Promote top-rated products

* 📣 **Targeted Marketing**

  * Focus on high-value age groups
  * Target express shipping users

---

## 🛠️ Tech Stack

* **Python** (Pandas, NumPy)
* **SQL (PostgreSQL)**
* **Power BI**
* **Jupyter Notebook**

---

## 🚀 How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/your-username/customer-shopping-analysis.git
```

2. Install dependencies:

```bash
pip install pandas numpy psycopg2
```

3. Run the Python script:

```bash
python analysis.py
```

4. Connect to PostgreSQL and execute SQL queries

5. Open Power BI dashboard file

---

## 📌 Conclusion

This project demonstrates how **data analysis + visualization** can uncover valuable business insights and improve decision-making.

