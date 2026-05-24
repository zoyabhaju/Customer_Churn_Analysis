# Customer Churn Analysis

## Overview

This project focuses on analyzing customer churn using MySQL and Power BI.
The goal of the project is to build a complete ETL pipeline, clean and transform customer data, perform SQL-based analysis, and create an interactive dashboard to generate meaningful business insights.

The project helps identify customer churn patterns, revenue impact, and key factors influencing churn.

---

# Dataset

The dataset contains telecom customer information including:

* Customer demographics
* Payment methods
* Contract details
* Internet services
* Monthly charges
* Customer status (Stayed, Joined, Churned)
* Churn categories and reasons

The dataset was initially provided in CSV format and later imported into MySQL for processing.

---

# Tools & Technologies Used

* **MySQL Workbench** – Database management and ETL process
* **SQL** – Data cleaning and analysis
* **Power BI** – Dashboard creation and visualization
* **Power Query** – Data transformation
* **Gamma AI** – PowerPoint presentation creation
* **CSV Dataset** – Source data

---

# Project Steps

## 1. Dataset Loading

* Imported the CSV dataset into MySQL Workbench
* Created staging and production tables

## 2. ETL Process

* Extracted raw customer data
* Transformed data using SQL and Power Query
* Loaded cleaned data into Power BI

## 3. Data Cleaning

* Checked null values
* Replaced missing values using SQL functions
* Created transformed tables for reporting
* Removed duplicates in power query
  
## 4. SQL Analysis

Performed SQL queries to analyze:

* Gender distribution
* Contract-wise customer count
* Churn distribution
* Revenue contribution
* State-wise churn analysis
* Internet type analysis

## 5. Power BI Dashboard

Created an interactive dashboard containing:

* KPI Cards
* Churn Rate Analysis
* Demographic Analysis
* Geographic Analysis
* Service Usage Analysis
* Interactive Filters & Tooltips

## 6. Report & Presentation

* Prepared a detailed project report
* Created a PowerPoint presentation using Gamma AI

---

# Dashboard

The Power BI dashboard provides insights into:

* Total Customers
* Total Churn
* Churn Rate
* New Joiners
* Customer demographics
* Contract and payment behavior
* Service-level churn trends

The dashboard is fully interactive and supports business decision-making through visual analytics.

<img width="900" height="510" alt="image" src="https://github.com/user-attachments/assets/f58eb144-93a4-4f64-85d6-5d8ac4104ef7" />


---

# Results & Insights

Key findings from the project:

* Month-to-month contract customers showed higher churn rates
* Fiber optic users had higher churn percentages
* Customers with lower tenure were more likely to churn
* Churn significantly impacted overall revenue
* Certain states contributed more to customer churn

These insights can help businesses improve customer retention strategies and marketing campaigns.

---

# How to Run the Project

## Step 1: Import Dataset

* Open MySQL Workbench
* Create a new database
* Import the CSV dataset using Table Data Import Wizard

## Step 2: Run SQL Queries

* Execute SQL scripts for:

  * Data cleaning
  * Null handling
  * Data analysis

## Step 3: Connect Power BI

* Connect MySQL database to Power BI using ODBC/MySQL connector
* Load transformed tables into Power BI

## Step 4: Build Dashboard

* Create visualizations
* Use of DAX functions to create KPIs,measures and calculated columns
* Add KPIs, charts, slicers, and filters

---

# Conclusion

This project demonstrates the practical implementation of ETL, SQL, Power BI, and business analytics concepts in a real-world customer churn analysis use case. It highlights how data-driven insights can help organizations improve customer retention and business performance.

