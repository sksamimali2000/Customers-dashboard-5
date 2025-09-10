# 📊 Power BI Customer Sales Dashboard

Welcome to the **Power BI Customer Sales Dashboard Project**!  
This interactive dashboard provides key insights into customer sales, product distribution, and country-wise sales performance.

---

## 🚀 Project Overview

This Power BI dashboard enables users to analyze customer and sales data effectively by visualizing:

- ✅ **Total Sales Amount**
- ✅ **Total Products Sold**
- ✅ **Customer Count**
- ✅ **Product Sales Distribution by Gender**
- ✅ **Country-wise Product Sales**

The dashboard is designed for business stakeholders to make data-driven decisions with ease.

---

## 🎯 Key Features

- ✅ **Dynamic Filters** for product colors
- ✅ **Interactive Charts** for easy visualization
- ✅ **Gender Split Visualization**
- ✅ **Country-wise Sales Bar Chart**
- ✅ **Responsive Layout**
- ✅ **Custom DAX Measures** for accurate KPIs

---

## 📊 Sample Visualization

![Dashboard Preview](./Customers%20Dashboard%205.jpg)

---

## 🛠️ Technologies Used

- Power BI Desktop
- DAX (Data Analysis Expressions)
- Excel (for initial data preparation)

---

## 📁 Data Source

The project is based on an Excel dataset that includes customer sales records with the following key columns:

- Customer Info
- Product Color
- Product Sales Amount
- Product Sold Quantity
- Country

---

## 🚧 How to Run

1. Download the dataset file: [Fourth Data Extract.xlsx](./Fourth%20Data%20Extract.xlsx)
2. Open Power BI Desktop.
3. Import the dataset.
4. Load the pre-built report (`.pbix` file) or recreate visualizations using the dataset.

---

## 📈 Dashboard Insights

- **Total Sales Amount:** $29.36M  
- **Total Products Sold:** 60K  
- **Total Customers:** 18K  
- **Gender Split:** Balanced distribution between Male (49.7%) and Female (50.3%)  
- **Top Performing Country:** United States leads in product sales.

---

## 🔧 Custom DAX Example

```DAX
% Sales Amount United States = DIVIDE(
    [SalesAmountUnitedStates],
    CALCULATE(
        SUM(fact_InternetSales[SalesAmount]),
        ALL(dim_SalesTerritory[SalesTerritoryCountry])
    )
)


## Customer
CUSTOMERS = COUNTROWS(dim_Customer)

## Products sold
ProductSold = COUNTROWS(fact_InternetSales)

## Total Sales Amount
TotalSalesAmount = SUM(fact_InternetSales[SalesAmount])

