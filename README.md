# 🏕️ European Adventure Gear Marketplace — Sales Analysis Dashboard

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi&logoColor=white" alt="Power BI">
  <img src="https://img.shields.io/badge/Excel-Data%20Source-green?logo=microsoftexcel&logoColor=white" alt="Excel">
  <img src="https://img.shields.io/badge/DAX-Measures-blue" alt="DAX">
  <img src="https://img.shields.io/badge/Status-Completed-success" alt="Status">
  <img src="https://img.shields.io/badge/License-MIT-blue" alt="License">
</p>

<p align="center">
  <strong>Full-year 2026 sales performance analysis of an adventure gear e-commerce business selling through the Marketplace channel across 17 European countries</strong><br>
  Revenue trends, product category performance, regional comparison, customer segmentation, and discount impact analysis.
</p>

---

## 📑 Table of Contents

- [About This Project](#about-this-project)
- [Problem Statement](#problem-statement)
- [Dataset Description](#dataset-description)
- [KPIs & DAX Measures](#kpis--dax-measures)
- [Dashboard Components](#dashboard-components)
- [Key Insights](#key-insights)
- [Project Structure](#project-structure)
- [Technical Stack](#technical-stack)
- [How to Use](#how-to-use)
- [Screenshots](#screenshots)
- [Author](#author)
- [License](#license)

---

## About This Project

This project is an end-to-end sales analytics solution built for a **European adventure gear e-commerce brand** operating in the Marketplace channel. The dataset captures **order-level transactions** across the full year 2026 and includes revenue, cost, profit, discount, and customer-level detail.

The analysis focuses on:

- **Revenue & profitability** — Total revenue, COGS, gross profit, and margin %
- **Product performance** — Which categories and SKUs drive revenue vs. margin
- **Geographic distribution** — Region and country-level sales contribution
- **Customer segmentation** — New vs. Returning vs. Business customer behavior
- **Discount impact** — How 0%–20% discount levels affect volume and margin
- **Seasonality** — Monthly and quarterly revenue trends

The dashboard enables stakeholders to identify high-margin products, optimize discounting, and prioritize high-value regions and customer segments.

---

## Problem Statement

This project answers six core business questions:

1. **What is the total revenue, COGS, and gross profit for 2026?**
2. **Which product categories (Cycling, Hiking, Camping, Travel, Fitness) contribute most to revenue and margin?**
3. **Which European regions and countries are the strongest performers?**
4. **How do New, Returning, and Business customers differ in spend and order frequency?**
5. **What is the impact of discount levels (0%–20%) on units sold and gross margin?**
6. **What are the monthly and quarterly revenue trends — where is seasonality visible?**

---

## Dataset Description

**File:** `Sales_Data.xlsx`  
**Sheet:** `Detail1` — *"Details for Total Revenue - Sales Channel: Marketplace"*

### Column Dictionary

| Column | Type | Description |
|--------|------|-------------|
| `ID` | Integer | Unique order identifier |
| `Order Date` | Date | Transaction date |
| `Year` | Integer | Year (2026) |
| `Quarter` | Text | Fiscal quarter (q1–q4) |
| `Month NO` | Integer | Month number (1–12) |
| `Month` | Text | Month name (Jan–Dec) |
| `Region` | Text | Western / Northern / Central / Southern Europe |
| `Country` | Text | 17 European countries |
| `Sales Channel` | Text | Marketplace |
| `Customer Type` | Text | New / Returning / Business |
| `Product Category` | Text | Cycling / Hiking / Camping / Travel / Fitness |
| `Product` | Text | 20 distinct SKU-level products |
| `Units Sold` | Integer | Quantity ordered |
| `Unit Price` | Decimal | Pre-discount price per unit (€) |
| `Discount %` | Decimal | 0, 0.05, 0.10, 0.15, 0.20 |
| `Unit Cost` | Decimal | COGS per unit (€) |
| `Revenue` | Decimal | Net revenue = `Unit Price × Units × (1 − Discount%)` |
| `COGS` | Decimal | Total cost = `Unit Cost × Units` |
| `Gross Profit` | Decimal | `Revenue − COGS` |
| `Gross Margin %` | Decimal | `Gross Profit / Revenue` |

### Data Characteristics

- **Time Range:** Full year 2026 (Jan–Dec)
- **Regions:** 4 (Western, Northern, Central, Southern Europe)
- **Countries:** 17
- **Product Categories:** 5
- **Distinct Products:** 20
- **Customer Types:** 3
- **Discount Range:** 0% – 20% (5 levels)
- **Price Range:** ~€35 (Insulated Bottle) to ~€345 (Alpine Tent 4P)
- **Margin Range:** ~25% – 65%

### Regions & Countries

| Region | Countries |
|--------|-----------|
| **Western Europe** | France, Netherlands, Belgium, United Kingdom |
| **Northern Europe** | Finland, Denmark, Norway, Ireland, Sweden |
| **Central Europe** | Germany, Switzerland, Austria, Poland, Czechia |
| **Southern Europe** | Italy, Spain, Portugal |

### Product Catalog (20 SKUs)

| Category | Products |
|----------|----------|
| **Camping** | Trail Tent 2P, Alpine Tent 4P, Compact Sleeping Bag, Portable Camp Stove |
| **Hiking** | Trekking Poles, Trail Boots, Summit Backpack 45L, Hiking Daypack 20L |
| **Cycling** | Commuter Helmet, Cycling Pack 12L, Trail Bike Light, Compact Repair Kit |
| **Travel** | Travel Backpack 35L, Carry-On Duffel, Packing Cube Set, Insulated Bottle |
| **Fitness** | Training Mat, Recovery Roller, Resistance Band Set, Weighted Vest |

---

## KPIs & DAX Measures

### Core KPIs

| KPI | Definition |
|-----|-----------|
| **Total Revenue** | Sum of net revenue after discounts |
| **Total COGS** | Sum of cost of goods sold |
| **Gross Profit** | Revenue − COGS |
| **Gross Margin %** | Gross Profit / Total Revenue |
| **Total Orders** | Distinct count of transaction IDs |
| **Total Units Sold** | Sum of quantities |
| **Average Order Value (AOV)** | Total Revenue / Total Orders |
| **Avg Discount %** | Mean discount applied across orders |

### DAX Measures

```dax
-- Total Revenue
Total Revenue = SUM(Sales[Revenue])

-- Total COGS
Total COGS = SUM(Sales[COGS])

-- Gross Profit
Gross Profit = SUM(Sales[Gross Profit])

-- Gross Margin %
Gross Margin % = DIVIDE([Gross Profit], [Total Revenue], 0)

-- Total Orders
Total Orders = DISTINCTCOUNT(Sales[ID])

-- Total Units Sold
Total Units = SUM(Sales[Units Sold])

-- Average Order Value
AOV = DIVIDE([Total Revenue], [Total Orders], 0)

-- Average Discount %
Avg Discount % = AVERAGE(Sales[Discount %])

-- Revenue Previous Month
Revenue PM =
CALCULATE(
    [Total Revenue],
    DATEADD('Date Table'[Date], -1, MONTH)
)

-- Revenue MoM %
Revenue MoM % =
DIVIDE([Total Revenue] - [Revenue PM], [Revenue PM], 0)
```

---

## Dashboard Components

### Page 1 — Executive Summary
- **KPI Cards:** Total Revenue, Gross Profit, Gross Margin %, Total Orders, AOV
- **Monthly Revenue Trend** — line chart with MoM % comparison
- **Revenue by Quarter** — bar chart (Q1–Q4)
- **Revenue by Region** — donut chart (4 European regions)

### Page 2 — Product & Category Analysis
- **Revenue by Category** — bar chart (5 categories)
- **Gross Margin % by Category** — comparison chart
- **Top 10 Products by Revenue** — horizontal bar
- **Revenue vs. Margin Scatter** — bubble chart (size = units)

### Page 3 — Geography Performance
- **Revenue by Country** — map or bar chart (17 countries)
- **Region → Country drill-down matrix** — Revenue / Profit / Margin
- **Regional share of total revenue** — treemap

### Page 4 — Customer Segmentation
- **Revenue by Customer Type** — New / Returning / Business pie chart
- **AOV by Customer Type** — bar chart
- **Customer Type × Category heatmap**
- **Monthly trend of customer types**

### Page 5 — Discount Impact
- **Discount % vs. Gross Margin %** — scatter plot
- **Gross Margin % by Discount Level** — bar chart (0%–20%)
- **Units Sold by Discount %** — bar chart
- **Discount sweet-spot recommendation**

### Interactive Slicers
Month, Quarter, Region, Country, Product Category, Customer Type

---

## Key Insights

### Revenue & Profitability
- Full-year 2026 revenue spread across **all 12 months**, with Q4 (Oct–Dec) showing strong order density — likely holiday gifting demand.
- **Gross margin** varies widely by product: low-cost accessories (Insulated Bottle, Resistance Band Set, Recovery Roller) achieve **55–65% margins**, while high-ticket tents and boots operate at **25–45% margins** despite higher absolute profit.

### Product Category Performance
- **Camping and Hiking** drive the highest absolute revenue due to high-ticket items (Trail Tent 2P, Alpine Tent 4P, Summit Backpack 45L).
- **Fitness and Cycling** deliver stronger percentage margins but lower average order values.
- **Travel accessories** provide consistent, high-margin volume.

### Geographic Distribution
- **Western Europe** (France, Germany, Netherlands, Belgium, UK) represents the largest revenue share.
- **Central Europe** shows balanced volume with strong AOV.
- **Northern Europe** has smaller volume but premium pricing behavior.
- **Southern Europe** is more discount-sensitive.

### Customer Segmentation
- **Returning customers** contribute repeat revenue with balanced category mix.
- **New customers** frequently convert through 10–20% discount campaigns.
- **Business customers** place larger multi-unit orders on mid-tier products (Travel Backpack 35L, Trekking Poles).

### Discount Strategy
- **0% discount** orders yield the highest per-unit margin.
- **10% discount** is the volume/margin sweet spot.
- **20% discount** boosts units but compresses margins to 25–35% on high-ticket items.

### Seasonality
- **Q4 (Oct–Dec)** shows the highest order density — year-end gifting.
- **Q1 (Jan–Feb)** slower start with more Cycling/Fitness discounting.
- **Q2–Q3** balanced volume with summer Travel/Hiking demand.

---

## Project Structure

```
eu-adventure-gear-sales-analysis/
├── README.md
├── Sales_Data.xlsx
├── Sales_Analysis_Dashboard.pbix
├── Sales_Analysis_Dashboard.pdf
├── LICENSE
├── .gitignore
└── img/
    ├── 01_executive_summary.png
    ├── 02_product_category_analysis.png
    ├── 03_region_country_analysis.png
    ├── 04_customer_segmentation.png
    ├── 05_discount_impact.png
    ├── 06_monthly_trend.png
    ├── 07_top_products.png
    └── 08_kpi_cards.png
```

---

## Technical Stack

| Tool | Purpose |
|------|---------|
| **Microsoft Excel** | Raw data storage & preparation |
| **Power BI Desktop** | Dashboard creation & visualization |
| **Power Query** | Data transformation |
| **DAX** | Custom KPI measures |

---

## How to Use

### Prerequisites
- [Power BI Desktop](https://powerbi.microsoft.com/desktop/)
- Microsoft Excel (for raw data viewing)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/eu-adventure-gear-sales-analysis.git
   cd eu-adventure-gear-sales-analysis
   ```

2. **Open the dataset** — `Sales_Data.xlsx`

3. **Open the dashboard** — `Sales_Analysis_Dashboard.pbix` in Power BI Desktop

4. **Update data source if needed** — `Home` → `Transform Data` → `Data Source Settings`

5. **Refresh** — click `Refresh` to update visuals

6. **Interact** — use slicers (Month, Region, Country, Category, Customer Type)

7. **Export** — `File` → `Export` → PDF / PowerPoint

---

## Screenshots

| # | Screenshot | Purpose |
|---|-----------|---------|
| 1 | `01_executive_summary.png` | Page 1 — KPI cards + monthly trend + region donut |
| 2 | `02_product_category_analysis.png` | Revenue & margin by category |
| 3 | `03_region_country_analysis.png` | Region + country breakdown |
| 4 | `04_customer_segmentation.png` | New/Returning/Business split |
| 5 | `05_discount_impact.png` | Discount % vs Margin % scatter |
| 6 | `06_monthly_trend.png` | Monthly revenue line chart |
| 7 | `07_top_products.png` | Top 10 products bar chart |
| 8 | `08_kpi_cards.png` | Zoomed KPI cards close-up |

---

## Author

**Your Name**

- GitHub: [@shilpi09](https://github.com/shilpi09)
- LinkedIn: [in/your-profile](https://linkedin.com/in/your-profile)

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

<p align="center">
  ⭐ If you found this project useful, please leave a star!
</p>
