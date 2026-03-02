Business Analytics Project: E-commerce Funnel & Cohort Analysis
🔍 Project Overview

This project analyzes user activity logs from an e-commerce platform to evaluate customer conversion performance and repeat purchasing behavior. The goal was to transform raw event-level data into clear business metrics that can guide product and marketing decisions.

Using Excel pivot tables and cohort analysis techniques, the project builds a three-stage conversion funnel and monthly retention cohorts to identify where users drop off and how customer engagement evolves over time.

🎯 Business Questions

The analysis focused on answering:

How effectively does the website convert product viewers into purchasers?

At which stage of the funnel do the largest drop-offs occur?

How well does the business retain customers month-to-month after their first purchase?

Which part of the customer lifecycle presents the biggest growth opportunity?

📁 Dataset

Source: Simulated e-commerce event logs
Time span: September 2020 – February 2021
Total events: 43,659

Each row represents a user action on the website.

Key fields

user_id — unique customer identifier

event_type — view, shopping_cart, purchase

category_code — product category

brand — product brand

price — product price (USD)

event_date — activity date

🛠️ Methodology
1️⃣ Conversion Funnel

Built a three-stage funnel using distinct user counts:

Product view

Shopping cart

Purchase

Metrics calculated:

Total conversion rate

Step-to-step conversion rate

2️⃣ Cohort Preparation

Purchase events were isolated and enriched with:

First purchase date per user

Event month (YYYY-MM)

First purchase month

Cohort age (months since acquisition)

3️⃣ Retention Analysis

Customers were grouped into monthly acquisition cohorts.
Retention was calculated as:

Unique users at cohort age ÷ original cohort size

Tracking window: up to 4 months post-purchase.

📈 Key Findings
🔹 Funnel Performance

10,453 users viewed products

29% progressed to cart

10.3% completed a purchase

Insight: The largest drop-off occurs between product view and cart, indicating friction in early purchase intent.

🔹 Retention Performance

Month-1 retention: ~4%–12%

Month-2 retention drops below ~6%

Month-3+ retention falls below 1% for most cohorts

Insight: The business is heavily dependent on one-time purchasers, with steep early churn.

💡 Business Recommendations

Based on the analysis:

Improve product page → cart conversion (UX, pricing clarity, trust signals)

Strengthen first-month re-engagement campaigns

Implement post-purchase lifecycle marketing

Explore loyalty or repeat-purchase incentives

🧰 Tools & Skills Demonstrated

Advanced Excel

Pivot tables with distinct counts

Conversion funnel analysis

Cohort and retention analysis

Data cleaning and validation

Business insight communication

🚀 Project Status

✅ Completed
✅ Reviewed and accepted
📌 Open to feedback and improvements

👩🏽‍💻 Author

Dr. Abena Ntim Asamoah (Abzzy)
Pharmacist | Healthcare Analytics | Business Intelligence
