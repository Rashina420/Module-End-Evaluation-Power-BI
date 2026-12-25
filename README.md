Power BI Sales Dashboard


## Overview
This Power BI dashboard analyzes sales data containing 1000 orders.
It shows order distribution by region, top trending products, 
profit trend over time, and total profit earned.

## Dataset:
- Table Name: Sales_data
- Total Records: 1000 rows
- Main Columns: OrderID, OrderDate, Product, Region, Quantity, 
  Sales, Cost, Profit

## Data Cleaning:
- Blank Region values were replaced with "unknown".
- OrderDate was converted to Date format.
- Data types were corrected in Power Query.

## Visualizations Created:
1. Pie Chart - Order Distribution by Region
   Shows the percentage of orders from East, West, North, 
   South, and unknown regions.

2. Column Chart - Top 5 Products by Orders
   Shows the top 5 products based on count of OrderID using Top N filter.
   Top products are Monitor, Laptop, Bookshelf, Cabinet, and Headphones.

3. Line Chart - Profit Trend Over Time
   Shows Sum of Profit by Year using OrderDate.

4. Card Visual - Total Profit
   Displays the total profit earned from all orders.

## DAX Calculations:

1. Calculated Table - EastRegionOrders
EastRegionOrders = FILTER(Sales_data, Sales_data[Region] = "East")
This table displays only the orders from the East region.

2. Calculated Column - ProfitCostDifference
ProfitCostDifference = Sales_data[Profit] - Sales_data[Cost]
This column calculates the difference between Profit and Cost for each row.

3. Calculated Measure - TotalProfit
TotalProfit = SUM(Sales_data[Profit])
This measure calculates the total profit earned.

## Key Insights
- East region has the highest number of orders.
- Monitor is the most ordered product.
- Profit shows fluctuation over the years.
- Some orders have negative profit, indicating loss.
