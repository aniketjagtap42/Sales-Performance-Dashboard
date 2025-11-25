# 📊 Sales Performance Dashboard – Power BI  

This repository contains an **Interactive Sales Performance Dashboard** created using **Microsoft Power BI**. The dashboard provides insights into sales trends, regional performance, product category distribution, and customer behavior for a retail company operating across multiple regions.

---

## 🗂 Project Structure  

```
/Dataset
    └── Custom_Sales_Dataset (CSV/Excel)

 /Dashboard
    └── SalesDashboard.pbix
    

README.md
```

---

## 🎯 Objective  

As a Data Analyst, the goal was to design a dashboard that helps management understand key business metrics such as:

- Total sales and profit  
- Best performing regions  
- Top product categories  
- Customer contribution to revenue  
- Monthly sales trends  

The dashboard improves decision-making by providing a visual and interactive view of business performance.

---

## 🛠 Tools & Technologies  

- **Microsoft Power BI Desktop**  
- **Power Query**  
- **DAX (Data Analysis Expressions)**  
- **Excel / CSV Dataset**  

---

## 🧹 Data Preparation (Power Query)  

The following transformations were applied:

1. Converted **Order Date** column to Date type  
2. Extracted **Year** and **Month** columns  
3. Removed duplicate records  
4. Filtered out rows where Sales or Profit ≤ 0  
5. Created a calculated column:  
   **Profit Margin = (Profit / Sales) × 100**

---

## 📄 Dashboard Pages & Visualizations  

### **📌 Page 1 — Sales Overview**
- KPI Cards: Total Sales, Total Profit, Avg Profit Margin  
- Bar chart: Sales by Region  
- Pie chart: Sales by Product Category  
- Line chart: Monthly Sales Trend  

### **📌 Page 2 — Regional Analysis**
- Stacked Column Chart: Sales vs Profit by Region  
- Map Chart: Total Sales by Region  
- Table: Product Name, Sales, Profit, Quantity Sold  

### **📌 Page 3 — Customer Insights**
- Donut Chart: Top 5 Customers by Sales  
- Clustered Bar Chart: Product Category Sales by Region  
- Slicers: Region, Year, Product Category  
- Cross-filtering enabled across all visuals  

---

## 📌 Key Insights  

1. **Top five customers contribute a major share of total revenue**, indicating dependency on a small customer segment.  
2. **Electronics and Home Appliances dominate sales**, while categories l

## 🔗 Connect With Me

- [LinkedIn](https:https://www.linkedin.com/in/aniket-jagtap-27b21835b)
- [GitHub](https:https://github.com/aniketjagtap42)
