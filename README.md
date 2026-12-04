# Customer Shopping Behavior Analysis

End-to-end analysis of 3,900 customer purchases to uncover spending patterns, customer segments, product preferences and subscription behavior. Built with **Python**, **mySQL** and **Power BI**.

![Customer Behavior Dashboard](https://github.com/DiyaZahra/sales_analysis_dashboard/blob/main/dashboard.jpeg)

## Dataset
- 3,900 rows, 18 columns
- **Demographics:** age, gender, location, subscription status
- **Purchase details:** item, category, purchase amount, season, size, color
- **Shopping behavior:** discount applied, promo code used, previous purchases, purchase frequency, review rating, shipping type
- 37 missing values in Review Rating

## Workflow
1. **Python (pandas):** explored the data, filled missing review ratings with each category's median, renamed columns to snake_case, created `age_group` and `purchase_frequency_days`, dropped the redundant `promo_code_used`, and loaded the clean data into PostgreSQL.
2. **SQL (MySQL):** answered 10 business questions: revenue by gender and age group, discount usage, top-rated products, shipping comparison, subscriber spending, customer segmentation and top products per category.
3. **Power BI:** built an interactive dashboard with KPIs and filters for subscription status, gender, category and shipping type.

## Key Insights


- **Revenue:** $233K in total. Male customers bring in 68% of it, matching their share of customers.
- **Subscriptions:** 27% of customers subscribe, but they spend about the same per order as non-subscribers ($59.49 vs $59.87).
- **Loyalty:** 80% of customers are Loyal; only 83 are New.
- **Categories:** Clothing leads in both revenue and units sold, followed by Accessories.
- **Shipping:** Express orders average $60.48, compared with $58.46 for Standard.
- **Discounts:** about half of all purchases of Hats, Sneakers and Coats are discounted.
- **Age groups:** Young adults generate the most revenue, but all four groups are within about 11% of each other.

## Recommendations
- Boost subscriptions with exclusive benefits
- Reward repeat buyers to grow the Loyal segment
- Review discount policy to protect margins
- Promote top-rated and best-selling products
- Target high-revenue age groups and express-shipping users

## Tools
Python (pandas) · MySQL· Power BI



https://github.com/user-attachments/assets/b804cc3b-14a6-4ea9-968d-3b768872aaf9


