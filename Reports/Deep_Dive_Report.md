# 📊 Sales Performance Dashboard — Deep Dive Analysis

## Interactive Business Intelligence Dashboard

### 👨‍💻 Submitted By

**Name:** Aradhya Maheshwari

---

# 📌 Objective

The objective of this analysis is to perform an interactive business intelligence study using Microsoft Power BI.

A segmentation analysis was conducted to identify sales patterns across customer groups, product categories, cities, and gender. Interactive dashboards and DAX measures were used to provide business insights and support data-driven decision making.

---

# 📂 Dataset Overview

| Attribute | Value |
|-----------|--------|
| Dataset | Sales Performance Dataset |
| Records | 1000 |
| Columns | 16 |
| Missing Values | 0 |
| Duplicate Records | 0 |

---

# 📊 Dashboard KPIs

The dashboard includes six key performance indicators.

| KPI | Description |
|------|-------------|
| 💰 Total Revenue | Overall revenue generated |
| 🛒 Total Orders | Total number of orders |
| 💵 Average Order Value | Revenue per order |
| 📦 Total Quantity Sold | Total units sold |
| 👥 Total Customers | Unique customers |
| 💲 Average Unit Price | Average selling price |

---

# 🎯 Segmentation Analysis

## 1. Category Analysis

The dashboard segments revenue across product categories.

### Observation

- Electronics generated the highest revenue.
- Fashion generated the lowest revenue.
- Revenue distribution indicates Electronics contributes significantly to overall sales.

Business Impact

High-performing categories should receive greater inventory planning and marketing investment.

---

## 2. City Analysis

Revenue was segmented by city.

### Observation

Top performing cities include:

- Patna
- Kolkata
- Bengaluru

Lower-performing cities include:

- Pune
- Gaya

Business Impact

Regional marketing strategies can be designed based on city performance.

---

## 3. Product Analysis

Revenue was analyzed by individual products.

### Observation

Revenue contribution is relatively balanced across products, with laptops and mobile devices contributing a larger share.

Business Impact

Top-performing products should receive priority during promotions and stock planning.

---

## 4. Customer Segmentation

The dashboard identifies the highest revenue-generating customers.

### Observation

Top customers contribute significantly to total revenue.

Business Impact

These customers can be targeted through loyalty programs and personalized offers.

---

## 5. Gender Analysis

Customer distribution was analyzed by gender.

### Observation

Male and female customers contribute almost equally.

Business Impact

Marketing campaigns can target both demographics without significant bias.

---

## 6. Monthly Revenue Trend

Monthly sales performance was analyzed.

### Observation

Revenue remains relatively stable throughout the year with noticeable peaks in selected months.

Business Impact

Seasonal peaks can guide inventory management and promotional campaigns.

---

# 📈 Dashboard Features

The Power BI dashboard provides:

- Interactive KPI Cards
- Dynamic Slicers
- Revenue Trend Analysis
- Product Performance Analysis
- Customer Segmentation
- Gender Distribution
- City-wise Performance Analysis

---

# 🎛 Interactive Filters

Users can dynamically filter the dashboard using:

- City
- Category
- Gender
- Month

All KPI cards and visualizations update automatically based on selected filters.

---

# 🧮 DAX Measures Used

```DAX
Total Revenue = SUM(Sheet1[Total_Sales])

Total Orders = COUNT(Sheet1[Order_ID])

Average Order Value =
DIVIDE([Total Revenue],[Total Orders])

Total Quantity Sold =
SUM(Sheet1[Quantity])

Total Customers =
DISTINCTCOUNT(Sheet1[Customer_ID])

Average Unit Price =
AVERAGE(Sheet1[Unit_Price])
```

---

# 💡 Key Business Insights

- Electronics is the highest revenue-generating category.
- Patna generated the highest overall revenue.
- Revenue remains relatively consistent throughout the year.
- Male and female customers contribute almost equally.
- A small group of customers contributes significantly to revenue.
- Interactive filtering enables quick business analysis across multiple dimensions.

---

# ✅ Conclusion

Power BI transformed the sales dataset into an interactive business intelligence dashboard.

The use of DAX measures, KPI cards, slicers, and dynamic visualizations enables users to monitor business performance and perform segmentation analysis efficiently.

The dashboard supports data-driven decision-making and provides a clear overview of sales performance across multiple business dimensions.
