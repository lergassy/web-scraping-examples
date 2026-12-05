> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Sports betting odds API: DraftKings, Pinnacle and prediction markets in one table

Compare odds for the same game across books without scraping each one yourself. This example pulls NBA moneylines; the same actor covers spreads and totals, player props, futures and prediction-market prices, across 28 leagues, with implied and fair probabilities on every row and an optional "edges" mode that flags prices better than the sharp line.

Actor: **[Sports Odds API](https://apify.com/lergassy/sports-odds-api?fpr=wmeplu)** (`lergassy/sports-odds-api`)

## When it helps

- **Line shopping and arbitrage.** All books for a game in one table; `includeEdges` with `minEdgePercent` returns only the mispriced ones.
- **Player props.** `"mode": "props"` for DFS and prop research across several books.
- **Betting models and dashboards.** Flat rows (one per book × market) drop straight into a sheet or database.

## Input

From a real run (NBA moneylines, 5 rows):

```json
{
  "leagues": ["nba"],
  "markets": ["moneyline"],
  "maxItems": 5
}
```

## What you get

| Field | Example | Meaning |
|---|---|---|
| `game` | Boston Celtics at Detroit Pistons | Matchup |
| `startTime` | 2026-12-06T00:30Z | Tip-off (UTC) |
| `homeTeamAbbr` / `awayTeamAbbr` | DET / BOS | Teams |
| `book` | DraftKings | Bookmaker |
| `market` | moneyline | Market |
| `homePrice` / `awayPrice` | 155 / -185 | American odds |
| `homeDecimal` / `awayDecimal` | 2.55 / 1.541 | Decimal odds |
| `homeImpliedProbability` | 0.3922 | With the margin |
| `homeFairProbability` / `awayFairProbability` | 0.3766 / 0.6234 | Margin removed |
| `overround` | 0.0413 | Book margin |
| `favorite` | away | Favorite |
| `venue` | Little Caesars Arena | Venue |
| `espnLink` | https://www.espn.com/nba/game/_/gameId/401909452/celtics-pistons | Game page |

## Limits

- A book appears only for games it actually prices.
- Odds move constantly — schedule the run rather than relying on one snapshot.

## Price

Pay per row, see the Apify page for the current price.

**[Run Sports Odds API on Apify →](https://apify.com/lergassy/sports-odds-api?fpr=wmeplu)**

Related: [Pinnacle Odds API](pinnacle-odds-api.md)
