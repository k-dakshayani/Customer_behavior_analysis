🛒 Customer Shopping Behavior End-to-End Data Analysis
An end-to-end data analytics project that analyzes customer shopping behavior, uncovering actionable purchasing patterns, demographics, and product performance metrics using Python, MySQL, and Power BI.

🚀 Project Overview
Understanding customer purchasing habits is vital for modern retail and e-commerce optimization. This project takes a raw dataset and processes it through a complete modern data stack:

Data Cleaning & Preprocessing: Handled missing values, standardized formats, and engineered features using Python (Pandas).

Database Management & Storage: Loaded cleaned data into a relational database using MySQL for structured querying.

Exploratory Data Analysis (EDA): Discovered underlying customer segments and trends.

Interactive Dashboarding: Built dynamic, executive-ready visualizations in Power BI.

🛠️ Technologies Used
Languages & Libraries: Python, Pandas, Jupyter Notebook

Database: MySQL

Visualization: Power BI Desktop

Version Control: Git & GitHub

📂 Repository Structure
Plaintext
├── customer_shopping_behavior.csv        # Raw dataset containing customer transactions
├── customer_shopping_behavior.ipynb      # Jupyter Notebook for data cleaning and EDA
├── create_database_customer_behavior.sql # MySQL script for schema setup and data loading
├── customer_behavior_dashboard.pbix      # Power BI interactive dashboard file
└── README.md                             # Project documentation
📊 Project Workflow
1. Data Processing & Analysis (Python)
Imported and inspected raw transaction data using Pandas.

Handled data anomalies, missing values, and type conversions.

Performed initial feature engineering to prepare data for SQL ingestion.

2. Database Setup & Querying (MySQL)
Designed a relational schema optimized for retail analytics.

Executed SQL queries to extract key metrics, such as high-value customer segments, top-performing categories, and seasonal purchasing trends.

3. Business Intelligence (Power BI)
Connected Power BI to the processed data source.

Designed a multi-page interactive dashboard tracking core KPIs:

Customer Demographics: Age distribution, gender breakdown, and geographic trends.

Spending Patterns: Average Order Value (AOV), lifetime value, and payment method preferences.

Product Performance: Best-selling categories, seasonal spikes, and stock turnover indicators.

💡 Key Insights
Demographic Trends: Identified primary buyer segments driving the highest revenue share.

Category Dominance: Highlighted top-performing product categories and underperforming items requiring targeted promotional strategies.

Repeat Purchasing: Uncovered behavioral patterns among returning customers versus one-time buyers.

📈 Business Recommendations
Targeted Marketing: Focus promotional campaigns on high-value demographic cohorts identified in the Power BI dashboard.

Inventory Optimization: Allocate stock adjustments dynamically based on category performance trends.

Retention Strategies: Implement personalized loyalty initiatives for repeat shoppers to increase Customer Lifetime Value (CLV).

🏁 Conclusion
This project successfully demonstrates a full-stack data analytics workflow. By combining the data manipulation power of Python, the robust storage and querying of MySQL, and the impactful visual storytelling of Power BI, raw transactional data is translated into actionable business intelligence.
