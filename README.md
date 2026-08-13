# EXECUTIVE SALES ANALYSIS DASHBOARD

An interactive Excel dashboard built to analyze historical sales data across product categories, time periods, and geographic regions using Excel's Data Model and PivotCharts.

---

## 📊 Dashboard Overview

The dashboard contains three core visualizations fed by underlying Pivot Tables:

1. **Sales by Category:** A column chart displaying total revenue breakdown across product lines (*Audio, Cameras and camcorders, Cell phones, Computers, Games and Toys, Home Appliances, Music, Movies and Audio Books, TV and Video*).
2. **Yearly Sales Trend:** A line chart showing revenue performance over time spanning **2016 to 2021**.
3. **Sales by Country:** A column chart comparing revenue performance across customer regions (*Australia, Canada, France, Germany, Italy, Netherlands, United Kingdom, United States*).

---

## 🎛️ Interactive Controls (Slicers)

The left panel features three dynamic slicers connected across all dashboard visuals:
* **Order Date (Year):** Filter data by individual or multiple years (2016–2021).
* **Category:** Filter metrics by specific product categories.
* **Country:** Filter metrics by regional markets.

---

## 🗂️ Workbook Architecture & Data Model

The Excel file (`SALES ANALYSIS DASHBOARD.xlsx`) utilizes a multi-table Data Model structured across the following sheets:

* **`Dashboard`:** The primary visual report canvas containing the customized dark-themed layout and slicer control panel.
* **`Pivots`:** Contains the back-end Pivot Tables that process and aggregate metrics for the charts.
* **`Sales`:** The primary fact table containing transaction records, revenue amounts, and order dates.
* **`Products`:** Dimension table containing product catalog items and category classifications.
* **`Customers`:** Dimension table storing customer geographic information.
* **`Stores`:** Dimension table containing store location metadata.
* **`Exchange Rates`:** Data reference table for currency conversions.
* **`Data Dictionary`:** Metadata definitions for fields across the data model.

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open `SALES ANALYSIS DASHBOARD.xlsx` in **Microsoft Excel**.
3. Go to the **`Dashboard`** sheet tab.
4. Click any button on the left **Slicers** to dynamically filter all three charts simultaneously.
