# Export Instagram followers and following, track unfollows

Goal: export the followers and following lists of a public Instagram account, mark mutual follows, and on repeated runs see who followed or unfollowed — without logging in with your own account.

Actor: **[Instagram Followers Scraper](https://apify.com/apimy/instagram-followers-scraper)** (`apimy/instagram-followers-scraper`)

Input:

```json
{
  "usernames": ["hubspot"],
  "listType": "followers",
  "maxItemsPerAccount": 200,
  "reportUnfollows": true,
  "markMutuals": true
}
```

You get one row per account: username, full name, verified flag, private flag, follower counts (with optional profile details), plus `isMutual` and new/unfollowed markers on scheduled re-runs.

Typical uses: audience overlap between brands, lead lists from a competitor's followers, monitoring unfollows after a campaign.
