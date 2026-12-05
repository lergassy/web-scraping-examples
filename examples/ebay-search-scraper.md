> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Scrape eBay search results: active listings, prices, sellers and stock

Export eBay search results for any keyword — price, shipping, total price, condition, auction or Buy It Now, best offer, seller feedback, item location, and for the first results also units sold and units left. Eight eBay sites (US, UK, DE, CA, AU, FR, IT, ES).

Actor: **[eBay Search Scraper](https://apify.com/apimy/ebay-search-scraper?fpr=wmeplu)** (`apimy/ebay-search-scraper`)

## When it helps

- **Pricing what you sell.** All competing listings for your product with total price including shipping.
- **Finding fast-moving items.** `quantitySold` and `quantityAvailable` show which sellers are actually moving stock.
- **Deal hunting and arbitrage.** `"sortBy": "price_asc"`, `condition` and price limits, on a schedule.

For prices items actually **sold** at, see [eBay sold prices](ebay-sold-prices.md).

## Input

From a real run (3 listings for one keyword):

```json
{
  "keywords": ["nintendo switch 2"],
  "maxItemsPerKeyword": 3
}
```

## What you get

| Field | Example | Meaning |
|---|---|---|
| `title` | Nintendo Switch 2 System Handheld Gaming Console 256GB Storage - New Open Box | Listing |
| `price` / `currency` | 450 / USD | Price |
| `shippingText` | Free shipping | Shipping |
| `totalPrice` | 450 | Price + shipping |
| `condition` | Open box | Condition |
| `listingType` | buy_it_now | Auction or Buy It Now |
| `bestOfferEnabled` | true | Accepts offers |
| `sellerUsername` | hitechpremiere-8 | Seller |
| `sellerFeedbackScore` / `sellerPositivePercent` | 3601 / 99.5 | Seller reputation |
| `topRated` | true | Top Rated listing |
| `quantitySold` / `quantityAvailable` | 15 / 7 | Sold so far / left |
| `categoryName` | Video Game Consoles | Category |
| `listedAt` | 2026-11-27T18:23:02.000Z | Listed on |
| `url` | https://www.ebay.com/itm/307305307153 | Listing link |

## Limits

- Units sold / left are filled for the first results of each keyword (20 by default, `stockForFirst`).
- Active listings only; sold history is a separate actor.

## Price

Pay per row, see the Apify page for the current price.

**[Run eBay Search Scraper on Apify →](https://apify.com/apimy/ebay-search-scraper?fpr=wmeplu)**
