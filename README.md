# E-Commerce Analytics Project

An analysis of UK online retail transactions using Excel, PostgreSQL and Power BI. The dashboard includes country and invoice-date slicers, KPI cards, a monthly trend and a country comparison.

## Files
`datasets.zip` contains raw and cleaned CSVs. The Excel workbook contains cleaning notes. The SQL script has analysis queries; the PBIX is the interactive dashboard; `monthly_line_values.csv` is a monthly export.

## Data
Source: Kaggle E-Commerce Data by carrie1 (https://www.kaggle.com/datasets/carrie1/ecommerce-data), based on UCI Online Retail by Daqing Chen (https://doi.org/10.24432/C5BW33), licensed CC BY 4.0.
License: https://creativecommons.org/licenses/by/4.0/ . The cleaned copy removes 5,268 exact duplicates, leaving 536,641 rows. Identical rows may be legitimate repeats. Missing IDs and descriptions, returns and adjustments were retained.

## Reproduce
Extract the ZIP. Import the cleaned UTF-8 CSV with headers into PostgreSQL as `retail_lines`, then run the SQL script. Use columns in this order: invoice_no, stock_code, description, quantity, invoice_date, unit_price, customer_id, country.
Use text for IDs and descriptions, integer for quantity, timestamp for invoice_date and numeric for unit_price. Map blank customer IDs to NULL. In Power BI Desktop, change the CSV source to the extracted cleaned CSV before refreshing on another computer.

## Interpretation
Net line value sums quantity times unit price over all lines, including returns and adjustments; it is not audited revenue. Positive metrics use quantity > 0 and unit price > 0. Customer metrics exclude missing IDs. December 2011 is partial.




