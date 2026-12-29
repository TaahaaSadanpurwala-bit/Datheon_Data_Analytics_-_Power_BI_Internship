# Superstore Sales & Profitability Analytics Dashboard (Power BI)

An interactive Power BI report built for the Superstore retail dataset following a Star Schema architecture, centralized DAX measures, cross-filtering visuals, and deliverable exports (`.pbix` and high-resolution PDF report).

---

## Deliverable Mapping

* **Star Schema Modeling:** Connected to the Superstore dataset and modeled into `Fact_Orders`, `Dim_Customer`, `Dim_Products`, and `Dim_Date` (alongside supporting dimension tables such as `Dim_People` and `Dim_Geography` and a dedicated `_Measures` table).
* **DAX Measures:** Implemented `[Total Sales]`, `[Total Profit]`, `[Profit Margin %] = DIVIDE([Total Profit], [Total Sales], 0)`, and `[YoY Sales Growth %]`, plus supporting profitability and discount metrics.
* **Interactive Visuals & Slicers:** Built KPI cards (Sales, Profit, Orders, plus Margin % and YoY Growth %), chronological monthly sales & margin trend visuals, regional/category treemap breakdowns, drill-down profitability matrix & scatter diagnostics, and dynamic Date (`Year`) and `Region` slicers (plus `Category` and `Reset Filters` bookmarks).
* **Exports:** Packaged as a Power BI `.pbix` file under `dashboards/` paired with a high-resolution exported PDF report and preview PNGs.

---

## Dashboard Preview

![Executive Sales & Profit Overview](dashboards/page1_executive_overview.png)
![Product & Discount Profitability](dashboards/page2_product_profitability.png)

---

## Key Findings

* **Headline Totals (2015–2018):** **$2.30M** Total Sales, **$286.40K** Total Profit, **12.47%** Profit Margin, and **5,009** orders.
* **Seasonality & Volatility:** Monthly revenue peaks in **November 2018 ($118.4K)**, with a margin trough in **January 2016 (-18.1%)**.
* **Regional Mix:** **West** and **East** carry the largest share of revenue; **Central** trails in margin efficiency.
* **Discount Erosion:** **Tables** (`-$17,725.48`, `-8.56%` margin at `26.13%` avg discount), **Bookcases** (`-$3,472.56`, `-3.02%` margin at `21.11%` avg discount), and **Supplies** (`-$1,189.10`, `-2.55%` margin at `7.68%` avg discount) pull down overall profitability, whereas **Copiers**, **Phones**, and **Accessories** lead profit generation.

---

## Pages & Interactive Features

### Page 1: Executive Sales & Profit Overview
* **KPI Cards:** Total Sales, Total Profit, Profit Margin %, Total Orders, and YoY Sales Growth %.
* **Monthly Sales & Profit Margin Trend:** Chronological column and line chart comparing revenue against profit margin %.
* **Regional & State Revenue Share:** Treemap colored by region (`#0F172A`, `#1E40AF`, `#D97706`, `#0D9488`) with cross-filtering.
* **Slicers & Navigation:** Year (`2015`–`2018`), Region, Category, Page Navigator, and Reset Filters bookmark.

### Page 2: Product & Discount Profitability
* **Profitability Matrix:** Drill-down across `Category` → `Sub-Category` → `Product Name` with conditional formatting for losses and margins.
* **Discount vs. Margin Scatter Plot:** Plots average discount against profit margin (sized by sales, colored by category) with `0%` break-even and `20%` discount reference lines.

---

## Repository Structure

```text
├── dashboards/
│   ├── superstore_dashboard.pbix
│   ├── superstore_dashboard_report.pdf
│   ├── page1_executive_overview.png
│   └── page2_product_profitability.png
├── notebooks/
│   └── Exploratory Data Analysis (EDA) on Superstore Retail Sales.ipynb
└── README.md
