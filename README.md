# 💹 Company Sales Dashboard | Power BI Data Modelling

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Data Modelling](https://img.shields.io/badge/Schema-Star%20Schema-success?style=for-the-badge)
![RLS](https://img.shields.io/badge/Security-Row--Level%20Security-blue?style=for-the-badge)

## Project Overview

This project focuses on designing and implementing a structured data model in **Microsoft Power BI** to analyze company sales, customer activity, inventory, order processing, marketing campaigns, and revenue targets.

The primary objective was to transform a complex, fragmented relational data structure into an organized dimensional model using multiple fact and dimension tables. A **Star Schema-based approach** was implemented to establish meaningful relationships, improve data organization, eliminate ambiguity, and enable efficient analytical reporting.

The project also includes a dedicated Date Dimension (`dim_date`), a centralized `_measures` table for reusable DAX calculations, and dynamic **Row-Level Security (RLS)** to support region-based data access control.

---

## Project Objectives

- Transform a complex relational data model into a structured dimensional model.
- Design multiple fact and dimension tables with clear grain and purpose.
- Implement a Star Schema-based data modelling approach.
- Establish appropriate one-to-many (`1:*`) relationships between fact and dimension tables.
- Create a centralized Date Dimension (`dim_date`) connected across all relevant fact tables.
- Develop reusable DAX measures for business performance analysis.
- Implement dynamic Row-Level Security (RLS) for region-based data access.
- Build an interactive dashboard for sales, campaign, and operational monitoring.

---

## Data Modelling Transformation

### 1. Before: Uncleaned / Raw Model

The initial raw dataset contained fragmented, uncleaned tables (`ORDERS_2025`, `ORDERS_2026`, `CUST_MASTER`, `INVOICES`, `CAMPAIGN_LOG`, `order_line_items`, `shipments`, `payments`, `inventory`, `exchange_rates`, etc.) with generic headers (`Column1`, `Column2`), disconnected entities, and complex relational links unsuitable for direct reporting.

**Screenshot:** `https://github.com/Vivek-3130/Power_BI_Data_Modelling/blob/main/Uncleaned_Model.jpg`

![Uncleaned Raw Model](https://github.com/Vivek-3130/Power_BI_Data_Modelling/blob/main/Uncleaned_Model.jpg)

### 2. After: Cleaned Star Schema Architecture

The raw model was transformed into a clean, structured **Star Schema** organized into dedicated **Dimension**, **Fact**, and **Supporting** tables.

**Screenshot:** `https://github.com/Vivek-3130/Power_BI_Data_Modelling/blob/main/Cleaned_Modelling.jpg`

![Data Model Architecture](https://github.com/Vivek-3130/Power_BI_Data_Modelling/blob/main/Cleaned_Modelling.jpg)

---

## Data Modelling Architecture

### 1. Dimension Tables

Dimension tables provide descriptive attributes that support filtering, grouping, and analyzing business transactions.

| Dimension Table | Key Attributes & Purpose |
|---|---|
| `dim_customer` | `customer_name`, `payment_terms`, `phone`, `region`, `segment`, `street` |
| `dim_geo` | `geo_key`, `city`, `region` — Geographical hierarchy for regional reporting |
| `dim_order_flags` | `flag_key`, `channel`, `order_channel` — Order channel classification |
| `dim_product` | `brand`, `category`, `price` — Product catalog attributes |
| `dim_campaign` | `campaign_key`, `campaign name`, `budget` — Marketing campaign metadata |
| `dim_date` | `date`, `month`, `year` — Centralized calendar table for time-based analysis |

### 2. Fact Tables

Fact tables contain transactional, date-event, and numerical business information.

| Fact Table | Key Attributes & Purpose |
|---|---|
| `fact_sales` | `bill_to_city_key`, `customer_id`, `flag_key`, `cost`, `discount_pct` |
| `fact_inventory` | `product_key`, `month`, `units` — Monthly product inventory availability |
| `fact_order_processing_dates` | `order_id`, `customer_id`, `order_date`, `invoice_date`, `delivery_date` |
| `fact_promotion_campaign` | `campaign_key`, `product_key` — Campaign-to-product promotional mapping |
| `fact_campaign_spend` | `campaign_key`, `date`, `clicks`, `impressions`, `spend` |
| `fact_sales_targets` | `date`, `target_revenue` — Monthly sales and revenue targets |

### 3. Supporting Tables

- `_measures`: Dedicated table to organize and manage all DAX measures cleanly.
- `security`: Supporting table containing `region` and `user_email` mappings for implementing Row-Level Security.

---

## Data Modelling Implementation

### Star Schema Design

- Restructured the fragmented relational model into a clean dimensional structure separating facts and dimensions.
- Established one-to-many (`1:*`) relationships between dimension and fact tables wherever applicable.
- Configured cross-filter directions strategically to ensure accurate analytical filtering across tables.
- Used shared (conformed) dimensions such as `dim_date`, `dim_customer`, and `dim_product` to connect multiple business processes.

### Centralized Date Dimension (`dim_date`)

Created a dedicated `dim_date` table containing:

- `date`
- `month`
- `year`

Connected `dim_date` across relevant fact tables (`fact_sales_targets`, `fact_campaign_spend`, `fact_inventory`, `fact_order_processing_dates`, etc.) to enable consistent time-intelligence analysis across monthly revenue targets, campaign spending, and order processing timelines.

### DAX Measures (`_measures`)

Created a dedicated `_measures` table to keep all business calculations organized and reusable:

| Measure | Purpose |
|---|---|
| `total_sales` | Calculates overall sales revenue |
| `total_orders` | Calculates the total number of orders |
| `avg_process_time(days)` | Calculates average order processing turnaround time in days |
| `base_total_customers` | Represents the total customer base count |
| `total_active_customers` | Calculates the count of active transacting customers |

---

## Row-Level Security (RLS)

Implemented dynamic **Row-Level Security (RLS)** using the `security` mapping table (`region` and `user_email`) to ensure users only view data for their assigned region.

### RLS Validation Example

When testing the **`Regional Access`** role in Power BI Desktop as **`nora.adel@arka.com`** (mapped to **North America**), all KPI cards dynamically filter to reflect only that region:

| KPI Metric | Global View (Asia Pacific / Unfiltered) | RLS Filtered View (`nora.adel@arka.com` — North America) |
|---|---|---|
| **Total Sales** | `527K` | `97K` |
| **Total Orders** | `80` | `11` |
| **Avg Process Time (Days)** | `33` | `30` |
| **Base Total Customers** | `60` | `11` |
| **Total Active Customers** | `47` | `7` |
| **Viewer's Region** | `Asia Pacific` | `North America` |

**Screenshot:** `https://github.com/Vivek-3130/Power_BI_Data_Modelling/blob/main/RLS.jpg`

![Row-Level Security Validation](https://github.com/Vivek-3130/Power_BI_Data_Modelling/blob/main/RLS.jpg)

---

## Dashboard & Business Analysis

The final dashboard provides an executive overview of company performance through KPI cards, target tables, campaign breakdowns, and channel fulfillment visuals.

**Screenshot:** `https://github.com/Vivek-3130/Power_BI_Data_Modelling/blob/main/Dashboard.jpg`

![Company Sales Dashboard](https://github.com/Vivek-3130/Power_BI_Data_Modelling/blob/main/Dashboard.jpg)

### Key Performance Indicators

- **Total Sales:** `527K`
- **Total Orders:** `80`
- **Average Processing Time:** `33 Days`
- **Base Total Customers:** `60`
- **Total Active Customers:** `47`
- **Viewer's Region:** `Asia Pacific`

### Dashboard Visualizations

**1. Target Revenue Per Month (`target_revenue_per_month`)**

- Tracks monthly revenue targets across **2025 (Qtr 1–4)** and **2026 (Qtr 1–2)**.
- Provides Year, Quarter, and Month-level hierarchical breakdowns.
- Total cumulative target revenue tracked: **`552,000`**.

**2. Campaign Statistics (`campaign_statistics`)**

- Compares campaign budgets, actual spending, and clicks generated across marketing initiatives:
  - **Spring Launch 2026** | Budget: `12,000` | Spend: `12,143.87` | Clicks: `53,405`
  - **Summer Sale** | Budget: `15,000` | Spend: `14,607.66` | Clicks: `45,435`
  - **Spring Launch** | Budget: `8,000` | Spend: `7,625.36` | Clicks: `45,218`
  - **Back to School** | Budget: `9,000` | Spend: `9,209.84` | Clicks: `38,767`
  - **New Year Clearance** | Budget: `7,000` | Spend: `7,188.62` | Clicks: `25,633`
- **Total:** Budget `81,000` | Spend `78,840.65` | Clicks `223,744`.

**3. Orders Per Channel (`order_per_channel(status)`)**

- Stacked bar visualization showing total orders across four sales channels: **Field Sale**, **Online Store**, **Retail Partner**, and **Wholesale**.
- Segmented by order fulfillment status: **Delivered**, **Processing**, and **Shipped**.

---

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query (Data Cleaning & Transformation)
- DAX (Data Analysis Expressions)
- Dimensional Modelling & Star Schema Architecture
- Relationship Management & Date Dimension
- Row-Level Security (RLS)
- Microsoft Excel (`https://github.com/Vivek-3130/Power_BI_Data_Modelling/blob/main/dataset.xlsx`)

---

## Repository Structure

```text
├── Data_Modelling.pbix          # Power BI project file
├── dataset.xlsx                 # Raw source dataset
├── Uncleaned_Model.webp         # Original uncleaned relational model screenshot
├── Cleaned_Modelling.webp       # Final Star Schema data model screenshot
├── RLS.webp                     # Row-Level Security validation screenshot
├── Dashboard.webp               # Final Company Sales Dashboard screenshot
└── README.md                    # Project documentation
