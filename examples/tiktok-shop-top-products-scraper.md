> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Find best-selling TikTok Shop products (revenue, units sold, growth)

You want to know which products are actually selling on TikTok Shop right now — not which ones go viral, but which ones bring in money: revenue for the last 30 days, units sold, average selling price, how fast sales are growing and whether the money comes from videos, LIVE streams or the shop window.

Actor: **[TikTok Shop Top Products Scraper](https://apify.com/lergassy/tiktok-shop-top-products-scraper?fpr=wmeplu)** (`lergassy/tiktok-shop-top-products-scraper`)

## When it helps

- **Product research for a new store.** Pull the top 25–500 products in the US for the last 30 days, sort by growth instead of revenue, and you see what is taking off before it saturates.
- **Affiliate picking.** `commissionRatePercent` sits next to revenue, so a creator can shortlist products that both sell and pay a decent commission.
- **Channel mix.** `videoRevenue` vs `liveRevenue` vs `shopWindowRevenue` tells you whether a product is sold by short videos or by LIVE hosts — that decides what content you should make.

## Input

This is the input of a real run (US market, last 30 days, top 25 by revenue):

```json
{
  "maxResultsPerSource": 25
}
```

Country, period, sort order, revenue and price ranges and category filters are optional fields in the form.

## What you get

One row per product. Values below are from the first row of that run:

| Field | Example | Meaning |
|---|---|---|
| `rank` | 1 | Position in the ranking |
| `title` | Nex Playground – The Active Play System for Kids & Families Game Console | Product name |
| `productId` | 1729472017600516508 | TikTok Shop product id |
| `url` | https://shop.tiktok.com/us/pdp/1729472017600516508 | Product page |
| `revenue` | 11333976 | Revenue for the period, USD |
| `unitsSold` | 50754 | Units sold for the period |
| `avgSellingPrice` | 223.31 | Average price paid |
| `revenueGrowthPercent` | 3381.76 | Growth vs the previous period |
| `videoRevenue` | 6339801 | Sold through short videos |
| `liveRevenue` | 3274920 | Sold during LIVE streams |
| `shopWindowRevenue` | 1719255 | Sold from the shop window |
| `commissionRatePercent` | 20 | Affiliate commission offered |
| `launchDate` | 2024-08-06 | When the product was listed |
| `categoryNames` | ["Phones & Electronics","Gaming & Consoles"] | Category path |
| `period` / `country` | last30Day / US | What the numbers cover |

## Limits

- Numbers are market estimates for a period (7/30 days and similar), not the seller's own dashboard.
- The analytics rows need a paid Apify plan; on the free plan the run returns a note that explains this instead of data.

## Price

Pay per row, see the Apify page for the current price.

**[Run TikTok Shop Top Products Scraper on Apify →](https://apify.com/lergassy/tiktok-shop-top-products-scraper?fpr=wmeplu)**

Related: [TikTok Shop creators](tiktok-shop-creators-scraper.md) · [TikTok Shop videos](tiktok-shop-videos-scraper.md) · [TikTok Shop shops & LIVE](tiktok-shop-shops-live-scraper.md)
