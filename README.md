# Supermarket Sales Analysis

**Student:** Anusrita Das **|**
**Organisation:** Sapphire IQ **|**
**Project Type:** Exploratory Data Analysis and Dashboard Visualisation **|** **Tools Used:** Python, Pandas, NumPy, Matplotlib, Seaborn  **|** **Environment:** Jupyter Notebook

## 1. Project Overview

This project analyses supermarket sales data to understand product performance, outlet performance, and sales distribution across different product and outlet categories.

The objective was to identify sales patterns, compare product categories, evaluate outlet characteristics, and explore relationships between variables using Python-based data analysis and visualisation.

The project also includes a consolidated dashboard that presents the key visualisations and findings in one view.

## 2. Dataset

The dataset contains **8,523 records and 12 columns** covering product-level and outlet-level information.

The dataset includes the following fields:

- Item Identifier
- Item Weight
- Item Fat Content
- Item Visibility
- Item Type
- Item MRP
- Outlet Identifier
- Outlet Establishment Year
- Outlet Size
- Outlet Location Type
- Outlet Type
- Sales
- Rating

The analysis focused on:
- Overall sales performance
- Sales across product categories
- Sales across outlet types and location tiers
- Outlet size and establishment year comparisons
- Item fat content and sales
- Item visibility and its relationship with sales
- Sales distribution and outlier analysis

## 3. Data Preparation

The dataset was inspected and cleaned using Pandas before performing the analysis.

The following steps were carried out:

- Checked missing values across all columns.
- Identified **1,463 missing values** in the Item Weight column.
- Handled missing Item Weight values using category-level median imputation, followed by the overall median where required.
- Checked for duplicate records; **no duplicate records** were identified.
- Standardised inconsistent labels in the Item Fat Content column.
- Reviewed column data types and descriptive statistics.
- Prepared the cleaned dataset for further analysis and visualisation.

After preparation, the dataset contained 8,523 records, 16 product categories, and 4 outlet types.

## 4. KPI Definitions

The following metrics were used to summarise the dataset:

| KPI | Definition |
|---|---|
| Total Records | Count of rows in the dataset |
| Total Sales | Sum of the Sales column |
| Average Sales | Mean of the Sales column |
| Product Categories | Count of unique Item Type values |
| Outlet Types | Count of unique Outlet Type values |
| Duplicate Records | Count of duplicated rows |
| Average Item Visibility | Mean of the Item Visibility column |

**Key calculations:**

- Total Sales = `SUM(Sales)`
- Average Sales = `MEAN(Sales)`
- Total Records = `COUNT(rows)`
- Product Categories = `NUNIQUE(Item Type)`
- Outlet Types = `NUNIQUE(Outlet Type)`
- Duplicate Records = `COUNT(duplicated rows)`

## 5. Dashboard Preview

The dashboard consolidates the major visualisations from the Python analysis into a single overview.

![Supermarket Sales Dashboard](screenshots/Supermarket_Sales_Dashboard.png)

The dashboard includes:
- Total sales by product category
- Total sales by outlet type
- Total sales by outlet location tier
- Total sales by outlet size
- Sales by outlet type and item fat content
- Total sales by outlet establishment year
- Sales by item type across outlet types
- Item visibility versus sales
- Distribution of sales
- Total sales by item fat content

## 6. Key Findings

The analysis revealed the following patterns:

1. **Leading product category:** Fruits and Vegetables generated the highest category sales, contributing approximately ₹178,124, followed closely by Snack Foods.

2. **Outlet performance:** Supermarket Type1 recorded the highest sales among outlet types, generating approximately ₹787,550.

3. **Location performance:** Tier 3 outlets recorded the highest total sales across the three outlet location tiers, contributing approximately ₹472,133.

4. **Product fat content:** Low Fat products generated higher total sales than Regular products in the dataset.

5. **Item visibility:** The correlation between Item Visibility and Sales was approximately -0.0013, indicating virtually no linear relationship between these two variables.

## 7. Recommendations

Based on the analysis, the following actions could be considered:

1. **Prioritise high-performing categories:** Maintain product availability and inventory planning for leading categories such as Fruits and Vegetables and Snack Foods.

2. **Evaluate outlet-level strategies:** Study the operational and product-mix characteristics of Supermarket Type1 outlets to understand the factors contributing to their higher sales.

3. **Review product visibility strategies:** Since item visibility showed almost no linear correlation with sales, visibility improvements should be evaluated alongside other factors such as product category, pricing, and outlet characteristics.

## 8. How to Use the Dashboard

The dashboard presents a consolidated visual summary of the Supermarket Sales Analysis performed using Python.

The dashboard can be viewed through the dashboard image or PDF provided in the `screenshots` folder.

**KPI metrics provide an overview of:**

- Total Sales
- Average Sales
- Total Records
- Product Categories
- Outlet Types

**Visual analysis areas allow users to explore:**

- Total sales by product category.
- Sales performance across outlet types.
- Sales distribution across outlet location tiers.
- Sales performance by outlet size.
- Sales by outlet type and item fat content.
- Sales trends by outlet establishment year.
- Item type sales comparisons across outlet types.
- Relationship between item visibility and sales.
- Distribution of sales values.
- Sales comparison between Low Fat and Regular products.

Users can refer to the dashboard image for a quick overview or access the PDF for a document-friendly version. The Jupyter Notebook provides the complete Python workflow, including data preparation, descriptive statistics, exploratory data analysis, correlation analysis, and individual visualisations.

## 9. Limitations

- The analysis is based on the available dataset and its recorded variables.
- The dataset does not provide a transaction date suitable for a monthly or daily sales trend analysis.
- Item visibility and sales correlation indicates linear association only and does not establish causation.

## Conclusion

This project provided an opportunity to apply Python-based data cleaning, exploratory data analysis, descriptive statistics, correlation analysis and data visualisation to a supermarket sales dataset.

The findings highlight differences in product category performance, outlet performance and sales distribution, providing a foundation for data-driven business observations and recommendations.
