# FinSight Distribution & Consumer Products Ltd. — Financial Analytics Capstone (Group 24)

**Prepared by:** Ifunanya Okpara & Group 24  
**Date:** December 2026  
**Tools:** Microsoft Excel / Power Query, Power BI Desktop, DAX, Star Schema Modeling

## Executive Summary

Over the 2024–2025 financial period, **FinSight Distribution & Consumer Products Ltd.** grew total revenue by **+52.63% YoY** (from **₦1.41B** in 2024 to **₦2.15B** in 2025, totaling **₦3.56B** across both years). Despite strong top-line expansion, **Net Profit Before Tax (NPBT)** moved deeper into loss—from **-₦691.10M** in 2024 to **-₦1.38B** in 2025 (**+99.01%** increase in net loss; **-₦2.07B** combined).

Profitability was compressed primarily by three cost pressures:
1. **Cost of Goods Sold (COGS) Inflation (+61.92% YoY):** COGS rose faster than revenue (from **₦1.17B** to **₦1.90B**), compressing **Gross Profit Margin** from **16.73%** in 2024 to **11.67%** in 2025 (**13.67%** combined).
2. **Generator Diesel & Fuel Costs (+183.23% YoY):** Diesel and generator fuel jumped from **₦176.88M** to **₦500.97M** (**+₦324.09M**), representing **46.8%** of the total operating expense increase.
3. **Secondary Outbound Freight (+190.32% YoY):** Secondary distribution and freight costs rose from **₦73.52M** to **₦213.44M** (**+₦139.92M**) amid broader haulage cost inflation.

## Data Model & DAX Architecture

* **Star Schema:** `FactFinancialTransactions` connected via single-direction, one-to-many relationships to `DimAccount`, `DimDepartment`, `DimBranch`, `DimCostCentre`, and a dynamic DAX calendar table (`DimDate`).
* **Data Hygiene & Modeling Fixes:** Converted `TransactionDate` to a proper date type, mapped missing `DepartmentID` (`96` rows) and `CostCentreID` (`58` rows) records to `Unassigned` (`DEP000` and `CC000`) so totals remain complete, separated `Bank & Merchant Charges`, and resolved `PLLineSort` and `YearMonthSort` ordering.
* **Key DAX Measures:** Core P&L measures (`Total Revenue`, `Cost of Goods Sold`, `Gross Profit`, `Gross Profit Margin %`, `Operating Expenses`, `Operating Profit (EBIT)`, `Net Profit Before Tax`, `Net Result`), YoY measures (`Revenue PY`, `Revenue YoY Growth NGN`, `Revenue YoY Growth %`, `OPEX PY`, `OPEX YoY Growth %`), and MoM measures (`Revenue PM`, `Revenue MoM Growth %`, `OPEX PM`, `OPEX MoM Growth %`).

## Four-Page Power BI Dashboard

* **Page 1 — Executive P&L Matrix & KPI Cards:** Hierarchical P&L statement (`PLSection`, `PLGroup`, `PLLine`) across 2024 and 2025 with combined two-year KPI cards (`₦3.56bn` Total Revenue, `13.67%` Gross Profit Margin %, `₦2.47bn` Operating Expenses, `-₦2.07bn` Net Profit Before Tax).
* **Page 2 — Monthly Trends & Expense Breakdown:** Chronological (`2024-01` to `2025-12`) monthly trend of Total Revenue vs. Operating Expenses, `Revenue MoM Growth %`, and Operating Expenses by `PLLine`.
* **Page 3 — Branch Performance:** Branch-level `Net Result` comparison and branch revenue cards across FinSight's commercial locations.
* **Page 4 — Departmental OPEX:** Operating expenses broken down by `DepartmentName` (including `Unassigned`), highlighting cost concentration in `Facilities & Administration` and `Logistics & Fleet`.

## Strategic Recommendations

1. **Solar-Hybrid Energy Transition:** Deploy commercial solar-hybrid inverter systems at high-consumption facilities to reduce generator runtime and cut power overhead by an estimated **35%–45%** in Year 1 (subject to site energy audits).
2. **Freight & Logistics Rationalization:** Consolidate secondary distribution routes and negotiate fixed-rate 3PL agreements to curb exposure to transport price volatility.
3. **Margin-Based Pricing Realignment:** Introduce cost-plus pricing adjustments across wholesale and institutional lines with a target gross margin floor of **18%** (up from **11.67%** in 2025).

## Repository Files

* `FinSight Financial Analytics Report Group24.pdf` — Final management report with Group 24 cover page, P&L tables, dashboard figures, and recommendations
* `Financial DashboardPDFGROUP24.pdf` — Exported 4-page Power BI executive dashboard
* `Financial DashboardGroup24CapstoneProject.pbit` — Power BI data model and template
* `FinSight_Cleaned_Data.xlsx` — Cleaned financial transaction and dimension tables
