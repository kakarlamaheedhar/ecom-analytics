# Business Questions

Each question has one agreed definition. These become the metrics layer
(Week 5) and the only things the MCP server will answer (Week 6).

## Q1. Daily revenue

**Question:** What was our revenue yesterday, and how does it compare to the
last 7 days?

**Definition:** Sum of `order_total` for orders with status `completed`
and a successful payment, excluding refunds and test orders, grouped by
order date in UTC.

**Grain:** one row per day (optionally per country or channel).
**Source events:** `orders`, `payments`
**Target model:** `fct_daily_revenue`
**Edge cases:** duplicate order events, late payment confirmation,
currency (assume single currency in v1).

## Q2. Conversion funnel

**Question:** Of the visitors who view a product, what share add to cart,
start checkout, and purchase?

**Definition:** Per session, stages are
`product_view → add_to_cart → checkout_start → purchase`.
Conversion rate = sessions reaching `purchase` / sessions with at least
one `product_view`. A session ends after 30 minutes of inactivity.

**Grain:** one row per day per funnel stage.
**Source events:** `clicks`, `orders`
**Target model:** `fct_funnel_daily`
**Edge cases:** sessions spanning midnight, bots, out-of-order events.

## Q3. Top products

**Question:** Which 10 products generated the most revenue this week, and
what is their share of total revenue?

**Definition:** Sum of `quantity * unit_price` on completed orders,
net of refunds, grouped by product, ranked descending.

**Grain:** one row per product per day.
**Source events:** `orders` (line items), product catalog CSV
**Target model:** `fct_product_sales`, joined to `dim_products`
**Edge cases:** price changes over time, discontinued products.

## Event inventory (draft)

| Topic | Key | Main fields |
|---|---|---|
| orders | customer_id | order_id, customer_id, items[], order_total, status, event_ts |
| clicks | customer_id | event_id, customer_id, session_id, event_type, product_id, event_ts |
| payments | customer_id | payment_id, order_id, amount, method, status, event_ts |
