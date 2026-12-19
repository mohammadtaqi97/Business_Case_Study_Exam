# Regional Sales Pipeline & Bottleneck Analysis (FY 2025)

Practical Exam – Set B business case study covering SQL analysis, Power BI reporting (`Business Case Study.pbix`), and executive documentation on `RegionalSales2025.csv` (25,000 orders across East, North, South, and West).

## Key Metrics
| Metric | Value | Share / Notes |
| :--- | :--- | :--- |
| Gross Pipeline | $13,577,429.81 | 25,000 orders (100.00%) |
| Completed Sales | $9,719,016.32 | 18,395 orders (73.58% completion) |
| Cancelled Orders | $1,775,266.49 | 3,297 orders (13.19%) |
| Returned Orders | $2,083,147.00 | 3,308 orders (13.23%) |
| Total Revenue Loss | $3,858,413.49 | 28.42% of gross pipeline |

## Key Findings
- **Seasonality:** Completed revenue is lowest in February ($580,848.68) and rises through Q4 to peak in December ($1,132,558.06).
- **Regions:** West leads completion at 77.87%. South is the main bottleneck with 61.40% completion and a 38.60% combined loss rate ($873,734.90 lost). North ($1,077,282.57) and West ($961,449.65) have higher raw dollar losses due to volume.
- **Product & Category Leakage:** Electronics leads completed sales ($4,219,884.21; AOV $1,133.77), while **UltraBook Pro 15** drives the top three region-product losses (North, West, East).
- **Agents:** Top 5 by completed revenue are Meera Iyer, Siddharth Verma, Ananya Shah, Vikram Desai, and Sneha Joshi. Higher cancellation rates appear for Rohan Kulkarni (24.45%), Neha Kapoor (23.54%), and Rahul Menon (21.17%).
- **Repeat Returns:** 215 customers have 3 or more returns, led by `CUST-3170` ($10,331.68) and `CUST-3198` ($7,965.58).

## Repository Contents
- `RegionalSales2025.csv` — FY 2025 order dataset
- `Business Case Study.pbix` — Interactive Power BI dashboard
- `README.md` — Project overview and summary
