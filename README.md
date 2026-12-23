# End-to-End E-Commerce Order Monitoring Pipeline

## Project Overview

This project demonstrates an end-to-end data pipeline for monitoring e-commerce orders, shipment status, and delivery performance using Python, Snowflake, dbt, and Power BI.

The project transforms raw e-commerce data into structured, analytics-ready data and presents key business insights through an interactive Power BI dashboard.

## Tech Stack

- **Python** – Sample data generation and data preparation
- **Snowflake** – Cloud data warehouse and data storage
- **dbt** – Data transformation and modelling
- **Power BI** – Interactive dashboard and data visualization
- **SQL** – Data querying and analysis

## Project Architecture

1. Generate sample e-commerce data using Python.
2. Load CSV files into Snowflake RAW schema.
3. Use dbt to transform raw data into staging models.
4. Create the final `ORDER_STATUS` model in the ANALYTICS schema.
5. Connect Power BI to Snowflake.
6. Build an interactive order monitoring dashboard.

## Project Structure

```text
e-comm/
│
├── dummy_data_creation/
│   ├── Python scripts
│   ├── Jupyter notebooks
│   └── Sample CSV files
│
├── dbt_ecommerce/
│   ├── models/
│   │   ├── staging/
│   │   └── marts/
│   ├── dbt_project.yml
│   └── packages.yml
│
├── powerbi/
│   └── ecommerce_order_monitoring.pbix
│
├── README.md
├── requirements.txt
└── .gitignore
```

## dbt Data Models

The dbt project contains four models:

- `stg_customers`
- `stg_orders`
- `stg_shipments`
- `order_status`

The final `order_status` model combines order, customer, and shipment information for reporting and analysis.

## Power BI Dashboard

The dashboard provides insights into:

- Total Orders
- Delivered Orders
- Shipped Orders
- Average Delivery Hours
- Order Status Distribution
- Orders by Customer
- Daily Order Trend

It also includes filters for order date and final order status.

## Key Learning Outcomes

- Generating and preparing data using Python.
- Working with a cloud data warehouse.
- Building staging and analytics models using dbt.
- Connecting Power BI to Snowflake.
- Creating KPIs and interactive business dashboards.
- Understanding an end-to-end analytics workflow.
