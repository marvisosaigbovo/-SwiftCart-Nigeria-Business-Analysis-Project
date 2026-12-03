# SwiftCart Nigeria — E-commerce Sales & Operations Analysis

An analysis of SwiftCart Nigeria's 2025 e-commerce order data, exploring sales performance, customer behaviour, geographical markets and delivery operations through an interactive Power BI report.

## Project Overview

This project examines SwiftCart Nigeria's e-commerce business performance across four key areas:

- Sales and revenue performance
- Customer purchasing behaviour
- Geographic and sales-channel performance
- Order fulfilment and delivery operations

**Reporting Period:** 1 January – 31 December 2025  
**Dataset Size:** 10,000 raw records  
**Records After Exact Duplicate Removal:** 9,900

## Business Questions

The analysis was designed to answer the following questions:

1. How much sales revenue and how many orders did SwiftCart record?
2. How did sales change across the months of 2025?
3. Which product categories and products generated the highest sales?
4. Which sales channels contributed the most revenue?
5. How many valid, repeat and one-time customers were identified?
6. Which states and cities generated the highest sales?
7. How were orders distributed across delivered, cancelled, returned and pending statuses?
8. How did average promised delivery days compare with average actual delivery days by state?
9. Which cities and states recorded the highest average delivery delays?

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data inspection, cleaning, standardisation and validation |
| Pandas | Tabular data preparation |
| Jupyter Notebook | Documenting the data preparation workflow |
| Power BI Desktop | Data modelling, measures, analysis and dashboard development |
| DAX | Creating analytical measures in Power BI |

**Project Workflow:** Python was used for cleaning, preparing and validating the raw data. Business analysis, measures and visualisations were developed in Power BI.

## Data Preparation

The raw dataset contained 10,000 rows and 18 columns.

The preparation workflow included:

- Inspecting dataset structure, data types and missing values.
- Identifying and removing exact duplicate records.
- Standardising date and categorical fields.
- Handling inconsistent values in quantity, unit price and delivery days.
- Checking recorded order totals against recalculated expected order totals.
- Validating order statuses and returned flags.
- Reviewing customer and product identifiers for consistency.
- Exporting the prepared dataset for Power BI.

After exact duplicate removal, the working dataset contained **9,900 rows**. The prepared output is named `Swiftcart_cleaned`.

## Power BI Dashboard Report

The Power BI report contains three interactive dashboard pages, each focusing on a different area of SwiftCart's business performance.

### 1. Executive Overview — Sales Performance

![SwiftCart Executive Overview Dashboard](images/executive_overview.jpg)

**Dashboard Overview**

This dashboard provides a high-level view of SwiftCart's sales and revenue performance throughout 2025.

**Key Performance Indicators:**

- Total Sales
- Total Orders
- Average Order Value
- Total Customers

**Visuals and Analysis:**

- Monthly Sales Trend
- Sales by Product Category
- Top 5 Products by Sales
- Sales by Channel

**Business Insights**

The dashboard helps identify the strongest product categories, leading products and sales channels. It also shows how sales performance changes throughout the year.

**Business Value:** Helps management monitor revenue performance, recognise successful products and identify opportunities to improve sales.

### 2. Customer & Market Analysis

![SwiftCart Customer and Market Analysis Dashboard](images/customer_market_analysis.jpg)

**Dashboard Overview**

This dashboard examines customer purchasing behaviour and geographical sales performance.

**Key Performance Indicators:**

- Valid Customers
- Repeat Customers
- One-time Customers
- Average Orders per Customer

**Visuals and Analysis:**

- Top 5 Customers by Sales
- Customer Purchasing Frequency
- Total Sales by State
- Total Orders by Payment Method
- Total Sales by City
- Customer Type Distribution

**Business Insights**

The dashboard highlights customer retention, purchasing patterns and geographical sales performance. It helps identify valuable customers, understand repeat purchasing behaviour and recognise locations contributing strongly to revenue.

**Business Value:** Helps management understand customer loyalty, identify important markets and develop better customer retention strategies.

### 3. Order & Delivery Operations

![SwiftCart Order and Delivery Operations Dashboard](images/order_delivery_operations.jpg)

**Dashboard Overview**

This dashboard examines order fulfilment outcomes and delivery performance across SwiftCart's operating locations.

**Key Performance Indicators:**

- Total Orders
- Delivered Orders
- Pending Orders
- Returned Orders
- Cancelled Orders

**Visuals and Analysis:**

- Order Status Distribution
- Average Promised vs Actual Delivery Days by State
- Average Delivery Delay by City
- Average Delivery Delay by State

**Business Insights**

The dashboard helps management monitor completed and unresolved orders, compare actual delivery duration with promised delivery duration and identify locations requiring operational attention.

**Business Value:** Helps improve order fulfilment, monitor delivery performance and identify areas where operational improvements may be needed.

## Selected Dashboard Findings

The following figures are reported in the Power BI dashboard:

| Metric | Reported Result |
|---|---:|
| Total Sales | Approximately ₦1.37 billion |
| Total Orders | 9,900 |
| Average Order Value | ₦138,379 |
| Total Customers on Executive Overview | 2,363 |
| Valid Customers on Customer & Market Analysis | 2,362 |
| Repeat Customers | 2,211 |
| One-time Customers | 151 |
| Delivered Orders | 7,716 (77.94%) |
| Cancelled Orders | 942 (9.52%) |
| Returned Orders | 856 (8.65%) |
| Pending Orders | 386 |

### Other Key Findings

- **Electronics** recorded the highest category sales at approximately ₦525M.
- **Marketplace** was the leading sales channel at approximately ₦350.05M.
- **Lagos** recorded the highest state sales at approximately ₦162.65M.
- **Ogbomoso** recorded the highest displayed average delivery delay by city at approximately 0.31 days.
- **Kano** recorded the highest displayed average delivery delay by state at approximately 0.11 days.

These findings describe patterns in the dashboard and do not establish the causes of the reported outcomes.

## Understanding Delivery Delay

The delivery-delay analysis compares actual delivery duration with promised delivery duration.

- **Positive delay:** Orders took longer than promised on average.
- **Negative delay:** Orders arrived earlier than promised on average.
- **Zero delay:** Actual and promised delivery durations were equal on average.

Average values may hide differences between individual orders, so order volume and on-time delivery rates should also be considered.

## Business Recommendations

Based on the dashboard findings, the following actions are recommended:

1. **Maintain stock availability:** Prioritise products and categories generating strong sales.
2. **Strengthen successful sales channels:** Build on the performance of leading channels.
3. **Improve customer retention:** Encourage repeat purchases through relevant loyalty offers.
4. **Reduce unresolved orders:** Investigate cancellations, returns and pending orders.
5. **Improve delivery performance:** Give additional attention to locations recording higher average delivery delays.

## Project Structure

```text
SwiftCart-Nigeria-Business-Analysis-Project/
│
├── images/
│   ├── executive_overview.jpg
│   ├── customer_market_analysis.jpg
│   └── order_delivery_operations.jpg
│
├── README.md
├── Swiftcart_Data_Cleaning.ipynb
├── Swiftcart_cleaned.csv
├── SwiftCart_Nigeria_Raw_Orders_10000.csv
├── SwiftCart Nigeria Business Analysis.pbix
├── SwiftCart_Technical_Report_Final.docx
└── SwiftCart_Business_Report.docx
```

## Key Deliverables

- Python data-cleaning and validation notebook
- Cleaned dataset
- Power BI dashboard report
- Technical project report
- Business performance report
- Three dashboard images

## Project Outcome

The SwiftCart Nigeria project demonstrates how e-commerce order data can be used to understand business performance, identify opportunities, monitor operational challenges and support better management decisions.
