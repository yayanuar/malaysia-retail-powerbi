# Malaysia Retail Sales Dashboard (Power BI)

An interactive Power BI report that analyses two years of retail sales across 12 stores in Malaysia. It has three report pages and a drill through page for every store.

![Executive Overview](images/page1-executive-overview.png)

## Business questions

1. Are sales and profit growing year on year?
2. Which regions and stores are hitting their targets?
3. Which categories and products drive profit, and where is margin being lost?
4. Who are our customers, and how and when do they buy?

## Key insights (2025)

* **Sales grew 24.6% to RM5.86M**, driven by more orders (up 13%) and larger baskets (average order value up 10%).
* **Electronics bring in 80% of revenue but earn under 20% margin.** Fashion earns over 50% margin at low volume, which makes it a growth opportunity.
* **KLCC Flagship sells the most (RM905K) but has the lowest margin (20.4%).** It also discounts the most among the large stores (6.6% compared with 3.9% at Mid Valley).
* **Only East Coast hit its sales target.** Every other region finished within 6% below target.
* **Customers aged 25 to 44 generate 63% of sales.** E wallets are the top payment method (39% of orders), and weekend orders run 28% above weekdays.

## Report pages

| Page | What it shows |
| --- | --- |
| Executive Overview | KPIs with change from last year, monthly trend against last year, sales against target by region, sales by category |
| Product & Store Performance | Category matrix, top 10 products by profit, store sales coloured by margin, revenue against margin scatter with quadrants |
| Customer Insights | Sales by age and gender, payment methods, spend per order by segment, orders by weekday |
| Store Detail (drill through) | Right click any store to see its KPIs, monthly trend against last year and category mix |

![Product and Store Performance](images/page2-product-store.png)
![Customer Insights](images/page3-customer-insights.png)
![Store Detail drill through](images/store-detail-drillthrough.png)

## Data

This is a synthetic dataset created for practice, so it contains no real company data. It covers 10,145 orders from January 2024 to December 2025, with 33 products, 400 customers, 12 stores and monthly regional targets. It was deliberately left with quality issues (duplicate orders, blank discounts and inconsistent text) so they could be cleaned.

| Table | Rows | Type |
| --- | --- | --- |
| Sales | 10,145 | Fact |
| Targets | 120 | Fact (budget) |
| Products | 33 | Dimension |
| Customers | 400 | Dimension |
| Stores | 12 | Dimension |
| Region | 5 | Dimension (built in Power Query) |
| Date | 731 | Dimension (built in DAX) |

## How it was built

### 1. Data cleaning (Power Query)

* Promoted header rows and set the correct data types, including dates that were stored as numbers
* Removed 25 duplicate orders that would have inflated revenue
* Replaced blank discounts with 0, trimmed category text and standardised segment capitalisation
* Added calculated columns for net sales and delivery days

### 2. Data model (star schema)

* Sales and Targets are fact tables, linked one to many to Date, Products, Customers, Stores and Region
* A separate Region table lets store level sales and region level targets filter together
* A marked Date table supports time intelligence
* ID columns are hidden, and all measures are kept in a dedicated `_Measures` table

![Data model](images/data-model.png)

### 3. DAX measures (selection)

```DAX
Total Sales = SUM ( Sales[NetSales] )
Gross Profit = [Total Sales] - SUMX ( Sales, Sales[Quantity] * RELATED ( Products[UnitCost] ) )
Profit Margin % = DIVIDE ( [Gross Profit], [Total Sales] )
Sales LY = CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )
YoY Growth % = DIVIDE ( [Total Sales] - [Sales LY], [Sales LY] )
Target Achievement % = DIVIDE ( [Total Sales], [Sales Target] )
```

### 4. Design and interactivity

* Chart titles state the finding, and each colour has one meaning: teal for the highlight, grey or tan for comparison, copper for a warning
* Year and Region slicers are synced across pages, with page navigation buttons and a bookmark that resets the filters
* Any store can be opened on its own detail page through drill through, and tooltips show its margin and discount

## Files

| File | Description |
| --- | --- |
| `Malaysia_Retail_Dashboard.pbix` | Power BI report (open with Power BI Desktop) |
| `Malaysia_Retail_Dashboard.pdf` | PDF export of all pages |
| `Malaysia_Retail_Sales.xlsx` | Source data |
| `images/` | Screenshots |

## Tools

Power BI Desktop, Power Query, DAX, Excel
