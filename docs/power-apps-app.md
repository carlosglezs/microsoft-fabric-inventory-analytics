# Inventory Management Canvas App

The **Inventory Management Canvas App** is the operational interface of the solution.
It allows users to manage the product catalog and monitor inventory levels through a simple and centralized interface built with **Microsoft Power Apps**.

The application connects directly to **Dataverse**, which stores the operational data used by the platform.

---

# Purpose of the Application

The main objective of the application is to provide a user-friendly interface for interacting with the product catalog and inventory system.

Through this interface, users can:

* browse the product catalog
* monitor inventory levels
* register new products
* enrich product information using AI

The application acts as the entry point for operational data that later feeds the analytical layer implemented in **Microsoft Fabric**.

---

# Data Integration

The application uses **Dataverse** as its backend database.

Key tables used by the application include:

* `ProductMaster`
* `InventoryCurrent`
* `ProductCategories`

These tables store the product catalog, inventory status, and product classification structure used throughout the platform.

The data stored in Dataverse is later integrated into Microsoft Fabric through **Dataflow Gen2 and Fabric notebooks**, enabling analytical processing and reporting.

---

# Application Screens

The application is organized into several screens designed to simplify product and inventory management.

## Home Screen

The Home screen acts as the main navigation hub of the application.

From this screen, users can access the main functional areas of the system.

Typical navigation options include:

* product catalog
* inventory overview
* new product creation

---

## Product Catalog

This screen displays the list of products stored in the catalog.

Users can browse product information including:

* product name
* category
* brand
* tags
* description
* safety stock configuration

The catalog provides a centralized overview of all products registered in the system.

---

## Inventory Monitoring

The inventory screen displays the current inventory records stored in Dataverse.

Users can view information such as:

* available stock
* safety stock level
* last update timestamp
* associated product

This screen provides operational visibility into the current stock situation.

---

## New Product Screen

The **New Product** screen allows users to register new products in the catalog.

Users provide an initial product description and basic metadata, which can then be enriched using artificial intelligence.

### AI Enrichment

The application includes a **"Suggest with AI"** button.

When triggered, this action calls a **Power Automate workflow** that analyzes the product description and generates structured catalog information.

The AI enrichment process automatically produces:

* a suggested product subcategory
* product tags
* an improved product description
* a recommended safety stock quantity

These values can then be reviewed and stored in Dataverse when the product is saved.

This feature improves catalog quality while reducing the manual effort required during product creation.

---

# Integration with Power Automate

The application interacts with several Power Automate workflows.

These workflows automate business processes related to product lifecycle and inventory management.

Examples include:

* AI-based product enrichment
* product approval workflow
* automatic inventory creation
* low stock alerting

By integrating the application with automation workflows, the platform ensures that operational processes remain consistent and scalable.

---

# Role in the Overall Architecture

Within the overall platform architecture, the Power Apps application serves as the **operational entry layer**.

The workflow can be summarized as follows:

Power Apps
↓
Dataverse
↓
Power Automate workflows
↓
Microsoft Fabric (Lakehouse)
↓
Power BI analytics

This architecture allows operational data captured in the application to be transformed into analytical insights.

---

# Design Philosophy

The application was designed with the following principles:

* simplicity for operational users
* structured product catalog management
* automation of repetitive processes
* integration with analytical platforms

By combining Power Apps, Dataverse, Power Automate, and Microsoft Fabric, the solution demonstrates how operational applications can be directly integrated with modern data platforms.
