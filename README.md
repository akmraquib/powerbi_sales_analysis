## Sales Performance Dashboard using Power BI

### Project overview
This project is a Sales Performance Dashboard built using Power BI to analyse business sales data and generate actionable insights.

The dashboard provides a clear view of sales trends, product performance, regional distribution, and profitability.

### Objectives
- Analyse overall sales and profit performance
- Identify top-performing products and categories
- Understand regional and city-level sales distribution
- Evaluate profitability using key metrics

### Tools & Technologies
- Power BI
- DAX (Data Analysis Expressions)
- Power Query
- Data Modelling

### Data Model
The dataset was structured into multiple tables to create a relational data model:
- Customers
- Orders
- Products
  
Relationships were established to enable accurate analysis and reporting.

### Key Features
**Dashboard Visualisations:**
- Sales Trend Over Time (Line Chart)
- Sales by Category (Column Chart)
- Top Performing Products (Bar Chart)
- Sales by Region (Donut Chart)
- Sales by City
- KPI Cards (Total Sales, Total Profit, Profit Margin)

### DAX Measures
**Key measures created using DAX:**

Total Sales = SUM(orders[sales])

Total Profit = SUM(orders[profit])

Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)

### Key Insights
- A small number of products contribute significantly to total sales
- Sales performance varies across regions and cities
- Certain categories generate higher revenue than others
- Sales trends show fluctuations over time
- High sales do not always result in high profit margins

### Screenshots
**Dashboard View**
<img width="1128" height="627" alt="dasboard" src="https://github.com/user-attachments/assets/933be8e5-d2ea-43ce-943e-5cdb99e72da9" /> <br/><br/>




**Data Model**

<img width="669" height="400" alt="model_view" src="https://github.com/user-attachments/assets/202ce7b0-dd04-4527-bd3c-bcde2054419f" /><br/><br/>





**DAX Measures**

<img width="699" height="633" alt="dax_measures" src="https://github.com/user-attachments/assets/eac47be5-8061-4acc-9ffb-3eaac6497302" />



### Conclusion
**This project demonstrates the ability to:**
- Build interactive dashboards in Power BI
- Create data models using multiple tables
- Write DAX measures for business metrics
- Generate meaningful business insights from data
