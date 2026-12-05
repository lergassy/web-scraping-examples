> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Find TikTok Shop affiliate creators who actually sell

Follower count does not tell you whether a creator moves product. This page shows how to get a list of TikTok Shop creators ranked by the GMV (sales) they generated in the last 30 days, with units sold, growth, and how much came from videos vs LIVE — the list a brand needs before sending free samples or paying for a collab.

Actor: **[TikTok Shop Creators Scraper](https://apify.com/lergassy/tiktok-shop-creators-scraper?fpr=wmeplu)** (`lergassy/tiktok-shop-creators-scraper`)

## When it helps

- **Influencer outreach for a TikTok Shop brand.** Take the top 100 creators in your country, filter by follower range (micro-creators often convert better and are cheaper), export to CSV and start DMs.
- **Vetting a creator before a deal.** Compare their `revenue`, `unitsSold` and `revenueGrowthPercent` with what they quote you.
- **Finding LIVE sellers.** Sort by `liveRevenue` to find hosts who sell during streams rather than with short videos.

## Input

From a real run (US, last 30 days, top 25 creators by revenue):

```json
{
  "maxResultsPerSource": 25
}
```

Optional: country, period, sort field, revenue range, follower range.

## What you get

| Field | Example (first row of that run) | Meaning |
|---|---|---|
| `rank` | 1 | Position |
| `username` | dealswithty | TikTok handle |
| `nickname` | Ty | Display name |
| `profileUrl` | https://www.tiktok.com/@dealswithty | Profile link |
| `followers` | 170100 | Followers |
| `revenue` | 5399637.08 | Sales generated in the period, USD |
| `unitsSold` | 33304 | Units sold |
| `revenueGrowthPercent` | 138.47 | Growth vs previous period |
| `videoRevenue` | 5385942.41 | Sales from videos |
| `liveRevenue` | 0 | Sales from LIVE |
| `contentViews` | 92913935 | Views on selling content |
| `bio` | Check out showcase for the best deals on tiktok | Profile bio |
| `totalVideos` | 3989 | Videos posted |
| `accountCreatedAt` | 2023-09-04T21:46:45.000Z | Account age |

Note the example: 170K followers, but .4M in sales in 30 days — that is the kind of creator a follower-sorted list hides.

## Limits

- Sales figures are market estimates for the period, not the creator's own payout report.
- Contact e-mail appears only when the creator published it in the bio.
- Needs a paid Apify plan for data; the free plan returns an explanatory note.

## Price

Pay per row, see the Apify page for the current price.

**[Run TikTok Shop Creators Scraper on Apify →](https://apify.com/lergassy/tiktok-shop-creators-scraper?fpr=wmeplu)**

Related: [TikTok Shop top products](tiktok-shop-top-products-scraper.md) · [TikTok Shop videos](tiktok-shop-videos-scraper.md)
