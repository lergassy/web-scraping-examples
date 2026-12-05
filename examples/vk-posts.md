> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Monitor VK community walls: posts, views, likes, reposts

Goal: scrape the wall of any public VK (ВКонтакте) community — post text, date, views, likes, reposts, comments, media — and on repeated runs get only the new posts.

Actor: **[VK Posts Scraper](https://apify.com/apimy/vk-posts-scraper?fpr=wmeplu)** (`apimy/vk-posts-scraper`)

Input:

```json
{
  "communities": ["ria"],
  "postsPerCommunity": 40,
  "monitoringMode": "new-only"
}
```

You get one row per post: text, date, views, likes, reposts, comment count, attached media; `monitoringMode: "new-only"` makes scheduled runs return only posts that appeared since the last run.

Typical uses: news monitoring, tracking a competitor's community, measuring post growth (views/likes over days) with remeasure mode.
