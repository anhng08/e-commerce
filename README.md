# E-Commerce Revenue & Retention Analysis

## Overview
This project analyzes one month of an e-commerce platform's order data to understand **when customers buy, where they come from, and who drives the most revenue**. The goal is to spot patterns that the business can act on — like which days to run promotions, which marketing channel to invest in, and how to reduce order cancellations.

## 1. Specific Problems
- Facebook drives nearly 20% of revenue but has a **lower conversion rate than other channels** — unclear whether to optimize it or scale it back
- Low-value orders get **cancelled the most** (especially via Referral), but there's no concrete action in place to reduce cancellations
- **The top 20% of customers generate 80% of revenue** — a high concentration risk if this group buys less, with no plan yet to grow the remaining customer base

## 2. Business Questions
1. **Weekly pattern**: How should marketing/promotion budget be allocated across the week to capitalize on Saturday/Monday and improve Friday's performance?
2. **Channel trade-off**: Among Direct, Facebook, and Referral, which channel deserves more investment, and which needs process improvements to lower its cancellation rate (Referral is currently unusually high)?
3. **Order value & cancellation**: The "Low" order-value segment has a noticeably higher cancellation rate than others — what deposit or minimum-order threshold would reduce cancellations without hurting revenue?
4. **Recommendation**: With the top 20% of customers carrying 80% of revenue, what should be prioritized next month — retaining the VIP customer group, or growing the base of new/low-frequency buyers?

## What This Project Covers
- **Data Overview:** Basic stats on orders, customers, and revenue
- **Daily Revenue Trend:** Which days of the week perform best (and worst)
- **Marketing Performance:** Which channels bring in customers, and how reliable they are
- **Customer Structure:** How much revenue comes from repeat/loyal customers vs. everyone else
- **Business Recommendations:** Concrete ideas to increase revenue and reduce cancellations

## How It Was Built
Data was cleaned, analyzed, and visualized using **Python** (pandas, matplotlib, seaborn).

## Key Findings
- **Period analyzed:** May 31 – June 30, 2021 | **Orders:** 1,050 | **Unique customers:** 299
- **Total sales (GMV):** ~515M VND | **Net revenue:** ~480M VND | **Average order value:** ~457,000 VND
- **Saturday and Monday** are the strongest days (~20M VND revenue each); **Friday is the weakest** (~11M VND).
  - Saturday sees 58% more orders and 16% higher order value than Friday — Friday's total revenue is only 55% of Saturday's.
- **Direct traffic** (customers coming straight to the site) is the biggest driver of sales.
- **Facebook** brings in nearly 20% of total revenue, but converts fewer visitors into buyers than other channels — there's room to improve here.
- **Order cancellations** are concentrated in low-value orders, and the **Referral** channel has an above-average cancellation rate, suggesting it may bring in less-committed customers.
- **The top 20% of customers generate about 80% of total revenue** (a classic 80/20 pattern) — loyal customers matter a lot, but the business shouldn't rely on them alone.

## Business Recommendations
1. **Improve Direct Channel Reliability**
   - Streamline the order confirmation process to cut down cancellations
   - Consider requiring deposits on high-value orders
2. **Optimize the Low-Value Order Segment**
   - Introduce product bundles to increase average order size
   - Offer tiered rewards/vouchers to encourage bigger carts
