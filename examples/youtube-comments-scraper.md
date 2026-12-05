> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Export YouTube comments (and replies) to CSV or JSON

Download the comments of any public YouTube video — top or newest first — with like counts, reply counts, pinned and "hearted by creator" flags, and the author's channel. Feed it video URLs, a channel, a playlist or a search query.

Actor: **[YouTube Comments Scraper](https://apify.com/lergassy/youtube-comments-scraper?fpr=wmeplu)** (`lergassy/youtube-comments-scraper`)

## When it helps

- **Audience research.** What viewers ask and complain about under your competitor's videos — export, then cluster or feed to an LLM.
- **Giveaways and contests.** All comments with author channel ids, to pick a winner fairly and skip duplicates.
- **Sentiment over time.** `"sort": "newest"` plus `commentsSince` on a schedule collects only fresh comments.

## Input

From a real run (one video, top 5 comments, no replies):

```json
{
  "videoUrls": ["https://www.youtube.com/watch?v=jNQXAC9IVRw"],
  "maxCommentsPerVideo": 5,
  "includeReplies": false
}
```

Use `channelUrls`, `playlistUrls` or `searchQueries` instead of `videoUrls` to cover many videos; `keyword` and `minLikes` filter the comments.

## What you get

| Field | Example | Meaning |
|---|---|---|
| `videoTitle` | Me at the zoo | Video |
| `channelName` | jawed | Video's channel |
| `text` | We're so honored that the first ever YouTube video was filmed here! | Comment |
| `authorName` | @SanDiegoZoo | Commenter |
| `authorIsVerified` | true | Verified commenter |
| `likes` | 4800000 | Likes on the comment |
| `replyCount` | 985 | Replies |
| `isPinned` | true | Pinned by the creator |
| `isCreatorHearted` | true | Hearted by the creator |
| `publishedAt` | 2020-12-04 | Date (approximate — YouTube shows "6 years ago") |
| `commentUrl` | https://www.youtube.com/watch?v=jNQXAC9IVRw&lc=UgzuC3zzpRZkjc5Qzsd4AaABAg | Direct link |
| `isReply` / `parentCommentId` | false / – | Reply threading |
| `authorChannelUrl` | https://www.youtube.com/channel/UCC5NfQ6Mf0dq_eEwv4P_hWA | Commenter's channel |

## Limits

- Dates come from YouTube's relative labels ("3 weeks ago"), so they are approximate for older comments.
- Comments disabled on a video → a row with `status` and `errorMessage`, not an empty run.

## Price

Pay per row, see the Apify page for the current price.

**[Run YouTube Comments Scraper on Apify →](https://apify.com/lergassy/youtube-comments-scraper?fpr=wmeplu)**
