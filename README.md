Superstore Sales Analytics Dashboard | Power BI

Project Overview

The Superstore Sales Analytics Dashboard is an interactive Business Intelligence project developed using Microsoft Power BI. It analyzes sales, profitability, product performance, and regional performance using the Superstore dataset.

The project transforms raw transactional data into meaningful business insights through data cleaning, data modeling, DAX calculations, and interactive visualizations. It helps identify sales trends, profitable product categories, regional performance, and opportunities for business improvement.

Project Objectives

* Analyze overall sales and profitability.
* Monitor key business performance indicators (KPIs).
* Identify high-performing product categories and sub-categories.
* Evaluate regional and state-level sales performance.
* Analyze the relationship between discounts and profitability.
* Compare sales performance over time.
* Provide interactive reporting for data-driven decision-making.

Tools & Technologies

* Microsoft Power BI Desktop – Dashboard development and data visualization.
* Power Query – Data cleaning, transformation, and preparation.
* DAX (Data Analysis Expressions) – KPI calculations and analytical measures.
* CSV Dataset – Source data for sales analysis.

Dashboard Pages

1. Sales Overview

Provides an overview of business performance through KPI cards and visualizations.

* Total Sales
* Total Profit
* Total Orders
* Profit Margin
* Monthly Sales Trend
* Sales by Category
* Sales by Region

2. Regional Analysis

Analyzes sales and profitability across geographical regions.

* Sales by State using map visualization
* Sales by Region
* Profit by Region
* Top 10 States by Sales
* Interactive Region filtering

3. State Details – Drill-through Analysis

Provides detailed analysis of an individual state through Power BI drill-through functionality.

* State-level Sales
* State-level Profit
* State-level Orders
* State-level Profit Margin
* Sales by Category
* Profit by Category

4. Product & Profit Analysis

Evaluates product performance and profitability.

* Sales by Sub-Category
* Profit by Sub-Category
* Profit by Discount Category
* Category filtering
* Year filtering
* Sub-Category filtering

Key Performance Indicators (KPIs)

* Total Sales – Overall revenue generated.
* Total Profit – Total profit earned.
* Total Orders – Number of unique orders.
* Total Quantity – Total quantity of products sold.
* Profit Margin % – Profit as a percentage of sales.
* Average Discount – Average discount applied.
* Previous Year Sales – Sales from the previous year.
* Sales Growth % – Year-over-year sales growth.

Data Preparation & Modeling

The dataset was prepared using Power Query and Power BI.

Key data preparation steps:

* Data type validation and correction.
* Date field preparation.
* Sales and Profit data validation.
* Creation of calculated columns.
* Creation of a Date dimension table.
* Establishment of relationships between the Date table and sales data.
* Creation of calculated measures using DAX.

DAX Measures

Total Sales =
SUM(Fact_Superstore[Sales])
Total Profit =
SUM(Fact_Superstore[Profit])
Total Orders =
DISTINCTCOUNT(Fact_Superstore[Order ID])
Total Quantity =
SUM(Fact_Superstore[Quantity])
Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)
Average Discount =
AVERAGE(Fact_Superstore[Discount])
Previous Year Sales =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(Dim_Date[Date])
)
Sales Growth % =
DIVIDE(
    [Total Sales] - [Previous Year Sales],
    [Previous Year Sales],
    0
)

Key Business Insights

* Category Performance: Technology generates the highest sales among the product categories.
* Product Profitability: Copiers are the highest-profit sub-category.
* Profitability Challenge: Tables show the lowest profit performance and may require pricing, discount, or cost optimization.
* Discount Impact: Products sold without discounts generate the highest total profit, highlighting the importance of effective discount management.

Interactive Features

* Interactive slicers for Category, Year, Region, and Sub-Category.
* Page navigation across dashboard pages.
* Drill-through functionality for state-level analysis.
* Dynamic KPI cards and charts.
* Interactive filtering across report visuals.

Business Value

This dashboard supports business decision-making by helping users:

* Monitor sales and profitability.
* Identify high-performing products.
* Evaluate regional business performance.
* Understand discount impact.
* Identify areas for improvement.
* Make data-driven business decisions.

Project Files

File	Description
Power BI Dashboard (.pbix)	Interactive dashboard and data model
Dashboard Report (.pdf)	Static report export for viewing
Dataset (.csv)	Source dataset used for analysis

Power BI Project: Download the PBIX file from Google Drive

Conclusion

The Superstore Sales Analytics Dashboard demonstrates practical skills in data analysis, Power Query transformation, DAX measure development, data modeling, KPI reporting, interactive dashboard design, and business insight generation using Microsoft Power BI.

This project showcases the application of Business Intelligence techniques to transform raw sales data into actionable insights.

⸻

Developed as part of a Data Analytics project
Author:sayooj E
