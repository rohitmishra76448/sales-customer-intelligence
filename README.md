# Sales & Customer Intelligence — End-to-End SQL Data Warehouse

**PostgreSQL · PL/pgSQL · ETL · Dimensional Modelling · Business Analytics**

A hands-on PostgreSQL data warehousing and business analytics project that consolidates CRM and ERP source files into a dimensional data model and provides SQL-based reporting for sales performance, customer behaviour and product performance.

I adapted the architecture and analytical exercises from Data With Baraa's SQL Server data warehouse tutorial to PostgreSQL. The project helped me practice database-specific SQL, data transformation, data quality and analytical reporting in one connected workflow.

**Project status:** Portfolio / learning implementation. Source data and SQL scripts are included; a clean end-to-end database execution and reproducibility checks are still pending.

## Project at a glance

| Metric | Value |
| --- | ---: |
| CRM and ERP source files | 6 |
| Sales transaction lines | 60,398 |
| Distinct order numbers in sales data | 27,659 |
| Distinct customer IDs in sales data | 18,484 |
| Distinct product codes in sales data | 130 |
| Analytical SQL scripts | 12 |

Counts refer to the supplied CSV files and repository contents, not production system throughput or verified business impact.

## Business problem

Customer, product and transaction information is distributed across separate source files. Reporting directly from these sources makes it difficult to define consistent customer profiles, reconcile identifiers and calculate comparable business metrics. This project explores how a centralized analytical model can support questions such as:

- How are sales, order volumes and customer activity changing over time?
- Which products and categories contribute most to revenue?
- Who are the highest-spending customers, and how can customer groups be defined for reporting?
- How does product performance compare with previous observed years and historical averages?
- How can analysts check whether sales records connect to valid customer and product identifiers?

The datasets are used for portfolio analysis; no real organization is claimed to use the resulting reports.

## Architecture

The project uses a three-layer medallion pattern. The analytical layer is implemented with PostgreSQL views rather than a separate BI application.

![Bronze, Silver and Gold data warehouse architecture](docs/architecture-diagram.svg)

| Layer | Implementation | Purpose |
| --- | --- | --- |
| Bronze | Raw tables and CSV loading procedure | Preserve the source structure for ingestion. |
| Silver | Cleaned tables and PL/pgSQL transformation procedure | Standardize attributes, repair inconsistent values and prepare join keys. |
| Gold | Customer, product and sales views | Present a dimensional model for reporting. |
| Analytics | SQL queries and customer/product report views | Define KPIs, trends, rankings and segmentation. |

The load procedures use full-refresh operations (`TRUNCATE` followed by loading/insertion), with timing and diagnostic notices. Incremental ingestion and orchestration are not implemented.

## Data sources

| Source | File | Rows | Contents |
| --- | --- | ---: | --- |
| CRM | `cust_info.csv` | 18,494 | Customer identifiers, names and profile attributes |
| CRM | `prd_info.csv` | 397 | Product records, costs and validity dates |
| CRM | `sales_details.csv` | 60,398 | Order lines, quantities, amounts, dates and identifiers |
| ERP | `CUST_AZ12.csv` | 18,484 | Customer demographics |
| ERP | `LOC_A101.csv` | 18,484 | Customer location data |
| ERP | `PX_CAT_G1V2.csv` | 37 | Product category and subcategory mappings |

The source files are provided in [`datasets/`](datasets/). These are the files used in the tutorial-inspired project; confirm their provenance and reuse permissions before redistributing them outside the portfolio.

## ETL and data quality

The Silver layer demonstrates:

- Customer deduplication with `ROW_NUMBER()` ordered by creation date.
- Text cleaning, gender and marital-status normalization, and country-code mapping.
- Date conversion and handling of invalid date placeholders.
- Sales-value checks and correction logic using quantity and price.
- Product key and category extraction using string operations.
- Product validity end dates derived with `LEAD()`.
- CRM/ERP customer identifier standardization and reconciliation.

### Source-data reconciliation

Independent checks of the supplied CSV files and relevant key transformations found matching customer and current-product identifiers for all 60,398 source sales lines. The 18,484 distinct sales customer IDs were covered by the customer data. This is a source-key coverage check, not a guarantee of correct warehouse joins, absence of duplicate rows, or full ETL success.

## Dimensional model

![Sales star schema with customer and product dimensions](docs/star-schema-diagram.svg)

| View | Grain / purpose |
| --- | --- |
| `gold.fact_sales` | Intended grain: one source sales transaction line, linked to the customer and product dimensions. |
| `gold.dim_customers` | Customer profile integrating CRM and ERP attributes. |
| `gold.dim_products` | Current product records enriched with category information. |

The Silver layer derives historical product validity periods, but the Gold product view retains only current records. Therefore, this implementation is not a complete slowly changing dimension (SCD Type 2) model. Surrogate keys are generated in views using `ROW_NUMBER()` rather than maintained persistently.

## Business analytics

The 12 scripts in [`Data_Analysis/`](Data_Analysis/) progress from basic data exploration to consolidated reporting.

| Analysis | Business question |
| --- | --- |
| [Date range](Data_Analysis/Date_Range_Exploration.sql) | What periods and customer age ranges are represented? |
| [Dimensions](Data_Analysis/Dimensions_Exploration.sql) | Which countries, categories and product attributes appear in the data? |
| [Measures](Data_Analysis/Measures_Exploration.sql) | What are the sales, order, quantity and customer totals? |
| [Magnitude](Data_Analysis/Magnitude_Analysis.sql) | How are measures distributed across business entities? |
| [Ranking](Data_Analysis/Ranking_Analysis.sql) | Which products and customers rank highest or lowest? |
| [Change over time](Data_Analysis/Change_Over_Time_Analysis.sql) | How do sales and customer activity evolve? |
| [Cumulative analysis](Data_Analysis/Cumulative_Analysis.sql) | How do running sales totals and cumulative average prices change? |
| [Performance](Data_Analysis/Performance_Analysis.sql) | How does yearly product revenue compare with its average and previous observed year? |
| [Part to whole](Data_Analysis/Part_To_Whole_Analysis.sql) | What proportion of sales is attributable to each category? |
| [Segmentation](Data_Analysis/Data_Segmentation_Analysis.sql) | How can customers and products be grouped using business rules? |
| [Customer report](Data_Analysis/Customer_Report.sql) | How can customer activity and spend be summarized in one view? |
| [Product report](Data_Analysis/Product_Report.sql) | How can product revenue, demand and activity be consolidated? |

### Customer 360 reporting

The customer report defines total orders, revenue, units purchased, distinct products, purchase lifespan, recency, average order value and average monthly spend. The segmentation is rule-based:

| Segment | Project rule |
| --- | --- |
| VIP | Purchase lifespan of at least 12 months and total sales above 5,000 |
| Regular | Purchase lifespan of at least 12 months and total sales of 5,000 or less |
| New | Remaining customers (lifespan below 12 months) |

### Product 360 reporting

The product report defines revenue, quantity, order and customer counts, selling price, recency, lifespan and average monthly revenue. Products are grouped into High Performer, Mid-Range and Low Performer segments using project-defined revenue thresholds of 50,000 and 10,000. These thresholds are illustrative business rules, not validated commercial policies.

### Example analytical query

After the Gold layer has been successfully loaded and checked, the following query calculates sales, distinct orders and average order value by month using the actual Gold view column names. Numeric division preserves decimal precision.

```sql
SELECT
    DATE_TRUNC('month', order_date)::date AS order_month,
    SUM(sales_amount) AS revenue,
    COUNT(DISTINCT order_number) AS orders,
    ROUND(SUM(sales_amount)::numeric /
          NULLIF(COUNT(DISTINCT order_number), 0), 2) AS average_order_value
FROM gold.fact_sales
WHERE order_date IS NOT NULL
GROUP BY 1
ORDER BY 1;
```

The supplied source files establish the dataset scale and distinct order/customer counts above. Verified revenue rankings, growth trends and segment distributions will be documented after the complete SQL workflow has been executed successfully; no untested report outputs are presented as findings.

## Repository structure

```text
sales-customer-intelligence/
├── datasets/
│   ├── source_crm/
│   └── source_erp/
├── scripts/
│   ├── bronze_layer.sql
│   ├── silver_layer.sql
│   └── gold_layer.sql
├── Data_Analysis/          # 12 analytics scripts
├── docs/
│   ├── architecture-diagram.svg
│   └── star-schema-diagram.svg
└── README.md
```

## Running locally

**Requirements:** PostgreSQL (project developed using PostgreSQL 18) and pgAdmin 4 or another SQL client. Use a disposable local database because the scripts include `DROP` and `TRUNCATE` operations.

1. Download or clone this repository and create a new empty PostgreSQL database.
2. Review and resolve the known schema and query inconsistencies listed below before attempting a complete run.
3. In [`scripts/bronze_layer.sql`](scripts/bronze_layer.sql), replace the `/path/to/datasets/` paths in the server-side `COPY` statements with accessible absolute paths. Ensure the PostgreSQL server can read those files and the database role has the required permissions. Alternatively, import the CSVs using a client-side method into the Bronze tables instead of invoking the Bronze loader.
4. Execute the Bronze script to create the schemas, tables and loader. If using the loader, execute `CALL bronze.load_bronze();`.
5. Execute [`scripts/silver_layer.sql`](scripts/silver_layer.sql), then `CALL silver.load_silver();` to perform the transformations.
6. Execute [`scripts/gold_layer.sql`](scripts/gold_layer.sql) to create the analytical views.
7. Validate row counts, dimension uniqueness and unmatched keys before running the scripts in `Data_Analysis/`.

Example smoke checks after loading:

```sql
SELECT COUNT(*) AS fact_rows FROM gold.fact_sales;
SELECT COUNT(*) AS customer_rows FROM gold.dim_customers;
SELECT COUNT(*) AS product_rows FROM gold.dim_products;

SELECT
    COUNT(*) FILTER (WHERE customer_key IS NULL) AS missing_customer_keys,
    COUNT(*) FILTER (WHERE product_key IS NULL) AS missing_product_keys
FROM gold.fact_sales;
```

These are suggested verification queries, not a completed automated test suite. Inspect the loader notices for errors; the current exception handlers do not always propagate failures to the calling session.

## Known limitations and next steps

- [ ] Standardize `cst_material_status` in the Bronze definition to match `cst_marital_status` in Silver.
- [ ] Replace incorrect `gold.dim_customer` references with `gold.dim_customers` and obsolete `sls_price` references with `price` in analytical scripts querying the Gold layer.
- [ ] Add missing statement terminators in `Measures_Exploration.sql` and review numeric division in KPI calculations.
- [ ] Execute and validate the complete pipeline and all 12 scripts from a clean database; add automated row-count, uniqueness and referential-integrity checks.
- [ ] Document actual query outputs and analytical findings. Use a consistent reporting reference date for recency metrics on historical data.
- [ ] Improve failure propagation, historical dimension handling and persistent surrogate keys; consider incremental loading later.
- [ ] Extend the Gold model with a Power BI dashboard for sales, customer and product reporting (planned, not currently implemented).

## Tools and concepts

PostgreSQL, pgAdmin, PL/pgSQL, ETL, medallion architecture, dimensional modelling, star schema, views, joins, CTEs, `CASE`, `ROW_NUMBER()`, `LEAD()`, `LAG()`, ranking, window aggregations and business KPIs.

## Acknowledgements

This project is inspired by **Data With Baraa's SQL Data Warehouse and Data Analytics tutorial**, originally implemented in SQL Server. The business scenario, example datasets and analytical exercises follow that tutorial; my work involved following the learning material and adapting the implementation to PostgreSQL, including database-specific syntax and transformations. This is a learning project, not an original production warehouse design.

**Author:** Rohit Mishra · [GitHub](https://github.com/rohitmishra76448) · [LinkedIn](https://www.linkedin.com/in/rohit-mishra-data-analyst)
