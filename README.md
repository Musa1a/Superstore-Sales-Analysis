Superstore-Sales-Analysis
Superstore Sales Analysis
A beginner-level data analysis project using Python (Pandas, Matplotlib, Seaborn) on the popular Kaggle Superstore dataset. The project explores sales trends, regional performance, category profitability, and the impact of discounts on profit.

 Project Structure
superstore-sales-analysis/
│
├── Superstore_Analysis.ipynb   # Main Google Colab notebook
├── dataset/
│   └── superstore.csv          # Raw dataset (from Kaggle)
├── charts/
│   ├── sales_by_region.png
│   ├── profit_by_category.png
│   ├── monthly_trend.png
│   ├── subcategory_profit.png
│   └── discount_vs_profit.png
└── README.md

 Objectives
To analyze retail sales data and uncover actionable business insights around:

Which regions and categories generate the most revenue and profit
Monthly sales trends and seasonality
Which sub-categories are loss-making
How discounting strategy affects profitability


 Dataset

Source: Kaggle — Sample Superstore Dataset
Rows: ~9,994 orders
Key Columns: Order Date, Region, Category, Sub-Category, Sales, Profit, Discount, Quantity


 Tools & Libraries
Tool Purpose Python 3Core programming language Pandas Data cleaning & analysis Matplotlib Data visualization Seaborn Statistical charts Google Colab Cloud notebook environment Excel Initial data exploration

 Analysis Steps

Data Loading — Imported CSV into Pandas Data Frame
Data Cleaning — Handled nulls, fixed date types, removed duplicates
EDA — Grouped and aggregated data by Region, Category, Sub-Category, Month
Visualization — Created 5 charts to communicate findings visually
Insights — Summarized key business findings from the data

 Key Insights

West region generates the highest total sales, while South lags behind all other regions.
Technology is the most profitable category despite not having the highest sales volume.
Furniture has the lowest profit margin — high discounting is the main cause.
Tables and Bookcases are the top loss-making sub-categories (negative total profit).
Sales peak in Q4 (November–December), showing clear holiday seasonality.
Orders with discounts above 30% have negative average profit — heavy discounting destroys margins.


 How to Run

Open Google Colab
Upload Superstore_Analysis.ipynb
Upload superstore.csv when prompted
Run all cells top to bottom (Runtime → Run all)


 What I Learned

How to clean and prepare real-world messy datasets using Pandas
How to use groupby, sort_values, and aggregation functions for EDA
How to create professional charts using Matplotlib and Seaborn
How to derive business insights from raw transactional data
How discounting strategy directly impacts profitability


 About
Author: Musadiq Rashid
LinkedIn: www.linkedin.com/in/musadiq-rashid-616727271
Tools: Python · Pandas · Matplotlib · Seaborn · Google Colab
