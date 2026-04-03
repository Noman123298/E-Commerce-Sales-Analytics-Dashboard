# 📊 E-Commerce Sales Analytics & Interactive Dashboard

## 📝 Project Overview
This project demonstrates the complete data analytics workflow in Microsoft Excel—from handling chaotic, unstructured raw data to delivering a polished, interactive, and business-ready dashboard. The primary objective was to extract actionable business insights regarding sales performance, profit margins, and customer behavior across different regions and platforms.

## 🛠️ Tools Used
* **Microsoft Excel:** Data Cleaning, Pivot Tables, Advanced Charting, Dashboard Design.

## 🚀 The Process: From Chaos to Clarity

### 1. Data Cleaning & Formatting (Staging)
The original dataset was highly unorganized. Key transformations included:
* Standardizing date formatting inconsistencies.
* Identifying and removing "Invalid" or blank entries across key columns (City, State, Customer Name).
* Correcting pricing and currency inconsistencies.
* Establishing a clean, master dataset (`Processed_Data`) to act as the single source of truth.

### 2. Data Modeling & Backend Calculation
* Utilized **Pivot Tables** to aggregate and summarize massive amounts of transactional data.
* Created calculated fields for critical KPIs like **Total Profit**, **Average Order Value (AOV)**, **Profit Margin %**, and **Refund Rate %**.
* Built a structured backend sheet (`Analytics_Backend`) to feed the frontend visualizations without cluttering the UI.

### 3. Advanced Visualization & Dashboard Design
Designed a dark-themed, highly interactive UI focusing on user experience and data readability. Features include:
* **Logarithmic Scale Charting:** Implemented a logarithmic scale to accurately visualize comparative sales trends, ensuring massive sales spikes don't flatten smaller, crucial data points.
* **Dynamic Slicers:** Integrated top-level slicers (Canada, India, UK, USA, Bangladesh) allowing users to instantly filter the entire dashboard by region.
* **Multi-Dimensional Analysis:** Charts breaking down Order Status Percentage by Source, City-Wise Sales Performance, Product by Sales volume, and Sales by Payment Method.

## 📈 Key Metrics Tracked (KPIs)
* Total Sales & Total Profit
* Total Orders & Units Sold
* Average Order Value (AOV)
* Profit Margin (%)
* Refund Rate (%)

## 💡 How to Use This Dashboard
1. Download the `.xlsx` file from this repository.
2. Open the file in Microsoft Excel (ensure macros/content are enabled if prompted for slicers).
3. Navigate to the **Sales_Dashboard** tab.
4. Use the Country Slicers at the top to filter the data interactively. 
5. Click **Clear Filter** to return to the global view.

## 📬 Let's Connect!
I am passionate about turning raw data into strategic business decisions. 
* **LinkedIn: www.linkedin.com/in/md-noman-torofder-39998039b
