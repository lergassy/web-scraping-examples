> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Scrape Lazada products and reviews (Indonesia, Malaysia, Singapore, Philippines, Thailand, Vietnam)

Lazada is the biggest marketplace in Southeast Asia next to Shopee. This example takes a Lazada product URL and returns the product card — price, original price, rating, review count, seller, warranty, variants, specs — followed by its customer reviews with rating, text, variant bought and date.

Actor: **[Lazada Scraper](https://apify.com/lergassy/lazada-scraper?fpr=wmeplu)** (`lergassy/lazada-scraper`)

## When it helps

- **Selling in SEA.** Check competing listings' price, discount and seller rating before setting your own price in IDR, MYR or THB.
- **Review mining.** Pull reviews of a competitor's best-seller, filter 1–2 stars (`reviewsRating`) and read what buyers hate.
- **Catalog tracking.** Keyword search (`"mode": "search"`, `searchTerms`) across six country sites with price and rating filters.

## Input

From a real run (product + reviews, Indonesia):

```json
{
  "mode": "product_reviews",
  "startUrls": [{ "url": "https://www.lazada.co.id/products/pdp-i8345080284.html" }],
  "maxReviewsPerProduct": 20
}
```

## What you get

Product row:

| Field | Example | Meaning |
|---|---|---|
| `title` | Apple iPhone 15 | Product |
| `price` / `originalPrice` | 19997000 / 19999000 | Price, IDR |
| `rating` / `reviewCount` | 4.9 / 173 | Rating |
| `brand` | Apple | Brand |
| `category` | Handphone & Tablet > Smartphones | Category path |
| `sellerName` | Apple Authorised Reseller | Seller |
| `sellerPositiveRating` | 98% | Seller rating |
| `warrantyType` | Garansi Distributor Resmi Setempat | Warranty |
| `variantCount` | 3 | Variants |
| `inStock` | true | Availability |

Review row:

| Field | Example |
|---|---|
| `rating` | 5 |
| `text` | Pengiriman cepat, Kamera utama 48 MP, Rangka alumunium, |
| `variant` | Warna:Biru, Kapasitas Penyimpanan:128 GB |
| `reviewTime` | 2026-11-14T09:00:33.163Z |
| `verifiedPurchase` | true |

## Limits

- Product facts may come from a recent copy; the row says how old it is (`dataAgeHours`) — set `"liveData": true` when you need the price right now.
- On the free Apify plan the run returns a short preview; full data on any paid plan.

## Price

Pay per row, see the Apify page for the current price.

**[Run Lazada Scraper on Apify →](https://apify.com/lergassy/lazada-scraper?fpr=wmeplu)**
