# Sales Analytics Dashboard with PostgreSQL & Power BI

This project analyzes sales data using PostgreSQL for data storage/cleaning and Power BI for business intelligence reporting.

## Tools Used
- PostgreSQL
- pgAdmin
- Power BI
- SQL
- CSV data

## Project Goal
The goal of this project is to build a business intelligence dashboard that helps analyze sales performance by country, product line, customer, deal size, and time.

## Dataset
The dataset contains sales order data including:
- Order number
- Order date
- Sales amount
- Quantity ordered
- Product line
- Customer
- Country
- Deal size
- Order status

## Process
1. Imported CSV data into PostgreSQL
2. Checked and corrected data types
3. Converted order date from text into timestamp
4. Connected PostgreSQL to Power BI
5. Built KPI cards and interactive visuals

## Key KPIs
![-Deal Distribution](images/deal_size_distribution.png)
![-Monthly Performance 2004](images/monthly_performance_2004.pngg)
![-Sales by Country](images/sales_by_country.png)
![-Sales by Country Map](images/sales_by_country_map.png)
![-Sales by Product Line](images/sales_by_product_line.pngg)
![-Sales over Time](images/sales_over_time.png)
![-Top Customers](images/top_customers.png)


## Dashboard Preview
![Dashboard Overview](images/dashboard_overview.png)

## Example SQL

```sql
ALTER TABLE sales
ADD COLUMN orderdate_real timestamp;

UPDATE sales
SET orderdate_real = TO_TIMESTAMP(orderdate, 'MM/DD/YYYY HH24:MI');