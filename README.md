# customer-data-analysis-istanbul
Customer shopping behavior analysis — Istanbul Malls 2021-2023 | SQL + Power BI

# Customer Data Analysis — Istanbul Shopping Malls

Hi! I'm Mehtab Bibi, a data analyst intern at Rubixe AI through DataMites. This is my first end-to-end data analysis project where I analysed customer shopping data from Istanbul's shopping malls covering the years 2021 to 2023.

I wanted to understand how different types of customers shop — who buys more, what they buy, how they pay, and which age groups and genders drive the most revenue. The insights from this project can help mall management and retailers make smarter decisions about marketing, inventory, and customer experience.

## What This Project Is About

Istanbul shopping malls collect a lot of transaction data but it doesn't always get analysed properly. I took this dataset of nearly 100,000 transactions and tried to answer some real business questions using SQL queries and then visualised everything in Power BI.

The questions I explored:
- Do female or male customers shop more — and who spends more?
- Which age group is the most valuable customer segment?
- What product categories make the most money?
- How do customers prefer to pay — and does it affect how much they spend?

## Dataset Details

- **Source:** Istanbul Shopping Malls customer transaction data
- **Time period:** 2021 to 2023
- **Total records:** 99,457 transactions
- **Columns used:** gender, age, category, quantity, price, payment_method

## Tools I Used

- **SQL** — for all the data querying and analysis
- **Microsoft Power BI** — to build the interactive dashboard
- **DAX** — for calculated measures inside Power BI
- **PowerPoint** — for the project presentation

## What I Found

### Gender
Female customers placed 59,482 orders compared to 39,975 by male customers. They also sold more products (178,659 vs 120,053) and generated more revenue — around 150 million vs 101 million. So female customers are clearly the more active and higher-spending segment.

### Age Groups
This one surprised me a bit. The 50+ age group turned out to be the most active shoppers with 36,101 orders and the highest revenue at over 91 million. I expected younger customers to dominate but the data said otherwise. The below-20 group had the lowest activity across every metric.

| Age Group | Orders | Revenue |
|---|---|---|
| 50+ | 36,101 | 91,308,132 |
| 20–30 | 21,244 | 49,388,519 |
| 41–50 | 19,066 | 48,779,847 |
| 31–40 | 19,266 | 48,370,413 |
| Below 20 | 3,780 | 13,658,883 |

### Product Categories
Clothing is by far the top category — 34,487 orders and over 113 million in revenue. Shoes and Technology also performed well. Books, Souvenirs, and Food & Beverage brought in the least revenue despite some having decent order counts.

| Category | Revenue |
|---|---|
| Clothing | 113,996,791 |
| Shoes | 66,553,451 |
| Technology | 57,862,350 |
| Cosmetics | 6,792,863 |
| Food & Beverage | 849,535 |
| Books | 834,553 |
| Souvenir | 635,825 |

### Payment Methods
Cash was the most popular — 44,447 transactions and 112 million in revenue. Credit card came second and debit card was the least used. It seems customers in Istanbul malls still strongly prefer cash.


## My Recommendations

Based on what I found in the data:

1. **Focus marketing on female customers aged 50+** — they are the highest value segment by a clear margin. Loyalty programmes targeting this group would likely give the best return.

2. **Prioritise Clothing and Shoes** — together they make up most of the revenue. These categories deserve the best mall placement, promotions, and inventory investment.

3. **Don't ignore Technology** — it has a small order count but very high revenue per transaction. Premium tech brands could significantly boost this category further.

4. **Encourage digital payments** — cash dominance makes customer tracking harder. A small reward for using cards could shift behaviour and give retailers better data.

5. **Rethink Food & Beverage** — high footfall but very low revenue. Upgrading to premium dining options could help convert this traffic into actual earnings.

---

## Project Files

```
📁 customer-data-analysis-istanbul
│
├── README.md
├── SQL/
│   └── PRDA-05_SQL_Query_Solutions.pdf
├── Dashboard/
│   └── Customer_Data_Analysis.pbix
├── Presentation/
│   ├── PRDA-05_Customer_Data_Analysis.pptx
│   └── CUSTOMER_DATA_ANALYSIS_PPT.mp4
```

---

## Dashboard Preview

The Power BI dashboard has interactive slicers for gender, age group, category, and payment method. You can filter any visual and all the charts update together.


## About Me

I'm Mehtab Bibi from Jamshedpur, Jharkhand. I completed my Data Analyst training with DataMites in January 2026 and this is my first internship project at Rubixe AI. I'm currently working toward my Microsoft PL-300 Power BI certification and pursuing MCA (distance mode).

I'm actively looking for data analyst opportunities — especially in Dubai.

🔗 LinkedIn: https://www.linkedin.com/in/mehtab14/
💻 GitHub: https://github.com/Mehtab1406

---

*This project was completed as part of the DataMites Certified Data Analyst Internship — 2026*
