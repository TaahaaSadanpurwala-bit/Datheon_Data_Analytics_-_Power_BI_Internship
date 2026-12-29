# Superstore Sales Performance, Seasonality & Discount Sensitivity Analysis

**Organization:** Datheon (Virtual Internship — Task 1)

**Author:** Data Analyst Intern

**Tools:** Python (`pandas`, `numpy`, `matplotlib`, `seaborn`), Jupyter Notebook, Markdown

**Dataset:** `superstore_sales.csv` (Jan 2015 – Dec 2018 Retail Transactions)

## 1. Project Overview & Problem Statement

Retail profitability often erodes silently when promotional discounting and category mix are left unmonitored. This project analyzes four years of historical retail order data (`2015–2018`) to answer four core business questions:

1. **Customer Purchase Volume:** How frequently do customers order, and how concentrated are revenue and profit across the customer base?

2. **Monthly Seasonality:** How does sales velocity evolve over time, and which calendar months drive peak demand?

3. **Category, Region & Segment Performance:** Which product lines, geographic regions, and customer segments generate high revenue versus high profit margin?

4. **Discount Sensitivity:** At what discount threshold does promotional pricing flip line-item profitability from positive to negative?

## 2. Repository Structure

```
├── superstore_sales.csv            # Raw input dataset (10,800 rows x 21 columns)
├── superstore_sales_analysis.ipynb # End-to-end exploratory & statistical analysis notebook
└── README.md                       # Executive documentation, methodology & key takeaways

```

## 3. Data Cleaning & Preparation

A thorough data audit of `superstore_sales.csv` (`10,800` rows × `21` columns) identified and resolved three structural data-quality issues prior to aggregation:

* **Removal of Non-Order Rows:** Rows `0–9,993` (`9,994` rows) represent valid sales order line items. Rows `9,994–9,998` contain regional manager metadata (`Person`, `Region`) shifted into the first two columns, and rows `9,999–10,799` (`800` data rows) contain returned order IDs. Filtering `Order Date.notnull()` isolated the `9,994` valid order records without distorting revenue or order counts.

* **Missing Value Audit:** Only `11` valid order rows contained missing `Postal Code` values (all located in **Burlington, Vermont**). These records were retained as they do not affect regional, categorical, or financial metrics.

* **Feature Engineering:** Converted `Order Date` and `Ship Date` to `datetime64`, verified zero duplicate records, and engineered `Year`, `Month`, `MonthName`, `YearMonth`, `ShipDays`, and `ProfitMargin_%`.

## 4. Key Performance Indicators (2015–2018)

| Metric | Value | 
| ----- | ----- | 
| **Total Revenue** | \$2,297,200.86 | 
| **Total Profit** | \$286,397.02 | 
| **Overall Profit Margin** | 12.47% | 
| **Unique Orders** | 5,009 | 
| **Total Units Sold** | 37,873 | 
| **Unique Customers** | 793 | 
| **Average Order Value (AOV)** | \$458.61 | 
| **Avg Orders per Customer** | 6.32 orders (Median: 6.0) | 
| **Avg Spend per Customer** | \$2,896.85 (Median: $2,256.39) | 

## 5. Dimensional & Discount Findings

### Product Category Performance

| Category | Sales (\$) | Profit (\$) | Margin (%) | Units Sold | Unique Orders | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **Technology** | \$836,154.03 | \$145,454.95 | 17.40% | 6,939 | 1,544 | 
| **Furniture** | \$741,999.80 | \$18,451.27 | 2.49% | 8,028 | 1,764 | 
| **Office Supplies** | \$719,047.03 | \$122,490.80 | 17.04% | 22,906 | 3,742 | 

### Regional Performance

| Region | Sales (\$) | Profit (\$) | Margin (%) | Avg Discount | Unique Orders | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **West** | \$725,457.82 | \$108,418.45 | 14.94% | 10.9% | 1,611 | 
| **East** | \$678,781.24 | \$91,522.78 | 13.48% | 14.5% | 1,401 | 
| **Central** | \$501,239.89 | \$39,706.36 | 7.92% | 24.0% | 1,175 | 
| **South** | \$391,721.90 | \$46,749.43 | 11.93% | 14.7% | 822 | 

### Customer Segment Performance

| Segment | Sales (\$) | Profit (\$) | Margin (%) | Units Sold | Unique Orders | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **Consumer** | \$1,161,401.34 | \$134,119.21 | 11.55% | 19,521 | 2,586 | 
| **Corporate** | \$706,146.37 | \$91,979.13 | 13.03% | 11,608 | 1,514 | 
| **Home Office** | \$429,653.15 | \$60,298.68 | 14.03% | 6,744 | 909 | 

### Discount Sensitivity Summary

| Discount Tier | Line Items | Sales (\$) | Profit (\$) | Margin (%) | 
| ----- | ----- | ----- | ----- | ----- | 
| **0% (No Discount)** | 4,798 | \$1,087,908.47 | \$320,987.60 | +29.51% | 
| **10% – 20% Discount** | 3,803 | \$846,522.24 | \$100,785.48 | +11.91% | 
| **30% – 50% Discount** | 537 | \$298,541.41 | \-\$58,817.01 | \-19.70% | 
| **60% – 80% Discount** | 856 | \$64,228.74 | \-\$76,559.06 | \-119.20% | 

## 6. Executive Takeaways & Recommendations

1. **Enforce a 20% Discount Guardrail to Eliminate Margin Erosion:**

   Line items discounted between **0% and 20%** generate **\$421,773.08** in combined profit (`+11.82%` to `+29.51%` margins). Every discount tier at **30% or higher** produces net losses (`-10.05%` at 30% discount down to `-180.03%` at 80% discount), destroying **\$135,376.07** in profit. Leadership should cap standard promotional discounts at 20% and require managerial sign-off for deeper markdowns.

2. **Restructure Pricing & Discounting in Furniture:**

   **Technology** (`17.40%` margin) and **Office Supplies** (`17.04%` margin) account for **93.56%** of total profit. Conversely, **Furniture** generates **\$741,999.80** in top-line revenue (`32.30%` share) but delivers only **\$18,451.27** in profit (`2.49%` margin), heavily dragged down by deep discounts on Tables and Bookcases.

3. **Align Inventory & Fulfillment Ahead of September and Q4 Surges:**

   Cumulative sales peak in **November** (**\$352,461.07**, `753` orders), **December** (**\$325,293.50**, `702` orders), and **September** (**\$307,649.95**, `688` orders), compared to a Q1 low in **February** (**\$59,751.25**). Procurement, warehouse staffing, and targeted marketing should scale up in August ahead of the Q3/Q4 wave.

4. **Audit Promotional Practices in the Central Region:**

   The **Central** region records the lowest profit margin (**7.92%**, **\$39,706.36** profit on **\$501,239.89** sales) and the highest average discount (**24.0%**), more than double the **West** region's average discount (**10.9%**, **14.94%** margin). Aligning Central's discounting policy with West and East benchmarks offers an immediate bottom-line lift.

5. **Scale Repeat Purchase Frequency While Protecting High-Margin Segments:**

   **Consumer** drives the largest revenue scale (**\$1,161,401.34**, `50.56%` share), while **Home Office** delivers the strongest profitability (**14.03%** margin) followed by **Corporate** (**13.03%** margin). Retention campaigns should focus on increasing repeat order frequency (`6.32` orders per customer) via product bundling rather than steep price cuts.

## 7. How to Reproduce

1. Clone or download this repository and ensure `superstore_sales.csv` is in the root directory.

2. Install required Python libraries:

   ```
   pip install pandas numpy matplotlib seaborn jupyter
   
   ```

3. Launch Jupyter Notebook and run all cells in `superstore_sales_analysis.ipynb`:

   ```
   jupyter notebook superstore_sales_analysis.ipynb
   
   ```
