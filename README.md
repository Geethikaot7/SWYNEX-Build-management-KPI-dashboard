# Task 03 – Build Management KPI Dashboard

## Project Overview
This project focuses on building an interactive management KPI dashboard using retail sales data. The objective is to monitor sales performance, profitability, returns, and regional trends through meaningful visualizations.

This is a simulated retail profitability project completed as part of the Data Analyst Internship.

## Objectives
- Build an interactive management KPI dashboard.
- Track key business performance indicators.
- Analyze monthly sales trends.
- Compare profitability across product categories and regions.
- Enable filtering by month and region.
- Validate dashboard KPIs against Task 02 results.

## Tools & Technologies
- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Microsoft Excel

## Dataset Description
The original dataset contains 525 records and 8 fields.

| Column | Description |
|---|---|
| order_id | Unique order identifier |
| date | Transaction date |
| region | Sales region |
| category | Product category |
| quantity | Units sold |
| unit_price | Selling price per unit |
| unit_cost | Cost per unit |
| returned | Return indicator |

## Data Preparation
- Imported the supplied retail sales CSV into Power BI.
- Reused the cleaned dataset prepared during the previous project task.
- Verified column names and data types using Power Query.
- Prepared the dataset for KPI calculations and visualization.

## Dashboard Features

### KPI Cards
1. Net Sales
2. Gross Profit
3. Margin %
4. Return Rate

### Visualizations
- Monthly Net Sales Trend – Line Chart
- Category-wise Gross Profit – Column Chart
- Category-wise Profit Margin – Column Chart
- Regional Sales Performance – Bar Chart

### Interactive Filters
- Region slicer
- Month slicer

### Additional Information
- Dashboard date range
- Currency formatting (₹)
- Interactive filtering across visuals

## KPI Definitions

| KPI | Calculation |
|---|---|
| Net Sales | Quantity × Unit Price for non-returned transactions |
| Gross Profit | Net Sales − Net Cost |
| Margin % | Gross Profit / Net Sales × 100 |
| Return Rate | Returned transactions / Total transactions × 100 |

## Validation & Reconciliation
Dashboard KPI values were compared against Task 02 results.

Validation scenarios:
- T01 – Normal input
- T02 – Missing or empty input
- T03 – Documented constraint violation

Expected results, observed results, test status, and supporting evidence are recorded in the validation workbook.

## Assumptions
- Returned transactions are excluded from net sales and net cost.
- Return rate is calculated using the total transaction count.
- The cleaned dataset from the previous task is used for dashboard calculations.
- Currency is displayed in Indian Rupees (₹).

## Limitations
- The project uses fictional practice data.
- Dashboard accuracy depends on the quality of the supplied dataset.
- The dashboard is designed for the provided dataset and is not connected to live business systems.

## Project Deliverables
- Power BI dashboard (.pbix)
- KPI reconciliation workbook (.xlsx)
- Validation evidence (.xlsx / .csv)
- Dashboard screenshots
- Original and cleaned datasets

## Conclusion
This project demonstrates the use of Power BI, Power Query, and DAX to transform retail transaction data into an interactive management dashboard that supports business performance monitoring and profitability analysis.
