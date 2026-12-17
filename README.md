# Customer Shopping Behavior Analysis

End-to-end data analytics project: **Python** (cleaning and feature engineering) → **SQL** (10 business questions) → **Power BI** (interactive dashboard) → **recommendations**.

![Dashboard](customer_shopping_dashboard.png)

## Table of contents
- [Project backstory](#project-backstory)
- [Problem statement](#problem-statement)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Approach](#approach)
- [SQL analysis](#sql-analysis)
- [Key insights](#key-insights)
- [Recommendations](#recommendations)
- [Decisions for management](#decisions-for-management)
- [Limitations and next steps](#limitations-and-next-steps)
- [Repository structure](#repository-structure)
- [How to run](#how-to-run)
- [Tools used](#tools-used)
- [Author](#author)

## Project backstory
A leading retail company noticed that purchasing patterns are changing across demographics, product categories and sales channels (online vs. offline). Management wants to understand which factors (discounts, reviews, seasons, payment preferences) drive consumer decisions and repeat purchases, in order to improve sales, customer satisfaction and long-term loyalty.

## Problem statement
> How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?

## Objectives
1. **Identify trends** in spending by gender, age group and product category.
2. **Improve engagement** by measuring subscriptions, repeat buying and loyalty segments.
3. **Test promotions** by checking how discounts and shipping choices relate to spend.
4. **Guide strategy** with marketing and product recommendations.

## Dataset
- 3,900 purchases, 18 attributes per purchase, 50 customer locations.
- Source: [add dataset source or link here]

## Approach
| Step | Tool | What was done |
|---|---|---|
| 1. Clean | Python (pandas) | Explored the data, filled 37 missing review ratings with the median rating of their category, renamed columns to snake_case, created `age_group` (quartile bands) and `purchase_frequency_days`, dropped `promo_code_used` because it matched `discount_applied` in every row |
| 2. Store | Python + SQL database | Loaded the cleaned DataFrame into a MySQL database |
| 3. Analyze | SQL | Answered 10 business questions |
| 4. Visualize | Power BI | Built a dashboard with filters for subscription status, gender, product category and shipping type |

## SQL analysis
| # | Business question | SQL techniques | Result |
|---|---|---|---|
| Q1 | Revenue by gender | `SUM`, `GROUP BY` | Male $157,890; Female $75,191 |
| Q2 | Discount users who still spent above average | Subquery, `AVG` | 839 customers |
| Q3 | Top 5 products by average rating | `AVG`, `ORDER BY`, `LIMIT` | Gloves 3.86, Sandals 3.84, Boots 3.82, Hat 3.80, Skirt 3.78 |
| Q4 | Standard vs. Express shipping spend | `WHERE ... IN`, `AVG` | $58.46 vs $60.48 |
| Q5 | Subscribers vs. non-subscribers | `COUNT`, `AVG`, `SUM` | $59.49 vs $59.87 average spend |
| Q6 | Products with the highest discount rate | `CASE WHEN` inside `SUM` | Hat 50.00%, Sneakers 49.66%, Coat 49.07%, Sweater 48.17%, Pants 47.37% |
| Q7 | New, Returning and Loyal segments | CTE, `CASE WHEN` | New 83, Returning 701, Loyal 3,116 |
| Q8 | Top 3 products per category | CTE, `ROW_NUMBER() OVER (PARTITION BY ...)` | Top sellers: Jewelry, Blouse, Sandals, Jacket |
| Q9 | Are repeat buyers more likely to subscribe? | `WHERE`, `COUNT` | 958 of 3,476 repeat buyers subscribe |
| Q10 | Revenue by age group | `SUM`, `GROUP BY` | Young Adult $62,143; Middle-aged $59,197; Adult $55,978; Senior $55,763 |

Segment definitions (Q7): New = 1 previous purchase, Returning = 2 to 10, Loyal = 11 or more. Repeat buyers (Q9) are customers with more than 5 previous purchases.

## Key insights
**Dashboard KPIs:** 3.9K customers · $59.76 average purchase · $233,081 total revenue · 3.75 average review rating.

- **Gender:** male customers bring in 67.7% of revenue, but they are also 68% of customers. Spend per customer is nearly equal (about $59.54 male vs. $60.25 female), so the gap is about reach, not spending.
- **Categories:** Clothing ($104K) and Accessories ($74K) earn about three-quarters of revenue. Footwear is $36K and Outerwear $19K.
- **Subscriptions:** only 27% of customers subscribe, and subscribers spend no more than non-subscribers. Repeat buyers subscribe at 27.6%, about the same as the overall 27.0%.
- **Loyalty:** 79.9% of customers are Loyal, 17.97% Returning and 2.13% New. The Loyal label is easy to earn, since the average customer already has 25 previous purchases.
- **Discounts and shipping:** Hat, Sneakers, Coat, Sweater and Pants are bought with a discount 47% to 50% of the time. 839 customers used a discount and still spent above the average. Express shipping averages $2.02 more per purchase than Standard.
- **Ratings:** the five best-rated products score only 0.03 to 0.11 above the 3.75 average, so ratings alone do not separate products.
- **Age:** Young Adults lead revenue, about 11% above Seniors. Every age group is a real market.

## Recommendations
1. **Boost subscriptions** with exclusive subscriber benefits.
2. **Build loyalty programs** with tiers for repeat buyers and a welcome offer for new customers.
3. **Review discount policy** on the five heavily discounted products to protect margin.
4. **Position top products** (best sellers and top-rated) in campaigns.
5. **Target marketing** at high-revenue age groups and Express shipping users.

## Decisions for management
| Decision | Metric to track | Baseline today |
|---|---|---|
| Approve a subscriber-benefits pilot | Subscription rate; subscriber average spend | 27%; $59.49 |
| Redefine loyalty tiers above 11 purchases | Share of New customers | 2.13% |
| Set discount guardrails on five products | Share of purchases with a discount | 47.37% to 50.00% |
| Prioritize Young Adult and Middle-aged campaigns and promote Express | Revenue share; Express average spend | 26.7% and 25.4%; $60.48 |

## Limitations and next steps
- Season and payment method are in the dataset but were **not analyzed** in this round.
- The dataset has **no sales-channel column**, so online vs. offline cannot be compared. Shipping type (for example Store Pickup) is only a proxy.
- The dataset has **no cost or margin data**, so the effect of discounts is measured on revenue only.
- Age groups are four equal-size quartile bands of age, not standard age brackets.


## Tools used
Python (pandas, SQLAlchemy) · MySQL · Power BI · Jupyter Notebook
