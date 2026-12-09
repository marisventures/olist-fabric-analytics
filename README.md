# Olist End-to-End Analytics - Part 1: Data Engineering Pipeline

## 📌 Project Overview
This repository contains the data ingestion, cleaning, and modeling pipeline for the Olist Brazilian E-Commerce dataset using **Microsoft Fabric**. The architecture follows the Medallion (Bronze/Silver/Gold) approach.

## 🏗️ Architecture
- **Bronze Layer**: 9 raw CSV files ingested from Kaggle and stored as Delta tables.
- **Silver Layer**: Data cleaned (nulls removed, duplicates dropped, dates cast to timestamps, typo columns fixed). Validated using **8 Great Expectations (GX)** data quality checks.
- **Gold Layer**: Star Schema built for analytics.
  - **Fact**: `gold_fact_order_items`
  - **Dimensions**: `gold_dim_customer`, `gold_dim_seller`, `gold_dim_product`, `gold_dim_date`

## 📁 Repository Structure
- `notebooks/`: Contains the exported PySpark `.ipynb` files.
- `requirements.txt`: Python dependencies required to run the notebook.
- `README.md`: Project documentation.

## 🚀 How to Run
1. Create a Microsoft Fabric Workspace and Lakehouse.
2. Upload the 9 Olist CSVs to `Files/Bronze/olist/`.
3. Import the `.ipynb` notebook into Fabric and attach it to your Lakehouse.
4. Install the required packages by running `!pip install -r requirements.txt` in a notebook cell.
5. Run the cells sequentially to build the Bronze, Silver, and Gold layers.

## 📊 Data Quality (Great Expectations)
We implemented 8 data quality checks. Example checks include:
- `order_id` must not be null and must be unique.
- `price` must be greater than 0.
- `review_score` must be between 1 and 5.
- `customer_id` must be unique.
*(All 8 checks passed successfully).*

## Day 2 Updates
- Created Semantic Model with DAX measures (GMV, AOV, Total Orders, Revenue per Seller).
- Built a 3-page Power BI report (Executive Summary, Diagnostics, Drilldown).
- Statistical Analysis: Late deliveries drop review scores from 4.29 to 2.57 (p-value = 0.0).
- Set up Row-Level Security (RLS) for the state of São Paulo (SP).
