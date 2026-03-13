# Mahaba Entreprises Sales & Budget Performance Dashboard

## Executive Summary
This project features a comprehensive **Power BI Sales Analytics Dashboard** designed for **Mahaba Entreprises**. It provides a 360-degree view of retail performance, enabling data-driven decision-making by tracking key performance indicators (KPIs), analyzing trends, and evaluating budget adherence across various dimensions.

## Business Objectives
The primary goal of this dashboard is to transform raw transactional data into actionable business intelligence. Key focus areas include:
*   **Revenue Analysis:** Monitoring gross sales and growth trends over time.
*   **Profitability Tracking:** Evaluating profit margins across products and categories.
*   **Budget Variance:** Comparing actual performance against pre-defined targets to identify gaps.
*   **Segment Performance:** Assessing sales distribution across different regions, districts, and product categories.

## Technical Framework

### Data Architecture
The project utilizes a **Star Schema** data model to ensure optimal performance and scalability:
*   **Fact Table:** `Sales` (Transactional data) and `FactBudget` (Target data).
*   **Dimension Tables:** Automated relationship mapping between Products, Customers, Geography (ZipCode/State/Region), and Time.

### Tech Stack
*   **Power BI Desktop:** For data modeling and visualization.
*   **Power Query:** Used for ETL (Extract, Transform, Load) processes and data cleaning.
*   **DAX (Data Analysis Expressions):** Implementation of complex measures for Year-over-Year (YoY) growth, variance analysis, and running totals.

## Project Structure
```text
.
├── Mahaba Entreprises Sales Dashboard.pbix  # Main Power BI Report
├── assets
│   ├── Data                                # Raw CSV Data Sources
│   │   ├── FactBudget.csv
│   │   └── Sales.csv
│   └── img                                 # Documentation Assets
│       ├── dashboard.png                   # Main Dashboard Preview
│       ├── modellingAlltables.png          # Full Data Model
│       ├── sales modelling.png             # Sales Star Schema
│       └── budget modelling.png            # Budget Relationship View
└── README.md
```

## Visual Insights

### 1. Unified Dashboard
Comprehensive overview of sales, profit, and budget metrics.
![Dashboard Preview](assets/img/dashboard.png)

### 2. Advanced Data Modeling
The architecture supports complex filtering and time-intelligence calculations.
![Data Model](assets/img/modellingAlltables.png)

## Implementation Guide
1.  **Environment:** Ensure you have the latest version of [Power BI Desktop](https://powerbi.microsoft.com/desktop/) installed.
2.  **Data Links:** The report is linked to CSV files in the `assets/Data` folder. If paths change, use the *Data Source Settings* in Power BI to point to the local CSV files.
3.  **Exploration:** Use the slicers on the dashboard to filter by Region, Category, or Timeline.

---
*Developed by Mahaba Entreprises Data Analytics Team.*
