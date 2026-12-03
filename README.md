
# 👥👥 🛍️🛒 👩‍💻
# Customer Shopping Behavior Analysis
### *Data-Driven Insights into Consumer Purchasing Patterns*

---

## 📑 Table of Contents
- 🛍️ [Project Overview](#project-overview)
- 🏗️ [Project Architecture](#project-architecture)
- 📂 [Dataset Description](#dataset-description)
- 🔎 [Key Analysis Areas](#key-analysis-areas)
- 🛠️ [Tools & Technologies](#tools--technologies)
- 📊 [Dashboard Concept](#dashboard-concept)
- 🧩 [Model View](#model-view)
- 🖼️ [Power BI Dashboard](#power-bi-dashboard)
- 🔄 [Project Workflow](#project-workflow)
- 🗂️ [Project Structure](#project-structure)
- ▶️ [How to Run](#how-to-run)
- 🔍 [Data Validation](#data-validation)
- 💼 [Business Value](#business-value)
- 📌 [Business Recommendations](#business-recommendations)
- 🗄️ [SQL Insights](#sql-insights)
- ✅ [Conclusion](#conclusion)

---

## Project Overview

This project analyzes **customer shopping behavior** using transactional retail data to understand purchasing patterns and customer preferences.

The analysis focuses on buying trends, repeat purchases, discount usage, demographic segmentation, and seasonal insights to support data-driven business decisions.

The project also examines customer spending, subscription behavior, product performance, and repeat-purchase patterns to identify opportunities for improving customer engagement and business performance.

### 📊 Key Business Metrics

- 📊 **Total Customer Records:** 3,900
- 💵 **Average Order Value:** $59.76
- ⭐ **Average Customer Rating:** 3.75/5
- 👥 **Non-Subscriber Customers:** 73%
- 🔄 **Subscriber Customers:** 27%

Technologies used: **Python (Jupyter Notebook), SQL (PostgreSQL), and Power BI**.

---

## Project Architecture

![Project Architecture](project_architecture.png)

```text
Raw CSV Data
      ↓
Python (Data Cleaning & EDA)
      ↓
PostgreSQL (Business Queries & Segmentation)
      ↓
Power BI (Dashboard & Visualization)
      ↓
Business Insights & Recommendations
```

---

## Dataset Description

- 📊 **Total Records:** 3,900
- 🗂️ **Total Columns:** 18

### Key Attributes

- 👤 Customer demographics (Age, Gender, Location, Subscription Status)
- 🛒 Purchase details (Item Purchased, Category, Purchase Amount, Season, Size, Color)
- 💸 Discount indicators
- ⭐ Customer ratings and reviews
- 🔁 Purchase frequency
- 🚚 Shipping preferences

---

## Key Analysis Areas

- 🛍️ Customer buying behavior
- 🔄 Repeat vs one-time buyers
- 💰 Impact of discounts
- ⭐ Rating influence on purchases
- 🌦️ Seasonal demand trends
- 📦 Subscription behavior
- 👥 Customer segmentation by age group and purchasing patterns
- 🚚 Shipping preference and spending analysis
- 🏷️ Product and category performance
- 💵 Revenue analysis by customer demographics

### 💡 Key Business Findings

- 💵 **Average Order Value:** $59.76
- ⭐ **Average Customer Rating:** 3.75/5
- 📦 **Subscription Distribution:** 73% non-subscribers and 27% subscribers.
- 👥 **Customer Segmentation:** Analyzed customers by purchase category, age group, and shipping preference.
- 🔄 **Repeat Purchases:** Subscribers showed a higher repeat-purchase rate than non-subscribers.

---

## Tools & Technologies

- 🐍 **Python** – Data cleaning, transformation, exploratory analysis
- 🗄️ **SQL (PostgreSQL)** – Business queries and segmentation
- 🔍 **SQL Data Validation** – Record-count verification and cross-checking with Power BI
- 📊 **Power BI** – Data visualization and dashboard reporting

---

## Dashboard Concept

The dashboard highlights:

- 📈 Key Performance Indicators (KPIs)
- 👥 Customer segmentation
- 💵 Revenue trends
- 💸 Discount effectiveness
- 🚚 Shipping distribution

---

## Model View

![Model View](model_view.png)

The model consists of a single main table named **`public customer`**.

### Fields in `public customer`

- **customer_id** – Unique customer identifier
- **Age Category Clean** – Cleaned age classification
- **age_group** – Grouped age segments
- **gender** – Customer gender
- **category** – Product category
- **item_purchased** – Purchased item
- **Color** – Product color
- **discount_applied** – Indicates if discount was used
- **Frequency of Purchases** – Purchase frequency indicator

---

## Power BI Dashboard

![Customer Behaviour Dashboard](customer_behaviour_dashboard.png)

The final dashboard visualizes customer trends, revenue insights, discount impact, and segmentation analysis.

---

## Project Workflow

1. 📥 Data collection
2. 🧹 Data cleaning using Python
3. 🔎 Exploratory data analysis
4. 🗄️ SQL-based business analysis and insights
5. 📊 Dashboard development in Power BI
6. 🔍 **Data Validation and Cross-Verification**
7. 💡 Business recommendations

---

## Project Structure

```text
Customer-Behaviour-Analysis/
├── Business Problem Document.pdf
├── customer_behavior_queries.sql
├── customer_shopping_behavior.csv
├── customer_shopping_behavior.xls
├── customer_data_validation_queries...
├── project_architecture.png
├── model_view.png
├── customer_behaviour_dashboard.png
└── README.md
```

---

## How to Run

1. Clone the repository
2. Install required Python libraries (`pandas`)
3. Run the available Jupyter notebook files
4. Execute SQL queries in PostgreSQL
5. Open the Power BI dashboard

---

## 🔍 Data Validation

**Data accuracy and consistency were checked by comparing SQL query results with Power BI dashboard data.**

- 🗄️ **SQL Record Count:** Used `COUNT(*)` to verify the total number of records in the SQL table.
- 📊 **Power BI Cross-Check:** Compared the SQL record count with the total displayed in the Power BI Matrix visual.
- ✅ **Consistency Check:** Used this comparison to check that the data represented in Power BI was consistent with the SQL table.

This validation step helped verify the accuracy of the data used for dashboard reporting and business analysis.

---

## Business Value

- 🤝 Improves customer targeting
- 📈 Optimizes marketing strategies
- 💖 Supports customer retention
- 💵 Enables data-driven pricing decisions
- 🔎 Identifies high-revenue customer groups and purchasing patterns
- 📦 Highlights subscription opportunities and repeat-purchase behavior
- ✅ Emphasizes data reliability through SQL validation and Power BI cross-verification

---

## 📌 Business Recommendations

- 🎯 **Target High-Value Customers** - Focus on customer groups with higher revenue contribution, particularly Young Adults.
- 💸 **Use Strategic Discount Campaigns** - Review discount usage patterns to improve promotional strategies.
- 🔄 **Encourage Repeat Purchases** - Use loyalty initiatives to strengthen customer engagement.
- 🚚 **Optimize Logistics Strategy** - Review shipping preferences and customer spending patterns.
- 📊 **Leverage Analytics for Growth** - Use customer and product insights to support business decisions.

### 💡 Recommendations Based on Analysis

- 📦 **Boost Subscriptions** - Only 27% of customers are subscribers. Focus on subscription growth.
- 🧥 **Improve Outerwear** - Outerwear was the lowest-performing category in revenue and sales.
- 👕 **Product Positioning** - Promote Clothing, the strongest product category.
- 👥 **Targeted Marketing** - Focus on Young Adults, the highest-revenue age group.

---

## 🗄️ SQL Insights

1. 💸 **Discounts** - Discount users made high-value purchases.
2. 🧢 **Discount Usage** - Hats had the highest discount usage rate.
3. ⭐ **Product Ratings** - Gloves had the highest average rating.
4. 🏆 **Product Analysis** - Identified the top three products in each category.
5. 👥 **Revenue by Gender** - Male customers generated more revenue than female customers.
6. 📊 **Age Groups** - Young Adults had the highest revenue.
7. 🚚 **Shipping** - Express-shipping customers spent slightly more on average than standard-shipping customers.
8. 📦 **Subscriptions** - Non-subscribers generated more revenue than subscribers.
9. 🔄 **Repeat Purchases** - Subscribers had a higher repeat-purchase rate than non-subscribers (90.98% vs. 88.44%).
10. 🤝 **Customer Segments** - Most customers were in the Loyal group.

---

## Conclusion

This project demonstrates a customer behavior analysis workflow integrating **Python, SQL, and Power BI** to transform raw transactional data into actionable business insights.

The analysis identified patterns in customer spending, discount usage, product ratings, revenue contribution, shipping preferences, subscription behavior, and repeat purchases.

**An important part of the project was validating data consistency between SQL and Power BI**, helping ensure that the dashboard was based on verified record counts.

Overall, the project demonstrates how data analytics can help businesses understand customer behavior and make informed, data-driven decisions.
