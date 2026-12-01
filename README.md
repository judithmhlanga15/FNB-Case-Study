# FNB-Case-Study

## Project Overview

This project focuses on analysing sales performance for an FNB case study using historical daily sales data. The objective was to transform raw data into meaningful business insights by examining sales, cost of sales, quantity sold, pricing, and profitability.

The analysis aimed to identify sales trends, evaluate product performance, understand profitability, and assess price sensitivity during selected periods.

## Project Objectives

- Analyse daily and overall sales performance.
- Calculate daily selling prices and average unit selling prices.
- Evaluate gross profit and gross profit margins.
- Compare sales revenue against cost of sales.
- Investigate price elasticity of demand (PED) across three selected periods.
- Develop dashboards to communicate findings and support business decision-making.

## Tools & Technologies

- **Databricks SQL** – Data preparation, transformation, and analysis.
- **SQL** – Data cleaning, calculations, aggregations, and querying.
- **Microsoft Power BI** – Data visualisation and dashboard development.
- **Microsoft Excel** – Data analysis and reporting.
- **Miro** – Project planning and dashboard layout design.

## Dataset Description

The original dataset contains daily trading information with the following fields:

| Column | Description |
|---|---|
| Date | Daily transaction date |
| Sales | Total daily sales value |
| Cost of Sales | Total daily cost of sales |
| Quantity Sold | Total units sold per day |

Additional calculated fields were created during data preparation to support the analysis, including:

- Sales date breakdowns (year, month, quarter, and day).
- Daily sales price per unit.
- Daily cost per unit.
- Average unit selling price.
- Daily gross profit.
- Daily gross profit percentage.
- Daily gross profit per unit.

## Key Metrics Analysed

1. **Daily Sales Price per Unit** – Sales divided by quantity sold.
2. **Average Unit Selling Price** – Overall sales divided by total quantity sold.
3. **Daily Gross Profit** – Sales less cost of sales.
4. **Daily Gross Profit Percentage** – Gross profit expressed as a percentage of sales.
5. **Daily Gross Profit per Unit** – Gross profit divided by quantity sold.
6. **Price Elasticity of Demand (PED)** – Used to examine the relationship between price changes and quantity demanded during selected periods.

## Key Findings

The analysis produced the following overall results:

| Metric | Result |
|---|---:|
| Total Sales | R186.91 million |
| Total Cost of Sales | R194.03 million |
| Total Gross Loss | R7.12 million |
| Average Selling Price per Unit | R35.40 |
| Average Cost per Unit | R36.75 |
| Gross Profit Margin | -3.81% |

The findings indicate that the total cost of sales exceeded total sales revenue, resulting in an overall gross loss.

The difference between the average selling price and average cost per unit also highlights a potential pricing and cost-management concern.

### Price Elasticity of Demand

Three selected periods were analysed:

| Selected Period | PED |
|---|---:|
| 26 August – 8 September 2014 | -8.32 |
| 25 August – 7 September 2015 | -11.49 |
| 25 April – 8 May 2016 | -7.24 |

The negative PED values indicate an inverse relationship between price and quantity demanded. The selected periods were used for analysis and should not be treated as confirmed promotional periods without supporting promotional records.

## Dashboard Development

A Databricks dashboard was developed to present the analysis through visualisations and key performance indicators.

The dashboard focuses on:

- Overall sales performance.
- Sales versus cost of sales.
- Sales and pricing trends.
- Profitability analysis.
- Monthly and yearly performance.
- Quantity sold and sales trends.

Additional dashboard development and visual reporting were explored using Power BI and Excel.

## Business Recommendations

Based on the findings, the following areas deserve further investigation:

- Review pricing strategies to improve the selling price relative to unit cost.
- Investigate the factors contributing to the overall gross loss.
- Monitor cost of sales and gross profit trends regularly.
- Use demand sensitivity analysis when evaluating future pricing changes.
- Improve reporting through interactive dashboards and performance indicators.

## Skills Demonstrated

- SQL querying and data analysis.
- Data cleaning and transformation.
- Calculated fields and KPI development.
- Data aggregation and trend analysis.
- Gross profit and pricing analysis.
- Price Elasticity of Demand calculations.
- Dashboard design and data visualisation.
- Business insight generation and recommendations.

## Project Conclusion

This project provided practical experience in working with sales data, performing SQL-based analysis, developing business metrics, and communicating findings through dashboards.

It demonstrates how data analysis can support business decisions by identifying profitability challenges, evaluating pricing performance, and highlighting opportunities for improvement.

Judith Mhlanga

**Project Type:** Data Analytics Case Study  
**Industry:** Sales and Retail Analytics  
**Tools:** Databricks SQL, SQL, Power BI, Excel, Miro
