# Global Retailer – E-Commerce Sales Analytics

An end-to-end data analytics project exploring global retail sales performance, product profitability, customer behaviour, and store performance using **Python, Pandas, and Power BI**.

## Project Overview

This project analyzes a global retailer's sales data to identify business trends, evaluate product and customer performance, and generate actionable insights through data analysis and interactive dashboards.

The analysis covers sales transactions across multiple years and combines five datasets: Sales, Customers, Products, Stores, and Exchange Rates.

## Business Objectives

- Analyze overall revenue, profit, and sales trends.
- Identify high-performing product categories, products, and brands.
- Understand customer purchasing behaviour and repeat customers.
- Evaluate store and geographical performance.
- Compare online and physical store sales.
- Present key performance indicators and business insights through Power BI.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data cleaning, transformation, and analysis |
| NumPy | Numerical operations |
| Matplotlib / Seaborn | Data visualization |
| Power BI | Interactive dashboard and reporting |
| DAX | Measures and KPI calculations |
| Jupyter Notebook | Python analysis environment |

## Dataset Overview

The project uses five datasets:

| Dataset | Records | Description |
|---|---:|---|
| Sales | 62,884 | Transaction-level sales data |
| Customers | 15,266 | Customer demographic and geographical information |
| Products | 2,517 | Product, brand, category, and pricing information |
| Stores | 67 | Store location and size information |
| Exchange Rates | 11,215 | Currency exchange rate information |

The sales dataset contains transaction-level records, with each row representing an order line item.

**Analysis period:** January 1, 2016 – February 20, 2021.

## Project Workflow

### 1. Data Preparation & Cleaning – Python

- Loaded and explored the five datasets using Pandas.
- Examined dataset dimensions, data types, missing values, and duplicate records.
- Performed data cleaning and prepared analysis-ready datasets.
- Created derived fields and calculated business metrics.

### 2. Exploratory Data Analysis – Python

Conducted analysis across multiple business areas:

- **Sales Analysis:** Revenue, profit, order trends, monthly performance, and year-over-year growth.
- **Product Analysis:** Category, brand, and individual product performance.
- **Customer Analysis:** Customer spending, one-time vs. repeat customers, and RFM segmentation.
- **Store Analysis:** Store-level and geographical sales performance.
- **Delivery Analysis:** Delivery time distribution and related performance patterns.
- **Customer Cohort Analysis:** Customer behaviour across acquisition cohorts.

### 3. Interactive Dashboard – Power BI

Developed a five-page Power BI report:

1. **Executive Overview** – Overall business performance and sales trends.
2. **Product Performance & Profitability** – Category, brand, and product-level analysis.
3. **Customer Insights & Behaviour** – Customer distribution, spending, and repeat purchase behaviour.
4. **Store & Geographical Performance** – Online vs. physical store sales and geographical performance.
5. **Business Insights** – Key findings from the analysis.

## Key Business Insights

### Overall Sales Performance

- Total Revenue: **$55.76M**
- Total Profit: **$32.66M**
- Profit Margin: **58.58%**
- Total Orders: **26,326**
- Total Customers: **11,887**
- Average Order Value: **$2,117.89**
- 2019 recorded the highest annual revenue at approximately **$18.3M**.
- 2018 recorded the highest year-over-year revenue growth of approximately **72.2%**.
- Revenue generally peaked in December and was lowest in April.

### Product Performance

- Computers was the highest-revenue category, generating approximately **$19.3M**.
- Computers also generated the highest category profit at approximately **$11.3M**.
- Adventure Works was the leading brand, generating approximately **$11.88M**.
- WWI Desktop PC2.33 X2330 Black was the top-performing individual product by revenue.

### Customer Behaviour

- **7,272 repeat customers** compared with **4,615 one-time customers**.
- Repeat customers represented approximately **61%** of the customer base.
- North America accounted for **57.92%** of customers.
- The United States generated the highest customer revenue at approximately **$29.9M**.

### Store & Geographical Performance

- Physical stores generated approximately **$44M** in revenue.
- Online sales contributed approximately **$11.4M**, representing **20.45%** of revenue.
- The United States recorded the highest store revenue at approximately **$23.8M**.
- Nevada was the highest-revenue physical store state, generating approximately **$1.42M**.

## Business Recommendations

Based on the analysis:

1. **Seasonal Planning:** Align inventory and promotional campaigns with stronger sales periods, particularly December.
2. **Product Strategy:** Prioritize inventory and marketing efforts around high-performing categories and products.
3. **Customer Retention:** Develop loyalty initiatives and targeted campaigns to encourage repeat purchases.
4. **Geographical Strategy:** Evaluate opportunities in strong-performing markets while identifying areas with potential for growth.
5. **Online Channel Growth:** Explore ways to improve online sales contribution while maintaining physical store performance.

## Dashboard Preview

### 1. Executive Overview
![Executive Overview](images/executive-overview.png)

### 2. Product Performance
![Product Performance](images/product-performance.png)

### 3. Customer Insights
![Customer Insights](images/customer-insights.png)

### 4. Store Performance
![Store Performance](images/store-performance.png)

### 5. Business Insights
![Business Insights](images/business-insights.png)

## Repository Structure

```text
global-retailer-ecommerce-sales-analytics/
│
├── data/
│   ├── Sales.csv
│   ├── Customers.csv
│   ├── Products.csv
│   ├── Stores.csv
│   └── Exchange_Rates.csv
│
├── notebooks/
│   └── E_commerce analytics python.ipynb
│
├── powerbi/
│   ├── powerbi project pdf.pdf
│   └── powerbi project.pbix
│
├── images/
│   ├── executive-overview.png
│   ├── product-performance.png
│   ├── customer-insights.png
│   ├── store-performance.png
│   └── business-insights.png
│
└── README.md
```

## How to Explore the Project

**Python Analysis**
1. Clone or download this repository.
2. Install the required Python libraries: `pandas`, `numpy`, `matplotlib`, and `seaborn`.
3. Open `notebooks/END_TO_END_PROJECT.ipynb` using Jupyter Notebook or JupyterLab.
4. Update dataset paths if required and run the notebook cells.

**Power BI Dashboard**
1. Download the `.pbix` file from the `powerbi/` folder.
2. Open it using Microsoft Power BI Desktop.
3. Explore the report pages and interact with the available slicers and visuals.

## Important Notes

- The 2021 dataset contains data only up to February 20, 2021. Therefore, 2021 should not be interpreted as a complete-year comparison.
- Delivery analysis is based only on records with available delivery information.
- The project focuses on analytical insights and business reporting; it does not represent a production deployment.

---

**Project Focus:** Data Cleaning | Exploratory Data Analysis | Business Analytics | Customer Segmentation | Power BI | DAX | Data Visualization
