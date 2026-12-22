# Excel Inventory Management & Stock Optimization Analysis

## Project Overview

This project focuses on analyzing inventory data using Microsoft Excel to evaluate stock availability, inventory valuation, product movement, supplier contribution, warehouse distribution, and inventory risks.

An interactive Excel dashboard was developed to help users monitor inventory performance, identify products requiring replenishment, and understand potential inventory issues through KPI cards, charts, and slicers.

## Business Objectives

- Evaluate overall inventory levels and inventory value.
- Identify products with low stock and products that are out of stock.
- Determine replenishment requirements and suggested reorder quantities.
- Analyze inventory contribution across product categories and suppliers.
- Compare inventory distribution across warehouse locations.
- Identify slow-moving products and potential inventory risks.
- Highlight products requiring expiration-date or order-date review.

## Dataset

**Dataset:** Grocery Inventory and Sales Dataset  
**Source:** [GitHub Dataset Repository](https://github.com/vanchameghamshreddy-glitch/Grocery-Inventory-and-Sales-Dataset)  
**Records:** 990  
**Original Columns:** 16

The dataset contains product details, stock quantities, reorder levels, pricing, sales volume, inventory turnover, supplier information, warehouse locations, and relevant dates.

*Note: The dataset is synthetic and is used for portfolio and analytical practice purposes.*

## Tools & Technologies

- Microsoft Excel
- Power Query
- Excel Tables
- PivotTables and PivotCharts
- Excel Formulas
- Interactive Slicers
- Data Cleaning and Transformation
- Inventory Analysis and Dashboard Reporting

## Data Cleaning & Preparation

Power Query was used to prepare the dataset for analysis.

Key activities included:

- Assigned appropriate data types to text, numeric, and date columns.
- Replaced the missing category value with `Uncategorized`.
- Checked for duplicate Product IDs.
- Checked numeric fields for missing, zero, and negative values.
- Trimmed and cleaned relevant text columns.
- Examined date inconsistencies between Date Received, Last Order Date, and Expiration Date.
- Created a `Date_Quality_Status` field to identify records requiring date review.

Original date values were retained, and inconsistent records were flagged rather than deleted or silently modified.

## Calculated Columns

Additional analytical fields were created to support inventory monitoring:

| Column | Purpose |
|---|---|
| Inventory_Value | Calculates stock quantity multiplied by unit price. |
| Stock_Status | Classifies products as Out of Stock, Low Stock, or Sufficient Stock. |
| Reorder_Required | Identifies products that require replenishment. |
| Suggested_Reorder_Qty | Calculates the additional quantity suggested for replenishment. |
| Expiry_Status | Classifies expiration status and identifies dates requiring review. |
| Stock_Movement | Categorizes products based on inventory turnover rate. |
| Inventory_Risk | Identifies potential inventory and replenishment risks. |

Additional numerical flag columns were created to support interactive KPI calculations.

## Key Analysis Performed

1. **Category-wise Inventory Analysis** – Examined inventory value, stock quantity, and product count across categories.
2. **Supplier-wise Inventory Analysis** – Evaluated inventory value and stock contribution by supplier.
3. **Warehouse-wise Inventory Analysis** – Compared stock quantities and inventory value across warehouse locations.
4. **Stock Movement Analysis** – Classified products into slow, moderate, and fast-moving categories.
5. **Stock Replenishment Analysis** – Identified products requiring replenishment and their suggested reorder quantities.
6. **Inventory Risk Analysis** – Evaluated products based on expiration status, stock availability, and movement classification.

## Interactive Dashboard

The Excel dashboard includes:

- 8 KPI cards for inventory monitoring.
- 6 charts covering inventory value, stock movement, inventory risk, suppliers, warehouses, and replenishment.
- 4 interactive slicers:
  - Category
  - Supplier
  - Warehouse Location
  - Stock Status
- Dynamic KPI cards that respond to slicer selections.
- A report generation date and dataset information.

## Project Assumptions & Limitations

- The dataset is synthetic and may not represent actual business operations.
- Inventory movement classifications use project-defined turnover thresholds:
  - Slow Moving: below 2
  - Moderate Moving: 2 to below 5
  - Fast Moving: 5 or above
- Expiry status is calculated using the current date and updates over time.
- Records with inconsistent date relationships are flagged for review; original dates are preserved.
- The dataset does not contain detailed historical delivery or transaction records. Therefore, supplier delivery performance and historical stock movement trends are outside the scope of this analysis.

## Project Structure

```text
Excel-Inventory-Management-Analysis/
│
├── Inventory_Management_Analysis.xlsx
├── README.md
│
└── Screenshots/
    ├── Inventory_Dashboard.png
    ├── Category_Analysis.png
    ├── Supplier_Analysis.png
    └── Stock_Risk_Analysis.png
```

## Key Skills Demonstrated

- Excel Data Analysis
- Data Cleaning and Transformation
- Power Query
- Inventory KPI Development
- PivotTables and PivotCharts
- Excel Formulas
- Interactive Dashboard Development
- Business Data Interpretation
