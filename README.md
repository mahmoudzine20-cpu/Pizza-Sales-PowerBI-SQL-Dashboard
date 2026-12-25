# Pizza Sales Dashboard: Power BI + SQL

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![SQL Server](https://img.shields.io/badge/SQL_Server-T--SQL-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-Sales_Analytics-B93A3A?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-2E8B57?style=for-the-badge)

A two-page **Power BI** report on a pizza restaurant's order data, with all of the aggregation written as **SQL Server views** in T-SQL. The report answers the questions a restaurant manager asks first: how much did we sell, how many orders came in, when do orders arrive, which categories and sizes carry the revenue, and which pizzas sell best and worst.

![Home page](Screenshots/home_page.jpg)

![Best and worst sellers page](Screenshots/best_worst_sellers.jpg)

---

## Table of Contents

- [Project Overview](#project-overview)
- [What the Dashboard Answers](#what-the-dashboard-answers)
- [Tools and Technologies](#tools-and-technologies)
- [Report Pages](#report-pages)
- [Key Numbers](#key-numbers)
- [Best and Worst Sellers](#best-and-worst-sellers)
- [SQL Layer](#sql-layer)
- [Data](#data)
- [Data Model](#data-model)
- [Repository Structure](#repository-structure)
- [How to Open and Run](#how-to-open-and-run)
- [Notes and Limitations](#notes-and-limitations)
- [Skills Demonstrated](#skills-demonstrated)
- [Possible Next Steps](#possible-next-steps)
- [Author](#author)

---

## Project Overview

| Item | Details |
|------|---------|
| **Project type** | Business Intelligence / Data Visualization |
| **Domain** | Sales analytics, food and beverage |
| **Tools** | Microsoft Power BI Desktop, SQL Server (T-SQL views) |
| **Report pages** | 2: `Home` and `BEST/WORST SELLERS` |
| **SQL objects** | 17 views |
| **Dataset** | One table, `dbo.pizza_sales`, in the database `[pizza sales]` |
| **Dataset source** | Not included with the project files |

The design is deliberately SQL first: each visual reads a view that has already done the grouping, the ranking or the percentage calculation. The Power BI side stays thin, and the same numbers can be checked or reused by anyone with SQL access.

---

## What the Dashboard Answers

- What are total revenue, total orders, pizzas sold, average order value and average pizzas per order?
- Which weekdays and which months bring the most orders?
- What share of revenue does each pizza category and each pizza size contribute?
- Which pizzas are the top 5 and the bottom 5 by revenue, by quantity sold and by number of orders?

---

## Tools and Technologies

| Tool | Purpose |
|------|---------|
| **Microsoft Power BI Desktop** | Report design, visuals, slicers and page navigation |
| **SQL Server / T-SQL** | Aggregation layer: KPI, trend, share and ranking views |
| **Power BI Project export** | Report definition stored as readable JSON files |
| **GitHub** | Version control and portfolio hosting |

---

## Report Pages

### Page 1: Home

| Visual | Content |
|--------|---------|
| **KPI cards (5)** | Total revenue, average order value, pizzas sold, total orders, average pizzas per order |
| **Column chart** | *Daily Trend For Total Orders*: orders per weekday |
| **Line chart** | Orders per month |
| **Donut chart** | Share of revenue by pizza category |
| **Donut chart** | Share of revenue by pizza size |
| **Funnel** | Pizzas sold by category |
| **Slicer** | `pizza_category` |
| **Page navigator** | Button between `Home` and `BEST/WORST SELLERS` |

### Page 2: BEST/WORST SELLERS

| Visual | Content |
|--------|---------|
| **Funnel charts (6)** | Top 5 and bottom 5 pizzas by revenue, by quantity and by total orders |
| **KPI cards (5)** | The same five KPIs, kept in view while reading the rankings |
| **Slicer** | `pizza_category` |

---

## Key Numbers

Read from the `Home` page with no category filter applied:

| KPI | Value | How the view calculates it |
|-----|-------|----------------------------|
| **Total Revenue** | 817.86K | `SUM(total_price)` |
| **Average Order Value** | 38.31 | total revenue divided by distinct orders |
| **Total Pizzas Sold** | 50K | `SUM(quantity)` |
| **Total Orders** | 21K | `COUNT(DISTINCT order_id)` |
| **Average Pizzas per Order** | 2.32 | pizzas sold divided by orders |

A few things the visuals make clear:

- **Revenue is spread evenly across the four categories**, from 23.68% to 26.91%, so no single category carries the business.
- **Classic pizzas sell the most units** (1.5K, against roughly 1.1K to 1.2K for Supreme, Veggie and Chicken).
- **Order volume is fairly flat across the week**: Friday is the busiest day at about 3.5K orders and Sunday the quietest at about 2.6K.
- **Monthly order totals stay between roughly 1.6K and 1.9K**, and the last three months of the year are the lowest.

---

## Best and Worst Sellers

Top 5 by revenue:

| Rank | Pizza | Revenue |
|------|-------|---------|
| 1 | The Thai Chicken Pizza | 43.43K |
| 2 | The Barbecue Chicken Pizza | 42.77K |
| 3 | The California Chicken Pizza | 41.4K |
| 4 | The Classic Deluxe Pizza | 38.18K |
| 5 | The Spicy Italian Pizza | 34.83K |

Bottom 5 by revenue:

| Rank | Pizza | Revenue |
|------|-------|---------|
| 1 | The Brie Carre Pizza | 11.59K |
| 2 | The Green Garden Pizza | 13.96K |
| 3 | The Spinach Supreme Pizza | 15.28K |
| 4 | The Mediterranean Pizza | 15.36K |
| 5 | The Spinach Pesto Pizza | 15.60K |

The same page repeats the ranking by quantity sold and by number of orders. **The Brie Carre Pizza** is last on all three lists (11.59K revenue, 490 pizzas, 480 orders), and **The Thai Chicken Pizza** leads on revenue.

---

## SQL Layer

`SQL/pizza_sales_views.sql` creates 17 views. Every view is `CREATE OR ALTER`, so the script can be re-run on a database that already has them.

| View | Purpose |
|------|---------|
| `All_Pizza_Sales` | The source table unchanged, used by the category slicer |
| `vw_KPI_1_Total_Revenue` | Total revenue |
| `vw_KPI_2_Avg_Order_Value` | Revenue divided by distinct orders |
| `vw_KPI_3_Total_Pizza_Sold` | Total quantity sold |
| `vw_KPI_4_Total_Orders` | Distinct order count |
| `vw_KPI_5_Avg_Pizzas_Per_Order` | Pizzas per order, rounded to two decimals |
| `vw_Chart_1_Daily_Trend_Total_Orders` | Orders grouped by weekday |
| `vw_Chart_2_Monthly_Trend_Total_Orders` | Orders grouped by month |
| `vw_Chart_3_Pct_Sales_By_Category` | Revenue and percentage of total by category |
| `vw_Chart_4_Pct_Sales_By_Size` | Revenue and percentage of total by size |
| `vw_Chart_5_Total_Pizza_Sold_By_Category` | Quantity sold by category |
| `vw_Top5_Pizzas_By_Revenue` | Top 5 pizzas by revenue |
| `vw_Top5_Pizzas_By_Quantity` | Top 5 pizzas by quantity |
| `vw_Top5_Pizzas_By_Orders` | Top 5 pizzas by order count |
| `vw_Bottom5_Pizzas_By_Revenue` | Bottom 5 pizzas by revenue |
| `vw_Bottom5_Pizzas_By_Quantity` | Bottom 5 pizzas by quantity |
| `vw_Bottom5_Pizzas_By_Orders` | Bottom 5 pizzas by order count |

The trend views return both a sort key and a label (`Day_Num` with `Order_day`, `Month_Num` with `Month_Name`), so the charts sort chronologically while showing readable names.

---

## Data

One table, `dbo.pizza_sales`. These are the columns the views and the report use:

| Column | Used for |
|--------|----------|
| `order_id` | Counting orders |
| `order_date` | Weekday and month trends |
| `pizza_name` | Best and worst sellers |
| `pizza_category` | Category split and the slicer |
| `pizza_size` | Size split |
| `quantity` | Pizzas sold |
| `total_price` | Revenue and average order value |

---

## Data Model

The report model has **one table per SQL view**, 17 tables in total, with no separate fact or dimension tables and no date table. Each visual reads the single view that already contains its answer.

That is a simple and fast design for a fixed report: there are no relationship traps, and every number on the page can be traced to one view. It also means the model is not a star schema, and there is no DAX measure layer. The KPI cards read the KPI views directly, and the grouping, the ranking and the percentages all happen in T-SQL.

A star-schema version would take the same source table, add a date table and pizza dimension tables, and move those calculations into DAX measures. That is listed under possible next steps.

---

## Repository Structure

```
Pizza-Sales-PowerBI-SQL-Dashboard/
├── README.md
├── Dashboard/
│   └── Pizza_Sales_Dashboard.pbix
├── SQL/
│   └── pizza_sales_views.sql
└── Screenshots/
    ├── home_page.jpg
    └── best_worst_sellers.jpg
```

---

## How to Open and Run

### The report

1. Install **Power BI Desktop** (free, Windows).
2. Open `Dashboard/Pizza_Sales_Dashboard.pbix`.
3. Use the `pizza_category` slicer and the page navigator to move between `Home` and `BEST/WORST SELLERS`.
4. To refresh, point the model at your own SQL Server instance (`Transform data` then `Data source settings`) after running the SQL below.

### The SQL

1. Create a database named `[pizza sales]` and load the source table as `dbo.pizza_sales`. The script starts with `USE [pizza sales]` and every view selects from that table.
2. Open `SQL/pizza_sales_views.sql` in SQL Server Management Studio or Azure Data Studio.
3. Run the script. It creates 17 views and can be re-run safely.
4. Check one view, for example `SELECT * FROM dbo.vw_KPI_1_Total_Revenue;`.

---

## Notes and Limitations

- The percentage views compare each category or size against the whole table. The category slicer on the report filters the visuals, but the percentage columns themselves stay calculated over all data.
- The Top 5 and Bottom 5 views use `TOP 5`, so each chart always shows five bars rather than a rank that responds to the slicer.
- `vw_Chart_4_Pct_Sales_By_Size` names its percentage column `PST`, and the bottom ranking by order count uses `ROUND(COUNT(DISTINCT order_id), 2)`, which is harmless but unnecessary for an integer count.
- The source dataset is not included in this repository.

---

## Skills Demonstrated

- Writing a SQL aggregation layer: KPI views, grouped trend views, share-of-total calculations and `TOP N` rankings in T-SQL
- Building a two-page Power BI report with KPI cards, column, line, donut and funnel visuals
- Slicers, page navigation and consistent layout across pages
- Reading a report definition from the Power BI Project JSON files
- Documenting a BI project so the numbers can be traced from the visual back to the query

---

## Possible Next Steps

- Rebuild the model as a star schema with a date table, so time intelligence can be done in DAX
- Replace the static `TOP 5` views with a rank that responds to the category slicer
- Add a drill-through page per pizza with its own trend
- Add a month and weekday slicer to the trend visuals
- Publish the report to Power BI Service and add a live link

---

## Author

**Mahmoud Zain**, aspiring data analyst
[LinkedIn](https://www.linkedin.com/in/mahmoud-zine-2003b638b/) | [GitHub](https://github.com/mahmoudzine20-cpu)
