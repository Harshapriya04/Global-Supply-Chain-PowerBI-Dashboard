# Global Supply Chain & Inventory Analytics Dashboard

**Domain:** Supply Chain Management | Logistics | Inventory Analytics | Business Intelligence  
**Tools:** Microsoft Power BI Desktop, Power Query Editor, DAX, Data Modeling  

---

## Project Objective
To develop an interactive Power BI dashboard that integrates procurement, inventory, warehouse, logistics, supplier, and sales data into a centralized reporting solution—enabling stakeholders to monitor business performance, optimize inventory management, improve delivery efficiency, and support data-driven decision-making.

---

## Business Problem & Goal
* **Business Problem:** Organizations operating across multiple global hubs face challenges in monitoring inventory levels, supplier reliability, warehouse utilization, and delivery efficiency when operational data is fragmented across separate systems.
* **Goal:** Provide a centralized, interactive analytics solution that identifies supply chain bottlenecks, optimizes stock levels, reduces logistics costs, improves supplier performance, and ensures timely order fulfillment.

---

## Key Metrics & Insights Tracked
* **Scale & Reach:** 585 total orders across 5 global regions (*Asia Pacific, Europe, Latin America, Middle East, North America*), 5 global warehouses, and 6 active suppliers (`20-04-2025` to `06-03-2026`)
* **Financial Performance:** $4.56M Total Revenue | $2.68M Procurement Cost | $145.90K Total Logistics Cost | 37.9% Profit Margin
* **Inventory & Fulfillment:** $417.26K Total Inventory Value | 5,510 Available Stock Units | 95.6% Order Fulfillment Rate | 414 On-Time Deliveries | 4.3 Average Supplier Rating

---

## Data Model & Architecture
Designed using a **Star Schema** to support fast DAX calculations and seamless cross-page filtering:
* **Fact Table:** `Orders_Fact` (order quantities, revenue, procurement cost, logistics cost, order status, delivery status)
* **Dimension Tables:**
  * `Products_Inventory` (product names, categories, available stock, reorder levels, inventory valuation)
  * `Suppliers_Dim` (supplier names, country, performance ratings)
  * `Warehouses_Dim` (warehouse names, regions, maximum storage capacity)
  * `Calendar_Dim` (custom DAX date dimension supporting monthly and year-over-year trend analysis)

---

## Dashboard Architecture (6 Interactive Pages)

All pages share a unified corporate layout with **synced cross-page slicers** (*Date, Region, Warehouse_Name, Supplier_Name*) and a **top navigation bar**.

### 1. Executive Dashboard
* **KPI Cards:** Total Orders (585), Total Revenue ($4.56M), Inventory Value ($417.26K), Total Suppliers (6), Total Warehouses (5), Max Logistics Cost ($491.56)
* **Visuals:** Monthly Sales Trend, Revenue by Region, Order Status Breakdown (95.56% Delivered), Total Orders by Delivery Status (414 On Time, 145 Late, 26 Pending)
* **Focus:** Overall supply chain performance, revenue trends, and regional delivery efficiency

### 2. Inventory Analytics Dashboard
* **KPI Cards:** Lowest Inventory Stock Value ($33,300), Available Stock (5,510), No. Out-of-Stock Products (2), Total Suppliers (6)
* **Visuals:** Inventory Value by Category, Inventory Value by Product, Product Stock Details Table (`Product_Name`, `Category`, `Available_Stock`, `Reorder_Level`)
* **Focus:** Stock optimization, identifying out-of-stock products (*Heavy Duty Conveyor Belt*, *Pneumatic Cylinder Unit*), and minimizing stockouts

### 3. Supplier Performance Dashboard
* **KPI Cards:** Total Suppliers (6), No. of On-Time Deliveries (414), No. of Late Deliveries (145), Supplier Rating (4.3)
* **Visuals:** Top Suppliers by On-Time Deliveries, Monthly Delivered Orders Trend, Delivery Time vs. Logistics Cost Scatter Plot, Supplier Performance Scorecard (`Delivery Efficiency %`, `Supplier_Rating`)
* **Focus:** Vendor reliability, on-time delivery tracking, and evaluating delivery speed vs. logistics spend

### 4. Warehouse & Logistics Dashboard
* **KPI Cards:** Maximum Warehouse Capacity (60,000), Total Orders Shipped (573), Max Logistics Cost ($491.56), Average Delivery Time (7.2 days)
* **Visuals:** Global Warehouse Shipment Map, Warehouse Capacity Utilization % (led by Rotterdam Logistics Center at 85.56%), Monthly Shipment Volume, Total Logistics Cost by Warehouse
* **Focus:** Hub capacity balancing, regional shipment distribution, and logistics cost control

### 5. Order Fulfillment Dashboard
* **KPI Cards:** Total Orders (585), No. Delivered Orders (559), No. Pending Orders (12), Highest Fulfillment Rate (95.6%)
* **Visuals:** Monthly Order Volume Trend, Total Orders by Region, Top Selling Products by Revenue, Recent Order Details with conditional delivery status formatting
* **Focus:** Order processing efficiency, regional demand breakdown, and top-performing product lines

### 6. Financial Dashboard
* **KPI Cards:** Total Revenue ($4,555,240), Procurement Cost ($2,681,563), Total Logistics Cost ($145,896), Profit Margin % (37.9%)
* **Visuals:** Monthly Revenue vs. Net Profit Combo Chart, Net Profit by Product Category, Cost Structure Donut Chart (94.84% Procurement vs. 5.16% Logistics), Regional Profit & Loss Summary
* **Focus:** Profitability analysis, cost distribution, and regional P&L performance

---

## Dashboard Previews

### Page 1: Executive Dashboard
![Executive Dashboard](Screenshots/Executive%20Dashboard.png)

### Page 2: Inventory Analytics
![Inventory Analytics](Screenshots/Inventory%20Analytics.png)

### Page 3: Supplier Performance
![Supplier Performance](Screenshots/Supplier%20Performance.png)

### Page 4: Warehouse & Logistics
![Warehouse & Logistics](Screenshots/Warehouse%20&%20Logistics.png)

### Page 5: Order Fulfillment
![Order Fulfillment](Screenshots/Order%20Fulfillment.png)

### Page 6: Financial Dashboard
![Financial Dashboard](Screenshots/Financial%20Dashboard.png)

---

## Repository Structure
```text
├── Global_Supply_Chain_and_Inventory_Analytics.pbix   # Interactive Power BI report file
├── Global_Supply_Chain_Analytics_Dashboard.pdf        # Full 6-page PDF export
├── Dataset/                                           # Source data tables (Fact & Dimensions)
├── Screenshots/                                       # High-resolution PNG previews of all 6 pages
└── README.md                                          # Project documentation
