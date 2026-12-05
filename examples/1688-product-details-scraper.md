> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# 1688 product details: variants, SKU stock, price tiers and weight

Once you have picked an offer on 1688, the next questions are practical: which colors and sizes exist, what each SKU costs, how many are in stock, how heavy the parcel is (for shipping cost), what the supplier promises on dispatch. This example turns a 1688 product URL into one detailed row in English.

Actor: **[1688 Product Details Scraper](https://apify.com/blueskyscraper/1688-product-details-scraper?fpr=wmeplu)** (`blueskyscraper/1688-product-details-scraper`)

## When it helps

- **Landed cost.** `weightKgMin`/`weightKgMax` plus price per variant gives you freight and unit cost before you message the supplier.
- **Listing your own product.** Variant names in English, attributes and all images to brief your designer or forwarder.
- **Stock and price watch.** Re-run a list of product URLs daily to catch price changes and sold-out SKUs.

## Input

From a real run:

```json
{
  "productUrls": ["https://detail.1688.com/offer/787646790056.html"]
}
```

## What you get

| Field | Example | Meaning |
|---|---|---|
| `titleEn` | TPE Antibacterial Yoga Mat - Professional Anti-Slip, Thickened, Wide Female Fitness Mat… | English title |
| `priceText` | ¥26.00-57.00 | Price range as shown |
| `priceMinUsd` / `priceMaxUsd` | 3.89 / 8.53 | Range in USD |
| `priceBy` | by variant | Price depends on variant or quantity |
| `minOrder` / `unitEn` | 1 / piece | Minimum order |
| `stock` | 600387 | Units in stock |
| `skuCount` / `inStockSkus` | 84 / 84 | Variants and how many are available |
| `variantsEn` | {"Color":["Ice Ink Blue【Antibacterial】","Dream Purple【Antibacterial】",…]} | Variant options in English |
| `attributesEn` | [{"name":"Material","value":"TPE"},{"name":"Product Category","value":"Yoga Mat"}] | Specs |
| `weightKgMin` / `weightKgMax` | 0.794 / 1.775 | Parcel weight range |
| `shipsFromEn` | Fuzhou, Fujian | Dispatch location |
| `shippingPromiseEn` | Promise 48-hour shipment · Regularly uses YTO Express | Dispatch promise |
| `servicesEn` | ["Strictly selected quality, compensation guaranteed","7-day no-reason return"] | Guarantees |
| `reviewSummary.positiveRate` | 99.8 | Positive reviews, % |
| `wantToBuy` | 327 | Buyers who added it to purchase list |

## Limits

- One row per product URL; for search lists use the [products actor](1688-products-scraper.md).
- On the free Apify plan you get a small daily preview; full results on any paid plan.

## Price

Pay per row, see the Apify page for the current price.

**[Run 1688 Product Details Scraper on Apify →](https://apify.com/blueskyscraper/1688-product-details-scraper?fpr=wmeplu)**

Related: [1688 all-in-one](1688-scraper.md) · [1688 search by image](1688-image-search-scraper.md)
