> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Google News scraper: articles with the real publisher URL

Google News RSS gives you redirect links (`news.google.com/rss/articles/…`) instead of the article itself. This example searches Google News for several queries and returns each article with its title, publisher, publish time, snippet — and the resolved original article URL and domain, ready for a media-monitoring sheet or an LLM summary.

Actor: **[Google News Scraper](https://apify.com/lergassy/google-news-scraper?fpr=wmeplu)** (`lergassy/google-news-scraper`)

## When it helps

- **Brand and competitor mentions.** Schedule your brand names daily, de-duplicate by `articleUrl`.
- **Market news feeds for a niche.** Any language and country edition; topics like BUSINESS or TECHNOLOGY instead of queries.
- **Dataset for summaries or sentiment.** Real article URLs let you fetch the full text afterwards.

## Input

From a real run:

```json
{
  "queries": ["Bali", "Indonesia visa"]
}
```

Optional: `language`, `country`, `dateFrom` / `dateTo`, `topics`, articles per query.

## What you get

| Field | Example | Meaning |
|---|---|---|
| `query` | Bali | Which query found it |
| `title` | Swiss tourist jailed in Bali for insulting Hindu holiday | Headline |
| `source` | DW.com | Publisher |
| `sourceUrl` | https://www.dw.com | Publisher site |
| `publishedAt` | 2026-12-04T07:44:08.000Z | Publish time |
| `articleUrl` | https://www.dw.com/en/swiss-tourist-jailed-in-bali-for-insulting-hindu-holiday/a-78459089 | Original article |
| `articleDomain` | dw.com | Domain |
| `googleUrl` | https://news.google.com/rss/articles/CBMikwFBVV95… | Google's link |
| `articleId` | CBMikwFBVV95cUxQ… | Stable id for de-duplication |

## Limits

- Headlines and metadata only, not the full article text.
- Google News returns a limited number of articles per query; narrow with dates or split into more specific queries for depth.

## Price

Pay per row, see the Apify page for the current price.

**[Run Google News Scraper on Apify →](https://apify.com/lergassy/google-news-scraper?fpr=wmeplu)**
