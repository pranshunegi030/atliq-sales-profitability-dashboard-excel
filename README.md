# atliq-sales-profitability-dashboard-excel
An interactive Excel dashboard that tracks revenue, gross profit and margin for AtliQ Outdoors, a company selling camping, cycling, fitness, hiking and travel gear across Europe.

**Dashboard Preview:** https://bit.ly/48R7YEC

**Download the workbook:** https://bit.ly/3XhNbaI

**Project Overview:**

This project analyses **2,707 sales orders (Jan–Dec 2026)** across **17 European countries, 4 regions, 4 sales channels and 5 product categories**. Raw order data is loaded with Power Query into the Excel Data Model, summarised using 10 Pivot Tables, and presented on a single executive dashboard with slicers for Product Category, Country and Quarter.

**Business Problem:**

AtliQ Outdoors' leadership team has no single view of sales performance. Before planning budgets and promotions, they need answers to:

1. How much revenue and gross profit are we generating, and at what margin?
2. How does revenue move month to month? Is there seasonality?
3. Which countries and regions contribute the most revenue?
4. Which sales channels drive the business, and are they equally profitable?
5. Which product categories earn the best margins?

This dashboard answers these questions in one interactive view.

**Key Performance Indicators (KPIs):**

| KPI | Value |
|------|------|
| Total Revenue | $645,223 |
| Total COGS | $348,839 |
| Total Gross Profit | $296,384 |
| Gross Profit Margin | 45.94% |
| Total Units Sold | 6,698 |
| Total Orders | 2,707 |

**Dashboard Components:**

1. **KPI Cards:** Revenue, Gross Profit, Gross Profit Margin, Units Sold, Orders and COGS at a glance.
2. **Monthly Revenue & Profit (line chart):** Month-by-month trend to spot seasonality.
3. **Top 5 Countries by Revenue (bar chart):** United Kingdom, Germany, France, Italy, Spain.
4. **Sales Channel Comparison (pie chart):** Online Store, Corporate, Retail Partners, Marketplace.
5. **Region-wise Comparison (donut chart):** Western, Central, Northern and Southern Europe.
6. **Country-wise Map:** Revenue intensity across Europe.
7. **Slicers:** Filter everything by Product Category, Country and Quarter.

**Key Insights:**

1. **Healthy margins:** The business earned **$296K gross profit on $645K revenue (45.94% margin)**, with an average order value of about **$238**.
2. **Seasonality:** Revenue climbs from **$35.6K in February to a peak of $69.5K in June**, dips through autumn, then spikes again to **$65.5K in November**.
3. **Country concentration:** The **UK ($74.4K)** and **Germany ($70.0K)** lead, and the top 5 countries together generate about **46%** of revenue.
4. **Online Store is the main channel:** It brings in **40%** of revenue ($260K). **Corporate** is second (28%) but has the **lowest margin (42.1%)** versus about 47.5% for the other channels.
5. **Category mix:** **Camping** is the largest category (31% of revenue) but has the lowest margin (42.8%). **Fitness** is the smallest (9%) but the most profitable (51.2%).
6. **Regions are balanced on profitability:** Western Europe (31%) and Central Europe (30%) lead on revenue, while margins stay within 45.6%–46.3% in every region.

**Recommendations:**

1. Review pricing and discounts on Camping and Corporate orders to lift margin.
2. Grow Fitness and Cycling, the highest-margin categories.
3. Plan inventory and marketing around the June peak and the November spike.
4. Reduce reliance on the UK and Germany by growing mid-tier markets such as the Netherlands and Poland.

**Tools & Techniques Used:**

- **Microsoft Excel**
- **Power Query:** data loading and transformation
- **Data Model (Power Pivot):** pivot tables built on the data model
- **Pivot Tables & Pivot Charts**
- **Slicers:** interactive filtering
- **Excel Formulas:** Revenue, COGS, Gross Profit, Gross Margin % and date fields
- **Dashboard Design:** KPI cards, combo of line, bar, pie, donut and map charts

**Dataset:**

The `Data` sheet holds one row per order with these fields: Order ID, Order Date, Region, Country, Sales Channel, Customer Type, Product Category, Product, Units Sold, Unit Price, Discount %, Unit Cost. Revenue, COGS, Gross Profit and Gross Margin % are calculated columns:

1. Revenue = Units Sold × Unit Price × (1 − Discount %)
2. COGS = Units Sold × Unit Cost
3. Gross Profit = Revenue − COGS
4. Gross Margin % = Gross Profit ÷ Revenue

*This is a practice dataset and the company is fictional.*

**Workbook Structure:**

| Sheet | Purpose |
|--------|--------|
| Dashboard | Final executive dashboard with charts and slicers |
| Pivot_Table | All 10 pivot tables that feed the dashboard |
| Data | Cleaned order-level source data |

**Author:**
Pranshu Negi
