# Power Apps Application

This directory contains the **Power Apps Canvas application** used as the operational interface of the platform.

The application connects to Microsoft Dataverse to manage products and inventory.

---

# Application Overview

The application allows users to interact with the product catalog and monitor inventory conditions.

Key capabilities include:

* browsing product catalog
* creating new products
* monitoring inventory
* viewing enriched product metadata
* interacting with automated workflows

---

# Main Screens

The application includes several key screens.

### Home

![App Home](screenshots/app-home.png)

Provides an overview of the application and quick access to main functions.

### My Products

![Products](screenshots/app-products.png)

Displays the product catalog and allows users to explore product records.

### Inventory

![Inventory](screenshots/app-inventory.png)

Shows inventory information associated with the products.

Users can view stock levels and monitor inventory conditions.

### New Product

![New Product](screenshots/app-new-product.png)

Allows users to create new product records.

During product creation, users can trigger AI enrichment flows to automatically generate metadata such as subcategory, tags, improved descriptions, and recommended safety stock.

---

# Integration with Dataverse

The application uses Dataverse as the backend data store.

Key tables used:

* ProductMaster
* InventoryCurrent
* ProductCategories

---

# Integration with Power Automate

Several actions within the application trigger Power Automate flows.

These flows automate:

* AI product enrichment
* product approval processes
* automatic inventory record creation
* inventory monitoring and notifications

This integration enables a seamless operational workflow across the platform.
