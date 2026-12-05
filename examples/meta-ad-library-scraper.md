> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Scrape the Meta Ad Library (Facebook & Instagram ads) by keyword or advertiser

See which ads any brand is running on Facebook, Instagram, Messenger and Threads: ad text, headline, call to action, landing page, images and videos, start date, how many days it has been running and on which platforms. Search by keyword, advertiser name, page id or Ad Library URL.

Actor: **[Meta Ad Library Scraper](https://apify.com/lergassy/meta-ad-library-scraper?fpr=wmeplu)** (`lergassy/meta-ad-library-scraper`)

## When it helps

- **Winning-ad research.** Ads that have run for months are the ones that pay back — `daysShown` and `isLongRunning` find them.
- **Competitor creative tracking.** A competitor's page id on a schedule with `onlyNewAds` returns only ads launched since the last run.
- **Landing page and offer research.** `linkUrl`, `linkDomain`, `ctaType` show where the traffic goes.
- **EU reach.** For ads shown in the EU/UK, the optional EU reach add-on returns the transparency numbers Meta publishes.

## Input

From a real run (US, active ads matching "nike"):

```json
{
  "queries": ["nike"]
}
```

Optional: `country`, `activeStatus`, `mediaType`, `platforms`, `period` (e.g. `last7d`), `advertiserNames`, `pageIds`, `maxAds`.

## What you get

| Field | Example (first row of that run) | Meaning |
|---|---|---|
| `adLibraryUrl` | https://www.facebook.com/ads/library/?id=1550534860016399 | The ad in the Library |
| `pageName` | Perfect themes | Advertiser |
| `pageLikes` | 18486 | Page likes |
| `title` | 𝕊𝕦𝕡𝕖𝕣 𝕙𝕠𝕥 𝕨𝕚𝕕𝕘𝕖𝕥𝕤 𝕒𝕡𝕡 ！ | Headline |
| `bodyText` | 🔥🍭Themepack is a FREE and personalized APP😍 … | Ad copy |
| `ctaText` / `ctaType` | Install now / INSTALL_MOBILE_APP | Call to action |
| `linkDomain` | play.google.com | Landing domain |
| `displayFormat` | IMAGE | Format |
| `startDate` | 2026-05-19 | Running since |
| `daysShown` | 201 | Days running |
| `isLongRunning` | true | Running longer than the threshold (30 days) |
| `publisherPlatforms` | ["FACEBOOK","INSTAGRAM"] | Where it runs |
| `variantCount` | 1 | Ads sharing this creative |

As the example shows, a keyword search matches ad text, not only the brand — use `advertiserNames` or `pageIds` to get one advertiser's ads only.

## Limits

- Spend and impressions exist only for political and social-issue ads; nobody can give a commercial ad's spend.
- Meta cannot sort by "newest"; use `period` instead.
- Video files are not copied, only their links and preview frames.

## Price

Pay per row, see the Apify page for the current price.

**[Run Meta Ad Library Scraper on Apify →](https://apify.com/lergassy/meta-ad-library-scraper?fpr=wmeplu)**
