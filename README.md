# Supermarket Sales Dashboard (Power BI)

A one-page Power BI report on three months of supermarket sales: 989 invoices from January to March 2019, across three branches in three cities.

## Questions it answers

- What were total sales, gross income and cost of goods for the quarter?
- Which branch and which city bring in the most sales?
- Which product lines sell most, by sales, by gross income and by quantity?
- How do sales split between female and male customers?
- How did sales and gross income move month by month?

## What is in the report

One page, titled "Sales Report or 1Qrt 2019":

- three KPI cards: total sales, gross income, cost of goods (`cogs`)
- pie chart: sales by branch
- donut chart: sales by city
- treemap: sales by product line
- column chart: sales by gender
- month slicer (month level of the date hierarchy)
- line chart: total sales and gross income by month
- bar chart: gross income by product line
- bar chart: quantity by product line

## Data

The public Supermarket Sales sample dataset, a common practice dataset for BI tools. 989 invoices with branch (A, B, C), city (Yangon, Mandalay, Naypyitaw), customer type, gender, product line (6 lines), unit price, quantity, tax, total, cost of goods, gross income, payment method and rating. No customer names and no personal data.

## How it was built

Power Query only. There are no DAX measures in the model; every visual uses implicit aggregation (`Sum` of a column).

Query steps applied to the source CSV:

- promoted headers
- set data types (date, whole number, decimal number)
- replaced blank `Branch` values with `C`
- removed rows with errors on `Date`
- sorted by `gross income`
- removed duplicate values of `gross income`

## How to open it

Open `supermarket-sales-dashboard.pbix` in Power BI Desktop (free). The data is stored inside the file, so the report opens and works without the original CSV.

The Power Query source points at a CSV file on the machine where the report was built. To refresh it with your own copy of the dataset, open **Transform data > Data source settings** and change the file path.

## Notes

Duplicate removal is keyed on `gross income`, so invoices that happen to share a gross income value are dropped; keying on `Invoice ID` would keep them all.
