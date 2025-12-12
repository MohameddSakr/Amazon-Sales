# Amazon Sales Dashboard - Power BI Project

## Project Overview
This is my first Power BI project: a complete analytical dashboard for Amazon sales (based on the AdventureWorks dataset).  
The goal was to transform raw sales data into actionable insights to understand performance, compare years, and identify top products, customers, and regions.  
This project helped me learn Power BI from scratch, including **data cleaning, modeling, DAX, and dashboard design**.

## Key Features
- Year-over-Year comparison of Sales, Orders, Customers, and Profit
- Sales analysis by Country, Region, and Currency
- Identify the Best Month, Best Product, and Best Customer
- Interactive map of sales by region
- Performance tracking against goals

## Key Insights
- **Total Sales:** $29.31M (up 126.2% YoY)  
- **Total Orders:** 27K (up 115.2%)  
- **Customers:** 18.5K  
- **Total Profit:** $626K (193.68% above target)  
- **Top Countries:** USA, Australia, UK  
- **Best Month:** December ($3.21M)  
- **Best Product:** Mountain-200 Black, 46 ($1.37M)  
- **Best Customer:** Jordan Turner ($15,999)

## Project Steps
- **Data Cleaning**
  - Handled nulls
  - Removed duplicates
  - Converted unusual date formats
- **Data Modeling**
  - Created Star Schema
  - Linked `FactInternetSales` with main dimension tables (`DimCustomer`, `DimProduct`, `DimDate`, `DimCurrency`, `DimSalesTerritory`)
- **DAX Measures**
  - Created Calendar Table
  - Calculated Year-over-Year growth
  - Total Sales/Profit, Best Month/Product/Customer
  - Goal percentages
- **Visualization**
  - Designed 4 dashboard pages: Overview, Region, Analysis, Sales

## What I Learned
- Building a strong and efficient data model
- Power of DAX for complex business questions
- Importance of data cleaning before analysis
- Designing a dashboard that is visually appealing and easy to read

> It was challenging at first, but the result exceeded my expectations! 😊
