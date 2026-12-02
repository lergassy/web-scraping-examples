# Export Instagram followers and following, track unfollows

> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

Goal: export the followers and following lists of a public Instagram account, mark mutual follows, and on repeated runs see who followed or unfollowed — without logging in with your own account.

Actor: **[Instagram Followers Scraper](https://apify.com/apimy/instagram-followers-scraper?fpr=wmeplu)** (`apimy/instagram-followers-scraper`)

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
