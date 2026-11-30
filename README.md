# Sales & Customer Intelligence — PostgreSQL Data Warehouse

**PostgreSQL · SQL · PL/pgSQL · ETL · Medallion Architecture · Dimensional Modelling · Business Intelligence**

A data warehousing and business analytics portfolio project built using PostgreSQL. This project integrates CRM and ERP datasets into a structured analytical warehouse, transforming raw business data into meaningful customer, product and sales insights.

The implementation follows a Bronze, Silver and Gold architecture, incorporating data ingestion, data cleaning, standardization, validation, transformation and dimensional modelling.

## Project Overview

The project demonstrates how multiple business data sources can be consolidated into a centralized analytical environment to support consistent reporting and business intelligence.

### Dataset at a Glance

| Metric | Value |
|---|---:|
| Source files | 6 |
| Sales transaction lines | 60,398 |
| Distinct orders | 27,659 |
| Distinct customers in sales data | 18,484 |
| Distinct product codes in sales data | 130 |
| Analytical SQL scripts | 12 |

*Counts represent the supplied datasets and repository contents, not production-system performance.*

## Business Objectives

The project explores how structured data warehousing can support the following business questions:

- How are sales and order volumes changing over time?
- Which products and categories contribute most to revenue?
- Who are the highest-value customers?
- How can customers be segmented based on purchasing behaviour?
- How does product performance change across observed periods?
- How can data quality and identifier consistency be validated across multiple sources?

## Data Warehouse Architecture

The project follows a three-layer Medallion Architecture, with a separate SQL analytics layer.

![Medallion Architecture](docs/architecture-diagram.svg)

| Layer | Implementation | Purpose |
|---|---|---|
| Bronze | Raw tables and CSV ingestion | Preserve source data |
| Silver | Cleaned tables and PL/pgSQL transformations | Standardization, validation and data quality |
| Gold | Analytical views | Customer, product and sales reporting |
| Analytics | SQL scripts and reporting views | KPIs, trends, rankings and segmentation |

### Bronze Layer
- Creates the database schemas and raw tables.
- Loads CRM and ERP source files.
- Preserves the original source structure for downstream processing.

### Silver Layer
- Cleans and standardizes customer attributes.
- Handles invalid dates and inconsistent values.
- Deduplicates customer records.
- Reconciles CRM and ERP identifiers.
- Applies sales-value validation and product transformations.

### Gold Layer
- Creates customer and product dimensions.
- Defines the sales fact view.
- Organizes transformed data for analytical queries.
- Supports customer and product reporting.

**Implementation note:** The current loading procedures use full-refresh operations. Incremental ingestion and automated orchestration are not yet implemented.

## Data Sources

The warehouse integrates six CSV files from CRM and ERP sources.

| Source | Dataset | Records | Description |
|---|---|---:|---|
| CRM | cust_info.csv | 18,494 | Customer profiles |
| CRM | prd_info.csv | 397 | Product records and validity dates |
| CRM | sales_details.csv | 60,398 | Sales transaction details |
| ERP | CUST_AZ12.csv | 18,484 | Customer demographics |
| ERP | LOC_A101.csv | 18,484 | Customer location information |
| ERP | PX_CAT_G1V2.csv | 37 | Product category mappings |

Source datasets are available in the `datasets/` directory.

## ETL & Data Quality

The Silver layer demonstrates several data engineering and data quality techniques:

- Customer deduplication using `ROW_NUMBER()`.
- Text cleaning and attribute standardization.
- Gender and marital-status normalization.
- Country-code mapping.
- Date conversion and invalid-date handling.
- Sales-value validation using quantity and price.
- Product key extraction and category mapping.
- Product validity periods using `LEAD()`.
- CRM and ERP customer identifier reconciliation.

### Source Data Validation

Independent source-data checks identified matching customer and current-product identifiers for all 60,398 sales transaction lines.

The 18,484 distinct customer identifiers in the sales data were covered by the customer data.

These checks establish source-key coverage, not complete ETL correctness or guaranteed warehouse referential integrity.

## Dimensional Data Model

The Gold layer presents the analytical model through customer, product and sales views.

![Sales Star Schema](docs/star-schema-diagram.svg)

| View | Purpose |
|---|---|
| `gold.fact_sales` | Sales transaction data |
| `gold.dim_customers` | Consolidated customer profiles |
| `gold.dim_products` | Current product records with category information |

The intended grain of the sales fact view is one source sales transaction line.

**Modelling considerations:**
- Customer attributes combine CRM and ERP information.
- Product records are enriched with category information.
- Historical product validity periods are derived in Silver.
- The current Gold product view retains current records rather than implementing a complete SCD Type 2 model.
- Surrogate keys are generated using `ROW_NUMBER()` within views rather than maintained persistently.

## Business Analytics & SQL Reporting

The project includes 12 analytical SQL scripts, progressing from exploratory analysis to consolidated customer and product reporting.

| Analysis | Business application |
|---|---|
| [Date Range Exploration](Data_Analysis/Date_Range_Exploration.sql) | Understand data coverage and time periods |
| [Dimensions Exploration](Data_Analysis/Dimensions_Exploration.sql) | Explore countries, categories and attributes |
| [Measures Exploration](Data_Analysis/Measures_Exploration.sql) | Calculate sales, orders and quantities |
| [Magnitude Analysis](Data_Analysis/Magnitude_Analysis.sql) | Compare business measures |
| [Ranking Analysis](Data_Analysis/Ranking_Analysis.sql) | Identify top-performing products and customers |
| [Change Over Time](Data_Analysis/Change_Over_Time_Analysis.sql) | Analyze historical trends |
| [Cumulative Analysis](Data_Analysis/Cumulative_Analysis.sql) | Calculate running totals and cumulative averages |
| [Performance Analysis](Data_Analysis/Performance_Analysis.sql) | Compare product performance |
| [Part To Whole Analysis](Data_Analysis/Part_To_Whole_Analysis.sql) | Evaluate category contributions |
| [Data Segmentation](Data_Analysis/Data_Segmentation_Analysis.sql) | Group customers and products |
| [Customer Report](Data_Analysis/Customer_Report.sql) | Consolidate customer metrics |
| [Product Report](Data_Analysis/Product_Report.sql) | Consolidate product performance |

### Customer 360 Analysis

The customer report consolidates:

- Total orders and revenue.
- Units purchased.
- Distinct products purchased.
- Purchase lifespan and recency.
- Average order value.
- Average monthly spending.

Customer segmentation uses project-defined rules:

| Segment | Criteria |
|---|---|
| VIP | Purchase lifespan of at least 12 months and total sales above 5,000 |
| Regular | Purchase lifespan of at least 12 months and total sales of 5,000 or less |
| New | Purchase lifespan below 12 months |

### Product 360 Analysis

The product report evaluates:

- Revenue and quantity sold.
- Order and customer counts.
- Selling price.
- Product recency and lifespan.
- Average monthly revenue.

Products are categorized into High Performer, Mid-Range and Low Performer groups using project-defined revenue thresholds of 50,000 and 10,000.

These are illustrative analytical rules, not validated commercial policies.

### Example SQL Analysis

The following query calculates monthly revenue, distinct orders and average order value using the Gold sales view.

```sql
SELECT
    DATE_TRUNC('month', order_date)::date AS order_month,
    SUM(sales_amount) AS revenue,
    COUNT(DISTINCT order_number) AS orders,
    ROUND(
        SUM(sales_amount)::numeric /
        NULLIF(COUNT(DISTINCT order_number), 0),
        2
    ) AS average_order_value
FROM gold.fact_sales
WHERE order_date IS NOT NULL
GROUP BY 1
ORDER BY 1;
```

Verified revenue rankings, growth trends and segment distributions will be added after complete pipeline execution and validation.

## Repository Structure

```text
sales-customer-intelligence/
│
├── datasets/
│   ├── source_crm/
│   └── source_erp/
│
├── scripts/
│   ├── bronze_layer.sql
│   ├── silver_layer.sql
│   └── gold_layer.sql
│
├── Data_Analysis/
│   ├── Date_Range_Exploration.sql
│   ├── Dimensions_Exploration.sql
│   ├── Measures_Exploration.sql
│   ├── Magnitude_Analysis.sql
│   ├── Ranking_Analysis.sql
│   ├── Change_Over_Time_Analysis.sql
│   ├── Cumulative_Analysis.sql
│   ├── Performance_Analysis.sql
│   ├── Part_To_Whole_Analysis.sql
│   ├── Data_Segmentation_Analysis.sql
│   ├── Customer_Report.sql
│   └── Product_Report.sql
│
├── docs/
│   ├── architecture-diagram.svg
│   └── star-schema-diagram.svg
│
└── README.md
```

## Running the Project Locally

### Requirements

- PostgreSQL 18
- pgAdmin 4 or another PostgreSQL-compatible SQL client
- Access to the supplied CSV datasets

### Execution Steps

1. Clone or download the repository.
2. Create a new, empty PostgreSQL database.
3. Review the SQL scripts and resolve the known inconsistencies listed below.
4. Update the CSV file paths in `scripts/bronze_layer.sql` to accessible absolute paths.
5. Ensure the PostgreSQL server has permission to read the source files.
6. Execute the Bronze layer script and load the source data.
7. Execute the Silver layer script and run `CALL silver.load_silver();`.
8. Execute the Gold layer script to create analytical views.
9. Validate the warehouse tables and views.
10. Execute the analytical SQL scripts in `Data_Analysis/`.

**Important:** The scripts include `DROP` and `TRUNCATE` operations. Use a disposable local database.

### Basic Validation Queries

After loading the warehouse, the following queries can be used as initial smoke checks.

```sql
SELECT COUNT(*) AS fact_rows
FROM gold.fact_sales;

SELECT COUNT(*) AS customer_rows
FROM gold.dim_customers;

SELECT COUNT(*) AS product_rows
FROM gold.dim_products;

SELECT
    COUNT(*) FILTER (
        WHERE customer_key IS NULL
    ) AS missing_customer_keys,

    COUNT(*) FILTER (
        WHERE product_key IS NULL
    ) AS missing_product_keys

FROM gold.fact_sales;
```

These are suggested validation queries, not a completed automated test suite.

## Current Limitations & Future Improvements

The project is still undergoing technical validation. The following improvements are planned:

- [ ] Resolve the `cst_material_status` and `cst_marital_status` naming inconsistency.
- [ ] Correct outdated `gold.dim_customer` and `sls_price` references in analytical scripts.
- [ ] Fix missing statement terminators in `Measures_Exploration.sql`.
- [ ] Review numeric division and KPI calculations.
- [ ] Execute the complete pipeline from a clean database.
- [ ] Add automated row-count, uniqueness and referential-integrity tests.
- [ ] Improve error handling and failure propagation in loading procedures.
- [ ] Implement persistent surrogate keys and historical dimension handling.
- [ ] Explore incremental data loading.
- [ ] Develop a Power BI dashboard for sales, customer and product reporting.

## Technologies & Technical Skills

**Database:** PostgreSQL, SQL, PL/pgSQL

**Data Engineering:** ETL, data cleaning, data validation, data transformation, Medallion Architecture

**Data Modelling:** Dimensional Modelling, Star Schema, Fact Tables, Dimension Tables

**SQL Analytics:** Joins, CTEs, Subqueries, Aggregate Functions, CASE, Window Functions, `ROW_NUMBER()`, `LEAD()`, `LAG()`, Ranking and Cumulative Analysis

**Business Intelligence:** KPI Reporting, Customer Segmentation, Product Analytics, Sales Performance Analysis

## Acknowledgements

This learning project is based on the data warehousing scenario, source datasets and analytical exercises from Data With Baraa's SQL Data Warehouse and Data Analytics tutorial. The implementation adapts the SQL Server learning material to PostgreSQL.

## Author

**Rohit Mishra**

Data Analyst | SQL | Python | Power BI | Business Intelligence

- GitHub: https://github.com/rohitmishra76448
- LinkedIn: https://www.linkedin.com/in/rohit-mishra-data-analyst

