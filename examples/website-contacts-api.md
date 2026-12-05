> *Disclosure: links to Apify on this page are affiliate links. If you sign up through them, I earn a commission at no extra cost to you. I also build and sell the Actors listed here.*

# Get emails, phones and social links from a list of websites

You have a list of company websites (from a directory, a CRM export or Google Maps) and need contacts. This example reads each site's home, contact and about pages and returns one row per website: the best email, all emails with their type, phones in international format, WhatsApp and Telegram links, LinkedIn/Facebook/Instagram/X/YouTube/TikTok profiles, contact page and street address.

Actor: **[Email Scraper — Phones, Socials & Contacts from Any Website](https://apify.com/lergassy/website-contacts-api?fpr=wmeplu)** (`lergassy/website-contacts-api`)

## When it helps

- **Lead lists.** Turn 1,000 domains into a sheet with `bestEmail` and `bestPhoneFormatted` per company.
- **Enriching Google Maps or directory exports.** The website column in, contacts out.
- **Finding a company's social accounts** for outreach or ads audiences.

## Input

From a real run (four of its five websites):

```json
{
  "startUrls": [
    { "url": "https://www.basecamp.com" },
    { "url": "https://www.ycombinator.com" },
    { "url": "https://www.hubspot.com" },
    { "url": "https://www.zendesk.com" }
  ]
}
```

Plain domains work too (`"domains": ["zendesk.com"]`). `checkEmails` adds a domain-level mail check.

## What you get

| Field | Example (zendesk.com row) | Meaning |
|---|---|---|
| `companyName` | Zendesk | Company |
| `domain` | zendesk.com | Domain |
| `status` | ok | ok / no_contacts / blocked |
| `bestEmail` | ask.philippines@zendesk.com | Most useful email |
| `emailCount` | 5 | Emails found |
| `bestPhoneFormatted` | +1 888 851 9456 | Phone, international format |
| `linkedin` | https://linkedin.com/company/zendesk | LinkedIn |
| `instagram` | https://instagram.com/zendesk | Instagram |
| `x` | https://x.com/zendesk | X / Twitter |
| `youtube` | https://youtube.com/user/zendesk | YouTube |
| `tiktok` | https://tiktok.com/@zendesk | TikTok |
| `contactPageUrl` | https://www.zendesk.com/contact/ | Contact page |
| `addressStreet` / `addressCity` | 181 Fremont St. / San Francisco | Address |
| `pagesScannedCount` | 3 | Pages read |
| `durationMs` | 822 | Time for this site |

## Limits

- Only what the website publishes; no guessed addresses, no third-party databases.
- Sites that are an empty JavaScript shell can return `no_contacts`; sites behind heavy bot walls return `blocked` free of charge.
- The mail check is per domain — it cannot prove that a specific mailbox exists.

## Price

Pay per website with contacts found, see the Apify page for the current price.

**[Run Email Scraper on Apify →](https://apify.com/lergassy/website-contacts-api?fpr=wmeplu)**
