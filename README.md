# -E-Commerce-Sales-Dashboard
Interactive Power BI dashboard analyzing e-commerce sales, profit margins, customer trends, and regional performance using Power Query and DAX.

## 🎯 Project Objectives
* Track overall business health through real-time KPI monitoring (**Total Sales, Total Profit, Total Orders, Average Order Value, and Profit Margin**).
* Identify top-performing and underperforming product categories and sub-categories.
* Analyze monthly and seasonal sales trends to detect peak revenue periods.
* Evaluate regional sales performance and customer segment preferences.


## 🛠️ Tools & Technologies Used
* BI & Visualization: Power BI Desktop / Microsoft Excel 
* Data Cleaning & Transformation: Power Query
* Calculations & Modeling: DAX (Data Analysis Expressions) / Pivot Tables
  

## 📈 Key KPIs & Metrics Tracked
* Total Revenue (Sales): Overall gross sales generated across all regions.
* Total Profit & Profit Margin (%): Net profitability after discounts and operational costs.
* Total Quantity Sold & Order Count: Volume of units sold and total completed transactions.
* Average Order Value (AOV): Average revenue generated per customer order.
* Month-over-Month (MoM) Growth: Percentage change in sales compared to the previous month.

---

## 🔍 Key Insights & Findings
* Top Categories: Technology and Furniture drove the highest revenue share, while Office Supplies led in order volume.
* Seasonal Trends: Sales peaked during Q4 (festive/year-end season), showing a significant upward trend in customer orders.
* Regional Performance: Metro and Tier-1 regions contributed the majority of total profit, whereas heavy discounting in specific sub-categories negatively     impacted margins.
* Payment & Shipping: Standard shipping and digital payment modes were the most preferred options among repeat customers.

---

## ⚙️ Data Processing & Modeling Workflow
1. Data Extraction & Cleaning: Removed duplicates, handled missing values, standardized date/currency formats, and corrected data types using Power Query.
2. Data Modeling: Structured the dataset into a clean **Star Schema** connecting the Fact Sales table with Dimension tables (Customers, Products, Geography, and Calendar).
3. DAX Measures: Created custom measures for dynamic time-intelligence, profit margins, and KPI cards.
4. Dashboard Design: Built interactive slicers (Year, Region, Category, Segment) and drill-through views for seamless user exploration.


## 🚀 How to Use / View the Project
1. Clone or download this repository:
   ```bash
   git clone https://github.com
   ```
2. Open the `.pbix` (Power BI) or `.xlsx` (Excel) file from the repository folder.
3. Use the interactive filters on the dashboard canvas to explore metrics by year, region, or product category.



