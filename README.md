# 🛍️ Customer Shopping Behavior Analysis
### *📊 Data-Driven Insights into Consumer Purchasing Patterns*

---

## ⚡ Repository Quick Access

### 📌 1. Repository Documentation

| Resource | File |
|---|---|
| 📖 Project README | [README.md](README.md) |

### 📋 2. Business Problem

| Resource | File |
|---|---|
| 📋 Business Problem Document | [Business Problem Document](<Business Problem Document.pdf>) |

### 🏗️ 3. Project Architecture & Data Model

| Resource | File |
|---|---|
| 🏗️ Project Architecture | [Architecture Diagram](Project_Architecture.jpeg) |
| 🧩 Data Model | [Model View](model_view.png) |

### 📁 4. Dataset

| Resource | File |
|---|---|
| 📄 Original Customer Dataset | [CSV Dataset](customer_shopping_behavior.csv) |
| 📊 Excel Dataset | [Excel Dataset](customer_shopping_behavior.xls) |
| 🧹 Cleaned Customer Dataset | [Cleaned CSV Dataset](Cleaned_Customer_Shopping_Behavior.Csv) |

### 🐍 5. Python & SQL Analysis

| Resource | File |
|---|---|
| 🐍 Python Data Cleaning | [Jupyter Notebook](Customer_Data_Cleaning_Using_Pandas.ipynb) |
| 🗄️ SQL Business Analysis | [SQL Queries](customer_behavior_queries.sql) |

### 📊 6. Power BI Dashboard

| Resource | File |
|---|---|
| 🖼️ Dashboard Preview | [View Dashboard Image](customer_behaviour_dashboard.png) |
| 📊 Interactive Dashboard | [Power BI PBIX File](<Customer_Behavior_Dash Board.pbix>) |

### 📄 7. Project Presentation

| Resource | File |
|---|---|
| 📑 Project Presentation | [Customer Shopping Behavior Analysis PDF](<Customer-Shopping-Behavior-Analysis .pdf>) |

### 🔍 8. Project Validation Report

| Resource | File |
|---|---|
| 📑 Validation Report | [Customer Shopping Behavior Validation Report](Customer_Shopping_Behavior_Validation_Report.pdf) |
| 🗄️ SQL Validation Queries | [Data Validation SQL](customer_data_validation_queries.sql) |

---

## 📑 Table of Contents

- 🛍️ [Project Overview](#project-overview)
- 📋 [Business Problem Statement](#business-problem-statement)
- 🏗️ [Project Architecture](#project-architecture)
- 📁 [Dataset Description](#dataset-description)
- 🧩 [Model View](#model-view)
- 🐍 [Python Analysis](#python-analysis)
- 🗄️ [SQL Analysis](#sql-analysis)
- 📊 [Power BI Dashboard](#power-bi-dashboard)
- 📄 [Project Presentation](#project-presentation)
- 🔍 [Data Validation](#data-validation)
- 🔎 [Key Analysis Areas](#key-analysis-areas)
- 🛠️ [Tools & Technologies](#tools--technologies)
- 🔄 [Project Workflow](#project-workflow)
- ▶️ [How to Run](#how-to-run)
- 💼 [Business Value](#business-value)
- 💡 [Business Recommendations](#business-recommendations)
- 🗄️ [SQL Insights](#sql-insights)
- ✅ [Conclusion](#conclusion)

---

## 🛍️ Project Overview

This project analyzes **customer shopping behavior** using transactional retail data to understand purchasing patterns and customer preferences.

The analysis focuses on buying trends, repeat purchases, discount usage, demographic segmentation, and customer preferences to support data-driven business decisions.

The project examines customer spending, subscription behavior, product performance, and repeat-purchase patterns to identify opportunities for improving customer engagement and business performance.

### 📊 Key Business Metrics

- 📊 **Total Customer Records:** 3,900
- 🗂️ **Total Dataset Columns:** 18
- 💵 **Average Order Value:** $59.76
- ⭐ **Average Customer Rating:** 3.75/5
- 👥 **Non-Subscriber Customers:** 73%
- 📦 **Subscriber Customers:** 27%

**🛠️ Technologies:** Python, Pandas, SQL, pgAdmin, and Power BI.

---

## 📋 Business Problem Statement

Retail businesses collect large amounts of customer transaction data, but understanding customer purchasing behavior and identifying meaningful patterns can be challenging.

This project analyzes customer shopping data to understand how customers make purchasing decisions, how discounts relate to spending, which products and categories perform well, and how customer demographics and subscription status influence purchasing behavior.

### 🎯 Business Questions

- 🛍️ What are the major customer purchasing patterns?
- 💸 How does discount usage relate to customer spending?
- 🏷️ Which products and categories perform best?
- ⭐ How do customers rate different products?
- 📦 How does subscription status relate to purchasing behavior?
- 🔄 Which customer groups show higher repeat-purchase rates?
- 👥 Which demographic groups contribute more revenue?
- 🚚 How do shipping preferences relate to customer spending?

**🎯 Objective:** Transform raw customer transaction data into meaningful insights and actionable recommendations that support better business decisions.

---

## 🏗️ Project Architecture

The project follows a structured data analytics workflow, starting with raw customer data and progressing through data cleaning, SQL analysis, and Power BI visualization to generate business insights.

![🏗️ Project Architecture](Project_Architecture.jpeg)

### 🔄 Project Architecture Flow

```text
📁 Raw CSV Data
       ↓
🐍 Python (Data Cleaning & EDA)
       ↓
📄 Cleaned Customer Dataset (CSV)
       ↓
🗄️ pgAdmin (SQL Business Queries & Segmentation)
       ↓
📊 Power BI (Dashboard & Visualization)
       ↓
💡 Business Insights & Recommendations
```

---

## 📁 Dataset Description

**📂 Dataset Files:**

- 📄 [Original Customer Shopping Behavior CSV](customer_shopping_behavior.csv)
- 📊 [Customer Shopping Behavior Excel](customer_shopping_behavior.xls)
- 🧹 [Cleaned Customer Shopping Behavior CSV](Cleaned_Customer_Shopping_Behavior.Csv)

### 📊 Dataset Overview

- **Total Records:** 3,900
- **Total Columns:** 18

The original dataset is used as the input for Python data cleaning. After cleaning and transformation, the prepared dataset is exported as a separate CSV file.

**Cleaned Dataset:** `Cleaned_Customer_Shopping_Behavior.Csv`

This cleaned dataset is used as the reference dataset for SQL business analysis.

### 📝 Key Attributes

- 👤 Customer demographics (Age, Gender, Location, Subscription Status)
- 🛒 Purchase details (Item Purchased, Category, Purchase Amount, Season, Size, Color)
- 💸 Discount indicators
- ⭐ Customer ratings and reviews
- 🔄 Purchase frequency
- 🚚 Shipping preferences

---

## 🧩 Model View

The project uses a single main table named **`public customer`** for the customer shopping behavior analysis.

![🧩 Model View](model_view.png)

### 🗂️ Fields in `public customer`

- **customer_id** – Unique customer identifier
- **Age Category Clean** – Cleaned age classification
- **age_group** – Grouped age segments
- **gender** – Customer gender
- **category** – Product category
- **item_purchased** – Purchased item
- **Color** – Product color
- **discount_applied** – Indicates whether a discount was used
- **Frequency of Purchases** – Purchase frequency indicator

---

## 🐍 Python Analysis

**📓 Notebook:** [Customer_Data_Cleaning_Using_Pandas.ipynb](Customer_Data_Cleaning_Using_Pandas.ipynb)

Python and Pandas are used to inspect, clean, and transform the original customer shopping dataset before SQL analysis.

### 🔧 Key Activities

- 🔍 Data inspection and understanding
- 🧹 Identifying and handling missing values
- 🔄 Checking duplicate records
- 🛠️ Renaming columns into a consistent format
- 📊 Cleaning and transforming customer data
- 👥 Creating useful customer age groups
- 🔢 Converting purchase frequency into estimated days
- 🔎 Comparing discount and promotional code information
- ✂️ Removing redundant columns
- 📁 Exporting the cleaned dataset as a CSV file

### 📄 Cleaned Dataset Output

`Cleaned_Customer_Shopping_Behavior.Csv`

The cleaned CSV file is used as the reference for SQL business analysis, ensuring that SQL queries are performed on the prepared dataset rather than the original raw data.

---

## 🗄️ SQL Analysis

**📂 SQL File:** [customer_behavior_queries.sql](customer_behavior_queries.sql)

SQL was used through pgAdmin to perform business analysis and identify customer and product trends.

The cleaned CSV dataset is imported into the database and used as the reference for writing and executing SQL queries.

### 🔎 Analysis Performed

- 💸 Discount usage analysis
- ⭐ Product rating analysis
- 🏆 Top-performing products
- 👥 Revenue by gender
- 📊 Revenue by age group
- 🚚 Shipping preference analysis
- 📦 Subscription analysis
- 🔄 Repeat-purchase analysis
- 👥 Customer segmentation

---

## 📊 Power BI Dashboard

**📂 Power BI File:** [Customer_Behavior_Dash Board.pbix](<Customer_Behavior_Dash Board.pbix>)

![📊 Customer Behaviour Dashboard](customer_behaviour_dashboard.png)

The Power BI dashboard presents customer shopping patterns through interactive visualizations and key performance indicators.

### 📌 Dashboard Highlights

- 📈 Key Performance Indicators (KPIs)
- 👥 Customer segmentation
- 💵 Revenue trends
- 💸 Discount effectiveness
- 🚚 Shipping distribution
- 🏷️ Product and category performance

---

## 📄 Project Presentation

**📑 Presentation:** [Customer Shopping Behavior Analysis PDF](<Customer-Shopping-Behavior-Analysis .pdf>)

The project presentation summarizes the business problem, analytical approach, major findings, and recommendations from the customer shopping behavior analysis.

---

## 🔍 Data Validation

Data accuracy and consistency were checked by comparing SQL query results with Power BI dashboard data.

### ✅ Validation Activities

- 🗄️ **SQL Record Count:** Used `COUNT(*)` to verify the total number of records in the SQL table.
- 📊 **Power BI Cross-Check:** Compared the SQL record count with the total displayed in the Power BI Matrix visual.
- 🔍 **Consistency Check:** Used this comparison to check that the data represented in Power BI was consistent with the SQL table.

### 📂 Validation Files

- 📑 [Customer Shopping Behavior Validation Report](Customer_Shopping_Behavior_Validation_Report.pdf)
- 🗄️ [Data Validation SQL Queries](customer_data_validation_queries.sql)

This validation step helped verify the data used for dashboard reporting and business analysis.

---

## 🔎 Key Analysis Areas

- 🛍️ Customer buying behavior
- 🔄 Repeat vs. one-time buyers
- 💸 Impact of discounts
- ⭐ Product rating analysis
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
- 👥 **Customer Segmentation:** Analyzed customers by purchase category, age group, and purchasing patterns.
- 🔄 **Repeat Purchases:** Subscribers showed a higher repeat-purchase rate than non-subscribers.

---

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| 🐍 Python | Data cleaning, transformation, and exploratory analysis |
| 🐼 Pandas | Data manipulation and analysis |
| 🗄️ SQL | Business queries and customer segmentation |
| 🔍 pgAdmin | SQL query execution and database management |
| 📊 Power BI | Data visualization and dashboard reporting |
| 📓 Jupyter Notebook | Python data cleaning environment |

---

## 🔄 Project Workflow

1. 📥 Collect and load the original customer shopping dataset.
2. 🔍 Inspect the dataset and understand its structure.
3. 🧹 Clean missing values and transform the data using Python and Pandas.
4. 👥 Create additional customer categories and useful features.
5. 📄 Export the cleaned dataset as `Cleaned_Customer_Shopping_Behavior.Csv`.
6. 🗄️ Import the cleaned CSV dataset into the database using pgAdmin.
7. 🔎 Perform SQL-based business analysis using the cleaned data.
8. 📊 Develop an interactive dashboard in Power BI.
9. 📄 Prepare the project presentation.
10. 🔍 Validate data consistency between SQL and Power BI.
11. 💡 Present business insights and recommendations.

---

## ▶️ How to Run

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
```

### 2. Install Required Python Libraries

```bash
pip install pandas
```

### 3. Run Python Data Cleaning

Open the Jupyter Notebook:

`Customer_Data_Cleaning_Using_Pandas.ipynb`

Run the notebook cells in order to inspect, clean, and transform the original customer shopping dataset.

The notebook generates the following cleaned dataset:

`Cleaned_Customer_Shopping_Behavior.Csv`

### 4. Import the Cleaned Dataset

Import `Cleaned_Customer_Shopping_Behavior.Csv` into your database using pgAdmin.

Use this cleaned dataset as the reference for SQL analysis.

### 5. Execute SQL Queries

Open and execute the following SQL files using pgAdmin:

- `customer_behavior_queries.sql`
- `customer_data_validation_queries.sql`

### 6. Open the Power BI Dashboard

Open:

`Customer_Behavior_Dash Board.pbix`

Refresh the data if required to view the dashboard.

---

## 💼 Business Value

- 🎯 Improves customer targeting
- 📈 Optimizes marketing strategies
- 💖 Supports customer retention
- 💵 Enables data-driven pricing decisions
- 🔎 Identifies high-revenue customer groups and purchasing patterns
- 📦 Highlights subscription opportunities and repeat-purchase behavior
- ✅ Emphasizes data reliability through SQL validation and Power BI cross-verification

---

## 💡 Business Recommendations

- 🎯 **Target High-Value Customers:** Focus on customer groups with higher revenue contribution, particularly Young Adults.
- 💸 **Use Strategic Discount Campaigns:** Review discount usage patterns to improve promotional strategies.
- 🔄 **Encourage Repeat Purchases:** Use loyalty initiatives to strengthen customer engagement.
- 🚚 **Optimize Logistics Strategy:** Review shipping preferences and customer spending patterns.
- 📊 **Leverage Analytics for Growth:** Use customer and product insights to support business decisions.

### 📌 Recommendations Based on Analysis

- 📦 **Boost Subscriptions:** Only 27% of customers are subscribers. Focus on subscription growth.
- 🧥 **Improve Outerwear:** Outerwear was the lowest-performing category in revenue and sales.
- 👕 **Product Positioning:** Promote Clothing, the strongest product category.
- 👥 **Targeted Marketing:** Focus on Young Adults, the highest-revenue age group.

---

## 🗄️ SQL Insights

1. 💸 **Discounts:** Discount users made high-value purchases.
2. 🧢 **Discount Usage:** Hats had the highest discount usage rate.
3. ⭐ **Product Ratings:** Gloves had the highest average rating.
4. 🏆 **Product Analysis:** Identified the top three products in each category.
5. 👥 **Revenue by Gender:** Male customers generated more revenue than female customers.
6. 📊 **Age Groups:** Young Adults had the highest revenue.
7. 🚚 **Shipping:** Express-shipping customers spent slightly more on average than standard-shipping customers.
8. 📦 **Subscriptions:** Non-subscribers generated more revenue than subscribers.
9. 🔄 **Repeat Purchases:** Subscribers had a higher repeat-purchase rate than non-subscribers (90.98% vs. 88.44%).
10. 🤝 **Customer Segments:** Most customers were in the Loyal group.

---

## ✅ Conclusion

This project demonstrates a customer behavior analysis workflow integrating **Python, Pandas, SQL, and Power BI** to transform raw transactional data into actionable business insights.

The analysis begins with cleaning and preparing the original dataset using Python and Pandas. The cleaned dataset is then used as the reference for SQL business analysis and validation. Finally, Power BI is used to visualize the findings and communicate meaningful business insights.

The analysis identified patterns in customer spending, discount usage, product ratings, revenue contribution, shipping preferences, subscription behavior, and repeat purchases.

An important part of the project was validating data consistency between SQL and Power BI, helping ensure that the dashboard was based on verified record counts.

Overall, the project demonstrates how data analytics can help businesses understand customer behavior and make informed, data-driven decisions.

---

### 👩‍💻 About This Project

**📌 Project Category:** Customer Behavior Analytics

**🎯 Focus Areas:** Python | Pandas | SQL | pgAdmin | Power BI | Data Cleaning | Customer Analytics | Business Insights
