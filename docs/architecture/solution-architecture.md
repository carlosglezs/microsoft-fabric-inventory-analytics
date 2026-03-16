# Solution Architecture

This document describes the overall architecture of the **Microsoft Fabric Inventory Analytics** platform.

The solution integrates operational systems built with **Microsoft Power Platform** with an analytical data platform implemented in **Microsoft Fabric**.

The architecture connects operational inventory management with historical demand analytics and business intelligence.

---

# High Level Architecture

The platform combines two main data pipelines:

1. **Operational inventory analytics** based on Power Apps and Dataverse
2. **Historical demand analytics** based on the Olist e-commerce dataset

Both pipelines converge in **Microsoft Fabric Lakehouse**, where the analytical model is prepared and later consumed in Power BI dashboards.

---

# Architecture Diagram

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

---

# Operational Layer

The operational part of the platform is built using **Microsoft Power Platform**.

### Power Apps

A Canvas App provides the user interface for managing products and monitoring inventory.

Users can:

* browse the product catalog
* monitor inventory levels
* create new products
* enrich product information using AI

### Dataverse

Dataverse acts as the operational database of the solution.

Key tables include:

* ProductMaster
* InventoryCurrent
* ProductCategories

### Power Automate

Several flows automate business processes:

* AI product enrichment
* product approval workflow
* low stock alerting
* automatic inventory creation

---

# Data Platform

The analytical layer is implemented in **Microsoft Fabric Lakehouse**.

The architecture follows a **Medallion Architecture pattern**.

### Bronze Layer

Raw ingested datasets from:

* Dataverse operational data
* Olist dataset

### Silver Layer

Cleaned and standardized datasets created using Fabric notebooks.

### Gold Layer

Curated analytical datasets optimized for reporting.

---

# Analytics Layer

The final analytical layer is implemented in **Power BI**.

Power BI dashboards provide insights into:

* inventory health
* product catalog quality
* historical sales patterns
* demand vs stock comparisons
