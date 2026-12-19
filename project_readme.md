# Regional Sales Pipeline & Bottleneck Analysis (FY 2025)

A business case study analysing **25,000 FY 2025 orders** across the East, North, South, and West regions using **SQL**, **Power BI**, and an executive summary report. The goal is to measure realized revenue, isolate regional fulfillment bottlenecks and return leakage, and identify top-performing products and sales agents.

## Project Files
- `RegionalSales2025.csv` — Raw FY 2025 sales dataset (25,000 orders)
- `BottleneckDashboard.pbix` — Interactive Power BI dashboard with KPI cards, Region/Category/Agent slicers, monthly trend, treemap, order status breakdown, and top 5 sales agents
- `ExecutiveSummary_Report.docx` / `.pdf` — Written case study and actionable recommendations
- `monthly_sales_trend.png` — Monthly completed sales trend across regions
- `order_status_by_region_2.png` — Order status distribution (Completed vs. Cancelled vs. Returned)

## Key KPIs (FY 2025)
| Metric | Value | Share / Notes |
| :--- | :--- | :--- |
| **Gross Pipeline** | $13,577,429.81 | 25,000 orders (100.00%) |
| **Completed Sales** | $9,719,016.32 | 18,395 orders (73.58% completion) |
| **Cancelled Orders** | $1,775,266.49 | 3,297 orders (13.19%) |
| **Returned Orders** | $2,083,147.00 | 3,308 orders (13.23%) |
| **Total Revenue Loss** | $3,858,413.49 | 28.42% of gross pipeline |

## Key Findings
- **Seasonality:** Completed revenue dips lowest in **February** ($580,848.68), rises steadily through Q4 (October–December), and peaks in **December** ($1,132,558.06).
- **Regional Performance:** **West** leads completion at **77.87%**, while **South** is the primary bottleneck with only **3,790 orders**, **61.40% completion**, and a **38.60% combined loss rate** (19.76% cancelled, 18.84% returned; $873,734.90 lost).
- **Volume-Driven Losses:** **North** ($1,077,282.57) and **West** ($961,449.65) lose more in raw dollars than South due to nearly double the order volume.
- **Category & Product Leakage:** **Electronics** leads completed revenue ($4,219,884.21; AOV $1,133.77), yet **UltraBook Pro 15** drives the top three region–product losses: North ($338,712.35 | 110 orders), West ($280,082.80 | 90 orders), and East ($242,123.11 | 80 orders).
- **Top 5 Sales Agents (Completed Revenue):** Meera Iyer ($808,394.02), Siddharth Verma ($774,140.52), Ananya Shah ($749,574.68), Vikram Desai ($739,145.75), and Sneha Joshi ($734,698.24).
- **High-Cancellation Agents:** Rohan Kulkarni (East, 24.45%), Neha Kapoor (North, 23.54%), and Rahul Menon (South, 21.17%).
- **Repeat Returns:** 215 customers have ≥ 3 returns, led by `CUST-3170` (22 returns, $10,331.68) and `CUST-3198` (22 returns, $7,965.58).

## Actionable Recommendations
1. **South Region (P1 – Operations):** Audit delivery SLAs, order confirmation/COD checks, and regional stock allocation to reduce the 38.60% loss rate.
2. **UltraBook Pro 15 (P1 – Product/QA):** Run pre-dispatch hardware/packaging QA and verify listing specs before shipping to curb high-value returns.
3. **High-Cancel Agents (P2 – Sales Training):** Coach Rohan Kulkarni, Neha Kapoor, and Rahul Menon on lead qualification and follow-ups.
4. **Repeat-Return Accounts (P3 – Risk and Policy):** Add return-eligibility checks and flag repeat accounts (e.g., `CUST-3170`, `CUST-3198`) for manual review.

## Tools Used
- **SQL** — Data cleaning, aggregation, and bottleneck isolation
- **Power BI** — Interactive executive dashboard (`BottleneckDashboard.pbix`)
- **Microsoft Word / PDF** — Executive summary report (`ExecutiveSummary_Report.docx`)