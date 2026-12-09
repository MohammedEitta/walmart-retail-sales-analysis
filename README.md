# Walmart Retail Sales Analysis

## Project Overview

This project explores Walmart historical retail sales data using Python and Exploratory Data Analysis (EDA).

The goal is to understand sales performance across stores and departments, investigate weekly and monthly sales patterns, examine holiday effects, and explore relationships between sales and economic factors.

## Business Objectives

- Analyze overall retail sales performance.
- Identify high-performing stores and departments.
- Examine weekly and monthly sales trends.
- Compare holiday and non-holiday sales patterns.
- Investigate missing values, duplicate records, and negative sales.
- Explore correlations between sales and economic variables.
- Present actionable business observations through data visualization.

## Dataset

The analysis uses the Walmart sales dataset, including historical sales records and supporting store and economic information.

The main dataset contains 421,570 historical sales records.

Key variables include:

- Store
- Department
- Date
- Weekly_Sales
- IsHoliday
- Temperature
- Fuel_Price
- CPI
- Unemployment
- MarkDown variables
- Store Type and Size

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Workflow

1. Data Loading
2. Initial Data Inspection
3. Data Quality Assessment
4. Data Cleaning
5. Data Integration
6. Feature Engineering
7. Descriptive Statistics
8. Weekly and Monthly Sales Analysis
9. Store Performance Analysis
10. Department Performance Analysis
11. Holiday Sales Analysis
12. Sales Distribution Analysis
13. Economic Correlation Analysis
14. Business Insights
15. Final Data Validation

## Key Findings

The executed analysis reported:

- Total sales: 6,737,218,987.11
- Average sales per record: 15,981.26
- Median sales per record: 7,612.03
- Highest-performing store by total sales: Store 20
- Negative sales records identified: 1,285

The sales distribution is right-skewed, indicating that a relatively small number of observations have considerably higher sales values.

Store size showed a positive correlation with weekly sales in the executed analysis. Correlation does not establish causation.

## Data Quality Considerations

- Missing Markdown values were preserved rather than automatically replaced with zero.
- Negative sales observations were investigated and retained.
- Date values were converted to datetime.
- Duplicate records and data consistency were checked.

## Important Limitation

This project analyzes sales performance, not actual business profit.

The dataset does not provide sufficient cost and expense information to calculate actual profit or profit margins.

## Repository Structure

```text
walmart-retail-sales-analysis/
│
├── README.md
├── walmart_retail_sales_analysis.ipynb
├── images/
└── reports/
```
## Data Visualizations

### 1. Weekly Sales Distribution
![Sales Distribution](images/sales_distribution.png)

### 2. Correlation Heatmap
![Correlation Heatmap](images/correlation_heatmap.png)

### 3. Top 10 Stores by Total Sales
![Store Performance](images/store_performance.png)

### 4. Top 10 Departments by Total Sales
![Department Analysis](images/department_analysis.png)
## Kaggle Notebook

[View the original Kaggle Notebook](https://www.kaggle.com/code/mohammedeitta/retail-sales-analysis-python-exploratory-data)

## Author

Data Analysis Learner | Python | Pandas | Data Visualization

This project is part of my practical journey in Data Science and Data Analytics.
