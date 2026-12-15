# Superstore Sales Dashboard (Excel)

An interactive Excel dashboard that analyzes 9,800 Superstore order lines (2015–2018) to show sales trends, top categories, regions and states, and customer segments.

![Dashboard](images/dashboard.png)

## Business questions
- How did sales change over time, and is there seasonality?
- Which categories, sub-categories, regions and states drive sales?
- Which customer segments matter most?
- Is growth coming from more orders or from larger orders?

## Dataset
- Source: [add the Kaggle link you downloaded it from]
- 9,800 rows and 18 columns, orders from January 2015 to December 2018
- This version has Sales only (no Profit, Quantity or Discount), so the analysis focuses on sales.

## Tools
Excel: [Power Query, PivotTables and PivotCharts, Slicers, calculated fields - keep only what you used]

## Process
1. Imported the CSV and fixed data types (dates as dd/mm/yyyy, postal code as text).
2. Cleaned the data: restored leading zeros in postal codes, filled 11 missing postal codes, and reviewed possible duplicate rows [write your decision].
3. Added helper columns: Year, Month, Quarter and Shipping Days.
4. Built PivotTables and checked their totals against the source data.
5. Designed the dashboard with 4 KPI cards, 6 charts and 4 slicers.

## Key insights
- Sales grew 50% from 2015 ($479,856) to 2018 ($722,052).
- Growth came from more orders (+75%) while the average order value fell from $507 to $435.
- Q4 brings 38.5% of yearly sales, and November is the peak month.
- Technology is the top category (36.6% of sales).
- California and New York together make up about a third of sales.

## Files
- dashboard/Superstore_Dashboard.xlsx - the Excel dashboard
- dashboard/Superstore_Dashboard.pdf - PDF export
- data/superstore_dataset.csv - source data

## Author
Mostafa El-Shahat | [LinkedIn](https://www.linkedin.com/in/mostafa-el-shahat-3b6709249) | [GitHub](https://github.com/MostafaElShahat7)
