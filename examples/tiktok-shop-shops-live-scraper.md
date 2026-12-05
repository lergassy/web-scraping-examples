> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# TikTok Shop top shops and LIVE sellers by revenue

Competitor research for TikTok Shop sellers: which shops earn the most, how much of it comes from affiliates vs their own account vs the shop window, how many products they sell and at what average price. Switch the list type to LIVE to see the top live-stream sessions instead.

Actor: **[TikTok Shop Shops & Live Scraper](https://apify.com/lergassy/tiktok-shop-shops-live-scraper?fpr=wmeplu)** (`lergassy/tiktok-shop-shops-live-scraper`)

## When it helps

- **Benchmark your shop.** See where you would rank and how the leaders split revenue between affiliates and their own content.
- **Decide on an affiliate program.** When `affiliateRevenue` is 90% of a leader's sales, creators — not ads — are the channel in that niche.
- **Brand vs reseller landscape.** `shopType` separates official brand stores from other sellers.

## Input

Real run input (top shops, US, last 30 days, 25 rows):

```json
{
  "maxResultsPerSource": 25
}
```

`listType` switches between `shops` (default) and LIVE sessions; price, revenue, follower and shop-type filters are optional.

## What you get

| Field | Example | Meaning |
|---|---|---|
| `rank` | 1 | Position |
| `shopName` | medicube US Store | Shop |
| `shopId` | 7495514739648989419 | Shop id |
| `shopType` | BRAND | Brand store or retailer |
| `revenue` | 72350991.27 | Revenue for the period, USD |
| `unitsSold` | 2924468 | Units sold |
| `avgSellingPrice` | 24.74 | Average order price |
| `revenueGrowthPercent` | 1.93 | Growth vs previous period |
| `affiliateRevenue` | 65163226.61 | Sold by affiliate creators |
| `ownAccountRevenue` | 4991729.91 | Sold by the shop's own account |
| `shopWindowRevenue` | 2196034.75 | Sold from the shop window |
| `productsOnSale` | 163 | Active products |
| `period` | last30Day | Period covered |

In this example 90% of the top shop's revenue came from affiliates.

## Limits

- Market estimates for the period, not the shop's back office.
- Paid Apify plan required for data.

## Price

Pay per row, see the Apify page for the current price.

**[Run TikTok Shop Shops & Live Scraper on Apify →](https://apify.com/lergassy/tiktok-shop-shops-live-scraper?fpr=wmeplu)**

Related: [TikTok Shop top products](tiktok-shop-top-products-scraper.md) · [TikTok Shop creators](tiktok-shop-creators-scraper.md)
