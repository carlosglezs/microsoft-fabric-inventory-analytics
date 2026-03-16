# Dataverse Data Model

The operational data layer of the platform is built using **Microsoft Dataverse**.

Dataverse stores the product catalog, inventory records, and product categorization used by the Power Apps application and the Power Automate workflows.

---

# Entity Relationship Overview

The core entities of the operational model are:

* ProductCategories
* ProductMaster
* InventoryCurrent

The relationships between these entities are designed to support product management and inventory monitoring.

```
ProductCategories
        │
        │ (1:N)
        ▼
ProductMaster
        │
        │ (1:N)
        ▼
InventoryCurrent
```

---

# ProductCategories

This table stores the available product categories used to classify items in the catalog.

Typical fields include:

* Category ID
* Category Name
* Category Description

Each category can be associated with multiple products.

---

# ProductMaster

The **ProductMaster** table stores the core information about each product in the catalog.

Key attributes include:

* SKU
* Product Name
* Category reference
* Product description
* Default safety stock quantity
* Product status
* Approval information

This table represents the central entity of the catalog.

Each product belongs to a single category but can have multiple inventory records.

---

# InventoryCurrent

The **InventoryCurrent** table stores inventory records for products.

Each record represents the current inventory state of a product in a specific context (for example, warehouse, channel, or location).

Key attributes include:

* inventory identifier
* product reference
* available quantity
* safety stock quantity
* last updated timestamp
* notification status for low stock

Multiple inventory records can exist for a single product.

This design allows the platform to support multiple inventory contexts, such as:

* multiple warehouses
* different sales channels
* regional stock distribution

---

# Data Flow Integration

The Dataverse tables are integrated with the analytical platform through **Dataflow Gen2 and Microsoft Fabric notebooks**.

Operational data is periodically ingested into the Fabric Lakehouse where it is processed through the Medallion Architecture layers.

This allows the system to combine operational inventory data with historical demand datasets.

---

# Operational Usage

The Dataverse data model supports several operational processes:

* product creation and catalog management
* product approval workflows
* automatic inventory record creation
* low stock monitoring
* AI-assisted product enrichment

These processes are implemented through the integration of Power Apps and Power Automate.
