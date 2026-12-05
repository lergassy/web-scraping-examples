> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Find TikTok Shop videos that sell (revenue per video, ad ROAS)

Which TikTok videos actually made sales last month — and were they organic or paid ads? This example pulls the top-grossing TikTok Shop videos with revenue, views, engagement, an ad flag and ad ROAS, so you can copy hooks and formats that convert instead of ones that just get views.

Actor: **[TikTok Shop Videos Scraper](https://apify.com/lergassy/tiktok-shop-videos-scraper?fpr=wmeplu)** (`lergassy/tiktok-shop-videos-scraper`)

## When it helps

- **Creative research for ads.** Filter to `isAd: true` and sort by `adsRoas` — a swipe file of paid videos that paid back.
- **UGC briefs.** Give your creators 10 top-selling videos in your category as references, with real revenue next to each.
- **Spotting AI-made content.** The `aiVideos` filter and `isAiVideo` field separate AI-generated videos from filmed ones.

## Input

Real run input (US, last 30 days, top 25 by revenue):

```json
{
  "maxResultsPerSource": 25
}
```

## What you get

| Field | Example | Meaning |
|---|---|---|
| `rank` | 1 | Position |
| `url` | https://www.tiktok.com/@mydlvz1/video/7707267947466607885 | Video link |
| `title` | #ttsbfcm #discoveryourgift #stockingstufferideas #medicube #medicubefacemask | Caption |
| `creatorUsername` | mydlvz1 | Who posted it |
| `revenue` | 869040 | Sales attributed to the video, USD |
| `views` | 19151242 | Views |
| `likes` / `shares` / `comments` | 71246 / 4802 / 533 | Engagement |
| `isAd` | true | Promoted as an ad |
| `adsRoas` | 4.42 | Revenue per $1 of ad spend |
| `adRevenueSharePercent` | 79.5 | Share of revenue from the paid part |
| `adViewSharePercent` | 61.55 | Share of views from the paid part |
| `isAiVideo` | false | AI-generated video |
| `publishedAt` | 2026-11-12 07:56:10 | Posting date |
| `revenueGrowthPercent` | -198.01 | Change vs previous period |

## Limits

- Revenue and ROAS are market estimates, not the advertiser's ad account numbers.
- Paid Apify plan required for data; the free plan gets an explanatory note.

## Price

Pay per row, see the Apify page for the current price.

**[Run TikTok Shop Videos Scraper on Apify →](https://apify.com/lergassy/tiktok-shop-videos-scraper?fpr=wmeplu)**

Related: [TikTok Shop creators](tiktok-shop-creators-scraper.md) · [TikTok Shop top products](tiktok-shop-top-products-scraper.md)
