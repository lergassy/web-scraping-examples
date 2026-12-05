> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Scrape Threads posts and profiles without logging in

Export a public Threads account's posts with likes, replies, reposts, quotes, shares and view counts — plus the profile itself (followers, bio, links, verified badge). No Threads or Instagram login, no cookies: the run reads only what a logged-out visitor can see, so your own account is never involved.

Actor: **[Threads Scraper](https://apify.com/lergassy/threads-scraper?fpr=wmeplu)** (`lergassy/threads-scraper`)

## When it helps

- **Competitor and brand monitoring.** Track what a competitor posts on Threads and which posts get traction (`viewCount`, `likeCount`, `repostCount`).
- **Influencer vetting.** Followers next to real engagement per post, with the profile's topic tags.
- **Research and archiving.** Keyword search (`"mode": "search"`), whole conversations (`"mode": "thread"`) and replies are separate modes of the same actor.

## Input

From a real run (two accounts, posts plus the profile row):

```json
{
  "usernames": ["zuck", "natgeo"],
  "includeProfile": true
}
```

## What you get

A post row (values from that run):

| Field | Example | Meaning |
|---|---|---|
| `url` | https://www.threads.net/@zuck/post/DgfgliqGxvH | Post link |
| `text` | Big Muse guy 😂 | Post text |
| `createdAt` | 2026-12-03T16:00:31.000Z | Posted at |
| `likeCount` | 2121 | Likes |
| `replyCount` | 238 | Replies |
| `repostCount` / `quoteCount` | 60 / 28 | Reposts and quotes |
| `shareCount` | 51 | Shares |
| `viewCount` | 56262 | Views |
| `mediaType` | image | text / image / video / carousel |
| `topicTag` | Muse | Topic tag of the post |
| `isPaidPartnership` | false | Marked as paid partnership |
| `authorFollowers` | 5791828 | Author's followers at scrape time |

And the profile row: `username: zuck`, `fullName: Mark Zuckerberg`, `biography: Mostly superintelligence and MMA takes`, `followerCount: 5791828`, `isVerified: true`, `profileTags: ["aithreads","UFCThreads"]`.

## Limits

- Private accounts return a free error row, not data.
- Followers / following lists are not public on Threads and are not offered.
- Search depth is what Threads serves a visitor: one page per query and result type, expanded with related queries.

## Price

Pay per row, see the Apify page for the current price.

**[Run Threads Scraper on Apify →](https://apify.com/lergassy/threads-scraper?fpr=wmeplu)**
