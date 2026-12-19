# Customer Journey & Funnel Analysis Dashboard

## Objective
To create a Power BI dashboard (with an interactive HTML prototype and Excel workbook) that tracks customer behavior from awareness (**Website Visit**) to **Purchase**, analyzing conversion rates and drop-offs at each funnel stage.

## Package Contents
- `index.html` — Interactive web dashboard with KPI cards, funnel visualization, channel revenue chart, What-If Conversion Simulator, and DAX formulas.
- `Customer_Journey_Funnel_Dashboard.xlsx` — Styled Excel workbook with `Dashboard`, `Funnel_Data`, and `Channel_Data` tabs, live formulas, and embedded charts.
- `data/funnel_summary.csv` — Core funnel stage dataset (`10,000` visits → `3,000` signups → `600` purchases → `₹3,00,000` revenue).
- `data/channel_funnel_breakdown.csv` — Acquisition channel breakdown (Organic, Paid Ads, Social Media, Email/Direct).
- `powerbi/DAX_Measures.dax` — Ready-to-paste DAX measures for Power BI Desktop.
- `docs/Interview_QA_Guide.md` — Project explanation and predicted interview questions with answers.

## How to Build in Power BI Desktop
1. Open Power BI Desktop → **Get Data** → **Text/CSV** and import `data/funnel_summary.csv` and `data/channel_funnel_breakdown.csv`.
2. Create a new measures table and paste the formulas from `powerbi/DAX_Measures.dax`.
3. Add a **Funnel Chart** visual: Category = `Stage`, Values = `Users`.
4. Add **KPI / Card** visuals for `Total Visits`, `Total Signups`, `Total Purchases`, `Overall Conversion %`, `Total Revenue`, and `Revenue per Customer (AOV)`.
5. Add a **Clustered Column Chart** for Revenue by `Channel`.
