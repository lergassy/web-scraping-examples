> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Get real eBay sold prices (comps) by keyword

Goal: see what an item actually sells for — not asking prices. Sold listings with price, shipping, sold date, condition and auction/Buy-It-Now flag, plus the median price per keyword. Works on 8 eBay sites.

Actor: **[eBay Sold Listings Scraper](https://apify.com/apimy/ebay-sold-listings-scraper?fpr=wmeplu)** (`apimy/ebay-sold-listings-scraper`)

Input:

```json
{
  "keywords": ["nintendo switch 2"]
}
```

You get one row per sold listing: title, sold price, shipping, total, sold date, condition, auction or Buy It Now, best-offer flag, seller rating, link — and a median price summary per keyword.

Typical uses: pricing a resale item, flipping research, market value for insurance, tracking comps over time on a schedule.
