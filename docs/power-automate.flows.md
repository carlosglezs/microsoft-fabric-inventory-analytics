# Power Automate Workflows

Power Automate flows play a central role in automating business processes within the platform.

The workflows enrich product data, control product approval processes, monitor inventory incidents, and ensure that inventory records are created automatically.

---

# AI Product Enrichment Flow

One of the most innovative components of the solution is the integration of AI into the product creation process.

This flow analyzes the product description provided by the user and automatically generates structured catalog information.

## Generated attributes

The AI process produces:

* suggested product subcategory
* product tags
* improved product description
* recommended safety stock quantity

This enrichment improves catalog quality and reduces manual work.

---

# Product Approval Flow

This workflow manages the product approval process.

When a product changes its status to **Pending for approval**, the system automatically starts an approval request.

The reviewer receives key information about the product, including:

* SKU
* category

If the product is approved:

* the product status is updated
* the approval user is recorded
* the approval timestamp is stored

This ensures governance over the product catalog.

---

# Low Stock Alert Flow

This flow continuously monitors inventory levels.

When the available quantity falls below the defined safety stock threshold, the system automatically generates a notification.

To prevent duplicate alerts, the system uses a flag that indicates whether a notification has already been sent.

If stock levels recover, the flag is reset, allowing the system to trigger alerts again in the future.

---

# Automatic Inventory Creation

When a product is approved, the system automatically creates an initial inventory record.

This ensures that every approved product has a corresponding inventory entry.

The created record includes:

* inventory identifier
* initial stock quantity
* safety stock level
* timestamp
* relational link to the product

This automation guarantees consistency between the product catalog and the inventory system.
