<p align="center"><a href="https://celine1515.github.io/twitter-profile-scraper/"><img src="assets/banner.jpg" alt="Twitter Profile Scraper to Export Tweets from Any X User" width="100%"></a></p>

# Twitter Profile Scraper to Export Tweets from Any X User

Export the tweets of any public X profile, with likes, reposts and views on every row.

[![Apify](https://img.shields.io/badge/Apify-Run%20scraper-246DFF?style=for-the-badge)](https://apify.com/social_developer/x-twitter-profile-timeline-scraper) [![Website](https://img.shields.io/badge/Website-Live%20guide-111827?style=for-the-badge)](https://celine1515.github.io/twitter-profile-scraper/) [![Price](https://img.shields.io/badge/Price-%240.60%20per%201K-0F9D58?style=for-the-badge)](https://apify.com/social_developer/x-twitter-profile-timeline-scraper/pricing) [![Login](https://img.shields.io/badge/Login-Not%20required-6B7280?style=for-the-badge)](https://celine1515.github.io/twitter-profile-scraper/#faq) [![MCP](https://img.shields.io/badge/MCP-Ready-7C3AED?style=for-the-badge)](https://celine1515.github.io/twitter-profile-scraper/#api)

**[Try the X Twitter Profile Timeline Scraper free on Apify](https://apify.com/social_developer/x-twitter-profile-timeline-scraper)** or **[open the interactive website](https://celine1515.github.io/twitter-profile-scraper/)**.


## Contents

* [What is the X Twitter Profile Timeline Scraper?](#what-is-the-x-twitter-profile-timeline-scraper)
* [Why use this Twitter profile scraper](#why-use-this-twitter-profile-scraper)
* [What data the Twitter profile scraper extracts](#what-data-the-twitter-profile-scraper-extracts)
* [How to export tweets from a Twitter user](#how-to-export-tweets-from-a-twitter-user)
* [Input options](#input-options)
* [Ready to use examples](#ready-to-use-examples)
* [X Twitter Profile Timeline Scraper use cases](#x-twitter-profile-timeline-scraper-use-cases)
* [Twitter profile scraper API for Python, JavaScript and cURL](#twitter-profile-scraper-api-for-python-javascript-and-curl)
* [Use the Twitter profile scraper with ChatGPT, Claude, Cursor and Codex](#use-the-twitter-profile-scraper-with-chatgpt-claude-cursor-and-codex)
* [Automation with n8n, Make, Zapier and Google Sheets](#automation-with-n8n-make-zapier-and-google-sheets)
* [Twitter profile scraper pricing](#twitter-profile-scraper-pricing)
* [Downloading tweets from a user to Excel or CSV](#downloading-tweets-from-a-user-to-excel-or-csv)
* [A cheap Twitter scraper for regular monitoring](#a-cheap-twitter-scraper-for-regular-monitoring)
* [Profiles only by design](#profiles-only-by-design)
* [Limitations](#limitations)
* [Twitter profile scraper FAQ](#twitter-profile-scraper-faq)
* [More scrapers by Celine](#more-scrapers-by-celine)
* [Related searches](#related-searches)
* [Contact](#contact)


## What is the X Twitter Profile Timeline Scraper?

> The X Twitter Profile Timeline Scraper is a Twitter profile scraper on Apify. Paste X handles or profile links and it exports their tweets with likes, reposts, replies and views. It can also collect replies, media, mentions, profile details, followers and following. No X login is needed.

Exporting tweets from a user is one of the most common reasons people look for a Twitter scraper. Journalists archive what a public figure said. Marketers study a competitor's posting habits. Researchers need a clean record of an account over a set period.

This Twitter profile scraper is built around the profile. Paste one handle or fifty, choose what to collect and set how many items you want from each. Every tweet row includes the text, the engagement numbers and the profile details of the author, so a single export is enough for most reports.

At 0.60 dollars per 1,000 results plus Apify platform usage, it is the cheapest way in the Celine collection to pull X timelines in volume.

| Quick facts | |
| --- | --- |
| Platform | X |
| Runs on | Apify cloud |
| Actor name | `social_developer/x-twitter-profile-timeline-scraper` |
| Actor ID | `ydpFqlWddxdlOjfhO` |
| Price | $0.60 per 1,000 results plus platform usage |
| Free trial | Yes, with the free Apify plan |
| X login | Not required |
| Export formats | JSON, CSV, Excel, XML, HTML |
| Integrations | API, Python, JavaScript, MCP, n8n, Make, Zapier, Google Sheets |
| Publisher | [Celine on Apify](https://apify.com/social_developer) |

## Why use this Twitter profile scraper

| Feature | What it means for you |
| --- | --- |
| **Full timeline export** | Tweets with text, likes, reposts, replies, views and dates. |
| **More than tweets** | Collect replies, media, likes, mentions, about, followers or following. |
| **Date windows** | Limit tweets to the period you are studying. |
| **Useful filters** | Filter by language, media type, reposts and minimum likes. |
| **Profile details included** | Follower counts and verification status sit on each tweet row. |
| **No login** | No X account or cookies are required. |

## What data the Twitter profile scraper extracts

Every result is one row in an Apify dataset. These are the main fields you will work with.

| Field | Description |
| --- | --- |
| `inputProfile` | The profile you entered |
| `username` | Handle |
| `name` | Display name |
| `followersCount` | Followers |
| `followingCount` | Following |
| `verified` | Verification status |
| `tweetId` | Tweet ID |
| `text` | Tweet text |
| `likeCount` | Likes |
| `retweetCount` | Reposts |
| `replyCount` | Replies |
| `viewCount` | Views |
| `createdAt` | Publish time |
| `url` | Link to the tweet |
| `bio` | Bio on people rows |
| `itemType` | tweet, user or skip |

### Sample output

This sample shows the shape of a result. The values are illustrative.

```json
{
  "itemType": "tweet",
  "inputProfile": "@example_brand",
  "username": "example_brand",
  "followersCount": 125000,
  "tweetId": "1234567890",
  "text": "We are live with our new launch",
  "likeCount": 940,
  "retweetCount": 210,
  "replyCount": 64,
  "viewCount": 45200,
  "createdAt": "2026-11-18T08:00:00Z"
}
```

## How to export tweets from a Twitter user

1. **Open the scraper.** Go to the X Twitter Profile Timeline Scraper on Apify.
2. **Paste the profiles.** Add handles or profile links, one per line.
3. **Choose what to collect.** Pick tweets or another option and set the limit per profile.
4. **Download.** Run it and export the timeline as CSV, Excel or JSON.

Open the scraper here: [https://apify.com/social_developer/x-twitter-profile-timeline-scraper](https://apify.com/social_developer/x-twitter-profile-timeline-scraper)

## Input options

| Option | Type | Description |
| --- | --- | --- |
| `paste` | Text | Handles or profile links, one per line. |
| `collect` | Choice | tweets, auto, replies, media, likes, mentions, about, followers, following or verified_followers. |
| `maxItems` | Number | Limit for each profile. Default 100. |
| `fromDate` | Date | Keep posts on or after this day. |
| `toDate` | Date | Keep posts on or before this day. |
| `sort` | Choice | latest or top. |
| `replies` | Choice | How replies are treated in the timeline. |
| `reposts` | Choice | Include, hide or keep only reposts. |
| `media` | Choice | Limit to posts with certain media or text only. |
| `language` | Choice | Keep posts in one language. |
| `minLikes` | Number | Drop posts below this many likes. |
| `verifiedOnly` | On or off | Keep verified accounts only. |

### Example input

```json
{
  "paste": "@NASA\nhttps://x.com/ISRO",
  "collect": "tweets",
  "maxItems": 100
}
```

## Ready to use examples

### Export followers

Switch collect to followers.

```json
{
  "paste": "@NASA",
  "collect": "followers",
  "maxItems": 200
}
```

### Tweets from one month

Add a date window for a monthly review.

```json
{
  "paste": "@NASA\n@esa",
  "collect": "tweets",
  "maxItems": 300,
  "fromDate": "2026-11-01",
  "toDate": "2026-11-30"
}
```

### Profile details only

The about option returns one row per profile.

```json
{
  "paste": "@NASA\n@ISRO\n@esa",
  "collect": "about"
}
```


## X Twitter Profile Timeline Scraper use cases

### Executive and brand monitoring

Follow what leaders and brands post each day.

### Competitor content review

See which tweets from rival accounts get the most views and reposts.

### Archiving public statements

Keep a dated copy of posts from public accounts.

### Audience research

Export followers or following to understand who surrounds an account.


## Twitter profile scraper API for Python, JavaScript and cURL

You can run the X Twitter Profile Timeline Scraper from your own code with the Apify API. Create a token in your Apify account settings and keep it in an environment variable called `APIFY_TOKEN`.

### Python

Install the client with `pip install apify-client`.

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("social_developer/x-twitter-profile-timeline-scraper").call(run_input={
    "paste": "@NASA\nhttps://x.com/ISRO",
    "collect": "tweets",
    "maxItems": 100
})

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item)
```

### JavaScript and Node.js

Install the client with `npm install apify-client`.

```javascript
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor("social_developer/x-twitter-profile-timeline-scraper").call({
  "paste": "@NASA\nhttps://x.com/ISRO",
  "collect": "tweets",
  "maxItems": 100
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### cURL

This request runs the scraper and returns the results in one response. It suits smaller jobs.

```bash
curl -X POST "https://api.apify.com/v2/actors/social_developer~x-twitter-profile-timeline-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"paste": "@NASA\nhttps://x.com/ISRO", "collect": "tweets", "maxItems": 100}'
```

## Use the Twitter profile scraper with ChatGPT, Claude, Cursor and Codex

The X Twitter Profile Timeline Scraper is available as a tool through the Apify MCP server. Add the address below to any client that supports remote MCP servers and sign in with your Apify account when asked.

```json
{
  "mcpServers": {
    "twitter-profile-scraper": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=social_developer/x-twitter-profile-timeline-scraper"
    }
  }
}
```

Then ask your assistant in plain language. For example:

```text
Use the Apify Actor social_developer/x-twitter-profile-timeline-scraper with this input and summarise the results in a table: {"paste": "@NASA\nhttps://x.com/ISRO", "collect": "tweets", "maxItems": 100}
```

Coding agents such as Codex, Claude Code and Cursor can also call it from a script with the Python or JavaScript examples above. The exact Actor name to give an agent is `social_developer/x-twitter-profile-timeline-scraper`.

## Automation with n8n, Make, Zapier and Google Sheets

Apify has ready integrations for n8n, Make and Zapier, so you can add this Twitter profile scraper to a workflow without writing code. A common setup is a scheduled run that appends new rows to Google Sheets and posts a short summary to Slack or email. Inside Apify you can also save tasks, set schedules and attach webhooks that fire when a run finishes.

## Twitter profile scraper pricing

It costs $0.60 per 1,000 results, plus the Apify platform usage of the run. A very small start fee also applies to each run. You can start for free with the monthly credit included in the free Apify plan, and there is no subscription for this scraper.

| Results | Cost |
| --- | --- |
| 100 | $0.06 |
| 1,000 | $0.60 |
| 10,000 | $6.00 |
| 100,000 | $60.00 |

Platform usage is added on top of these figures and depends on how long the run takes.

Prices were checked on December 27, 2026. The [pricing tab on Apify](https://apify.com/social_developer/x-twitter-profile-timeline-scraper/pricing) always shows the current rate.

## Downloading tweets from a user to Excel or CSV

Once the run finishes, open the dataset and choose Excel or CSV. Each tweet is a row. Sort by likeCount or viewCount to find the strongest posts, or group by week to see posting frequency. Because the profile details are on the same row, you can combine many accounts in one sheet.

## A cheap Twitter scraper for regular monitoring

Monitoring jobs repeat the same profiles every day, so the price per result adds up. This scraper charges 0.60 dollars per 1,000 results plus platform usage. Set fromDate to yesterday on a daily schedule and you only collect fresh tweets.

## Profiles only by design

This tool accepts profiles. Tweet links, hashtags and search phrases are skipped and listed in a separate view. If your work mixes those in, use X Scraper Studio instead.

## Limitations

* Accepts profiles only. Tweet links, hashtags and searches are skipped.
* Protected accounts cannot be read.
* Date filters apply to tweet results only.
* How far back a timeline goes depends on what X makes available.

## Twitter profile scraper FAQ

### How can I export all tweets from a Twitter user?

Paste the handle into this Twitter profile scraper, set collect to tweets and raise maxItems. Download the result as CSV or Excel.

### Is there a free Twitter profile scraper?

You can try this one free with the monthly credit on a free Apify account. After that it costs 0.60 dollars per 1,000 results plus platform usage.

### Do I need to log in to X?

No. No login or cookies are required.

### Can it scrape Twitter followers?

Yes. Set collect to followers or following.

### Can I scrape tweets from a specific date range?

Yes. Use fromDate and toDate.

### Does it work with twitter.com and x.com links?

Yes. Handles and profile links are accepted.

### Can I search hashtags with it?

No. Use X Scraper Studio for hashtags and keyword search.

### Is this an X profile scraper API?

Yes. It can be called through the Apify API as social_developer/x-twitter-profile-timeline-scraper.

### Can I schedule the Twitter profile scraper to run automatically?

Yes. Save your input as a task in Apify and add a schedule, for example every morning or once a week. Each run creates a new dataset that you can download or send on to another app.

### Which file formats can I export?

Apify datasets can be downloaded as JSON, CSV, Excel, XML, HTML or RSS. You can also send them to Google Sheets, a database or a webhook.

### Does this GitHub repository contain the scraper code?

No. This repository is the documentation and guide for the X Twitter Profile Timeline Scraper. The scraper itself is hosted and maintained on Apify, where you can run it in your browser or through the API.

### Is it legal to scrape X data?

The scraper only collects publicly available data. Public data can still include personal information, which is protected by laws such as the GDPR. Make sure you have a legitimate reason to collect it, respect the terms of X and ask a lawyer if you are unsure.


## More scrapers by Celine

| Scraper | Guide | Run |
| --- | --- | --- |
| X Scraper Studio | [Website](https://celine1515.github.io/twitter-x-scraper/) and [GitHub](https://github.com/Celine1515/twitter-x-scraper) | [Apify](https://apify.com/social_developer/x-scraper-studio) |
| Facebook Reels Play Count Scraper | [Website](https://celine1515.github.io/facebook-reels-play-count-scraper/) and [GitHub](https://github.com/Celine1515/facebook-reels-play-count-scraper) | [Apify](https://apify.com/social_developer/facebook-playcount-scraper) |
| Facebook Posts and Reels Scraper | [Website](https://celine1515.github.io/facebook-post-scraper/) and [GitHub](https://github.com/Celine1515/facebook-post-scraper) | [Apify](https://apify.com/social_developer/facebook-posts-links-scraper) |
| Facebook Profile and Page Scraper | [Website](https://celine1515.github.io/facebook-page-scraper/) and [GitHub](https://github.com/Celine1515/facebook-page-scraper) | [Apify](https://apify.com/social_developer/facebook-profile-page-scraper) |
| Instagram Reels Scraper | [Website](https://celine1515.github.io/instagram-reels-scraper/) and [GitHub](https://github.com/Celine1515/instagram-reels-scraper) | [Apify](https://apify.com/social_developer/instagram-reels-scraper) |
| Instagram Post Scraper | [Website](https://celine1515.github.io/instagram-post-scraper/) and [GitHub](https://github.com/Celine1515/instagram-post-scraper) | [Apify](https://apify.com/social_developer/instagram-post-link-scraper) |
| Instagram Follower Count Scraper | [Website](https://celine1515.github.io/instagram-follower-count-scraper/) and [GitHub](https://github.com/Celine1515/instagram-follower-count-scraper) | [Apify](https://apify.com/social_developer/instagram-follower-count-scraper) |
| Reddit Scraper | [Website](https://celine1515.github.io/reddit-scraper/) and [GitHub](https://github.com/Celine1515/reddit-scraper) | [Apify](https://apify.com/social_developer/reddit-scraper) |
| Reddit Post and Comment Scraper | [Website](https://celine1515.github.io/reddit-comment-scraper/) and [GitHub](https://github.com/Celine1515/reddit-comment-scraper) | [Apify](https://apify.com/social_developer/reddit-post-scraper) |
| Threads Profile and Posts Scraper | [Website](https://celine1515.github.io/threads-scraper/) and [GitHub](https://github.com/Celine1515/threads-scraper) | [Apify](https://apify.com/social_developer/threads-profile-scraper) |
| YouTube Video and Shorts Scraper | [Website](https://celine1515.github.io/youtube-video-scraper/) and [GitHub](https://github.com/Celine1515/youtube-video-scraper) | [Apify](https://apify.com/social_developer/youtube-video-link-scraper) |
| India Instagram Influencer Scraper | Search Indian Instagram creators | [Apify](https://apify.com/social_developer/india-instagram-influencer-scraper-modashs) |

## Related searches

People find this page when they look for twitter profile scraper, x profile scraper, twitter timeline scraper, export tweets from user, download tweets from user, scrape tweets from user, twitter followers scraper, twitter feed scraper, twitter profile scraper free, twitter profile scraper apify, x profile post scraper, export tweets to csv, cheap twitter scraper, twitter user scraper or scrape twitter profile.

## Contact

Questions, custom scrapers and partnerships are welcome at [socialdeveloperx@gmail.com](mailto:socialdeveloperx@gmail.com). For a problem with a specific run, open an issue on the [Apify page](https://apify.com/social_developer/x-twitter-profile-timeline-scraper/issues) and include the run link.

<sub>This is an independent tool built by Celine. It is not affiliated with or endorsed by X. Last updated December 27, 2026.</sub>
