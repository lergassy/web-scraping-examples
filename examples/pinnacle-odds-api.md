> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Pinnacle odds as data: sharp lines, no-vig fair probabilities and betting limits

Pinnacle is the market-making sportsbook: its lines are the benchmark bettors use to judge "closing line value", and its limits show how confident the book is in a number. This example pulls Pinnacle moneyline, spread and total odds for upcoming NFL, NBA and Premier League games, with implied and vig-free fair probabilities and the maximum stake (`limitUsd`) on every row.

Actor: **[Pinnacle Odds API](https://apify.com/lergassy/pinnacle-odds-api?fpr=wmeplu)** (`lergassy/pinnacle-odds-api`)

## When it helps

- **Fair odds for your own model.** `homeFairProbability` / `awayFairProbability` are Pinnacle's prices with the margin removed — the usual baseline for +EV betting.
- **Closing line value tracking.** Schedule the run hourly and store the line until kick-off.
- **Limits as a signal.** Rising `limitUsd` into the start means the book has settled on its number.

## Input

From a real run:

```json
{
  "leagues": ["nfl", "nba", "epl"]
}
```

28 leagues are available (NFL, NCAA, NBA, MLB, NHL, top European soccer, UFC, tennis, F1…); odds in American, decimal, fractional or implied format.

## What you get

| Field | Example (EPL row of that run) | Meaning |
|---|---|---|
| `game` | Liverpool at Chelsea | Matchup |
| `startTime` | 2026-12-05T12:30Z | Kick-off (UTC) |
| `league` | epl | League |
| `market` | moneyline | moneyline / spread / total |
| `homePrice` / `awayPrice` / `drawPrice` | 250 / 109 / 284 | American odds |
| `homeDecimal` / `awayDecimal` / `drawDecimal` | 3.5 / 2.09 / 3.84 | Decimal odds |
| `homeImpliedProbability` | 0.2857 | With the margin |
| `homeFairProbability` | 0.2789 | Margin removed |
| `awayFairProbability` | 0.467 | Margin removed |
| `overround` | 0.0246 | Book margin (2.46%) |
| `favorite` | away | Favorite |
| `limitUsd` | 20000 | Max stake accepted |
| `venue` | Stamford Bridge | Venue |
| `sourceUrl` | https://www.pinnacle.com/en/soccer/matchup/1641290944 | Matchup page |

## Limits

- Upcoming games by default; `includeFinished` keeps games that are already final (closing lines).
- For other books next to Pinnacle (DraftKings, prediction markets), see [Sports Odds API](sports-odds-api.md).

## Price

Pay per row, see the Apify page for the current price.

**[Run Pinnacle Odds API on Apify →](https://apify.com/lergassy/pinnacle-odds-api?fpr=wmeplu)**
