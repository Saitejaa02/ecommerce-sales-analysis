# E-Commerce Sales Dashboard

In this project I analyzed sales data of Olist, a Brazilian e-commerce company, using SQL Server and Power BI.

![Dashboard](dashboard.png)

## Dataset
Brazilian E-Commerce Public Dataset by Olist, downloaded from Kaggle. I used 5 tables: orders, order items, products, customers and category translation.

## Tools
SQL Server (SSMS), Power BI

## What I did
- Loaded the CSV files into a SQL Server database
- Checked row counts, duplicate orders and blank values
- Answered 6 business questions with SQL
- Built a one page dashboard in Power BI

## Key Findings
- Total revenue is about R$ 13.59 million from 98,666 orders.
- Sales grew through 2017. Data for 2016 and the last months of 2018 is incomplete.
- health_beauty, watches_gifts and bed_bath_table earn the most.
- SP state has the highest revenue, followed by RJ and MG.
- 6,535 orders were delivered after the estimated date.
- 2,997 customers ordered more than once.

## Files
- `sales_analysis.sql`: SQL queries
- `sales_dashboard.pbix`: Power BI dashboard
- `dashboard.png`: dashboard screenshot
