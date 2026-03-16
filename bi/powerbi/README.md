# Power BI Dashboard

This directory contains the Power BI report used to visualize the analytical datasets generated in Microsoft Fabric.

The report is designed as a single dashboard composed of four analytical pages.

## Report

### Inventory Analytics Dashboard

This report combines operational inventory data from Dataverse with historical sales data from the Olist dataset.

The dashboard is structured into four pages:

#### 1. Sales Analysis (Olist Dataset)

![Sales Analysis](../../docs/screenshots/powerbi-sales-analysis.png)

This page focuses on historical sales performance using the Olist Brazilian E-Commerce Dataset.

Main insights include:

- total number of orders
- total revenue
- number of products sold
- sales distribution by category
- sales evolution over time

This section provides the historical demand context used later for comparison with current inventory conditions.

#### 2. Inventory Status Analysis

![Inventory Analysis](../../docs/screenshots/powerbi-inventory-analysis.png)

This page analyzes the current inventory status based on operational data stored in Dataverse and processed in Microsoft Fabric.

Main insights include:

- products with low inventory levels
- difference between available stock and safety stock
- inventory distribution by warehouse
- percentage of products at risk of stockout

A detailed product-level view is also included for operational monitoring.

#### 3. Product Catalog Quality Analysis

![Product Quality](../../docs/screenshots/powerbi-product-quality.png)

This page evaluates the quality and completeness of product catalog data.

Main indicators include:

- percentage of products with tags
- percentage of products with descriptions
- percentage of products with subcategory
- average safety stock by category

This section helps assess the impact of AI-assisted metadata generation.

#### 4. Sales vs Inventory Analysis

![Sales vs Stock](../../docs/screenshots/powerbi-sales-vs-stock.png)

This page connects historical sales with current inventory conditions.

Main insights include:

- units sold by product
- revenue generated
- current on-hand inventory
- safety stock levels
- difference between current stock and recommended stock

This analysis helps identify:

- high-demand products with low stock
- overstocked products with low rotation
- categories with greater stockout risk

## Data Source

The report consumes analytical datasets generated in Microsoft Fabric Lakehouse.

Pipeline overview:

- Olist Dataset → Fabric Notebook → Lakehouse → Power BI
- Dataverse → Dataflow Gen2 → Fabric Lakehouse → Power BI

## Note

The PBIX file included in this repository keeps a live connection to online data sources and is provided for demonstration and portfolio purposes.