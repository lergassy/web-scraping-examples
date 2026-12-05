> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Scrape 1688.com in English: products, factories, prices in USD

1688.com is China's wholesale marketplace — factory prices, usually well below Alibaba.com — but it is in Chinese and built for domestic buyers. This example searches 1688 with an English keyword and returns rows with English titles, prices in CNY and USD, sales, repeat-purchase rate and a full supplier scorecard (manufacturer or trader, years on 1688, factory audit, service scores).

Actor: **[1688 Scraper](https://apify.com/blueskyscraper/1688-scraper?fpr=wmeplu)** (`blueskyscraper/1688-scraper`)

One actor, four modes: keyword search (`products`), product pages (`details`), search by photo (`image`) and supplier search (`suppliers`). If you only need one of them, the single-purpose actors below are simpler.

## When it helps

- **Sourcing for Amazon / Shopify / dropshipping.** Search in English, keep only manufacturers, compare landed prices.
- **Supplier due diligence.** `supplierYears`, `factoryAudited`, `supplierRepeatBuyerRate` and five service scores in one row, no need to read Chinese pages.
- **Price monitoring.** Re-run the same keyword weekly and compare `priceCny` and `soldCount`.

## Input

From a real run:

```json
{
  "keywords": ["yoga mat"]
}
```

The English keyword was translated for 1688 automatically (the row shows `query: "瑜伽垫"`).

## What you get

| Field | Example | Meaning |
|---|---|---|
| `titleEn` | TPE antibacterial yoga mat - professional anti-slip, thickened, widened, home fitness mat… | English title |
| `title` | TPE抗菌瑜伽垫专业防滑加厚女加宽健身垫家用减震静音舞蹈垫定制 | Original title |
| `url` | https://detail.1688.com/offer/787646790056.html | Product page |
| `priceCny` / `priceUsd` | 26 / 3.89 | Price |
| `soldCount` | 1400 | Units sold |
| `repurchaseRate` | 6% | Buyers who reordered |
| `orderCount` | 718 | Orders |
| `isAd` | true | Sponsored placement |
| `supplierName` | 福清胜德智造科技有限公司 | Supplier |
| `supplierType` | Manufacturer | Manufacturer or trading company |
| `supplierYears` | 17 | Years on 1688 |
| `supplierProvince` / `supplierCity` | 福建 / 福清市 | Location |
| `supplierRepeatBuyerRate` | 40% | Supplier-level repeat buyers |
| `supplierScore` | 4.5 | Overall service score |
| `factoryAudited` | true | On-site factory audit |

## Limits

- 1688 sells to Chinese buyers: you still need an agent or forwarder to pay and ship.
- On the free Apify plan you get a small daily preview; full results on any paid plan.

## Price

Pay per row, see the Apify page for the current price.

**[Run 1688 Scraper on Apify →](https://apify.com/blueskyscraper/1688-scraper?fpr=wmeplu)**

Related: [1688 keyword search only](1688-products-scraper.md) · [1688 search by image](1688-image-search-scraper.md) · [1688 product details](1688-product-details-scraper.md) · [Alibaba.com products](alibaba-products-scraper.md)
