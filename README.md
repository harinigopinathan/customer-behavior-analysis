# Customer Behavior Analysis

An end-to-end data analysis of 3,900 retail purchases. I cleaned the data in **Python**, answered business questions with **SQL (MySQL)** and built an interactive **Power BI** dashboard to find where revenue comes from and where it can grow.

![Customer Behavior Dashboard](dashboard/dashboard-screenshot.png)

## Business questions

- Which categories, products and age groups drive revenue?
- How do discounts and shipping type affect spend?
- Do subscribers and repeat buyers behave differently?
- What should the business do next?

## Dataset

`customer_shopping_behavior.csv`: 3,900 rows and 18 columns.

| Group | Fields |
| --- | --- |
| Customer demographics | Age, Gender, Location, Subscription Status |
| Purchase details | Item Purchased, Category, Purchase Amount, Season, Size, Color |
| Shopping behavior | Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type |

Data quality: 37 missing values in `Review Rating`.

## Tools

Python (pandas) · MySQL Workbench · Power BI

## Approach

1. **Load and inspect:** checked shape, data types, head, summary statistics and duplicates with pandas.
2. **Clean:** filled the 37 missing Review Ratings with the median rating of each category.
3. **Feature engineering:** created `age_group` by binning ages and `purchase_frequency_days` from purchase data; renamed all columns to snake_case.
4. **Redundancy check:** compared `discount_applied` with `promo_code_used` and dropped `promo_code_used`.
5. **SQL analysis:** loaded the cleaned data into MySQL Workbench and ran 10 queries (see below).
6. **Dashboard:** built an interactive Power BI report with KPIs and filters.

## SQL analysis

1. Revenue by gender
2. High-spending customers who used a discount
3. Top 5 products by average rating
4. Shipping type comparison (Express vs Standard)
5. Subscribers vs non-subscribers
6. Discount-dependent products
7. Customer segmentation (New, Returning, Loyal)
8. Top 3 products per category
9. Repeat buyers and subscriptions
10. Revenue by age group

## Key findings

| Area | Finding |
| --- | --- |
| Total revenue | $233,081 across 3,900 purchases; average purchase $59.76 |
| Gender | Male customers generate $157,890 (68%) vs $75,191 for female customers |
| Categories | Clothing and Accessories lead revenue; Footwear and Outerwear are the weakest |
| Age groups | Young adults earn the most ($62,143), followed by Middle-aged ($59,197), Adult ($55,978) and Senior ($55,763) |
| Segments | 3,116 Loyal (80%), 701 Returning (18%), 83 New (2%) |
| Discounts | 839 customers used a discount and still spent above average; Hat has the highest discount rate (50.00%) |
| Subscriptions | 27% of customers subscribe; subscribers spend $59.49 on average vs $59.87 for non-subscribers |
| Repeat buyers | 2,518 of 3,476 repeat buyers (72%) are not subscribed |
| Shipping | Express averages $60.48 vs $58.46 for Standard |
| Ratings | Average rating is 3.75; Gloves are rated highest at 3.86 |

## Recommendations

- Keep Clothing and Accessories well stocked, since they earn the most revenue.
- Prioritize young adults in marketing campaigns.
- Add bundles and promotions for Footwear and Outerwear.
- Review feedback on low-rated products to raise the 3.75 average rating.
- Focus discounts on products with lower discount usage.
- Offer subscriber benefits that raise spend, starting with repeat buyers who are not yet subscribed.

## Repository structure

```
customer-behavior-analysis/
├── README.md
├── data/
│   ├── raw/        customer_shopping_behavior.csv
│   └── cleaned/    customer_shopping_behavior_cleaned.csv
├── notebooks/      cleaning.ipynb
├── sql/            analysis.sql
├── dashboard/      Customer Behavior Dashboard.pbix, dashboard-screenshot.png
└── docs/           Customer Behavior Analysis Report.docx, Customer Behavior Analysis PPT.pptx
```

## How to reproduce

1. Open `notebooks/cleaning.ipynb` and run it. It reads the raw CSV and writes the cleaned CSV.
2. Import the cleaned CSV into MySQL Workbench as a table named `customer_shopping_behavior_cleaned`, then run `sql/analysis.sql`.
3. Open `dashboard/Customer Behavior Dashboard.pbix` in Power BI Desktop to explore the dashboard.

## Author

**Harini G**, B.Tech IT

[Email](mailto:harinigobinathan2@gmail.com) · [LinkedIn](https://www.linkedin.com/in/harini-gopinathan) · [GitHub](https://github.com/harinigopinathan)
