# Superstore Sales Dashboard (Excel)

An interactive Excel dashboard that analyzes 9,800 Superstore order lines (2015–2018) to show sales trends, top categories, regions and states, and customer segments.

![Dashboard](images/Dashboard.png)

## Business questions
- How did sales change over time, and is there seasonality?
- Which categories, sub-categories, regions and states drive sales?
- Which customer segments matter most?
- Is growth coming from more orders or from larger orders?

## Dataset
- Source: [Kaggle - rohitsahoo/sales-forecasting](https://www.kaggle.com/datasets/rohitsahoo/sales-forecasting)
- 9,800 rows and 18 columns, orders from January 2015 to December 2018
- This version has Sales only (no Profit, Quantity or Discount), so the analysis focuses on sales.

## Tools
Excel: Power Query, PivotTables and PivotCharts, Slicers, calculated fields and formulas

## Process
1. Imported the CSV with Power Query and fixed data types (dates as dd/mm/yyyy, postal code as text).
2. Cleaned the data: restored leading zeros in 429 postal codes, filled 11 missing postal codes (Burlington, VT), and checked 8 rows with a repeated Order ID and Product ID.
3. Added helper columns: Year, Month, Quarter and Shipping Days.
4. Built PivotTables and checked their totals against the source data.
5. Designed the dashboard with 4 KPI cards, 6 charts and 4 slicers.

## Key insights
- Sales grew 50% from 2015 ($479,856) to 2018 ($722,052).
- Growth came from more orders (+75%) while the average order value fell from $507 to $435.
- Q4 brings 38.5% of yearly sales, and November is the peak month.
- Technology is the top category (36.6% of sales).
- California and New York together make up about a third of sales.

## Recommendations
Based on sales data only (this dataset has no profit information):
- Plan stock, marketing and staffing ahead of Q4, which brings 38.5% of yearly sales.
- Protect the top sub-categories (Phones and Chairs), which are about 29% of sales.
- Look for growth in the South and Central regions, which have the lowest sales.

## How to use
1. Download Dashboard/superstore_project.xlsx.
2. Open it in Excel (2013 or newer, so the slicers work).
3. Use the slicers (Year, Region, Category, Segment) to filter all charts and KPI cards.

## Limitations
- The dataset has Sales only, so profit and discount effects were not analyzed.
- The data covers 2015–2018 only.

## Files
- [Dashboard/superstore_project.xlsx](Dashboard/superstore_project.xlsx) - the Excel dashboard
- [Dashboard/Superstore sales Dashboard.pdf](Dashboard/Superstore%20sales%20Dashboard.pdf) - PDF export
- [Data/superstore dataset.csv](Data/superstore%20dataset.csv) - source data

## Author
Mostafa El-Shahat | [LinkedIn](https://www.linkedin.com/in/mostafa-el-shahat-3b6709249) | [GitHub](https://github.com/MostafaElShahat7)