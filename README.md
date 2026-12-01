# UK Ecommerce Sales Dashboard

An interactive Power BI dashboard analysing a full year (Jan to Dec 2018) of UK ecommerce orders. It shows revenue, profit, product mix, regional performance, customer value and payment behaviour in a single view.

![UK Ecommerce Sales Dashboard](UK_Ecommerce_Sales_Dashboard.png)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Dashboard View](#dashboard-view)
- [Business Questions](#business-questions)
- [Dataset](#dataset)
- [Data Model](#data-model)
- [Key Metrics and DAX Measures](#key-metrics-and-dax-measures)
- [Key Insights](#key-insights)
- [Dashboard Features](#dashboard-features)
- [Tools and Skills](#tools-and-skills)
- [How to Use](#how-to-use)
- [Assumptions and Limitations](#assumptions-and-limitations)
- [Author](#author)

---

## Project Overview

This project turns two raw CSV files into a decision-ready sales dashboard. It covers the full workflow: loading and validating the data, modelling the relationship between orders and line items, writing DAX measures, and designing a clear, executive-style report.

---

## Dashboard View

![UK E-Commerce Sales Dashboard](https://github.com/IndumathiDT/E-Commerce-Sales-Analysis/blob/main/UK_Ecommerce_Sales_Dashboard.png)

---

**Scope at a glance**

| | |
|---|---|
| Period | 1 Jan 2018 to 31 Dec 2018 |
| Geography | 4 UK nations, 19 regions, 26 cities |
| Orders | 500 |
| Line items | 1,500 |
| Unique customers | 336 |
| Currency | GBP (£), assumed |

---

## Business Questions

The dashboard is designed to answer:

1. How much revenue and profit did the business generate, and how did it vary by quarter and month?
2. Which regions and customers drive the most revenue?
3. Which product categories and sub-categories are the most profitable?
4. Which payment methods do customers prefer?
5. When and where is the business losing money?

---

## Dataset

Two related CSV files, joined on `Order ID`.

### `Orders_UK.csv` (500 rows, one row per order)

| Column | Description |
|---|---|
| `Order ID` | Unique order identifier (primary key) |
| `Order Date` | Date of order (`DD-MM-YYYY`) |
| `CustomerName` | Customer who placed the order |
| `City` | City of delivery (26 cities) |
| `State` | Region or county (19 regions) |
| `Country` | UK nation: England, Scotland, Wales, Northern Ireland |

### `Details_UK.csv` (1,500 rows, one row per order line)

| Column | Description |
|---|---|
| `Order ID` | Foreign key to Orders |
| `Amount` | Line revenue |
| `Profit` | Line profit (can be negative) |
| `Quantity` | Units sold |
| `Category` | Clothing, Electronics or Furniture |
| `Sub-Category` | 17 sub-categories (e.g. Printers, Bookcases, Dresses) |
| `PaymentMode` | Pay on Delivery, Bank Transfer, Debit Card, Credit Card, Instalments |

**Data quality:** no missing values in either file, every order has matching line items, and `Order ID` is unique in the Orders table.

---

## Data Model

A simple one-to-many star-style relationship:

```
Orders_UK (1) ────────< (many) Details_UK
        Order ID                  Order ID
```

- `Orders_UK` acts as the dimension table (who, where, when).
- `Details_UK` acts as the fact table (what, how much, how paid).
- `Order Date` is converted to a Date type (`DD-MM-YYYY` format) and used for the month and quarter breakdowns.

---

## Key Metrics and DAX Measures

```DAX
Total Revenue = SUM ( Details_UK[Amount] )

Total Profit = SUM ( Details_UK[Profit] )

Total Quantity = SUM ( Details_UK[Quantity] )

Total Orders = DISTINCTCOUNT ( Orders_UK[Order ID] )

Avg Order Value = DIVIDE ( [Total Revenue], [Total Orders] )

Profit Margin % = DIVIDE ( [Total Profit], [Total Revenue] )

Revenue by Quarter =
CALCULATE ( [Total Revenue], VALUES ( 'Calendar'[Quarter] ) )
```

> The quarter and month visuals use a date table or the date hierarchy built from `Order Date`.

---

## Key Insights

| Metric | Result |
|---|---|
| Total revenue | **£438K** |
| Total profit | **£37K** (8.4% margin) |
| Total quantity sold | **5,615 units** |
| Average order value | **£876** |

**Findings**

- **Revenue is concentrated in two regions.** Greater London (£102.5K) and West Midlands (£87.5K) together generate roughly 43% of total revenue.
- **Q1 was the strongest quarter** at £161.3K, followed by Q4 at £117.7K. Q3 was the weakest at £71.7K.
- **Profit is volatile.** Nov was the best month (£10.3K profit), while May, Jul, Sep and Dec all made a loss. May was the worst at -£3.7K.
- **Clothing drives volume, not value.** It accounts for 62.6% of units sold, but its profit (£13.3K) is only marginally ahead of Electronics (£13.2K), which sells under a third of the units.
- **Printers and Bookcases are the top profit sub-categories** (£8.6K and £6.5K), together contributing more than the next three combined.
- **Pay on Delivery is the dominant payment method** at 43.7% of units, followed by Bank Transfer (20.6%).
- **Customer revenue is spread out.** The top customer (Isla Reid, £9.9K) accounts for only about 2% of total revenue, so there is low dependency on any single buyer.
- **About 35% of order lines (529 of 1,500) are loss-making**, which is the main driver of the thin overall margin and the biggest opportunity for improvement.

---

## Dashboard Features

- **KPI cards:** revenue, profit, quantity and average order value.
- **Revenue by Quarter:** quick view of seasonality.
- **Profit by Month:** column chart with negative months highlighted in red.
- **Revenue by Region (Top 5):** where the money comes from.
- **Quantity by Category:** donut chart of the product mix.
- **Revenue by Customer (Top 4):** highest-value customers.
- **Quantity by Payment Method:** donut chart of payment preferences.
- **Profit by Sub-Category (Top 5):** most profitable product lines.
- Consistent navy, blue and red colour palette, with red and teal used for emphasis.

---

## Tools and Skills

- **Power BI Desktop:** data modelling, DAX and report design
- **DAX:** measures and aggregations
- **Power Query:** data loading and type conversion
- **Data visualisation:** KPI cards, bar, column and donut charts
- **Python (pandas):** used to validate the dashboard figures against the raw data

---

## Assumptions and Limitations

- Amounts are assumed to be in **GBP (£)**, as the source files do not state a currency.
- The data covers a single year, so year-over-year trends cannot be assessed.
- `Profit` is taken as provided. Cost and discount details are not in the dataset, so the causes of loss-making lines cannot be explored.
- "Top 5" and "Top 4" visuals show only the leading categories, not the full distribution.

---

## Author

**Indumathi**
GitHub: [@IndumathiDT](https://github.com/IndumathiDT)
LinkedIn: _add your profile link_

Feedback and suggestions are welcome. Feel free to open an issue or get in touch.
