> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Find the factory on 1688 from a product photo (reverse image search)

You have a photo of a product — from Amazon, AliExpress, Instagram or a competitor's store — and want the factory price. Text search fails because you do not know the Chinese name. This example feeds an image URL to 1688's image search and gets back the matching offers with prices in USD and supplier details.

Actor: **[1688 Image Search Scraper](https://apify.com/blueskyscraper/1688-image-search-scraper?fpr=wmeplu)** (`blueskyscraper/1688-image-search-scraper`)

## When it helps

- **"Where do they buy this?"** Paste the main image of a bestseller and see who manufactures it and for how much.
- **Checking a dropshipping margin.** Compare a store's retail price with `priceUsd` of the same item on 1688.
- **Finding alternatives.** Image search returns visually similar items from several suppliers, so you can compare minimum order and supplier type.

## Input

From a real run (one image URL):

```json
{
  "imageUrls": ["https://cbu01.alicdn.com/img/ibank/O1CN01aFqi4A1LCVMseFDZZ_!!1012701263-0-cib.jpg"]
}
```

Any public image URL works (JPG/PNG/WebP).

## What you get

| Field | Example | Meaning |
|---|---|---|
| `searchRank` | 1 | Match position |
| `titleEn` | TPE antibacterial yoga mat - professional anti-slip, thickened, widened for women… | English title |
| `url` | https://detail.1688.com/offer/787646790056.html | Matching offer |
| `priceCny` / `priceUsd` | 26 / 3.89 | Price |
| `minOrder` | 1 | Minimum order quantity |
| `soldCount` | 1400 | Units sold |
| `soldScope` | this listing | What the number covers |
| `repurchaseRate` | 40% | Buyers who reordered |
| `serviceTagsEn` | ["Buy now, pay later","Dropshipping with free shipping"] | Services |
| `supplierName` | 福清胜德智造科技有限公司 | Supplier |
| `supplierType` | Manufacturer | Manufacturer or trader |
| `supplierYears` | 17 | Years on 1688 |
| `factoryAudited` | true | Factory audited |
| `image` | https://cbu01.alicdn.com/img/ibank/O1CN01aFqi4A1LCVMseFDZZ_!!1012701263-0-cib.jpg | Offer image |

## Limits

- Results are visually similar items; check the title and photos before treating a match as the same product.
- On the free Apify plan you get a small daily preview; full results on any paid plan.

## Price

Pay per row, see the Apify page for the current price.

**[Run 1688 Image Search Scraper on Apify →](https://apify.com/blueskyscraper/1688-image-search-scraper?fpr=wmeplu)**

Related: [1688 keyword search](1688-products-scraper.md) · [1688 product details](1688-product-details-scraper.md)
