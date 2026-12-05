> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Scrape Booking.com hotel prices for your dates

Search Booking.com for a destination and dates and get every property with the real total price for the stay, price per night, discount, taxes not included, review score, room type, free-cancellation deadline and "rooms left" — the numbers a traveler sees, in a spreadsheet.

Actor: **[Booking.com Scraper](https://apify.com/lergassy/booking-hotels-scraper?fpr=wmeplu)** (`lergassy/booking-hotels-scraper`)

## When it helps

- **Hotel rate shopping / revenue management.** Your competitors' prices for the same dates, every day.
- **Travel content and deal sites.** Top-rated properties with `discountPercent` and `priceBadges` like "Early 2027 Deal".
- **Market research for a villa or hotel investment.** Price per night, review score and property type across an area.
- **Reviews.** `"mode": "reviews"` returns guest reviews of a hotel; `"mode": "calendar"` the price per day ahead, to find the cheapest dates.

## Input

From a real run:

```json
{
  "destination": "Bali",
  "checkin": "2027-01-15",
  "checkout": "2027-01-17",
  "maxResults": 5
}
```

## What you get

| Field | Example | Meaning |
|---|---|---|
| `name` | Anandari Ubud Villa | Property |
| `propertyType` / `stars` | Villa / 4 | Type and class |
| `area` | Ubud | Area |
| `priceTotal` | 173.95 | Total for the stay, USD |
| `pricePerNight` | 86.98 | Per night |
| `priceBeforeDiscount` / `discountPercent` | 325.99 / 47 | Crossed-out price and discount |
| `taxesAndFeesExcludedTotal` | 18.91 | Taxes and fees on top |
| `reviewScore` / `reviewCount` | 9.3 / 588 | Guest rating |
| `roomName` | One bedroom Villa with Garden View | Cheapest room offered |
| `roomBeds` | 1 king bed | Beds |
| `freeCancellationUntil` | 2026-12-31T16:00:00Z | Free cancellation deadline |
| `roomsLeft` | 2 | "We have 2 left at this price" |
| `priceBadges` | ["Early 2027 Deal"] | Deal labels |
| `urlWithDates` | https://www.booking.com/hotel/id/anandari-ubud-villa-ubud.html?checkin=2027-01-15&checkou… | Link with your dates |

## Limits

- Prices are for the dates, guests and currency in the input — change any of them and prices change.

## Price

Pay per row, see the Apify page for the current price.

**[Run Booking.com Scraper on Apify →](https://apify.com/lergassy/booking-hotels-scraper?fpr=wmeplu)**
