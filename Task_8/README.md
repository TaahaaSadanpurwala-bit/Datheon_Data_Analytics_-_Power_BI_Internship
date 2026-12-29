# Customer Value Segments — RFM Analysis (Task 8)

A customer segmentation project built on the **Superstore Sales** dataset as part of the **Datheon Data Analytics & Power BI Virtual Internship**. Using **Recency, Frequency, and Monetary (RFM)** scoring, this notebook scores all **793 unique customers**, groups them into actionable business segments, compares customer share against sales share, and delivers a prioritized marketing action plan.

---

## Project Objectives

* **Snapshot Date:** Set the reference date (`"today"`) as the day after the latest `Order Date` in the dataset.
* **Customer-Level Aggregation:** Collapse order line items into one row per customer (`Recency`, `Frequency` via unique `Order ID`, and `Monetary` via total `Sales`) and verify all **793** customers are accounted for.
* **Quartile Scoring (1–4):** Split `Recency`, `Frequency`, and `Monetary` into 4 equal buckets (small recency receives the highest score of `4`; tie-handling applied to `Frequency` and `Monetary`).
* **Customer Segmentation:** Map RFM scores into readable business segments: `Champions`, `Loyal Customers`, `Potential Loyalists`, `At Risk`, `Hibernating`, and `Lost`.
* **Value vs. Volume Analysis:** Compare `% of Customers` against `% of Sales` per segment to highlight revenue concentration.
* **Marketing Deliverables:** Export the scored customer list for marketing (`rfm_segments.csv`), generate a paired share chart (`rfm_segment_shares.png`), and outline one prioritized action per segment.

---

## Segment Action Plan

| Priority | Segment | Primary Action |
| :---: | :--- | :--- |
| **1** | **Champions** | VIP early access, loyalty perks, and referral incentives |
| **2** | **At Risk** | Targeted win-back campaign with a time-bound offer |
| **3** | **Loyal Customers** | Cross-sell higher-margin categories and bundle offers |
| **4** | **Potential Loyalists** | Onboarding nudges and second-order threshold discounts |
| **5** | **Hibernating** | Reactivation email digest highlighting new arrivals |
| **6** | **Lost** | Low-cost automated check-in; cap paid retargeting spend |

---

## Visualization Preview

![Customer Value Segments: Share of Sales vs. Share of Customers](rfm_segment_shares.png)

---

## Repository Contents

```text
├── rfm.ipynb                  # End-to-end RFM analysis notebook
├── rfm_segments.csv           # Scored customer list (793 customers + segments)
├── rfm_segment_shares.png     # Paired horizontal bar chart (% Sales vs. % Customers)
└── README.md                  # Project documentation

Tools Used
Python (pandas, numpy, matplotlib)

Jupyter Notebook

How to Run
Place superstore_sales.csv in the same folder as rfm.ipynb.

Open rfm.ipynb in Jupyter Notebook or VS Code and run all cells top to bottom.

Outputs (rfm_segments.csv and rfm_segment_shares.png) will be generated automatically in the working directory.
