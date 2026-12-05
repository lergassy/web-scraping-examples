> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Scrape Alibaba.com products with price tiers, MOQ and supplier checks

On Alibaba.com the price depends on quantity, the minimum order differs per supplier, and "Verified" and "Trade Assurance" badges matter more than the photo. This example searches Alibaba.com by keyword and returns one row per product with the price tiers, MOQ, lead time, certifications and a long list of supplier facts — years, orders, response rate, factory size, ratings.

Actor: **[Alibaba Products Scraper](https://apify.com/blueskyscraper/alibaba-products-scraper?fpr=wmeplu)** (`blueskyscraper/alibaba-products-scraper`)

## When it helps

- **RFQ shortlist.** Keep `verifiedSupplier` and `tradeAssurance` suppliers, sort by the price at your quantity from `priceTiers`.
- **Comparing Alibaba with 1688.** Run the same keyword on [1688](1688-products-scraper.md) — the same factory is often on both, with different prices and MOQ.
- **Supplier research at scale.** `supplierOrders`, `supplierResponseRate` and `supplierFactorySizeM2` separate real factories from small traders.

## Input

From a real run:

```json
{
  "keywords": ["yoga mat"],
  "maxResultsPerInput": 50
}
```

Optional filters: Trade Assurance only, verified suppliers only, sort order, hide ads.

## What you get

| Field | Example | Meaning |
|---|---|---|
| `title` | SHENGDE Wholesale High Quality Eco Friendly Foldable Kids Non Slip Double Sided Travel Fi… | Product |
| `url` | https://www.alibaba.com/product-detail/_1601617846699.html | Product page |
| `priceText` | US $2.65-$2.90 | Price range |
| `priceTiers` | [{"minQuantity":300,"maxQuantity":499,"price":2.9,"unit":"pieces"},…] | Price by quantity |
| `minOrderText` | 300 pieces | Minimum order |
| `leadTimeDays` | 35 | Production lead time |
| `certifiedBy` | SGS | Certification body |
| `productRating` | 4.7 | Product rating |
| `supplierName` | Fuqing Shengde Ruibo Technology Co., Ltd. | Supplier |
| `supplierType` | ["Trading Company"] | Business type |
| `supplierYears` | 3 | Years on Alibaba |
| `verifiedSupplier` / `tradeAssurance` | true / true | Badges |
| `supplierResponseRate` | 97.5% | Response rate |
| `supplierOrders` / `supplierOrdersValue` | 89 / 210,000+ | Orders on Alibaba |
| `supplierFactorySizeM2` | 160 | Factory floor area |

## Limits

- Search rows by default; `"includeDetails": true` also opens each product page and merges its specs into the row (slower).
- Prices are what Alibaba shows before negotiation and shipping.

## Price

Pay per row, see the Apify page for the current price.

**[Run Alibaba Products Scraper on Apify →](https://apify.com/blueskyscraper/alibaba-products-scraper?fpr=wmeplu)**

Related: [1688 products](1688-products-scraper.md) · [1688 all-in-one](1688-scraper.md)
