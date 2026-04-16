# ☕ Nestlé Nespresso Sales Analysis Dashboard

## 📌 Project Overview
This project delivers a multi-page interactive **Excel Dashboard** analyzing the sales
performance of **Nestlé Nespresso** across products, channels, customers, and regions.
Built entirely in **Microsoft Excel**, the dashboard uses **Power Query** for data
transformation and cleaning, and advanced **Excel formulas** for dynamic KPI calculations,
Z-Score anomaly detection, and rolling averages across all pages.

The dashboard provides a comprehensive view of revenue trends, product category performance,
customer segmentation, channel analytics, regional distribution, and anomaly detection.

---

## 📂 Dataset
- **Source:** Nespresso Sales Dataset (Excel)
- **Content:** Data on orders, revenue, product categories, sales channels,
  customer types, and regional performance across Italy.

**Key metrics analyzed:**
- Total Revenue, Total Orders & Average Order Value (AOV)
- MoM Revenue Growth
- Revenue by Product Category (Capsules, Vertuo, Accessories, Machines)
- Channel Performance (Mobile App, Nespresso Boutique, Pick-up, Desktop)
- Customer Segmentation (New vs Returning)
- Regional Performance across Italian regions
- Anomaly Detection using Z-Score & Rolling Averages

---

## 📊 Dashboard Preview

<img width="739" height="369" alt="image" src="https://github.com/user-attachments/assets/4657427f-85d7-4e28-81f6-fccab6b18a65" />
<img width="909" height="402" alt="image" src="https://github.com/user-attachments/assets/6d477304-d231-4651-811d-3d69c700b80a" />


---

## 📑 Dashboard Pages

### 🏠 Page 1 — Home (Overview)
**KPIs:**
- €52,214 Total Revenue | 500 Total Orders | 160.7 AOV | 31.9% MoM Growth (Jan26 vs Dec25)

**Visuals:**
- Bar chart: Total Revenue by Category
- Line chart: Total Revenue trend over time
- Pie chart: Revenue Share % by Channel
- Line chart: Monthly Revenue by Channel

---

### 📦 Page 2 — Product & Category
**KPIs:**
- Category Revenue Share %: Capsules (4.2%) | Vertuo (6.0%) | Overall (10.7%) | Machines (29.0%)
- Underperformance Flag Count: 700 | Total SKUs: 1,200

**Visuals:**
- Horizontal bar chart: Total Revenue by SKU
- Pie chart: Revenue Share % by Category
- Treemap: Category Revenue Share (Capsules Orig., Capsules Vertuo, Accessories, Machines)

---

### 📡 Page 3 — Channel Analytics
**KPIs:**
- Revenue from Mobile App Channel: €16,780.62 (across all segments)

**Visuals:**
- Bar chart: AOV by Channel (Mobile App, Nespresso Boutique, Pick-up, Desktop)
- Donut chart: AOV (€) distribution by Channel
- Line chart: Monthly Revenue by Channel (Mobile App, Boutique, Desktop)
- Bar chart: MoM Growth % by Channel

---

### 👥 Page 4 — Customer Segmentation
**KPIs:**
- 500 Total Orders | 43.3% Returning Customer Rate | 56.3% Revenue from Top 20%

**Visuals:**
- Line chart: New vs Returning Revenue by Month
- Line chart: Returning Customer % trend over time

---

### 🗺️ Page 5 — Regional Performance
**KPIs:**
- Top Region: **Sicilia** (20.1% — High Performance)
- Lowest Region: **Campania** (9.4% — Low Performance)
- Top Category: **Machines** (Most Sold — Stable)
- Highest MoM Growth: **Lazio** (+484.5% in September)
- Lowest MoM Growth: **Veneto** (-100% in June)

**Visuals:**
- Bar chart: Revenue by Region (€)
- Stacked bar chart: Category Mix per Region
- Line chart: Monthly Revenue Trends by Region

---

### 🚨 Page 6 — Anomaly & Trend Radar
**Methodology:** Z-Score based anomaly detection using a 7-day rolling average

**Calculation Table includes:**
- Daily Revenue (€)
- Rolling 7-Day Average (€)
- Rolling 7-Day StdDev
- Upper Band & Lower Band (€)
- Z-Score
- Anomaly Flag (flagged when Z-Score exceeds threshold)

---

## 🎯 Objectives
- Track overall Nespresso sales performance through key revenue and order KPIs.
- Analyze product category contribution and identify underperforming SKUs.
- Compare channel performance and monthly growth rates across all sales channels.
- Segment customers into New vs Returning and evaluate loyalty metrics.
- Identify top and bottom performing Italian regions and their category mix.
- Detect revenue anomalies using statistical Z-Score analysis.

---

## 🛠 Tech Stack
- **Data Processing:** Power Query (Excel)
- **Visualization:** Microsoft Excel (PivotTables, PivotCharts, Line Charts,
  Bar Charts, Donut Charts, Treemap, Slicers, KPI Cards)
- **Anomaly Detection:** Z-Score with 7-day Rolling Average & Standard Deviation
- **Data Source:** Microsoft Excel (.xlsx)

---

## 🔄 Project Workflow
1. **Data Cleaning:** Standardizing product categories, channel names, region labels,
   and date formats using Power Query.
2. **Feature Engineering:** Creating MoM Growth %, Returning Customer Rate,
   Revenue Share %, Category Revenue Share, Underperformance Flags, and Z-Score calculations.
3. **Anomaly Detection:** Building a Daily Revenue table with Rolling 7-Day Average,
   Upper/Lower Bands, Z-Score, and Anomaly Flags to surface unusual revenue spikes or drops.
4. **Dashboard Development:** Designing a 6-page Excel dashboard with branded navigation,
   dynamic KPI cards, interactive charts, and a statistical anomaly radar table.

---

## 📊 Key Insights

- **Revenue:** Total revenue reached **€52,214** across **500 orders**
  with an AOV of **€160.7** and a strong MoM growth of **31.9%**.
- **Top Category:** Machines dominate revenue share at **29%**,
  making them the highest-value product category.
- **Channels:** Mobile App leads in revenue contribution at **€16,780.62**,
  with consistent performance across all channel segments.
- **Customer Loyalty:** **43.3%** of customers are returning buyers,
  with the top 20% of customers generating **56.3%** of total revenue.
- **Regional Leader:** Sicilia tops regional performance at **20.1%**,
  while Lazio recorded the highest single-month MoM growth at **+484.5%**.
- **Anomalies:** The Z-Score model successfully flags unusual daily revenue spikes,
  with the first anomaly detected on **07-Jan-25** (Z-Score: 2.47).

📌 **Key Insight:** Machines are the highest revenue driver, while the Mobile App channel
and returning customers are the most valuable segments — making them priority targets
for retention campaigns and promotional strategies.

---

## 📂 Repository Structure
* 📂 **1- Data Source:** Raw Excel data and cleaned versions.
* 📂 **2- Excel Dashboard:** Interactive `.xlsx` file with all 6 dashboard pages.
* 📂 **3- Dashboard Images:** Screenshots of all dashboard pages.

---

## 📫 Connect with Me
**Aya Ahmed**
* LinkedIn: https://www.linkedin.com/in/aya-a7med/
* Email: aya.ibrahim.official.2@gmail.com

---

## ⭐️ Support
If you found this project useful, give it a ⭐️ on GitHub!
