# F&B Sales Analysis

![F&B Sales Dashboard](images/Dashboard.png)

Sales analysis of an anonymized Indonesian F&B business with three outlets in Surabaya, East Java. The project covers 53,820 transactions from January to September 2025. Data was cleaned and analyzed in MySQL and presented in an interactive Excel dashboard.

## Key Findings

- **Overall:** Rp1.18 billion in revenue from 53,820 orders and 61,973 items sold. Average order value (AOV) is about Rp22.7K.
- **Trend:** Revenue peaked in June (Rp164.7M) and was lowest in April (Rp99.3M), 28% below March. After June it declined every month, reaching Rp121.6M in September.
- **Peak hours:** Evening hours (17:00–22:00) generate about Rp85–88M each, roughly 20–25% more than midday hours (about Rp70M). The quietest hours are 07:00–08:00 (about Rp51M).
- **Products and categories:** Coffee is the largest category at 36% of revenue, followed by Menu Gedhe (26%), Other (17%), Tea (13%) and Snacks (7%). The top 5 products are all coffee drinks. Add-ons account for only 1% of revenue.
- **Outlets:** [Which outlet earns the most, its share of revenue, and how the other outlets compare]
- **Payment methods:** [Most used method and how AOV differs between methods]
- **Loyalty cards:** [Share of loyalty transactions and what the zero-value records mean]

## Recommendations

1. **Staff and stock for the evening.** Revenue is highest from 17:00 to 22:00, so scheduling and preparation should focus on those hours.
2. **Promote add-ons at checkout.** They are only 1% of revenue, which leaves room to grow average order value.
3. **Investigate the April dip and the decline after June.** The April drop may be related to the Lebaran holiday period, but this needs validation. Planning promotions ahead of similar periods could soften the effect.
4. [Recommendation based on the outlet, payment or loyalty findings]

## Business Background

The business records daily transactions, including sales amount, products purchased, payment method, outlet and loyalty card usage. It needs a clearer view of which products, outlets and time periods drive sales, and when activity is highest. This analysis provides that view to support business decisions.

## Business Questions

1. What are the overall revenue, order volume, AOV and items sold?
2. How do these metrics change over time?
3. How do they differ across outlets, and what explains the differences?
4. Which products and categories contribute the most to sales?
5. Which payment methods are used most, and how does AOV differ between them?
6. What are the peak transaction hours?
7. What patterns appear in loyalty card transactions?

## Dataset

| | |
|---|---|
| Transactions | 53,820 records with 11 attributes (amount, date, time, outlet, payment method, items, loyalty card usage) |
| Products | 96 products (name, variant, category, price, description) |
| Outlets | 3 |
| Period | January to September 2025 |

The transaction and product tables were combined during data preparation to allow product- and category-level analysis.

## Approach

1. Cleaned and validated the transaction data in MySQL.
2. Joined transactions with product information.
3. Calculated revenue, orders, items sold and AOV by month, outlet, product, category, payment method and hour.
4. Built an interactive Excel dashboard with slicers for outlet, month, hour, payment method, loyalty status and category.

**Metric note:** [Explain how AOV is calculated, for example whether zero-value loyalty transactions are excluded]

## Repository

- `dashboard.png`: screenshot of the dashboard
- [`sql/`: cleaning and analysis queries]
- [`fnb-sales-dashboard.xlsx`: Excel dashboard]

## Tools

- **MySQL and MySQL Workbench:** data cleaning, transformation and analysis
- **Excel:** pivot tables, slicers and dashboard
- **Git and GitHub:** version control and documentation
