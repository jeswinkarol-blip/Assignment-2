# Assignment-2
# Data Cleaning and Transformation

An Excel-based data cleaning project that prepares a product inventory dataset for consistent reporting and analysis. The workbook includes an **Instructions** sheet outlining the tasks and a **Dataset** sheet containing product records and the transformed fields.

## Project overview

The exercise focuses on common data-quality issues, including missing values, inconsistent text, duplicates, date parsing, and presentation formatting.

### Cleaning and transformation tasks

1. **Handle missing values**
   - Check the price column and use mean-value imputation where appropriate.
   - Assign a consistent placeholder to unavailable categories.
2. **Standardize text**
   - Correct inconsistent product names and category spelling using Find and Replace.
3. **Remove duplicates**
   - Identify and remove duplicate records based on all columns.
4. **Split and combine fields**
   - Extract **Manufacturing Date** and **Country Code** from the encoded **Product ID**.
   - Combine **Brand Name** and **Product Name** into **Product Brand**.
5. **Format values**
   - Display prices as US-dollar currency and dates as `DD-MM-YYYY`.
6. **Apply conditional formatting**
   - Use data bars to compare prices visually.
   - Highlight records whose category is **Electronics**.

## Dataset

The `Dataset` worksheet contains these columns:

| Column | Description |
| --- | --- |
| Product ID | Encoded identifier with date and country components |
| Product Name | Name of the product |
| Brand Name | Product manufacturer or brand |
| Price ($) | Unit price in US dollars |
| Quantity | Inventory quantity |
| Category | Product category or `Unavailable` placeholder |
| Manufacturing Date | Date extracted from the identifier |
| Country Code | Two-letter country code |
| Product Brand | Combined brand and product name |

## Tools used

- **Microsoft Excel**
- Find and Replace
- Duplicate removal
- Text splitting and concatenation
- Cell number formatting and conditional formatting

## How to explore the project

1. Download `Assignment 2 - Data Cleaning and Transformation.xlsx` from this repository.
2. Open the workbook in Microsoft Excel.
3. Review the **Instructions** worksheet for the assignment requirements.
4. Open **Dataset** to examine the product records, derived columns, and conditional formatting.

## Key takeaways

This project demonstrates practical Excel techniques for creating more consistent, readable, and analysis-ready inventory data. It also shows how formatting rules can make patterns in a dataset easier to spot.

- `Assignment 2 - Data Cleaning and Transformation.xlsx` — project workbook containing the instructions and dataset.

