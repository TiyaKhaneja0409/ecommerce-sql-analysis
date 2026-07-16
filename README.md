# E-Commerce SQL Analysis

A SQL-based analysis of a real-world Brazilian e-commerce dataset (Olist), exploring sales performance, regional trends, and customer satisfaction across ~99,000 orders and 7+ relational tables.

## Overview
Loaded multiple relational CSV files into a SQLite database and used SQL joins and aggregations to answer real business questions around revenue, regional performance, and customer satisfaction.

## Key Insights
- **Average Order Value:** R$137.75 across ~99,000 orders
- **Customer Satisfaction:** Strong overall average review score of 4.09/5 across 99,224 reviews
- **Top Revenue Category:** Beauty & Health (~R$1.26M), followed closely by Watches & Gifts despite fewer items sold — indicating a higher price point per item
- **Lowest-Rated Category:** Office Furniture, with the lowest average review score (3.49) among categories with 100+ reviews — a potential red flag for product/service quality in that segment
- **Regional Performance:** Identified top-performing states by both order volume and total revenue

## Tools & Methods
- **Python (Pandas):** Loaded and structured CSV data into a relational SQLite database
- **SQL (SQLite):** Multi-table joins, GROUP BY aggregations, HAVING filters, and subqueries to answer business questions

## Files
- `sql_analysis.ipynb` — Full SQL analysis notebook with queries and outputs
