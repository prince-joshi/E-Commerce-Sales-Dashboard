# 🛒 E-Commerce Sales Dashboard

> An interactive Power BI dashboard built to analyze e-commerce sales performance across regions, categories, products, and customer demographics.

---

## 📌 Short Description / Purpose

This dashboard provides a comprehensive view of e-commerce sales data — helping businesses track revenue, monitor shipping performance, identify top-selling products, and understand customer buying behavior across different regions and genders.

---

## 📁 File Format

| File | Description |
|------|-------------|
| `E-Commerce_Sales_Dashboard.pbix` | Power BI dashboard template (open in Power BI Desktop) |
| `realistic_e_commerce_sales_data.csv` | Dataset used to build the dashboard |
| `dashboard_screenshot.png` | Preview of the final dashboard |

---

## 🗃️ Data Source

- **Dataset:** Custom realistic e-commerce sales dataset
- **Records:** 1,000 orders
- **Columns:** Customer ID, Gender, Region, Age, Product Name, Category, Unit Price, Quantity, Total Price, Shipping Fee, Shipping Status, Order Date
- **Time Period:** Year 2023 (Jan – Dec)

---

## ✨ Features / Highlights

### 🔍 Business Problem
E-commerce businesses generate large volumes of transactional data daily. Without proper visualization, it's difficult to identify which products are driving revenue, which regions are underperforming, or how shipping efficiency is affecting customer satisfaction.

### 🎯 Goal of the Dashboard
To deliver an interactive and filterable sales analytics tool that enables business stakeholders to:
- Track overall sales performance at a glance
- Compare category and product-level revenue
- Analyze shipping status distribution
- Understand gender-based and region-based buying patterns

### 📊 Walkthrough of Key Visuals

- **KPI Cards** — Total Sales (71.5K), Total Orders (0.2K), Total Quantity (1K), Total Shipping Cost (2.9K), Avg Order Value (0.3K)
- **Sales by Category** *(Horizontal Bar Chart)* — Wearables lead with 38K, followed by Accessories at 34K
- **Sales Trend** *(Line Chart)* — Monthly sales trend across Jan–Dec 2023, with peak in January
- **Orders by Shipping Status** *(Pie Chart)* — Delivered (33.47%), In Transit (28.87%), Returned (32.64%), Pending (5.02%)
- **Sales by Gender** *(Donut Chart)* — Nearly equal split: Male (50.46%) vs Female (49.54%)
- **Top Products** *(Bar Chart)* — Smartwatch is the best-seller at ~40K, followed by Headphones and Keyboard
- **Sales by Region** *(Bar Chart)* — East region dominates with 41K vs North at 30K
- **Slicers** — Filter by Region, Gender, and Category for dynamic analysis

### 💡 Business Impact & Insights

- **Wearables & Accessories** are the top revenue-generating categories — ideal for targeted marketing campaigns
- **High return rate (~32%)** signals potential issues with product quality or customer expectations — needs operational attention
- **Smartwatch** is the star product — inventory and promotions should prioritize it
- **East region** outperforms all others — can be used as a benchmark for other regions
- **Gender split is nearly equal** — marketing strategies should be balanced across both segments

---

## 🖼️ Dashboard Preview

![E-Commerce Sales Dashboard](dashboard_screenshot.png)

---

## 🛠️ Tools Used

- **Power BI Desktop** — Dashboard development
- **DAX** — Calculated measures and KPIs
- **Power Query** — Data transformation and cleaning
- **Microsoft Excel / CSV** — Data source

