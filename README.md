# Decoding Customer Value: A SQL-Driven Retention Strategy

## Project Overview

A D2C fashion brand with 3,900 customers had no structured way to understand who its most valuable customers were, whether its promotional program was building loyalty or just attracting one-time bargain hunters, and what its ideal customer profile looked like.

This project builds a complete customer intelligence system from scratch using only transactional and behavioral data — with no pre-built loyalty scores, no churn labels, and no timestamps.

---

## Business Problem

> *"Is the business successfully building a loyal customer base, or is it reliant on continuous promotional activity? What strategic actions should be taken under either scenario?"*

---

## Key Findings

- **42.7% of revenue is promo-driven** — nearly half the business depends on discounts
- **Only 16.1% of customers are genuinely loyal** — 627 out of 3,900
- **100% of loyal customers have zero promo dependency** — promos do not create loyalty
- **Even Premium tier customers are 42% promo dependent** — discounting is brand-wide
- **Boomers (55+) are the largest and highest-spending segment** — untargeted by the brand
- **Arizona, Tennessee, and Alaska show strong organic demand** — commercially underlevered

---

## Project Structure

```
├── data/
│   └── customer_value_clean.csv        # Cleaned + engineered dataset (3,900 rows, 28 features)
├── python/
│   ├── Customer_Value_Day1_Feature_Engineering.ipynb   # Data cleaning + feature engineering
│   └── Customer_Value_Day2_EDA.ipynb                   # Exploratory data analysis
├── sql/
│   └── customer_segmentation_queries.sql               # 5 segmentation queries
├── dashboard/
│   └── Customer_Value_Dashboard.pbix   # Power BI 4-panel founder dashboard
└── reports/
    ├── Executive_Summary.pdf           # 1-page findings + recommendations
    └── Retention_Playbook.pdf          # Promo sunset plan + ideal customer profile
```

---

## Engineered Features

| Feature | Description |
|---|---|
| `Promo_Dependency_Score` | How reliant is this customer on discounts to buy? (0 = never, 1 = always) |
| `Value_Tier` | Overall customer worth — Low / Medium / High / Premium |
| `Loyalty_Def1` | Behavioral loyalty — frequent buyer, high history, zero promo dependency |
| `Loyalty_Def2` | Value + satisfaction loyalty — high spend, high rating, subscribed |
| `Satisfaction_Flag` | At-risk indicator based on review rating threshold |
| `Frequency_Score` | Numeric mapping of purchase frequency (1 = Annually, 7 = Weekly) |
| `Age_Group` | Generational cohort — Gen Z, Millennial, Mid-Millennial, Gen X, Boomer |

**Two competing loyalty definitions were built and tested.** Definition 1 (Behavioral) was adopted because Definition 2 loyal customers showed 100% promo dependency — meaning they are high spenders driven by incentives, not genuine loyalty.

---

## SQL Queries

| Query | Business Question |
|---|---|
| Query 1 | Who are genuinely loyal customers vs discount hunters? |
| Query 2 | What behavioral patterns predict high customer value? |
| Query 3 | Which geographies signal organic vs discount-driven demand? |
| Query 4 | Which categories and seasons attract high-tenure customers? |
| Query 5 | What does the brand's ideal customer profile look like? |

---

## Dashboard (Power BI)

Four-panel founder dashboard:
1. **Customer Pyramid** — value tier distribution across the base
2. **Promo Dependency vs Loyalty Rate** — by value tier
3. **Geographic Opportunity Map** — organic vs discount-driven states
4. **Average Spend by Category and Season** — category performance breakdown

---

## Retention Playbook Summary

**Promotional Sunset Plan:**
- Stop discounts for Genuinely Loyal segment immediately — they never used them anyway
- Pilot in Fall season (lowest promo dependency) starting with Arizona, Tennessee, Texas
- 4-phase rollout over 12 months
- Track: % revenue without promo codes (target: below 30% in 12 months)

**Ideal Customer Profile:**
- Age: Boomer (55+)
- Category: Clothing
- Season: Spring & Fall
- Payment: Cash or Credit Card
- Promo Dependency: 0.00 — never uses discounts
- Purchase History: 37+ previous purchases

---

## Tools Used

| Tool | Purpose |
|---|---|
| Python (Google Colab) | Data cleaning, feature engineering, EDA |
| MySQL Workbench | Customer segmentation queries |
| Power BI Desktop | Founder dashboard |
| Microsoft Word | Executive summary + retention playbook |

---

## Dataset

3,900 customers | 18 original features | 28 features after engineering
