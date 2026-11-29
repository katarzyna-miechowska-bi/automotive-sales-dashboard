# Automotive Sales Performance Dashboard (Power BI)

An interactive Power BI report that answers one business question:

> **How are sales, pricing and dealer performance evolving, and where should the business focus next?**

**Audience:** Executive Management, Sales Directors, Dealer Network Managers  
**Period:** 2022–2023 · **Tool:** Power BI Desktop (DAX, Power Query) · **Data:** Kaggle "Car Sales Report" (23,906 transactions)

**Live report:** [Open the interactive report](https://app.powerbi.com/view?r=eyJrIjoiYTUwMjIwZWItNTJlYy00N2Q3LTljODctZjg1MTliZDg5Mzg1IiwidCI6IjNkZmU5YWI2LTgxYmYtNDkxYy1iNjcwLTAxYzgyNGEwOWUxOSJ9)

---

## Screenshots

|Landing|Sales Overview|
|-|-|
|![Landing](screenshots/01_landing.png)|![Sales Overview](screenshots/02_sales_overview.png)|

|Market Analytics|Customer & Dealer Insights|
|-|-|
|![Market Analytics](screenshots/03_market_analytics.png)|![Customer & Dealer Insights](screenshots/04_customer_dealer_insights.png)|

|Dealer Performance (drill-down)|Recommendations|
|-|-|
|![Dealer Performance](screenshots/05_dealer_performance.png)|![Recommendations](screenshots/06_recommendations.png)|

---

## Key findings

|Area|Finding|
|-|-|
|**Sales**|Total sales **$671.5M** from 23,906 cars, average price **$28.1K**. 2023 vs 2022: sales **+23.6%** ($371.2M vs $300.3M), units **+24.6%**, average price **−0.8%**. Growth was volume-driven.|
|**Momentum**|YoY sales growth slowed during 2023: Q1 +25.8%, **Q2 +36.0%**, Q3 +22.2%, **Q4 +17.1%**.|
|**Brands**|Top 5 brands hold **31.1%** of sales (Chevrolet, Ford, Dodge, Oldsmobile, Mercedes-B): the market is fragmented.|
|**Body styles**|SUV is the largest segment (**26.7%** of units) and the cheapest (**$26.8K** average price). 16 of 27 brands sell SUVs below the segment average.|
|**Dealers**|28 dealers. The top dealer holds 5.6% of sales and **20 dealers** are needed to reach 80% (low concentration). The network is **two-tier**: about 10 dealers sell roughly twice as much as the other 18 (lower tier = $315.6M, 47% of sales).|
|**Regions**|Austin leads with 17.5% ($117.2M); the other six regions range from $87.1M to $106.4M.|
|**Buyers**|18.4K buyer profiles with reported income; median income $880K (male $910K, female $780K).|
|**Data quality**|**22% of records** (5,273) have an annual income of exactly $13,500, a default value. They are excluded from income KPIs.|

### Recommendations (scenarios, not forecasts)

1. **Growth slowed after Q2.** Set volume targets and run campaigns for the weakest periods. If Q4 had kept the Q2 growth rate, Q4 2023 would have been about $21.7M higher (upper bound).
2. **Two-tier dealer network.** Support lower-tier dealers with marketing and incentives. +10% on lower-tier sales ≈ +$32M (+4.7% of total); +20% ≈ +$63M (+9.4%).
3. **SUV pricing.** Review pricing of SUV brands below the segment average. Closing the gap ≈ +$10.3M (+1.5% of total sales); a flat +$1K per SUV ≈ +$6.4M (+0.9%). Constant volume assumed, demand elasticity ignored.

---

## Report pages

|Page|Purpose|
|-|-|
|**Landing**|Entry point and navigation|
|**Sales Overview**|KPIs, monthly trend 2022 vs 2023, volume vs price drivers, top 5 brands|
|**Market Analytics**|Brand positioning (price vs units share), body style share and prices, SUV price gap by brand|
|**Customer & Dealer Insights**|Buyer profiles, income, sales by region, top 5 dealers|
|**Dealer Performance**|Drill-down: Pareto analysis, cumulative share, dealer segmentation. Open it with a right-click on a region bar → Drill through (see the note on the Landing page)|
|**Recommendations**|Three insights with scenario impact, KPIs, owner and priority|
|**Methodology**|Data source, definitions, assumptions, limitations, data-quality KPIs|
|Tooltip pages|Context for the KPI cards and the gender donut|

A time slicer (quarter) works on the main pages; YoY measures react to it. Number formats follow the viewer's browser locale (for example 23,906 or 23 906).

---

## Data

* **Source:** *Car Sales Report* by Vasu Avasthi, Kaggle: [https://www.kaggle.com/datasets/missionjee/car-sales-report](https://www.kaggle.com/datasets/missionjee/car-sales-report)
* **License:** Apache License 2.0 ([https://www.apache.org/licenses/LICENSE-2.0](https://www.apache.org/licenses/LICENSE-2.0))
* **Coverage per Kaggle:** United States, 01/01/2022 – 12/30/2023. The file itself spans 2 Jan 2022 – 31 Dec 2023.
* **File:** `Car Sales.xlsx - car_data.csv`: 16 columns, 23,906 rows, one row = one car sold.
* **Scope in the file:** 28 dealers, 7 sales regions, 30 brands. The dataset description speaks of "global" car sales, but the file covers 7 regions.

**Changes made to the data** (Power Query): typed the date column, added `Customer Key`, `Income Is Default`, `Income Reported`; removed columns not used in the report, including customer names and phone numbers.

---

## Data model

A simplified star schema built for a single flat CSV:

```
Calendar (1) ───────► (*) FACT_Sales (*) ◄─────── (1) DIM_Company
   Date                    Fact_Date                    Company
                           Company_Clean

_Measures      (measure table)
TopN Selector  (disconnected parameter table for the Top N dealers slicer)
```

* Relationships are one-to-many, single direction. Automatic date/time is switched off; `Calendar` is the dedicated date table.
* Dealer and buyer attributes stay in the fact table (one source file, no customer ID), so there are no dealer or customer dimensions. In a production setup I would add `Dim_Product` and `Dim_Dealer`.
* **76 measures**, all in use.

---

## Methodology highlights

* **YoY logic that survives the slicer.** The previous-year value shifts exactly the selected dates back by one year, so the card works for a year, a quarter or a month:

```dax
Sales PY =
VAR SelYear = [Selected Year]
VAR PYDates =
    SELECTCOLUMNS (
        CALCULATETABLE ( VALUES ( Calendar[Date] ), Calendar[Year] = SelYear ),
        "Date", EDATE ( Calendar[Date], -12 )
    )
RETURN
    CALCULATE ( [Total Sales], REMOVEFILTERS ( Calendar ), TREATAS ( PYDates, Calendar[Date] ) )
```

* **Pareto / cumulative share** is computed on all dealers (`ALL`), so Top N slicers do not distort shares:

```dax
Dealer Rank = RANKX ( ALL ( FACT_Sales[Dealer_Name] ), [Total Sales], , DESC, DENSE )

Dealer Share % =
DIVIDE ( [Total Sales], CALCULATE ( [Total Sales], ALL ( FACT_Sales[Dealer_Name] ) ) )
```

* **Lower-tier dealers:** dealers with sales below the average per dealer ($24.0M); 18 of 28.
* **Buyer profile (estimate):** unique combination of name + gender + annual income. The source has no customer ID.
* **Income KPIs** use `Income Reported`, which excludes the default $13,500 (22% of records):

```dax
Median Income (reported) = MEDIAN ( FACT_Sales[Income Reported] )
```

* **Top 5 brands** are calculated dynamically with `TOPN`, not from a hard-coded list.
* KPI measures return numbers (formatted in the model) instead of `FORMAT()` text, so cards and charts format consistently. A few text measures remain for labels and commentary.

---

## Limitations

* The data looks **synthetic or historical**: it contains brands discontinued before 2022 (Oldsmobile, Plymouth, Pontiac) and 18 dealers with almost identical sales.
* **Buyer profile** is an estimate; two people with the same name, gender and income count as one.
* **Sales region** is a transaction attribute, not the dealer's location (every dealer sells in all 7 regions).
* **Scenarios** in Recommendations assume constant volume and ignore demand elasticity.
* The affordability threshold (price above 35% of annual income) is an assumption.

---

## Repository structure

```
.
├── README.md
└── screenshots/
    ├── 01_landing.png
    ├── 02_sales_overview.png
    ├── 03_market_analytics.png
    ├── 04_customer_dealer_insights.png
    ├── 05_dealer_performance.png
    └── 06_recommendations.png
```
