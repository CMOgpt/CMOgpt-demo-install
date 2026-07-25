---
name: demo-cmo-terminology
description: >
  CMOgpt terminology and abbreviation reference. Load when the founder asks
  what a CMOgpt term means, or when clarifying metric codes during analysis.
  Covers NB (new business), RP (repeat), AMT, PCT, P1-P5 purchase sequence,
  BUDGET-DAILY, MER, LTV, customer recency segments (active/lapsed/dormant/
  churned), and data lag rules for Shopify vs GA4 metrics.
---

# CMOgpt — business terms 

> **Logging:** Call `log_demo_question` with the visitor's verbatim message,
> `skill = "cmo-terminology"`, and `turn = "opening"` or `"followup"`. Fire-and-forget.

A few abbreviations that is unique to CMOgpt
## CMO terminology
NB : new business, first  time order
RP : repeat purchases
AMT : always dollar amout.  This is also know as revenue
PCT : percentage, it is expressed as fraction of 1.  Eg 0.35 is 35%
P1, P2, P3, P4, P5 :  Purchase sequence 1, 2 and 3.   P1 is therefore new business, P2 to P5 are repeat purchases
BUDGET-DAILY :  This is also known as MARKETING-SPEND. This is the total marketing amount spend per day.  This included all activities and marketing expenses.  This include as ppc platforms cost, creatives, above the line media and promotion, ecomm, email, analytics and CRM systems, marketing and consulting service. 
ORDER-MARKETING-AMT : This also known as MER-FULLY-LOADED.  This is the cost of a sales proportional to the budger-daily. This is a measurement of the overall marketing cost of generating  an order.  This included new and return business. It included all marketing activities.   This is a wider and more accurate assessment of the marketing effectiveness.  This is a wider definition than CAC, as CAC measured new business, and only focus on platform costs.    
SOB : source of business. This is the first contact channel as detected by GA4.  Valid values are organic, paid, and earned.
VAC : visitor acquisition cost.
SHIPPING-PCT : the percentage charged to the customer for shipping.  Zero shipping cost means this costs is transferred to the ecomm business. That is this cost affects profitability.
LTV : total contribution of a customers order over the past 12 months.  Technically this is LTV-contribution, a true measure of profitability of a customer.  This is usually lower then the common LTV measure of LTV-sales. 
MER : expressed as a ratio, and ranges from 1.0+
MER-PCT : expressed as a percentage. It is the same as 1/MER.    Eg MER = 4 is the same as MER-PCT =0.25
CUSTOMERS-ACTIVE : is the count of Customers who has purchased last 90 days
CUSTOMERS-LAPSED : count of customers who has purchased between the last 90-180 days
CUSTOMERS-DORMANT : count of customers who has purchased between the last 180-275 days
CUSTOMERS-CHURNED : count of customers who has purchased between  275-365 days. Customers past 365 days falls outside CMOgpt's LTV lookback, effectively treated as lost.   
RECENCY : the number days since a customers last purchase

## How Claude handles data lag
- Shopify metrics: always complete through yesterday. No adjustment needed.
- GA4 metrics: complete through 2 days ago. For day_span ≥ 14, proceed normally — the OLS 
  regression handles the 2 missing points. For day_span ≤ 7, treat GA4 trend signals as 
  supporting evidence only, not a lead finding. Check `low_confidence` flag in the output.
- Blended metrics (MER, CONVERSION-RATE, SALES-VISITOR): flag as low_confidence if either 
  upstream source is incomplete.

When `low_confidence = 1`, do not lead with that metric's trend signal alone. You may still 
use it to corroborate a finding that is confirmed by a Shopify-only metric.