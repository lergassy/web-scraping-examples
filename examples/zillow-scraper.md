> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Scrape Zillow listings: homes for sale, rentals and sold homes

Pull Zillow search results for a city, ZIP or neighborhood into a spreadsheet: price, beds, baths, square feet, lot size, days on Zillow, tax-assessed value, broker, open-house flag and photos. Switch `listingType` to `forRent` or `sold` for rental comps and recent sales.

Actor: **[Zillow Scraper](https://apify.com/lergassy/zillow-scraper?fpr=wmeplu)** (`lergassy/zillow-scraper`)

## When it helps

- **Investor deal screening.** Every active listing in a market with `pricePerSqft` and `taxAssessedValue`, sorted by price cuts or newest.
- **Comps for an offer or appraisal.** `"listingType": "sold"` returns recent sales with `soldPrice` and `soldDate`.
- **Agent prospecting and market reports.** `isFsbo`, `brokerName`, `isOpenHouse` and `daysOnZillow` per home.

## Input

From a real run:

```json
{
  "listingType": "forSale",
  "locations": ["Austin, TX"]
}
```

Several locations per run are fine. Filters: home type, days on Zillow, seller type, features; sort by newest, price, price cut and more.

## What you get

| Field | Example | Meaning |
|---|---|---|
| `address` | 1900 Woodland Ave, Austin, TX 78741 | Address |
| `price` | 750000 | Asking price, USD |
| `beds` / `baths` | 4 / 3 | Bedrooms / bathrooms |
| `sqft` | 2073 | Living area |
| `lotSizeSqft` | 13094 | Lot size |
| `pricePerSqft` | 362 | Price per square foot |
| `homeType` | house | Property type |
| `taxAssessedValue` | 681289 | Tax-assessed value |
| `daysOnZillow` | 6 | Days listed |
| `isOpenHouse` / `cardHighlight` | true / Open: Sat 11am-1pm (12/5) | Open house |
| `has3DTour` | true | 3D tour available |
| `brokerName` | eXp Realty, LLC | Listing broker |
| `isFsbo` | false | For sale by owner |
| `latitude` / `longitude` | 30.23775 / -97.730865 | Location |
| `url` | https://www.zillow.com/homedetails/1900-Woodland-Ave-Austin-TX-78741/29461521_zpid/ | Listing |

## Limits

- Search rows by default; `"includeDetails": true` opens each home page for more fields and is slower.
- US listings only (Zillow's own coverage).

## Price

Pay per row, see the Apify page for the current price.

**[Run Zillow Scraper on Apify →](https://apify.com/lergassy/zillow-scraper?fpr=wmeplu)**
