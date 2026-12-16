# E-Commerce-Sales-Power-BI-Dashboard


## 1. Project Overview

The E-Commerce Sales Dashboard provides a comprehensive analysis of sales performance, customer behavior, product profitability, and business growth trends. The dashboard helps stakeholders identify revenue drivers, optimize product strategies, and improve customer retention through data-driven insights. The project uses Power Query, DAX measures, and interactive visualizations to generate business insights and deliver data-driven recommendations to enhance strategic decision-making and business performance. The dashboard incorporates interactive slicers enabling users to filter data, explore key metrics, and gain detailed insights from multiple perspectives. Through interactive dashboards and visual analysis helps businesses optimize marketing strategies, inventory management, and customer retention.


## 2. Project Objectives

Analyze e-commerce transactions to understand sales trends, customer purchasing behavior, product performance, and profitability, enabling better business decisions and sustainable revenue growth.


## 3. Tools & Technologies

- Power BI Desktop – Dashboard development and data visualization.
- DAX – Measures and KPI calculations.


## 4. Dataset Overview

The dataset contains customer, product, order, and sales transaction data designed for e-commerce analysis. It supports reporting on sales trends, customer behavior, product performance, profitability, and revenue growth using Power BI.

## Fact Tables
## Orders
- Order_ID
- Customer_ID
- Order_Date
- Payment_Method
- Order_Status

## Order_Details
- Order_Detail_ID
- Order_ID
- Product_ID
- Quantity
- Sales_Amount

## Dimension Tables
## Customers
- Customer_ID
- Customer_Name
- Gender
- Age
- City
- Country

## Products
- Product_ID
- Product_Name
- Category
- Sub_Category
- Price
- Cost

## Date Table
- Date
- Year
- Quarter
- Month
- Month Name

## Star Schema Data Model

A Star Schema is a data modeling technique used in Power BI and data warehouses that consists of a central Fact Table connected to multiple Dimension Tables. It simplifies reporting, improves query performance, and supports accurate business analysis.

The E-Commerce Sales Dashboard utilizes a star schema data model consisting of fact and dimension tables to enable efficient reporting and analysis. Transactional data is stored in the Orders and Order_Details fact tables, while Customers, Products, and Date tables provide descriptive business context. This structure supports sales, customer, product, and profitability analysis, improves report performance, and enables advanced DAX calculations such as revenue growth, profit margin, and time intelligence metrics.

<img width="803" height="416" alt="image" src="https://github.com/user-attachments/assets/9116644a-ada5-4bf0-9772-41dabb9cb532" />

## Relationship Configuration

The relationships connect customers, orders, products, and dates to create a star schema model, enabling comprehensive analysis of sales, customer behavior, product performance, and business trends.

<img width="993" height="160" alt="image" src="https://github.com/user-attachments/assets/32ac52d8-a212-46a4-93b5-4eb895de3eaa" />
