# 📊 Power BI Assignment 1 – E-Commerce Sales Analysis

## 📌 Project Overview

This project demonstrates data transformation, data cleaning, data merging, aggregation, and data modeling using **Microsoft Power BI**.

The objective is to prepare e-commerce sales data for analysis by transforming multiple datasets, combining related information, creating summary tables, and establishing relationships between tables.

## 🎯 Project Objectives

- Import multiple CSV datasets into Power BI.
- Clean and transform data using Power Query Editor.
- Merge tables using common identifiers.
- Identify missing values and duplicate records.
- Apply sorting and filtering techniques.
- Create grouped and aggregated summary tables.
- Establish relationships between tables using Model View.

## 📂 Dataset Description

The project uses three CSV files:

| Dataset | Description |
|---|---|
| `List of Orders.csv` | Contains order dates, customer names, states, cities, and order IDs. |
| `Order Details.csv` | Contains order amounts, profits, quantities, categories, and sub-categories. |
| `Sales target.csv` | Contains monthly sales targets for different product categories. |

## 🛠️ Tools & Technologies

- Microsoft Power BI Desktop
- Power Query Editor
- Data Modeling
- CSV Datasets

## 🔄 Tasks Completed

### 1. Data Import

- Imported all three CSV datasets into Power BI.
- Opened the datasets in Power Query Editor for transformation.

### 2. Data Transformation

Performed the following transformations:

- Retained the first 500 rows from the `List of Orders` table.
- Changed `Order Date` to the Date data type.
- Converted `Amount` and `Target` columns to Fixed Decimal Number.
- Applied Proper Case formatting to `CustomerName`.
- Merged `City` and `State` into a new column named `Location`, using the format `City, State`.
- Created a custom column named `Profit Margin` using Profit divided by Amount.
- Created a conditional column named `Profit Status`:
  - Loss – Profit less than 0.
  - Break-Even – Profit equal to 0.
  - Profit – Profit greater than 0.

### 3. Data Merging

- Merged `List of Orders` and `Order Details` using `Order ID`.
- Created a new combined table named `Orders Data`.

### 4. Handling Missing Values & Duplicates

- Checked the datasets for missing values.
- Identified duplicate records.
- Considered appropriate handling strategies.
- Distinguished repeated Order IDs from duplicate records, since an order can contain multiple product line items.

### 5. Sorting and Filtering

- Sorted `Order Date` in descending order to view recent orders.
- Filtered the data to focus on Tamil Nadu for regional analysis.

### 6. Grouping and Aggregation

Created separate summary tables using the Group By feature in Power Query.

| Summary Table | Grouping Column | Calculation |
|---|---|---|
| `Order ID Count` | Order ID | Count Rows |
| `Avg Profit Category` | Category | Average Profit |
| `Amount SubCategory` | Sub-Category | Total Amount |
| `Monthly Sales Target` | Month of Order Date | Total Target |

### 7. Data Modeling

Created relationships between the original datasets:

| Tables | Common Column | Relationship |
|---|---|---|
| List of Orders – Order Details | Order ID | One-to-Many (1:*) |
| Order Details – Sales target | Category | Many-to-Many (*:*) |

Both required relationships were configured as active relationships.

## 📊 Key Learning Outcomes

Through this assignment, I gained practical experience in:

- Importing and transforming datasets.
- Using Power Query for data cleaning.
- Creating custom and conditional columns.
- Merging tables using common columns.
- Identifying missing and duplicate records.
- Applying sorting and filtering techniques.
- Performing grouping and aggregation.
- Building relationships between tables in Power BI.

## 📁 Project Files

Suggested repository structure:

```text
Power-BI-Assignment-1/
│
├── README.md
│
├── Dataset/
│   ├── List of Orders.csv
│   ├── Order Details.csv
│   └── Sales target.csv
│
├── Power BI File/
│   └── E-Commerce Sales Analysis.pbix
```

*Add the actual PBIX file, datasets, and screenshots to the repository if you intend to include them.*

## 👩‍💻 Project Information

**Project:** Power BI Assignment 1 – Data Transformation & Data Modeling  
**Domain:** E-Commerce Sales Analysis  
**Tool:** Microsoft Power BI Desktop  
**Focus:** Data Transformation, Data Cleaning, Data Aggregation & Data Modeling

---

✨ **Conclusion**

This assignment provided hands-on experience in preparing and modeling e-commerce data using Power BI. It strengthened my understanding of Power Query transformations, data aggregation, and relationships between multiple datasets.
