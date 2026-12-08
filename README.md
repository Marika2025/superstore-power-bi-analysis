# Superstore Sales and Profit Analysis

This Power BI report explores Superstore sales, profit, and profit margins
by year, region, and product category from 2014 to 2017.

## Dashboard preview

![Superstore Sales and Profit Analysis dashboard](superstore-dashboard.png)

## Key findings

- Overall profit margin was **12.47%**.
- Technology had the highest profit margin at **17.40%**, followed by Office Supplies at **17.04%**.
- Furniture had a **2.49%** margin overall but made a loss in the Central region.
- Annual sales dipped slightly in 2015 and reached their highest point in 2017 at **733.2K**.

## How I built the report

I imported the Superstore workbook into Power BI and used Power Query to remove
the Excel totals row and standardise the date columns. I created DAX measures
for total sales, total profit, and profit margin, then checked the results
against Excel. A Region slicer lets viewers explore the results by region.
