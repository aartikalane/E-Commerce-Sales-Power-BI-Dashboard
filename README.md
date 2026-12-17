# E-Commerce-Sales-Power-BI-Dashboard


## 1. Project Overview

The E-Commerce Sales Dashboard provides a comprehensive analysis of sales performance, customer behavior, product profitability, and business growth trends. The dashboard helps stakeholders identify revenue drivers, optimize product strategies, and improve customer retention through data-driven insights. The project uses Power Query, DAX measures, and interactive visualizations to generate business insights and deliver data-driven recommendations to enhance strategic decision-making and business performance. Through interactive dashboards and visual analysis helps businesses optimize marketing strategies, inventory management, and customer retention.


## 2. Project Objectives

Analyze e-commerce transactions to understand sales trends, customer purchasing behavior, product performance, and profitability, enabling better business decisions and sustainable revenue growth.


## 3. Tools & Technologies

- Power BI Desktop – Dashboard development and data visualization.
- DAX – Measures and KPI calculations.


## 4. Dataset Overview

The dataset contains customer, product, order, and sales transaction data designed for e-commerce analysis. It supports reporting on sales trends, customer behavior, product performance, profitability, and revenue growth using Power BI.

### Fact Tables
### Orders
- Order_ID
- Customer_ID
- Order_Date
- Payment_Method
- Order_Status

### Order_Details
- Order_Detail_ID
- Order_ID
- Product_ID
- Quantity
- Sales_Amount

### Dimension Tables
### Customers
- Customer_ID
- Customer_Name
- Gender
- Age
- City
- Country

### Products
- Product_ID
- Product_Name
- Category
- Sub_Category
- Price
- Cost

### Date Table
- Date
- Year
- Quarter
- Month
- Month Name

### Star Schema Data Model


A Star Schema is a data modeling technique used in Power BI and data warehouses that consists of a central Fact Table connected to multiple Dimension Tables. It simplifies reporting, improves query performance, and supports accurate business analysis.

The E-Commerce Sales Dashboard utilizes a star schema data model consisting of fact and dimension tables to enable efficient reporting and analysis. Transactional data is stored in the Orders and Order_Details fact tables, while Customers, Products, and Date tables provide descriptive business context. This structure supports sales, customer, product, and profitability analysis, improves report performance, and enables advanced DAX calculations such as revenue growth, profit margin, and time intelligence metrics.

<img width="803" height="416" alt="image" src="https://github.com/user-attachments/assets/9116644a-ada5-4bf0-9772-41dabb9cb532" />

### Relationship Configuration

The relationships connect customers, orders, products, and dates to create a star schema model, enabling comprehensive analysis of sales, customer behavior, product performance, and business trends.

<img width="993" height="160" alt="image" src="https://github.com/user-attachments/assets/32ac52d8-a212-46a4-93b5-4eb895de3eaa" />


## 5. Key Performance Indicators (KPIs)

The dashboard tracks the following key metrics:

- Total Revenue
- Total Orders
- Total Customers
- Total Profit
- Profit Margin %
- Average Order Value


## 6. DAX Measures

DAX was used to create key business calculations and performance indicators.

**Total Revenue**
```dax
Total Revenue = SUM(Order_Details[Sales_Amount])
```

**Total Quantity Sold**
```dax
Total Quantity Sold = SUM(Order_Details[Quantity])
```

**Total Cost**
```dax
Total Cost = SUMX(
    Order_Details,
    Order_Details[Quantity] * RELATED(Products[Cost])
)
```

**Total Profit**
```dax
Total Profit = [Total Revenue] - [Total Cost]
```

**Total Orders**
```dax
Total Orders = DISTINCTCOUNT(Orders[Order_ID])
```

**Total Customers**
```dax
Total Customers = DISTINCTCOUNT(Customers[Customer_ID])
```

**Profit Margin %**
```dax
Profit Margin % = DIVIDE([Total Profit],[Total Revenue],0)
```

**Revenue Growth %**
```dax
Revenue Growth % = 
VAR PrevMonth = 
  CALCULATE(
    [Total Revenue],
    DATEADD('Date Table'[Date], -1, MONTH)
    )
RETURN
DIVIDE(
    [Total Revenue]-PrevMonth,
    PrevMonth
)
```

**Sales Contribution %**
```dax
Sales Contribution % = 
DIVIDE(
    [Total Revenue],
    CALCULATE(
        [Total Revenue],
        ALL(Products)
    )
)
```

**Product Rank**
```dax
Product Rank = 
IF(
    ISINSCOPE(Products[Product_Name]),
    RANKX(
       ALLSELECTED(Products[Product_Name]),
       [Total Revenue],
    ,
    DESC,
    Dense
    )
)
```

**Average Order Value**
```dax
Average Order Value = DIVIDE([Total Revenue],[Total Orders],0)
```

## 7. **Dashboard Pages**

### Executive Summary

Provides a high-level overview to executives of overall performance, category contribution, geographic performance, and business growth trends on a single dashboard page.

<img width="975" height="558" alt="image" src="https://github.com/user-attachments/assets/019ea648-b009-46d7-9b0c-d2ea4f199c18" />

### Sales Analysis

This page provides a complete Sales Performance Analysis, helping stakeholders understand sales trends, category performance, product contribution, and customer payment behavior in a single view.

<img width="976" height="549" alt="image" src="https://github.com/user-attachments/assets/dfd3e772-f7cc-45cc-8726-98bfef586820" />

### Customer Analysis

The Customer Analysis page provides insights into customer demographics, geographic distribution, purchasing behavior, and revenue contribution. It helps identify high-value customers, key market regions, and customer segments that drive business growth and profitability.

<img width="979" height="561" alt="image" src="https://github.com/user-attachments/assets/074df3f4-ca57-4059-8ebd-94e580adcf4e" />

### Product Performance

The Product Performance page evaluates product and category success by analyzing revenue, profitability, sales contribution, and rankings. It helps identify top-performing products, profitable categories, and key revenue drivers to support inventory, pricing, and product strategy decisions.

<img width="978" height="557" alt="image" src="https://github.com/user-attachments/assets/689d4e41-d3b9-45f0-be28-a0d9bee22380" />

### Profitability Analysis

The Profitability Analysis page evaluates business performance by examining profit trends, category profitability, profit margins, and product-level returns. It helps identify the most profitable products and categories while highlighting opportunities to improve margins and overall financial performance.

<img width="976" height="551" alt="image" src="https://github.com/user-attachments/assets/fdc89399-72f7-4c9c-956b-1e57058abd05" />


## 8. Key Business Questions & Findings

### Executive Summary

•	How much revenue has the business generated?
  
   Business generated revenue of 149.25 M GBP.

•	Is revenue increasing over time?

   Revenue changes over time with peak sales during December, January, March and October. 

•	Which categories contribute most to revenue?

   Category Fashion contribute most to revenue of 37 M GBP.

•	How does revenue growth change month over month?

  Revenue growth fluctuated throughout the year when compared to the previous month, with significant increases during      peak sales periods and occasional declines in lower-demand months. 


### Sales Analysis

•	Which product categories contribute the highest sales?
  
   Category Fashion contribute most to r highest sales of 37 M GBP.

•	Which product generate the most revenue?

   Product 414 generate the most revenue of 0.74 M GBP.

•	Which payment methods are most commonly used?

   Payment method Apple Pay is most commonly used.


### Customer Analysis

•	Which product category contributes the largest share of total revenue?
  
   Product category Fashion contributes the largest share of total revenue of 37.16 M (24.9%).
   
•	Which age group has the most customers?

   Age group 45-54 has the most customers of 394. 

•	Who are the highest-value customers?

   James Brown are the highest-value customers of 2.7 M GBP.

•	What are the top 5 cities by total orders?

   Glasgow (2147), Manchester (2115), Newcastle (2108), Leeds (2054) and Sheffield (2052) are top 5 cities by total orders. 


### Product Performance

•	Which products are the best sellers?

   Product 395 is the best seller with total quantity sold of 420 and total profit 0.38 M GBP.
   
•	Which products generate the highest revenue?

   Product 414 generate the highest revenue of 0.74 M GBP.

•	Which categories have the strongest performance?

   Category Fashion have strongest performance with sales contribution of 24.90% and profit of 15 M GBP.


### Profitability Analysis

•	Which products are most profitable?

   Product 395 is most profitable with total profit of 0.38 M GBP.
   
•	Which categories provide the highest margins?

   Category Fashion provide the highest profit margin of 40.48%.

•	Which products generate high revenue but low profit?

   Product 414 of Fashion category generate high revenue but low profit with revenue of 0.74 M GBP and profit of 0.33 M GBP. 



## 9. Key Business Insights & Recommendation

Based on the analysis, the following business insights were identified:

### 1. Strong Overall Sales Performance

•	The business generated £149.25M in total revenue, demonstrating substantial sales activity.

•	Revenue fluctuated throughout the year, with peak sales occurring in December, January, March, and October.

•	Month-over-month revenue growth showed both positive and negative fluctuations, indicating variations in customer demand.

### 2. Fashion Dominates Sales and Profitability

•	Fashion was the highest-performing product category, generating £37.16M in revenue, contributing 24.9% of total revenue.

•	The category also generated approximately £15M in profit, with a reported profit margin of 40.48%.

•	This highlights Fashion as a key contributor to overall business performance.

### 3. Strong Performance Among Leading Products

•	Product 414 generated the highest revenue at £0.74M.

•	Product 395 was the best-selling product, with 420 units sold, and generated the highest profit of £0.38M.

•	These findings demonstrate that the products generating the highest revenue are not necessarily those generating the highest profit.

### 4. Customer Demographics and High-Value Customers

•	Customers aged 45–54 represented the largest age group, with 394 customers.

•	James Brown was identified as the highest-revenue customer name, associated with £2.7M in sales.

•	These findings highlight important customer groups for targeted marketing and retention strategies.

### 5. Geographic Sales Performance

•	Glasgow recorded the highest number of orders (2,147), followed by Manchester (2,115), Newcastle (2,108), Leeds (2,054), and Sheffield (2,052).

•	These five cities represent important markets with strong purchasing activity.

### 6. Customer Payment Preferences

•	Apple Pay was the most commonly used payment method.

•	This highlights the importance of providing convenient digital payment options to customers.

### 7. Revenue and Profitability Differences

•	Product 414 generated £0.74M in revenue and £0.33M in profit, demonstrating strong revenue and profit contributions.

•	Differences between product revenue and profitability highlight the importance of evaluating both financial measures when assessing product performance.


## Business Recommendations

### 1. Strengthen Sales During Low-Performing Months

•	Introduce seasonal promotions and targeted marketing campaigns during months experiencing declining revenue.

•	Analyze peak sales periods to identify successful sales patterns and improve future planning.

### 2. Prioritize High-Performing Product Categories

•	Maintain adequate inventory levels for Fashion products to support customer demand.

•	Invest in marketing initiatives for profitable categories while identifying growth opportunities in lower-performing categories.

### 3. Optimize Product Pricing and Profitability

•	Prioritize products such as Product 395 that demonstrate strong sales volume and profitability.

•	Review product-level costs, pricing, and margins to identify opportunities for improving overall profitability.

•	Evaluate high-revenue products alongside their profit contribution before making pricing or promotional decisions.

### 4. Improve Customer Targeting and Retention

•	Develop targeted marketing campaigns for the 45–54 age group, while exploring growth opportunities among other customer segments.

•	Introduce personalized offers and loyalty programmes to encourage repeat purchases.

•	Identify and retain high-value customers through customer relationship management strategies.

### 5. Expand Regional Sales Opportunities

•	Focus marketing and customer engagement strategies on Glasgow, Manchester, Newcastle, Leeds, and Sheffield.

•	Analyze cities with lower order volumes to identify potential opportunities for customer acquisition and sales growth.

### 6. Enhance Payment Convenience

•	Maintain a seamless Apple Pay checkout experience.

•	Continue supporting alternative payment methods to accommodate different customer preferences.

### 7. Improve Data-Driven Business Planning

•	Monitor monthly revenue growth, category profitability, customer purchasing patterns, and product performance.

•	Use historical sales trends to support demand forecasting, inventory planning, and marketing decisions.



## 10. Project Conclusion

The E-Commerce Sales Analysis reveals strong business performance, generating £149.25M in total revenue, with Fashion emerging as the leading category in both revenue and profitability.
Product 395 demonstrated outstanding sales volume and profit performance, while Product 414 contributed the highest product revenue. Customer and regional analyses identified important purchasing patterns and key markets for business growth.
By optimizing product profitability, strengthening customer retention, improving seasonal sales strategies, and targeting high-potential markets, the business can enhance operational efficiency and support sustainable revenue growth.
