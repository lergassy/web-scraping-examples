> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Build a 1688 supplier shortlist from an English keyword

A sourcing shortlist usually starts with "show me everyone on 1688 who makes X, cheapest and most trusted first". This actor does just that one job: English keyword in, a ranked list of 1688 offers out — with an English title, USD price, sales and the supplier's scorecard on every row, ready to sort in a spreadsheet.

Actor: **[1688 Products Scraper](https://apify.com/blueskyscraper/1688-products-scraper?fpr=wmeplu)** (`blueskyscraper/1688-products-scraper`)

## When it helps

- **First pass of product sourcing.** 60 offers per keyword, filter `supplierType = Manufacturer` and `factoryAudited = true`, sort by `priceUsd`.
- **Comparing several products at once.** Put 10 keywords in one run (`"keywords": ["yoga mat", "yoga block", "resistance band"]`) and get one table.
- **Spotting the real factory behind Amazon listings.** The same product often appears under traders and one manufacturer — `supplierType` and `supplierYears` show which is which.

## Input

From a real run:

```json
{
  "keywords": ["yoga mat"]
}
```

Optional: manufacturers only, sort by sales, hide ads, open each product page.

## What you get

| Field | Example | Meaning |
|---|---|---|
| `searchRank` | 1 | Position in 1688 search |
| `titleEn` | TPE antibacterial yoga mat - professional anti-slip, thickened, widened, home fitness mat… | English title |
| `productId` | 787646790056 | Offer id |
| `priceUsd` | 3.89 | Price in USD (CNY in `priceCny`) |
| `soldText` | 全网1400+件 | Sales as shown on 1688 |
| `soldScope` | all channels | What the sales number covers |
| `serviceTagsEn` | ["Factory audited on site","Buy now, pay later"] | Service badges in English |
| `supplierType` | Manufacturer | Manufacturer or trader |
| `supplierYears` | 17 | Years on 1688 |
| `supplierLogisticsScore` | 3.43 | Shipping score |
| `supplierDisputeScore` | 5 | Dispute handling score |
| `supplierReturnScore` | 4.33 | Returns score |
| `supplierGoodsScore` | 4.33 | Goods-as-described score |
| `supplierUrl` | https://shengdecn.1688.com/ | Supplier storefront |

## Limits

- Search results only; open a product with the [details actor](1688-product-details-scraper.md) for variants, stock and weight.
- On the free Apify plan you get a small daily preview; full results on any paid plan.

## Price

Pay per row, see the Apify page for the current price.

**[Run 1688 Products Scraper on Apify →](https://apify.com/blueskyscraper/1688-products-scraper?fpr=wmeplu)**

Related: [1688 all-in-one](1688-scraper.md) · [1688 search by image](1688-image-search-scraper.md) · [Alibaba.com products](alibaba-products-scraper.md)
