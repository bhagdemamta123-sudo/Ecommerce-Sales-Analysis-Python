# E-commerce Sales Analysis using Python
An end-to-end E-commerce Sales Analysis project using Python, Pandas, NumPy, Matplotlib and Seaborn, covering data cleaning, exploratory data analysis, KPI analysis, visualisation and RFM customer segmentation.

## Project Overview
This project explores e-commerce sales data using Python to understand sales performance, profitability, product trends, customer behaviour, and geographical performance. It also includes RFM (Recency, Frequency, Monetary) analysis to segment customers based on purchasing behaviour.

## Business Problem
An e-commerce business generates large amounts of sales and customer data, but raw data alone does not provide clear insights into business performance.

The business needs to understand which products and categories generate the most revenue, which regions contribute to sales and profit, how sales change over time, and how customers differ in their purchasing behaviour.

Without proper analysis, it can be difficult to identify profitable products, understand customer value, recognise sales trends and make informed business decisions.

## Objectives
- Clean and prepare the e-commerce datasets.
- Combine order-level and transaction-detail data for analysis.
- Calculate key business performance indicators (KPIs).
- Analyse sales and profit trends over time.
- Identify high-performing product categories and states.
- Explore customer purchasing behaviour.
- Segment customers using RFM analysis.
- Summarise findings into actionable business insights.

## Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Repository Structure
```text
Ecommerce-Sales-Analysis-Python/
│
├── Data/
│   ├── Orders.csv
│   └── Details.csv
│
├── Notebooks/
│   └── Ecommerce_Sales_Analysis.ipynb
│
├── README.md
└── requirements.txt
```

## Project Workflow
- ### Data loading and inspection
            Load the datasets and review their structure, columns and data types.
- ### Data cleaning
            Check for missing values, duplicates and inconsistencies.
- ### Data preparation
            Standardise column names, convert date fields and prepare the datasets for analysis.
- ### Data merging
            Combine the orders and details datasets using the relevant order identifier.
- ### Exploratory Data Analysis (EDA)
            Examine sales, profit, quantity, products, customers and locations.
- ### KPI analysis
            Calculate key business metrics.
- ### Visualisation
            Use charts to communicate trends and comparisons.
- ### RFM analysis
            Calculate Recency, Frequency and Monetary values and group customers into segments.
- ### Insights and recommendations
            Interpret the results and identify business opportunities.

## Key Business KPIs

  | Metric | Result |
|---|---:|
| Total Sales | ₹437,771 |
| Total Profit | ₹36,963 |
| Total Quantity Sold | 5,615 |
| Total Orders | 500 |
| Average Order Value (AOV) | ₹875.54 |
| Profit Margin | 8.44% |

## Key Findings
- Electronics recorded the highest sales among the categories, at ₹166,267.
- January 2018 was the highest-sales month, with sales of ₹61,632.
- Maharashtra recorded the highest state-level sales, at ₹102,498.
- Madhya Pradesh recorded the highest state-level profit, at ₹7,382.
- RFM analysis was used to group customers by purchasing behaviour and identify customer segments for targeted engagement.

## RFM Analysis
RFM analysis evaluates customers using three measures:
- Recency   : How recently a customer made a purchase.
- Frequency : How often a customer made purchases.
- Monetary  : How much a customer spent.
The analysis helps distinguish valuable, loyal, recent and potentially inactive customers and can support more targeted marketing decisions.

## Future Scope
 Develop an interactive Power BI dashboard to visualize key sales metrics, profit trends, product performance, geographical sales and RFM-based customer segments.  This will make the analysis easier to explore and support data-driven business decisions.

## Requirements
 The main Python libraries used in this project are listed below :
 - pandas
 - numpy
 - matplotlib
 - seaborn
 - jupyter

## Author
Mamta Bhagde

GitHub: https://github.com/bhagdemamta123-sudo

  
