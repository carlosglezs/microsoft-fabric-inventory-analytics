# Microsoft Fabric Inventory Analytics

![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-Data%20Platform-blue)
![Power BI](https://img.shields.io/badge/Power%20BI-Analytics-yellow)
![Power Apps](https://img.shields.io/badge/Power%20Apps-Application-purple)
![Power Automate](https://img.shields.io/badge/Power%20Automate-Workflows-blue)
![Spark](https://img.shields.io/badge/Spark-Data%20Engineering-orange)
![License](https://img.shields.io/badge/license-MIT-green)

An end-to-end **inventory management and demand analytics platform** built with **Microsoft Power Platform and Microsoft Fabric**.

The solution demonstrates how operational systems can be integrated with modern data platforms to deliver **inventory monitoring, catalog enrichment, and analytical insights**.

The architecture combines:

* Power Apps for operational inventory management
* Dataverse as the transactional data store
* Power Automate for workflow automation
* Microsoft Fabric Lakehouse for data engineering
* Power BI for business intelligence

---

# Architecture Overview

The platform integrates operational inventory systems with an analytical data platform built on **Microsoft Fabric**.

Operational data captured through Power Apps flows through Dataverse and automated workflows before being integrated into the Lakehouse architecture.

Historical demand data from the **Olist e-commerce dataset** is also integrated to provide analytical context.

```mermaid
flowchart LR

subgraph Operational Layer
A[Power Apps Canvas App]
B[Dataverse]
C[Power Automate Workflows]
end

subgraph Data Integration
D[Dataflow Gen2]
end

subgraph Data Platform
E[Microsoft Fabric Lakehouse]
F[Bronze Layer]
G[Silver Layer]
H[Gold Layer]
I[Fabric Notebooks]
end

subgraph External Dataset
J[Olist E-Commerce Dataset]
end

subgraph Analytics
K[Power BI Dashboards]
end

A --> B
B --> C
C --> B
B --> D
D --> E

E --> F
F --> G
G --> H

I --> E
J --> I

H --> K
```
The architecture combines operational data captured through Power Platform with analytical processing in Microsoft Fabric, enabling end-to-end inventory analytics.
---
# Semantic Model

The Power BI report is built on top of a dimensional semantic model generated in Microsoft Fabric.

The model includes:

- fact tables for orders and shipments
- dimensional tables for product, customer, seller and date
- analytical tables for inventory KPIs and product quality

![Semantic Model](docs/screenshots/semantic-model.png)
---

## Problem Statement

Many organizations struggle to connect operational inventory data with analytical insights.

Typical challenges include:

* fragmented systems
* incomplete product catalog information
* limited visibility into stock levels
* lack of integration between operations and analytics

This solution addresses these challenges by implementing:

* manages product and inventory data through a custom application
* enriches product metadata using automated workflows and AI
* integrates operational data into a modern analytics architecture
* combines inventory status with historical demand data
* delivers actionable insights through Power BI dashboards

---

# Key Features

## Operational Inventory Management

A **Power Apps Canvas App** provides the operational interface for managing products and monitoring inventory.

Users can:

* browse the product catalog
* monitor inventory levels
* create new products
* enrich product information using AI

The application stores all operational data in **Dataverse**.

![Power Apps](docs/screenshots/app-new-product.png)

---

## Automated Business Workflows

Several **Power Automate flows** automate key operational processes:

* AI-based product enrichment
* product approval workflow
* automatic inventory creation after approval
* low stock alert notifications

These workflows reduce manual work and ensure operational consistency.

---

## AI-Assisted Product Enrichment

During product creation, the application includes a **Suggest with AI** feature.

This action triggers a Power Automate workflow that analyzes the product description and automatically generates:

* a suggested product subcategory
* product tags
* an improved product description
* a recommended safety stock quantity

This significantly improves catalog quality while reducing manual effort.

---

## Data Engineering with Microsoft Fabric

Operational data is integrated into **Microsoft Fabric Lakehouse** following a **Medallion Architecture**:

**Bronze layer**

Raw ingested datasets from:

* Dataverse operational tables
* Olist e-commerce dataset

**Silver layer**

Cleaned and standardized datasets generated using Fabric notebooks.

Typical transformations include:

* schema normalization
* product mapping logic
* category alignment
* data cleansing

**Gold layer**

Curated analytical datasets optimized for reporting and dashboard consumption.

---

## Demand Analysis with Historical Data

The platform integrates the **Olist Brazilian E-Commerce Dataset** to provide historical demand context.

This enables analytical comparisons between:

* current inventory levels
* historical sales patterns
* category-level demand trends

---

## Business Intelligence with Power BI

Power BI dashboards provide insights into:

* inventory health
* safety stock monitoring
* product catalog quality
* sales vs stock relationships
* demand patterns by category

These dashboards support data-driven inventory decisions.

# Dashboard Pages

The Power BI report is structured into four analytical pages:

**Sales Analysis (Olist Dataset)**  
Analysis of historical e-commerce performance including orders, revenue and sales trends.

**Inventory Status Analysis**  
Operational inventory monitoring based on Dataverse data.

**Product Catalog Quality**  
Evaluation of catalog metadata completeness and the impact of AI enrichment.

**Sales vs Inventory**  
Comparison between historical demand and current stock levels to identify stock risks.

![Inventory Dashboard](docs/screenshots/powerbi-sales-vs-stock.png)

---

# Repository Structure

```
microsoft-fabric-inventory-analytics
│
├── README.md
├── LICENSE
├── .gitignore
│
├── app
│   └── power-apps
│       └── CanvasAppAlmacén.msapp
│
├── fabric
│   └── notebooks
│       ├── 01_olist_bronze_to_silver.ipynb
│       └── dataverse_to_fabric.ipynb
│
├── bi
│   └── powerbi
│       └── inventory-analytics-dashboard.pbix
│
├── docs
│   ├── architecture
│   │   ├── solution-architecture.md
│   │   ├── data-architecture.md
│   │   └── power-platform-architecture.md
│   │
│   ├── screenshots
│   │   ├── semantic-model.png
│   │   ├── powerbi-sales-analysis.png
│   │   ├── powerbi-inventory-analysis.png
│   │   ├── powerbi-product-quality.png
│   │   ├── powerbi-sales-vs-stock.png
│   │   ├── app-home.png
│   │   ├── app-products.png
│   │   ├── app-inventory.png
│   │   └── app-new-product.png
│   │
│   ├── dataverse-data-model.md
│   ├── power-apps-app.md
│   └── power-automate-flows.md
│
└── data
    └── sample
        ├── dataverse
        │   ├── cr723_productmasters.csv
        │   ├── cr723_inventorycurrents.csv
        │   └── cr723_productcategories.csv
        │
        └── olist
            ├── olist_orders_dataset_sample.csv
            ├── olist_order_items_dataset_sample.csv
            ├── olist_products_dataset_sample.csv
            ├── olist_customers_dataset_sample.csv
            ├── olist_sellers_dataset_sample.csv
            └── product_category_name_translation_sample.csv
```

---

# Technology Stack

## Application Layer

- Power Apps
- Dataverse
- Power Automate

## Data Platform

- Microsoft Fabric
- Lakehouse Architecture
- Apache Spark / PySpark
- Medallion Architecture

## Analytics

- Power BI

---

# Dataset

Historical demand analysis uses the **Olist Brazilian E-Commerce Dataset**.

Dataset source:

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

The dataset provides historical transaction data that enables comparisons between operational inventory and historical demand patterns.

A small sample is included in the repository for demonstration purposes.

---

# Example Use Cases

The platform enables organizations to answer questions such as:

* Which products are at risk of stockout?
* Which products may be overstocked?
* How does historical demand compare with current inventory levels?
* Which product categories require more attention?
* How complete and reliable is the product catalog?

---

# Future Improvements

Potential future extensions include:

* demand forecasting models
* automated product matching using machine learning
* inventory optimization recommendations
* integration with real e-commerce platforms
* real-time analytics and streaming data pipelines

---

# Disclaimer

This repository is intended for **demonstration and portfolio purposes**.

Sensitive data, credentials, and production-specific configurations have been removed.

---

# Author

Carlos González Sotelino

LinkedIn
https://www.linkedin.com/in/carlosglezs/

GitHub
https://github.com/carlosglezs

Email
[cargonsot@gmail.com](mailto:cargonsot@gmail.com)
