# SwiftCart Nigeria — E-commerce Sales & Operations Analysis

A data analytics capstone project completed as part of the **Tech4Youth programme**. The project analyses SwiftCart Nigeria's 2025 e-commerce order data and presents business performance findings through an interactive Power BI report.

## Project Overview

SwiftCart's order data was prepared and validated with Python, then analysed and visualised in Power BI. The work focuses on four connected business areas:

- Sales and revenue performance
- Customer purchasing behaviour
- Geographic and sales-channel performance
- Order fulfilment and delivery operations

**Reporting Period:** 1 January – 31 December 2025  
**Dataset Size:** 10,000 raw records  
**Records After Exact Duplicate Removal:** 9,900

## Business Questions

The analysis was designed to answer questions such as:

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
| Jupyter Notebook | Documenting and running the data preparation workflow |
| Power BI Desktop | Data modelling, measures, analysis and dashboard development |
| DAX | Creating analytical measures in Power BI |

> **Project Workflow Rule:** Python was used for cleaning, preparing and validating the raw data. Business analysis, measures and visualisations were developed in Power BI.

## Data Preparation

The raw dataset contained 10,000 rows and 18 columns. The preparation workflow included:

- Inspecting the dataset structure, data types and missing values.
- Identifying and removing exact duplicate records.
- Standardising date and categorical fields.
- Handling inconsistent values in fields such as quantity, unit price and delivery days.
- Checking order totals against recalculated expected order totals.
- Validating order statuses and returned flags.
- Reviewing customer and product identifiers for consistency.
- Exporting the prepared dataset for use in Power BI.

After exact duplicate removal, the working dataset contained **9,900 rows**. The prepared output used for the Power BI stage is referred to in the project workflow as `Swiftcart_cleaned`.

## Power BI Report

The Power BI report contains three pages.

### 1. Executive Overview

Provides a high-level view of sales and business performance.

**Includes:**
- Total Sales
- Total Orders
- Average Order Value
- Total Customers
- Monthly Sales Trend
- Sales by Product Category
- Top 5 Products
- Sales by Channel

**Purpose:** Help management monitor overall performance and identify the leading products, categories and sales channels.

### 2. Customer & Market Analysis

Explores customer purchasing behaviour and geographic sales performance.

**Includes:**
- Valid Customers
- Repeat Customers
- One-time Customers
- Average Orders per Customer
- Top 5 Customers by Sales
- Customer Purchasing Frequency
- Total Sales by State
- Total Orders by Payment Method
- Total Sales by City

**Purpose:** Understand customer purchase frequency, identify high-value customers and compare market performance across locations and payment methods.

### 3. Order & Delivery Operations

Examines order outcomes and delivery performance.

**Includes:**
- Total Orders
- Delivered Orders
- Pending Orders
- Returned Orders
- Cancelled Orders
- Order Status Distribution
- Average Promised vs Actual Delivery Days by State
- Average Delivery Delay by City
- Average Delivery Delay by State

**Purpose:** Monitor fulfilment outcomes, compare actual delivery time with promised delivery time and identify locations that may need operational attention.

## Selected Dashboard Findings

The following figures are displayed in the supplied Power BI dashboard export:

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

Other dashboard observations:

- **Electronics** is the highest-sales product category, at approximately ₦525M.
- **Marketplace** is the highest-sales channel, at approximately ₦350.05M.
- **Lagos** is the highest-sales state, at approximately ₦162.65M.
- **Ogbomoso** has the highest displayed average delivery delay by city, at approximately 0.31 days.
- **Kano** has the highest displayed average delivery delay by state, at approximately 0.11 days.

These are descriptive results from the dashboard, not evidence that any one factor caused the outcomes.

## Understanding Delivery Delay

The delivery-delay analysis compares actual delivery duration with promised delivery duration:

- A **positive** delay means the order took longer than promised on average.
- A **negative** delay means the order was delivered faster than promised on average.
- A value near **zero** means actual and promised delivery durations were close on average.

Average values can hide variation between individual orders. Order volume and on-time delivery rates should also be considered when investigating a location.


## How to Explore the Project

1. Open the data-cleaning notebook in `notebooks/` to review the Python preparation workflow.
2. Review the technical report for the data preparation and validation process.
3. Open the Power BI file in `powerbi/` using Power BI Desktop.
4. Use the three report pages to explore sales, customers, markets and delivery operations.
5. Read the business report for the findings and management recommendations.

## Key Deliverables

- Python data-cleaning and validation notebook
- Cleaned dataset export
- Power BI dashboard (`.pbix`)
- Technical project report
- Business performance report
- Dashboard screenshots
