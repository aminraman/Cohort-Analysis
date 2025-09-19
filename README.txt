# 🛒 E-Commerce Cohort Analysis: Customer Retention

This project analyzes customer retention for an e-commerce company using **cohort analysis** in **Python**. It includes data cleaning, exploratory data analysis (EDA), cohort group creation, retention calculation, and visualization — all aimed at uncovering churn patterns and improving customer lifetime value.

---

## 📌 Objective

To assess **customer retention trends** by grouping users based on their first purchase month and tracking how many return in subsequent months. The insights can help optimize **onboarding**, **loyalty**, and **win-back** strategies.

---

## 📁 Dataset

The dataset contains historical transaction-level data with the following columns:

| Column        | Description                            |
|---------------|----------------------------------------|
| InvoiceNo     | Unique invoice number                  |
| InvoiceDate   | Date of purchase                       |
| CustomerID    | Unique identifier for each customer    |
| StockCode     | Product/item code                      |
| Description   | Product description                    |
| Quantity      | Number of items purchased              |
| UnitPrice     | Price per item                         |
| Country       | Customer’s country                     |

---

## 🛠️ Tools & Technologies

- **Python**
- **Pandas** – data cleaning and cohort creation  
- **Matplotlib & Seaborn** – data visualization  
- **Jupyter Notebook** – interactive analysis

---

## 📊 Project Workflow

### 1. Data Cleaning
- Removed rows with missing `CustomerID`
- Handled negative quantities (returns)
- Converted `InvoiceDate` to datetime

### 2. Exploratory Data Analysis (EDA)
- Checked for missing values and outliers
- Analyzed:
  - Orders over time
  - Top-selling products
  - Sales by country
  - Number of returns

### 3. Cohort Analysis
- Grouped customers by their **first purchase month** (`CohortMonth`)
- Tracked repeat purchases over subsequent months
- Calculated **CohortIndex** = months since first purchase

### 4. Retention Matrix
- Built a matrix showing the **percentage of retained customers**
- Each row = a cohort (first purchase month)
- Each column = months since first purchase

### 5. Visualization
- Heatmap of retention matrix using Seaborn
- Easy visual identification of drop-off trends

---

## 📈 Sample Output: Retention Heatmap

![cohort heatmap](retention_heatmap_example.png)  
*Example only — add your actual output image here*

---

## 🔍 Key Insights

- Retention drops significantly after the **first month** for most cohorts.
- Some cohorts retained users slightly better, possibly due to promotions or seasonality.
- Strong opportunity to improve onboarding and re-engagement in the first 2 months.

---

## ✅ Business Impact

- Quantified churn timing using data
- Suggested areas to focus retention strategies (e.g., first 30 days)
- Framework can be reused to monitor future cohorts

---

## 📁 File Structure

