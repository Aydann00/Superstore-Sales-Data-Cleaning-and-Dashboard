markdown
# 📊 Superstore Sales & Profitability Analysis (Excel)

![Dashboard Preview](dashboard_preview.png)

## 📌 Project Overview
This end-to-end data analysis project evaluates **9,994 retail orders** from the US Superstore dataset using **Microsoft Excel**. The primary goal was to clean raw transactional data, document every transformation step, identify profit-draining products and discount patterns, and build an executive dashboard for decision-making.

## 📂 Repository Structure
* `Superstore_Sales_Analysis.xlsx` — Complete Excel workbook containing 5 structured sheets:
  * **`Raw_Data`**: Original untouched dataset (9,994 rows).
  * **`Cleaning_Log`**: Step-by-step documentation of all data quality issues and fixes.
  * **`Cleaned_Data`**: Standardized dataset (9,977 unique rows) with engineered KPI columns.
  * **`Analysis`**: Pivot Tables summarizing performance by Category, Sub-Category, Region, and Discount tiers.
  * **`Dashboard`**: Interactive visual summary with KPI cards and business recommendations.
* `dashboard_preview.png` — High-resolution preview of the final Excel dashboard.

## 🧹 Data Cleaning & Feature Engineering
Before analysis, the dataset underwent a thorough audit and cleaning process:
1. **Duplicate Removal**: Identified and removed **17 exact duplicate rows**, leaving 9,977 unique records.
2. **Postal Code Standardization**: Restored missing leading zeros for US East Coast zip codes (e.g., `6824` → `06824`) using `=TEXT(F2, "00000")`.
3. **Data Verification**: Checked all text columns for hidden double spaces (`Find & Replace`).
4. **Formatting**: Standardized `Sales` and `Profit` to Currency (`$#,##0.00`) and `Discount` to Percentage (`0%`).
5. **Feature Engineering**:
   * Created **`Profit Margin`** (`=M2/J2`) to measure order-level profitability.
   * Created **`Order Status`** (`=IF(M2>0, "Profitable", IF(M2<0, "Loss", "Break-Even"))`) to flag loss-making transactions.

## 💡 Key Business Insights
* **Overall Performance**: Generated **$2,295,952.43** in total sales and **$286,168.47** in net profit (**12.46%** overall profit margin).
* **The Discount Trap**: Orders with **0%–20% discounts** remain highly profitable, whereas any discount **above 20%** (30% to 80%) consistently results in net financial losses.
* **Loss-Making Sub-Categories**: **Tables** (-$17,725.48), **Bookcases** (-$3,472.56), and **Supplies** (-$1,189.10) negatively impact overall profitability despite strong sales volume.
* **Regional Disparity**: **West** leads in both sales ($725K) and profit ($108K), while **Central** underperforms in profit ($39.6K) despite generating $500K in revenue due to aggressive discounting.

## 🎯 Actionable Recommendations
1. **Cap Standard Discounts at 20%**: Require management approval for any discount exceeding 20% to prevent margin erosion.
2. **Re-evaluate Furniture Pricing & Logistics**: Review supplier costs and shipping fees for **Tables** and **Bookcases**, or bundle them with high-margin Technology accessories.
3. **Audit Central Region Promotions**: Align Central region discounting strategies with the West and East regions to recover lost profit margins.

## 🛠️ Tools & Excel Skills Used
* **Data Cleaning**: Remove Duplicates, `TEXT`, `IF`, Find & Replace, Paste Values
* **Data Analysis**: Pivot Tables, Calculated Metrics, Multi-dimensional Grouping
* **Data Visualization**: Clustered Column Charts, Line Charts, KPI Cards
