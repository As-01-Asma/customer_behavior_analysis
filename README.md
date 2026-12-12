# 🛍️ Customer Shopping Behavior Analysis
### *📊 Data-Driven Insights into Consumer Purchasing Patterns*

---

## ⚡ Repository Quick Access

### 📄 1. Project Documentation

| Resource | File |
|---|---|
| 📋 Business Problem | [Business Problem Document](<Business Problem Document.pdf>) |
| 📑 Project Documentation | [Customer Shopping Behavior Analysis PDF](<Customer-Shopping-Behavior-Analysis .pdf>) |

### 📊 2. Power BI Dashboard

| Resource | File |
|---|---|
| 🖼️ Dashboard Preview | [View Dashboard Image](customer_behaviour_dashboard.png) |
| 📊 Interactive Dashboard | [Power BI PBIX File](<Customer_Behavior_Dash Board.pbix>) |

### 🐍 3. Python & SQL Analysis

| Resource | File |
|---|---|
| 🐍 Python Analysis | [Jupyter Notebook](Customer_Shopping_Behavior_Analysis.ipynb) |
| 🗄️ SQL Business Analysis | [SQL Queries](customer_behavior_queries.sql) |

### 📁 4. Dataset & Data Validation

| Resource | File |
|---|---|
| 📄 Customer Dataset | [CSV Dataset](customer_shopping_behavior.csv) |
| 📊 Excel Dataset | [Excel Dataset](customer_shopping_behavior.xls) |
| 🔍 SQL Validation Queries | [Data Validation SQL](customer_data_validation_queries.sql) |
| 📑 Validation Report | [Validation Report PDF](Customer_Shopping_Behavior_Validation_Report.pdf) |

### 🏗️ 5. Technical Documentation & Project Visuals

| Resource | File |
|---|---|
| 🏗️ Project Architecture | [Architecture Diagram](project_architecture.png) |
| 🧩 Data Model | [Model View](model_view.png) |

### 📌 6. Repository Documentation

| Resource | File |
|---|---|
| 📖 Project README | [README.md](README.md) |

---

## 📑 Table of Contents

- 🛍️ [Project Overview](#project-overview)
- 📋 [Business Problem Statement](#business-problem-statement)
- 🐍 [Python Analysis](#python-analysis)
- 🔍 [Data Validation](#data-validation)
- 🖼️ [Project Images](#project-images)
- 🏗️ [Project Architecture](#project-architecture)
- 📊 [Power BI Dashboard](#power-bi-dashboard)
- 🗄️ [SQL Analysis](#sql-analysis)
- 📁 [Dataset Description](#dataset-description)
- 🧩 [Model View](#model-view)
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

**🛠️ Technologies:** Python, SQL (PostgreSQL), and Power BI.

---

## 📋 Business Problem Statement

The project focuses on understanding customer purchasing behavior and identifying factors that influence retail sales and customer engagement.

### 🎯 Business Questions

- 🛍️ What are the major customer purchasing patterns?
- 💸 How does discount usage relate to customer spending?
- 🏷️ Which products and categories perform best?
- ⭐ How do customers rate different products?
- 📦 How does subscription status relate to purchasing behavior?
- 🔄 Which customer groups show higher repeat-purchase rates?
- 👥 Which demographic groups contribute more revenue?
- 🚚 How do shipping preferences relate to customer spending?

**🎯 Objective:** Convert transactional data into actionable insights that support better business decisions.

---

## 🐍 Python Analysis

**📓 Notebook:** [Customer_Shopping_Behavior_Analysis.ipynb](Customer_Shopping_Behavior_Analysis.ipynb)

Python was used for data cleaning, transformation, and exploratory data analysis.

### 🔧 Key Activities

- 🔍 Data inspection and understanding
- 🧹 Handling missing values
- 🔄 Checking duplicate records
- 🛠️ Data cleaning and transformation
- 👥 Creating useful customer categories
- 📊 Exploratory data analysis
- 📁 Preparing data for SQL analysis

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

## 🖼️ Project Images

The project architecture, data model, and dashboard visuals are displayed in their respective sections below.

---

## 🏗️ Project Architecture

The following architecture illustrates the analytical workflow, from raw customer data to business insights and recommendations.

![🏗️ Project Architecture](project_architecture.png)

### 🔄 Project Workflow Architecture

```text
📁 Raw CSV Data
       ↓
🐍 Python (Data Cleaning & EDA)
       ↓
🗄️ PostgreSQL (Business Queries & Segmentation)
       ↓
📊 Power BI (Dashboard & Visualization)
       ↓
💡 Business Insights & Recommendations
