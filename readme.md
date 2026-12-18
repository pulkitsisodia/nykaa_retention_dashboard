# Nykaa customer retention and marketing budget dashboard

An interactive one-page Power BI dashboard analyzing why newly acquired Nykaa customers do not return for a second purchase, built to guide marketing budget allocation across channels, welcome offers, and product categories.

![Nykaa Interactive Dashboard](dashboard.png)

## Business problem

Nykaa spent heavily from June to August on Instagram influencers, Google Ads, and welcome discounts (up to 40% off) to acquire new customers. While first-time orders rose, repeat purchases stalled. This dashboard evaluates acquisition cost, customer retention, and order behavior across a sample of 2,000 customers so leadership can decide where to allocate the next quarter's marketing budget (January to March).

## Business questions and hypotheses solved

1. Which acquisition channels bring loyal buyers versus one-time buyers?
   Hypothesis: The growth manager suspected Instagram influencers only created hype for one-time orders and wanted to move budget to Google Ads.
   Finding: Disproved. Google Ads has the lowest repeat rate (~21%) despite a high acquisition cost (nearly ₹380 per customer). Instagram influencers have the highest CAC (over ₹420), but they retain customers at a higher rate (~31%) than Google Ads. Referral brings the highest repeat rate (~40%) at roughly ₹150 per customer, and organic leads at ~35% repeat rate with the lowest CAC (under ₹75).

2. Does the 40% welcome offer attract loyal customers or deal hunters?
   Hypothesis: The CRM team suspected heavy welcome discounts only attract deal hunters who leave after one order.
   Finding: Confirmed. Customers acquired with no welcome offer have the highest repeat rate (~45%). Repeat rate drops to ~34% at 20% off and falls to ~15% at 40% off.

3. Do Skincare buyers return more often than Makeup buyers?
   Hypothesis: The category team suspected Skincare buyers reorder more frequently than Makeup buyers.
   Finding: Confirmed. Skincare generates 44.93% of repeat-rate share (18.60% overall), and nearly half of all Skincare orders are repeat orders. Haircare follows with 25.6% share and roughly 45% repeat orders. Makeup accounts for 15.46% share, with roughly 85% of its orders coming from first-time buyers.

4. Which cities and customer segments show the strongest retention?
   Finding: Lucknow leads all cities in repeat rate (over 42%), followed by Raipur (~38%) and Delhi (~35%). Interactive slicers allow filtering all metrics by City Tier (Metro, Tier 2, Tier 3) and Brand.

## Key metrics overview

- Total Sales: ₹2.18M
- New Customers: 2K
- Repeat Customers: 603
- Repeat Rate: 30.15%
- Customer Acquisition Cost (CAC): ₹298.73

## Recommendations

- Reallocate budget away from Google Ads toward referral programs. Increasing the referral incentive from ₹150 toward ₹200 to ₹250 can scale the highest-retaining channel while staying well below paid ad CAC.
- Phase out the 40% welcome offer. Test smaller incentives (up to 20% off) or loyalty points redeemable on the second order so discounts drive retention instead of one-time deals.
- Use Skincare and Haircare as retention anchors. Target first-time Makeup and Fragrance buyers with cross-sell bundles or replenishment reminders for Skincare to lift repeat orders.
- Expand retention campaigns in high-performing non-metro hubs such as Lucknow and Raipur where repeat rates already outpace major metros.

## Data model and tools

- Tool: Power BI (Power Query, Data Modeling, DAX)
- Dataset: 4 relational tables (`channels`, `customers`, `orders`, `products`) covering 2,000 customers and order activity through October.
- Data cleaning (Power Query): Checked column quality and distribution to verify unique primary keys, standardized city names (replaced "Bombay" with "Mumbai"), trimmed trailing whitespace (fixed "Indore "), and converted spend and MRP columns to fixed decimal currency formats.
- DAX measures: Created a dedicated measures table for Total Sales, New Customers, Repeat Customers, Repeat Rate, and CAC to keep the data model lightweight instead of adding calculated columns to fact tables.

## Dashboard visuals

- KPI cards: Sales, New Customers, Repeat Customers, Repeat Rate, and CAC.
- Slicers: City Tier and Brand for dynamic cross-filtering.
- Charts:
  - Repeat Rate by Acquisition Channel (column chart)
  - Repeat Rate by Welcome Offer (column chart)
  - Repeat Rate by Category (pie chart)
  - CAC by Acquisition Channel (horizontal bar chart)
  - Total Orders by Category and Order Type (100% stacked column chart)
  - Repeat Rate by City (scrollable horizontal bar chart)

## Reference

Project structure and business case inspired by WsCube Tech's Power BI live session: [Power BI Project for Data Analyst | Build End-to-End Nykaa Interactive Dashboard](https://www.youtube.com/live/6Qu5HioQ9EU).