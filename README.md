# Urban_retail_analysis
Urban Retail Orders Analysis
1. Project Overview
This project analyses 4,996 cleaned retail orders placed between January 2024 and September
2026, using Python, SQL and Power BI. The goal is to understand what drives revenue and profit
across regions, categories, sales channels, discounts and customer segments.
2. Business Problem
Urban Retail earned INR 1.94M in revenue but only INR 220K in profit, a margin of 11.35%. It gave
INR 252K in discounts, and about one order in three lost money. Management needs to know where
profit is being lost and what to change.
Key question: How can Urban Retail improve profit without giving up revenue?
3. Dataset Summary
• Rows – 5,040 raw, 4,996 after cleaning
• Columns – 20 original, 29 after feature engineering
• Customer details – customer ID, segment, city, region
• Order details – product, category, quantity, price, cost, discount, channel, payment mode
• Service details – delivery days, rating, returns, shipping cost, stock
• Missing data (raw) – City 30, Customer Segment 60, Delivery Days 41, Customer Rating
91
4. Exploratory Data Analysis using Python
• Data loading – imported the data with pandas and checked its structure.
• Data quality checks – looked for duplicates, invalid values and missing values.
• Cleaning – removed duplicates and zero-quantity rows, fixed invalid discounts and delivery
days, and filled missing values. Customer rating was left blank where missing.
• Feature engineering – added date parts, gross sales, discount amount, net sales, cost of
goods, revenue and profit. Returned orders count as zero revenue and lose the shipping
cost.
• Charts – monthly trend, category comparison and profit by discount.
5. Data Analysis using SQL
The queries below answer the main business questions. They use standard SQL suited to the
MySQL orders table; the results shown were computed with SQLite on the same cleaned data.
1. Revenue and Profit by Region
Which regions bring in the most money?
SELECT region, ROUND(SUM(revenue),0) AS revenue, ROUND(SUM(profit),0) AS profit,
ROUND(100.0*SUM(profit)/SUM(revenue),2) AS margin_pct
FROM orders
GROUP BY region
ORDER BY SUM(revenue) DESC;
2. Category Performance
Which categories sell well but earn little?
SELECT category, ROUND(SUM(revenue),0) AS revenue, ROUND(SUM(profit),0) AS profit,
ROUND(100.0*SUM(profit)/SUM(revenue),2) AS margin_pct
FROM orders
GROUP BY category
ORDER BY SUM(revenue) DESC;
3. Sales Channel Comparison
How do the four channels compare?
SELECT sales_channel, COUNT(*) AS orders, ROUND(SUM(revenue),0) AS revenue, ROUND(SUM(profit),0) AS
profit, ROUND(100.0*SUM(profit)/SUM(revenue),2) AS margin_pct
FROM orders
GROUP BY sales_channel
ORDER BY SUM(revenue) DESC;
4. Top 5 Products by Profit
Which products earn the most?
SELECT product, ROUND(SUM(revenue),0) AS revenue, ROUND(SUM(profit),0) AS profit,
ROUND(100.0*SUM(profit)/SUM(revenue),2) AS margin_pct
FROM orders
GROUP BY product
ORDER BY SUM(profit) DESC
LIMIT 5;
5. Bottom 5 Products by Margin
Which products earn the least per rupee sold?
SELECT product, ROUND(SUM(revenue),0) AS revenue, ROUND(SUM(profit),0) AS profit,
ROUND(100.0*SUM(profit)/SUM(revenue),2) AS margin_pct
FROM orders
GROUP BY product
ORDER BY 1.0*SUM(profit)/SUM(revenue)
LIMIT 5;
6. Impact of Discounts
At what discount level do orders lose money?
SELECT discount, COUNT(*) AS orders,
 ROUND(AVG(profit),2) AS avg_profit,
 ROUND(100.0*SUM(CASE WHEN profit<0 THEN 1 ELSE 0 END)/COUNT(*),2) AS loss_order_pct
FROM orders
GROUP BY discount
ORDER BY discount;
7. Returns by Category
Where are returns highest?
SELECT category, COUNT(*) AS orders,
 ROUND(100.0*SUM(CASE WHEN returned='Yes' THEN 1 ELSE 0 END)/COUNT(*),2) AS return_pct
FROM orders
GROUP BY category
ORDER BY return_pct DESC;
8. Customer Segments
Which customer segments are most valuable?
SELECT customer_segment, COUNT(DISTINCT customer_id) AS customers,
 ROUND(SUM(revenue),0) AS revenue, ROUND(SUM(profit),0) AS profit,
ROUND(100.0*SUM(profit)/SUM(revenue),2) AS margin_pct
FROM orders
GROUP BY customer_segment
ORDER BY SUM(revenue) DESC;
9. Yearly Trend (January to September)
Is the business growing, comparing the same months?
SELECT order_year, COUNT(*) AS orders, ROUND(SUM(revenue),0) AS revenue, ROUND(SUM(profit),0) AS
profit, ROUND(100.0*SUM(profit)/SUM(revenue),2) AS margin_pct
FROM orders
WHERE order_month <= 9
GROUP BY order_year
ORDER BY order_year;
A customer can appear in more than one segment, because segment is recorded on each order.
6. Dashboard in Power BI
The Power BI dashboard shows revenue by region, sales channel, year and category, along with
profit.
Figure: dashboard view recreated in Python from the .pbix layout and data.
7. Business Recommendations
• Limit deep discounts – orders at 25% and 30% discount lost about INR 12.4K in total. Test
a 20% cap and watch whether sales volume holds.
• Fix loss-making products – review price and cost for Whole Wheat Atta (loss of INR 3.8K)
and Bamboo Toothbrush.
• Improve Staples margin – it is the top category by revenue but earns only 4.84%.
• Promote high-margin lines – feature Beverages, Home Care, Personal Care and Snacks
in campaigns.
• Recover 2026 performance – against January to September 2025, revenue is down 5.0%
and profit down 11.3%.
• Reduce returns – start with Beverages and Home Care, which have the highest return
rates.
