# 🌾 Commodity Price Fluctuation Analysis in India

An end-to-end agricultural market analytics and business intelligence solution analyzing **18,020 wholesale mandi transactions** across **28 Indian States/Union Territories**, **523 districts**, **1,946 standardized markets**, **274 commodities**, and **579 crop varieties** (trading date: **December 11, 2026**).

---

## 📊 Executive Summary & Key Metrics

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Total Mandi Transactions** | **18,020** | Across 28 States/UTs & 1,946 markets |
| **Cumulative Modal Value** | **₹9.60 Cr** | Exact: ₹9,60,01,228.23 |
| **Mean Modal Price / Qtl** | **₹5,327.48** | Median: ₹3,850.00 \| Std Dev: ₹7,254.27 |
| **Avg Intra-Day Volatility** | **₹908.68 / Qtl** | 17.06% of Mean Modal Price (Median: ₹500.00) |

---

## 🎯 Project Objective

To clean, standardize, and model wholesale agricultural pricing records from **Data.gov.in** using **Excel**, **Power Query**, and **Power BI**. The interactive executive dashboard evaluates:
* **Benchmark Modal Pricing:** Comparing mean vs. median modal rates across regions and crops.
* **Intra-Day Price Volatility:** Measuring daily price spreads (`Max Price - Min Price`).
* **Regional & Grade Concentration:** Identifying high-volume trading states and quality grading distributions.

---

## 🛠️ Tech Stack & Workflow

1. **Data Extraction & Audit (`Commodity Raw Data`):**
   * Ingested **18,020 rows × 10 columns** (`State`, `District`, `Market`, `Commodity`, `Variety`, `Grade`, `Arrival_Date`, `Min Price`, `Max Price`, `Modal Price`) with zero missing values.
2. **Data Transformation (`Power Query` & `Excel`):**
   * Standardized inconsistent casing, trailing spaces, and punctuation into imputed columns (`District Impultation`, `Market Impultation_2`, `Commodity Impultation`, `Variety Imputation`, `Grade Impultation`).
   * Consolidated **1,947 raw markets → 1,946 unique markets** and **14 raw grades → 12 clean grade tiers**.
   * Engineered the `Volatility` metric (`Max Price - Min Price`) resulting in an enriched **18,020 rows × 17 columns** dataset.
3. **Data Modeling & DAX (`Power BI`):**
   * Built a **One-to-Many (`1:*`) single-direction relationship** linking `State Wise Market Count` to `Data_Processing`.
   * Authored custom DAX measures (`Total_Revenue Per Day`, `Average Model Price`, `Avg Price Spread`, `Median of Model price`, `Price Volatility %`, `Top 5 States Market Count`) and calculated columns (`Price_Tier`, `Price Stability`, `Modal Skew`).
4. **Data Visualization (`Power BI Executive Dashboard`):**
   * Designed a single-page executive report featuring **4 KPI cards**, **2 bar charts**, **1 funnel chart**, **1 donut chart**, **1 filled/bubble map**, **1 pivot matrix**, and **2 interactive slicers** (`Commodity`, `State`).

---

## 📈 Key Analytical Insights

* **Regional Concentration:** Over **62%** of national mandi activity is concentrated in four states—led by **Tamil Nadu** (7,153 entries, ~39.7%), **Madhya Pradesh** (1,853), **Maharashtra** (1,250), and **Kerala** (1,085).
* **Price Dispersion:** Average Min, Modal, and Max prices stand at **₹4,839.44**, **₹5,327.48**, and **₹5,748.12** per quintal, reflecting an average intra-day spread of **₹908.68/quintal**.
* **Tamil Nadu Price Stability:** Within Tamil Nadu's 7,153 records, **72.88% (5.21K)** exhibit active intra-day price fluctuations (`Volatility > 0`), while **27.12% (1.94K)** remain completely stable (`Volatility = 0`).
* **Grade Distribution:** **55.99% (10,090 records)** trade under unstandardized `Local` grading, followed by `Faq` (4,484), `Medium` (1,212), `Grade A` (723), `Non Faq` (631), and `Grade B` (470).

---

## 🔮 Strategic Market Forecast (Q1–Q2 2027)

* **Anchored Cereal Staples:** **Paddy Common** (avg spread ₹320.11/qtl) and **Wheat** (₹339.85/qtl) are projected to remain price-anchored within a **±4% to 6%** band backed by MSP procurement and steady rabi arrivals.
* **Elevated Perishable Volatility:** **Onion** (₹846.51/qtl), **Banana** (₹837.05/qtl), **Green Chilli** (₹740.03/qtl), and **Tomato** (₹423.70/qtl) face a high likelihood of **15%–25% upward price spikes** during winter-to-summer seasonal transitions across Maharashtra, Karnataka, and Madhya Pradesh.

---

## 📂 Repository Structure

```text
├── data/
│   ├── Commodity_Raw_Data.xlsx          # Original 18,020 × 10 dataset
│   └── Data_Processing.xlsx             # Cleaned 18,020 × 17 dataset with imputed fields
├── dashboard/
│   └── Commodity_Price_Analysis.pbix    # Power BI model, DAX measures & report visuals
├── docs/
│   └── Commodity_Price_Report.pdf       # Full technical audit & business intelligence report
└── README.md
```

---

 Query standardization pipeline.

