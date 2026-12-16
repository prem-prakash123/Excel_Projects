# NovaMart India — FY 2025–26 Executive MIS & Logistics Profitability Dashboard

An end-to-end Microsoft Excel & Power Query MIS portfolio project transforming two uncleaned half-year ERP order dumps (`525` raw rows) into an automated, slicer-driven executive dashboard tracking omnichannel revenue, net operating profit, courier SLA compliance, and RTO losses across 8 Indian hubs.



> **GitHub Setup Note:** Save your polished dashboard image as `assets/novamart_executive_dashboard.png` in this repository so it renders automatically above.

## Repository Metadata (Copy into GitHub Settings)

- **Repository Name:** `novamart-india-mis-excel-dashboard`
- **Short Description (About):** `End-to-end Excel & Power Query MIS project analyzing ₹1.77 Cr omnichannel sales, 23.13% net margin, courier SLA compliance, and RTO profitability across 8 Indian hubs (FY 2025–26).`
- **GitHub Topics / Tags:** `excel`, `power-query`, `mis-reporting`, `excel-dashboard`, `data-cleaning`, `data-analytics`, `pivot-tables`, `ecommerce-analytics`, `supply-chain-analytics`, `portfolio-project`

## Business Objective

Leadership at **NovaMart India** needed a single-view FY 2025–26 MIS report to replace fragmented H1 and H2 ERP exports and answer four core questions:

1. What is our true **Net Operating Profit** after accounting for discounts, COGS, shipping, fuel surcharges, COD fees, and RTO penalties?
2. Which **Indian hubs** and **product categories** drive the highest revenue and margin?
3. How do our **4 logistics partners** perform against city-level delivery SLA targets?
4. How much profit is being lost to **Return to Origin (RTO)** orders, and where does seasonal demand peak?

## Raw Data Challenges & Cleaning Pipeline

Starting from two uncleaned ERP sheets (`01_Raw_Orders_H1` for Apr–Sep 2025 and `02_Raw_Orders_H2` for Oct 2025–Mar 2026) plus three reference dimension tables (`Product_Master`, `Target_Master`, `Courier_Master`), the following ETL and audit steps were executed:

| Cleaning / Audit Area | Raw Data Issue Found | Resolution Applied |
| :--- | :--- | :--- |
| **Multi-Sheet Append** | FY 2025–26 transactions split across two separate H1 and H2 ERP exports (`265` + `260` = `525` rows) | Combined into one unified `Orders_Master` fact table via Power Query Append |
| **Cross-Sheet & Intra-Sheet Deduplication** | `15` duplicate `Order_ID` records hidden within H1, within H2, and overlapping late-September boundaries | Deduplicated to `510` unique orders while preserving first valid occurrence |
| **Date Standardization** | Mixed text date formats (`YYYY-MM-DD`, `DD/MM/YYYY`, `DD-Mon-YYYY`) and blank delivery dates | Parsed into true Excel Date serials; retained blank `Delivery_Date` for undelivered statuses |
| **City & Status Normalization** | Typo/alias city names (`Bombay`, `Calcutta`, `Hydrabad`, `New Delhi`, `Ahemdabad`) and split RTO labels (`Returned` vs. `RTO (Return To Origin)`) | Standardized to 8 official hubs and 4 clean statuses (`Delivered`, `RTO (Return To Origin)`, `Cancelled`, `In Transit`) |
| **Phone & Numeric Hygiene** | Mixed `+91`, leading `0`, spaces, hyphens in phone numbers; `"10%"` / `"15 %"` text discounts; `"units"` text in quantities | Stripped non-numeric characters and leading zeros; coerced quantities and discounts to numeric/percentage types |
| **Data Quality Exception Audit** | Impossible records (`Delivery_Date < Order_Date` and `Quantity <= 0`) | Flagged and isolated anomalies instead of fabricating fixes to protect SLA and revenue accuracy |

## Financial & Operational Modeling Logic

All three master tables (`Product_Master`, `Target_Master`, `Courier_Master`) were joined into `Orders_Master` using `VLOOKUP`, followed by engineered financial and operational metrics:

- **Delivered Net Revenue:** `Quantity × Unit_MRP × (1 − Discount_Pct)` for `Delivered` orders (`₹0` for Cancelled, RTO, and In Transit).
- **18% GST Amount:** `Net_Revenue × GST_Rate` tracked separately for tax reporting (excluded from operating profit).
- **COGS (`Total_Cost`):** `Quantity × Unit_Cost` for `Delivered` orders only.
- **Total Logistics Cost:**
  - `₹0` for `Cancelled` orders.
  - `(Base_Shipping + Weight_Handling) × (1 + Fuel_Surcharge_%)` for all shipped orders.
  - `+ COD_Fee` for `Delivered` COD orders.
  - `+ RTO_Penalty` for `RTO (Return To Origin)` orders.
- **Net Operating Profit:** `Net_Revenue − Total_Cost − Logistics_Cost` (with `In Transit` set to `₹0` pending delivery, while `RTO` records full negative logistics loss).
- **SLA Compliance:** `Delivered` orders where `(Delivery_Date − Order_Date) <= SLA_Target_Days` marked `Met`, otherwise `Breached` (`N/A` for undelivered orders).
- **Indian Financial Year Quarters (`FY_Quarter`):** `Q1` (Apr–Jun), `Q2` (Jul–Sep), `Q3` (Oct–Dec Diwali peak), `Q4` (Jan–Mar).

## Executive KPI Summary (FY 2025–26)

| KPI | FY 2025–26 Actual | Context |
| :--- | :---: | :--- |
| **Delivered Net Revenue** | **₹1,76,89,181** | Across `380` delivered orders (`510` total unique orders) |
| **Net Operating Profit** | **₹40,90,669** | After COGS, shipping, fuel surcharge, COD fees, and RTO penalties |
| **Net Profit Margin** | **23.13%** | Calculated dynamically via PivotTable Calculated Field |
| **SLA Compliance Rate** | **67.4%** | `256` Met vs. `124` Breached out of `380` delivered orders |
| **RTO Rate** | **14.71%** | `75` RTO orders out of `510` total orders (`43` Cancelled, `12` In Transit) |

## Key Business Insights

- **Festive Demand Surge:** The Oct–Nov Diwali period generated **₹53.5L** in Net Revenue (**30%** of full-year sales), peaking in November at **₹28.5L**.
- **Wide Courier SLA Gap:** **BlueDart** leads on-time delivery at **85.7% SLA** (`96/112`) followed by **Delhivery** at **70.9%** (`83/117`), whereas **Ecom Express** trails at **46.5%** (`33/71`) and **XpressBees** at **55.0%** (`44/80`).
- **Hub Revenue Concentration:** **Bengaluru (₹38.7L)** and **Mumbai (₹34.6L)** together drive **41%** of total revenue, while **Kolkata (₹6.9L)** and **Ahmedabad (₹8.0L)** remain under-penetrated.
- **Category Profit Drivers:** **Electronics (31%)** and **Ergonomic Furniture (28%)** contribute **59%** of total Net Profit, followed by **Home Appliances (24%)**, **Accessories (9%)**, and **Smart Wearables (8%)**.

## Business Recommendations

1. **Rebalance Courier Allocation:** Shift high-value Electronics and priority shipments away from Ecom Express (`46.5%` SLA) toward BlueDart and Delhivery to lift overall SLA compliance above `80%`.
2. **Reduce COD-Driven RTO Losses:** Introduce automated WhatsApp/IVR confirmation for COD orders and small prepaid checkout incentives to bring the `14.71%` RTO rate below `10%`.
3. **Pre-Position Q3 Festive Inventory:** Increase buffer stock in Bengaluru, Mumbai, and Hyderabad ahead of October to capture peak Diwali demand without SLA breaches.

## Tools & Excel Skills Demonstrated

- **Microsoft Excel & Power Query:** Multi-sheet append, deduplication, text/date normalization, data type enforcement
- **Formulas & Modeling:** `VLOOKUP`, nested `IF`/`AND`/`OR`, `GETPIVOTDATA`, `IFERROR`, `INDEX`/`MATCH`, `MONTH`/`CHOOSE` Indian FY logic
- **BI & Visualization:** PivotTables, Calculated Fields, Combo/Bar/Donut PivotCharts, KPI Cards linked via Formula Bar, Interactive Slicers synced with **Report Connections**

## Repository Structure

- `data/NovaMart_India_Raw_MIS_Portfolio_Project.xlsx` — Raw uncleaned dataset (`H1`, `H2`, and `Master_Tables`)
- `workbook/NovaMart_India_MIS_Executive_Dashboard.xlsx` — Completed workbook with `Orders_Master`, `Pivot_Staging`, and `Executive_Dashboard`
- `assets/novamart_executive_dashboard.png` — Final high-resolution Executive Dashboard preview
- `README.md` — Project documentation, methodology, KPIs, and business insights

## How to Upload to GitHub (5-Minute Steps)

1. Go to [github.com/new](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fnew), set **Repository name** to `novamart-india-mis-excel-dashboard`, paste the **Short Description** above, select **Public**, and click **Create repository**.
2. Click **uploading an existing file** and upload this `README.md` to the root folder.
3. Click **Add file → Create new file**, type `assets/novamart_executive_dashboard.png` (or use **Upload files** inside the `assets` folder) to upload your dashboard PNG, and upload your `.xlsx` file inside a `workbook/` folder.
4. Click the gear icon next to **About** on the right side of your repo and paste the **GitHub Topics / Tags** listed at the top so recruiters can find your project.
