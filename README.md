# E-Commerce Sales Dashboard — Power BI Project

**Author:** Naren Karthikeyan  
**Tool:** Microsoft Power BI Desktop  
**Dataset:** Indian E-Commerce Sales (2022–2023) — 4 tables, 10,760 total rows  
**Domain:** E-Commerce / Retail  
**GitHub:** github.com/A-NarenKarthikeyan
**LinkedIn:** linkedin.com/in/narenkarthikeyana/  

---

## Project Overview

An end-to-end Power BI project built on a multi-table Indian e-commerce dataset — covering data loading, Power Query cleaning, star schema data modelling, DAX measure writing, and interactive dashboard creation. The project follows a business-problem-first approach where every visualisation is driven by a real stakeholder question rather than arbitrary chart selection.

---

## Dataset Description

Four relational tables designed to mirror how real e-commerce data lives in a database:

| Table | Rows | Type | Description |
|---|---|---|---|
| Orders | 7,960 (after cleaning) | Fact | Transactional data — sales, profit, quantity, shipping, payment |
| Customers | 2,000 | Dimension | Customer demographics — city, state, segment |
| Products | 28 | Dimension | Product catalogue — category, price, cost, margin |
| Dates | 730 | Dimension | Full date table for time intelligence |

**Product categories:** Electronics, Fashion, Home, Sports, Books

**Customer segments:** Retail, Business, Premium

**Indian cities covered:** Mumbai, Delhi, Bangalore, Chennai, Hyderabad, Pune, Kolkata, Ahmedabad, Jaipur, Surat, Lucknow, Kochi

---

## Phase 1 — Power Query (Data Cleaning)

Each table was validated and cleaned inside Power Query Editor before loading:

| Table | Action Taken |
|---|---|
| Orders | Replaced null Payment_Method with "Unknown", removed duplicates, kept loss-making orders for profit analysis |
| Customers | Validated — clean, Join_Date confirmed as Date type |
| Products | Added custom column `Profit_Margin_Pct = (Unit_Price - Unit_Cost) / Unit_Price * 100` |
| Dates | Validated — 730 consecutive dates, no gaps, marked as official Date Table |

---

## Phase 2 — Data Modelling (Star Schema)

Built a Star Schema with Orders as the central Fact table and 3 Dimension tables:

```
           [Dates]
              |
           (1:*)
              |
(1:*)——— [Orders] ———(1:*)
|                        |
[Customers]          [Products]
```

**Relationships:**
| From | To | Cardinality | Cross Filter |
|---|---|---|---|
| Customers[Customer_ID] | Orders[Customer_ID] | One to Many | Single |
| Products[Product_ID] | Orders[Product_ID] | One to Many | Single |
| Dates[Date] | Orders[Order_Date] | One to Many | Single |

**Why Single cross-filter direction:**
Dimension tables filter the Fact table — not the other way around. This prevents ambiguous filter paths and incorrect DAX calculations.

---

## Phase 3 — DAX Measures

All measures written using best practices — DIVIDE for safe division, HASONEVALUE so year comparisons show only when one year is selected.

### Base Measures
```dax
Total Revenue = SUM(Orders[Sales])

Total Profit = SUM(Orders[Profit])

Total Orders = DISTINCTCOUNT(Orders[Order_ID])

AOV = DIVIDE([Total Revenue], [Total Orders], 0)

Profit Margin % = DIVIDE([Total Profit], [Total Revenue], 0) * 100

Loss Orders = CALCULATE([Total Orders], Orders[Profit] < 0)

Loss Amount = CALCULATE([Total Profit], Orders[Profit] < 0)
```

### CALCULATE Measures
```dax
Electronics Revenue = 
CALCULATE([Total Revenue], Products[Category] = "Electronics")

Delivered Revenue = 
CALCULATE([Total Revenue], Orders[Order_Status] = "Delivered")

Revenue % of Total = 
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALL(Products)), 0)
```

### Time Intelligence Measures
```dax
Revenue LY = 
CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(Dates[Date]))

Revenue Change =
IF(
    HASONEVALUE(Dates[Year]) && NOT ISBLANK([Revenue LY]),
    [Total Revenue] - [Revenue LY]
)

YoY Change % =
IF(
    HASONEVALUE(Dates[Year]),
    DIVIDE([Revenue Change], [Revenue LY])
)
```

### Operations Measures
```dax
Delivery Rate % = 
DIVIDE(
    CALCULATE([Total Orders], Orders[Order_Status] = "Delivered"),
    [Total Orders], 0) * 100
```

---

## Phase 4 — Dashboard

Six business problems solved, each driving a specific visualisation:

### Business Problem 1 — Revenue vs Profitability
**Question:** Which categories drive revenue vs actually make profit?
**Visual:** Line and Stacked Column Chart (combo)
**Finding:** Electronics = 83% of revenue but lowest margin (13.3%), and 94% of all losses. Books = highest margin (50.8%) but very low volume.

### Business Problem 2 — Growth Trend
**Question:** Are we growing compared to last year month by month?
**Visual:** Dual Line Chart (2022 vs 2023)
**Finding:** Revenue fell 1.8% in 2023, mainly because of drops in April, June and July.

### Business Problem 3 — Customer Segments
**Question:** Which segment is most valuable?
**Visual:** Donut Chart + AOV Card (cross-filtered)
**Finding:** Retail = 54% of revenue. AOV is similar across segments (₹28.3K–29.2K).

### Business Problem 4 — Order Fulfilment
**Question:** How healthy is our delivery vs returns vs cancellations?
**Visual:** 100% Stacked Bar Chart by Category
**Finding:** Delivery rates are similar across all categories (about 82–83%).

### Business Problem 5 — Payment Methods
**Question:** Which payment method is most popular and which drives highest spend?
**Visual:** Side-by-side Clustered Bar Charts
**Finding:** UPI = highest volume. COD = highest AOV. Improving COD experience could lift revenue.

### Business Problem 6 — Shipping Analysis
**Question:** Does faster shipping lead to better outcomes?
**Visual:** Donut + Bar + 100% Stacked Bar
**Finding:** Standard is the most used (59%). Delivery rates are close across modes (82–83%), so faster shipping shows no clear advantage.

---

## Key Business Insights

1. **Electronics dependency risk** — 83% of revenue at a 13.3% margin. Fashion, Sports and Books earn roughly 3x that margin, at much lower volume.

2. **Losses are concentrated** — Loss-making orders cost about ₹1.30M, and Electronics accounts for 94% of it.

3. **2023 decline** — Revenue fell 1.8%. April, June and July were the main drops. The cause needs further analysis.

4. **Premium segment is small** — 14% of revenue, with AOV similar to other segments.

5. **COD order value** — COD has the highest AOV (₹31.4K), though it is used in only about 10% of orders.

6. **Fulfilment** — Delivery rates are about 82–83% across all categories and shipping modes.

---

## Dashboard Features

- 5 KPI cards — Revenue, Profit, Orders, AOV, Profit Margin %
- Revenue vs Profit combo chart with margin % line
- Monthly trend dual line (2022 vs 2023 comparison)
- Customer segment donut with interactive AOV card
- Order status 100% stacked bar by category
- Payment method side-by-side bars
- Shipping mode analysis (3 visuals)
- Year slicer — filters entire dashboard
- Cross-filtering enabled across all visuals

---

## DAX Concepts Demonstrated

- Basic aggregations (SUM, DISTINCTCOUNT)
- Safe division (DIVIDE)
- Conditional filtering (CALCULATE)
- Context modification (ALL)
- Time intelligence (SAMEPERIODLASTYEAR)
- Selection checks (HASONEVALUE)
- Percentage of total pattern

---

## Data Modelling Concepts Demonstrated

- Star schema design
- Fact vs Dimension table distinction
- One-to-Many relationships
- Single cross-filter direction
- Date table configuration for time intelligence
- Power Query transformations (type fixing, null handling, custom columns)

---

## Tools Used

- Microsoft Power BI Desktop
- Power Query (M language)
- DAX (Data Analysis Expressions)

---

## Workbook Structure

| Page | Purpose |
|---|---|
| Dashboard | Final interactive dashboard — all visuals |
| Analysis | Individual visual exploration and testing |

---

*Part of an end-to-end Data Analyst preparation path covering SQL → Excel → Python → Statistics → Power BI.*
