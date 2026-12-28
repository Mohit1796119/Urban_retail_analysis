Urban Retail Business Analysis (Python, MySQL, Power BI)

An end-to-end analysis of retail orders: clean the raw data with Python, store it in MySQL and explore it in Power BI.

Business question

How can the company use its order data to grow revenue, protect profit margin and keep customers coming back?

Files
File	Purpose
urban_retail_analysis.py	Cleaning, analysis and MySQL loading
urban_retail_orders_raw.xls	Raw data (CSV text with an .xls name)
UrbanRetail_PowerBI/UrbanRetail.pbip	Power BI dashboard project
Workflow

Raw file → pandas cleaning → MySQL star schema → Power BI

Dataset

5,040 raw rows and 20 columns. 4,996 orders remain after cleaning, dated January 2024 to September 2026.

Data cleaning
Removed 40 duplicate rows
Filled 30 blank cities and 60 blank customer segments with Unknown
Removed 4 rows with zero quantity
Replaced 4 discounts of 140% with the median discount
Blanked 4 negative delivery-day values
Business rules
Revenue = unit price × quantity − discount (zero for returned orders)
Profit = revenue − product cost − shipping cost (a returned order loses its shipping cost)
Database: urban_retail_db
Tables: fact_orders, dim_date, dim_product, dim_location, customer_rfm
Views: vw_monthly_sales, vw_product_performance, vw_region_channel, vw_discount_impact
Dashboard pages
Sales Overview: KPIs, monthly trend, region, category and sales channel
Products and Customers: product performance, discount margin, customer segments and delivery rating
How to run

Requirements: Python 3.10+, MySQL Server 8, Power BI Desktop (Windows) and MySQL Connector/NET.

Unzip the project to a short path, such as C:\RetailProject.
Install the libraries: pip install pandas mysql-connector-python
Set your MySQL password in DB_PASSWORD at the top of the Python file.
From the project folder, run python urban_retail_analysis.py
Open UrbanRetail_PowerBI\UrbanRetail.pbip and click Refresh.
Choose Database login and enter your MySQL user and password.

If the .pbip file does not open, enable the Power BI Project and PBIR options under File > Options > Preview features, then restart.

Key findings
Measure	Result
Revenue	1,940,030
Profit	220,119 (11.3% margin)
Return rate	6.5%
Jan–Sep 2026 against Jan–Sep 2025	Revenue down 5.0%
Discounts above 20%	−7.4% margin
Staples	Highest revenue, 4.8% margin
Recommendations
Test a 10% cap on discounts and track order volume.
Review pricing and cost for Staples.
Run a win-back campaign for "At Risk" customers.
Reorder first the products with the lowest stock cover, starting with Protein Bar and Fresh Apples.
