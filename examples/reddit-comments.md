# Export all comments of a Reddit post (no API key)

Goal: get every top-level comment and the visible replies of a Reddit post as JSON/CSV — text, author, score, depth, date. No Reddit account, no API key.

Actor: **[Reddit Comments Scraper](https://apify.com/apimy/reddit-comments-scraper)** (`apimy/reddit-comments-scraper`)

Input:

```json
{
  "postUrls": [
    "https://www.reddit.com/r/bali/comments/1o1zliv/our_fail_with_indonesian_visa_and_how_not_to_be/"
  ],
  "maxResultsPerInput": 20
}
```

You get one row per comment: comment text, author, score, depth (reply level), permalink, created date. Works with several post URLs at once; `maxResultsPerInput` caps rows per post.

Typical uses: sentiment analysis of a thread, collecting answers under an AMA, exporting feedback threads for research.
