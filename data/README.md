# Data

This project uses the **Olist Brazilian E-Commerce Dataset**.

Original dataset source:

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

The complete dataset contains multiple CSV files related to orders, customers, products, sellers, payments, reviews, and geolocation.

Due to repository size constraints, the **full dataset is not included in this repository**.

---

# Dataset Usage in This Project

The data engineering pipeline implemented in the Fabric notebooks primarily relies on the following datasets:

* `olist_orders_dataset`
* `olist_order_items_dataset`
* `olist_products_dataset`
* `olist_customers_dataset`
* `olist_sellers_dataset`
* `product_category_name_translation`

These tables contain the core information required to reconstruct the transactional sales model used in the analytical layer.

Other tables present in the original dataset (such as payments, reviews, and geolocation) are not strictly required for the analytical use cases implemented in this project.

---

# Sample Data

To keep the repository lightweight, a **sample version of the dataset** is provided.

The sample contains a small subset of rows from the main tables and is intended only for demonstration and testing purposes.

Repository structure:

```
data/
   sample/
      olist/
         olist_orders_dataset_sample.csv
         olist_order_items_dataset_sample.csv
         olist_products_dataset_sample.csv
         olist_customers_dataset_sample.csv
         olist_sellers_dataset_sample.csv
         product_category_name_translation_sample.csv
```

---

# Full Dataset

To run the full pipeline, download the complete dataset from Kaggle and place the CSV files in:

```
data/raw/
```
