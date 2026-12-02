# Scrape Facebook Page posts: reactions, comments, video views

> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

Goal: pull the latest posts of any public Facebook Page or profile with all 7 reaction types, comment and share counts, video views, photos — filtered by date or keywords. No login.

Actor: **[Facebook Posts Scraper](https://apify.com/apimy/facebook-posts-scraper?fpr=wmeplu)** (`apimy/facebook-posts-scraper`)

Input:

```json
{
  "startUrls": [
    { "url": "https://www.facebook.com/humansofnewyork" },
    { "url": "https://www.facebook.com/NASA" }
  ],
  "maxPostsPerPage": 20,
  "sortBy": "newest"
}
```

You get one row per post: text, date, reactions split by type (like/love/haha/wow/sad/angry/care), comments, shares, video plays and views, photo URLs; optionally top comments and video transcripts.

Typical uses: competitor content analysis, engagement benchmarks, archiving a page, feeding a social listening dashboard.
