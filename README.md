# Growth UnBOXed — Agentic Revenue Root-Cause Analysis

A self-serve analytics engine that answers the question every revenue team asks first:
**why did revenue move?** For any day, week, month, or custom period, it explains the
change in plain language — and tells you whether it was the market or us.

> Note: this repository documents the methodology. Figures in any illustration are
> placeholder sample values, not company data.

## Problem

A dashboard that shows revenue went up or down 20% isn't actionable — the real question
is *why*, and *what to do about it*. Answering that by hand means pulling sales, traffic,
ads, rank (BSR), stock, Buy Box, ratings, promotions, and the search-query report into one
place, reconciling them, and reasoning through which factor actually drove the change. It
took ~2 days of manual digging per review, and by the time the answer landed, the window
to act had often closed.

The hardest part isn't the data — it's the logic: separating a normal post-sale dip from a
real problem, and telling apart "demand fell" (market) from "we lost share" (us).

## Approach

- **Decomposed every revenue change into a driver tree** — a `traffic × conversion ×
  price/mix` revenue bridge (waterfall) that attributes the move to its underlying causes,
  so the headline change is always broken into *how much came from where*.
- **Built a market-vs-us classifier** from Amazon's search-query report — compares whether
  searches on our keywords fell (demand) vs. whether our share of those searches fell
  (us), and if it's us, localizes to visibility (rank/bids), clicks (price/rating/image),
  or conversion (product page).
- **Scored six driver cards** — Rank (BSR), Units vs Price, Traffic, Conversion, Ads,
  Stock & Buy Box — each auto-labeled *Main driver / Contributing / Not a factor*, with the
  stock card quantifying revenue lost to out-of-stock SKUs.
- **Built a dedicated conversion-diagnosis layer** — when conversion drives the change, it
  ranks likely causes (organic vs. ad traffic mix, all-brands vs. our conversion, price,
  coupons, Buy Box, ratings, variant mix) and hides ruled-out checks one click away.
- **Encoded context so normal swings aren't misread** — sale events (e.g. festive sales)
  are flagged, weekday seasonality is baselined, and source-freshness labels show how
  current each feed is (traffic/conversion arrive ~2 days late).
- **Made it drillable** — click any category or SKU to re-run the full explanation for just
  that slice, down to the biggest declining/growing SKUs with the action needed.

## Tech

- **SQL (BigQuery)** — the revenue-bridge decomposition, market-vs-share logic, driver
  scoring, and conversion diagnosis
- **Python / HTML / CSS** — the plain-language verdict rendering and interactive cards
- **Hex** — hosts the dashboard with period and category/SKU controls
- Sources unified: Amazon sales, traffic, ads, BSR, stock, Buy Box, ratings, promotions,
  and the Search Query Performance report

## What you'd see

- **The "Why" summary** — a headline ("revenue grew X% (+₹Y)") and numbered reasons in order
  of impact, so within seconds you know whether it was fewer shoppers, lower conversion,
  price, a sale ending, a stock-out, or a rank drop
- **Search · market / our side / both** — whether shoppers searched less (demand) or we lost
  share, with branded-vs-generic keyword shifts
- **Driver cards** — six cards, each marked Main / Contributing / Not a factor, with the
  cost of stock-outs quantified
- **Revenue bridge, category view & SKU drill-down** — a waterfall from old to new revenue
  split by traffic × conversion × price/mix, each category/SKU's gain or loss with a reason
  tag and the number behind it
- **Why did conversion move?** — a ranked-cause breakdown for conversion changes
- **All factors checked** — every candidate cause marked Likely / Possible / Not a cause, for
  full transparency behind the verdict
