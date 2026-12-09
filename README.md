
# Sales Analysis Dashboard – Excel

*Analyzing sales performance, product contribution, and regional trends using Microsoft Excel.*

---

## 📌 Table of Contents

- [Sales Analysis Dashboard – Excel](#sales-analysis-dashboard--excel)
  - [📌 Table of Contents](#-table-of-contents)
  - [Overview](#overview)
  - [Business Objective](#business-objective)
  - [Dataset](#dataset)
  - [Tools \& Technologies](#tools--technologies)
  - [Data Preparation \& Calculations](#data-preparation--calculations)
  - [Key Findings](#key-findings)
  - [Dashboard](#dashboard)
  - [Project Structure](#project-structure)
  - [How to Use This Project](#how-to-use-this-project)
  - [Author](#author)

---

## Overview

This project analyzes sales data using Microsoft Excel to understand overall sales performance, product contribution, and regional distribution. An interactive Excel dashboard was developed to track key performance indicators and compare actual results against business targets.

---

## Business Objective

The main objectives of this project are to:

- Evaluate overall sales and units sold against targets.
- Compare sales performance across different regions and cities.
- Identify top-performing products based on sales and units.
- Analyze state-wise sales contributions.
- Monitor target achievement through KPI visuals.

---

## Dataset

The workbook contains **10,000 sales records** covering January 2013 to December 2014.

The dataset includes the following fields:

- Date
- SalesRep
- Product
- Units
- Price
- Total Sales
- City
- State
- Region
- Day, Month, and Year

The Excel workbook contains three worksheets:

- `Rwa_Data` – Original sales records.
- `Final_Working` – Summary calculations and performance metrics.
- `Dashboard` – Visual representation of sales performance.

---

## Tools & Technologies

- Microsoft Excel
- Excel Formulas
- Excel Tables
- PivotTables
- Charts & Data Visualization
- GitHub

---

## Data Preparation & Calculations

The workbook uses Excel formulas and summary calculations to prepare the data for analysis.

Key steps include:

- Organizing the sales records into an Excel table.
- Calculating `Total Sales` using Units × Price.
- Deriving Month and Year from the transaction date.
- Summarizing sales by region, city, state, and product.
- Comparing actual sales, units, and city coverage against their respective targets.
- Preparing summary metrics for dashboard visualizations.

---

## Key Findings

1. **Total Sales:** 10,226,625 across the recorded period.
2. **Units Sold:** 33,874 units.
3. **Sales Target:** 81.30% achievement against the target of 12,578,749.
4. **Units Target:** 91.74% achievement against the target of 36,923 units.
5. **Regional Performance:** North recorded the highest sales at 3,655,726.
6. **Product Performance:** Nestle Smarties Pop-Up generated the highest product sales at 1,588,831.
7. **City Performance:** Delhi recorded the highest city-wise sales at 1,764,426.
8. **City Coverage:** 23 cities were covered against a target of 28.

*Note: The workbook does not specify a currency, so sales figures are presented without a currency symbol.*

---

## Dashboard

The Excel dashboard provides an overview of sales performance through KPI indicators and charts.

Key dashboard visuals include:

- Sales target achievement.
- Units target achievement.
- City coverage against target.
- Region-wise total sales.
- City-wise sales performance.
- Product-wise units sold.

![Excel Sales Dashboard](image/Excel_Dashboard.png)

---

## Project Structure

```text
amazon-sales-analysis/
│
├── data/
│   └── Sales Analysis Dashboard Excel.xlsx
│
├── image/
│   └── ChatGPT Image Oct 4, 2026, 12_39_24 PM.png
│
├── outcome/
│   └── Excel Dashboard.pptx
│
├── .gitignore
└── README.md
```

---

## How to Use This Project

1. Clone the repository:

```bash
git clone https://github.com/kartikbhaskarx/amazon-sales-analysis-excel-data-cleaning-dashboard-development.git
```

2. Open the downloaded project folder.

3. Open the Excel workbook:

```text
data/Sales Analysis Dashboard Excel.xlsx
```

4. Explore the worksheets:

   - `Rwa_Data` – Review the sales records.
   - `Final_Working` – Explore summary calculations and performance metrics.
   - `Dashboard` – View the sales dashboard.

*Microsoft Excel is required to explore the workbook and its interactive dashboard.*

---

## Author
**Kartik Bhaskar**  
Data Analyst  
📧 Email: kartikbhaskarx@gamil.com  
🔗 [LinkedIn](https://www.linkedin.com/in/kartikbhaskarx/)