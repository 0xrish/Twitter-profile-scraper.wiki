# Output Format

Data is delivered as clean, structured JSON. Export it as **JSON, CSV, Excel, XML, RSS, or an HTML table** from the Dataset tab.

## Profile output

```json
{
  "type": "profile",
  "username": "apify",
  "fullname": "Apify",
  "bio": "Web scraping and automation platform for data extraction",
  "followers": 12500,
  "following": 567,
  "tweets": 1234,
  "likes": 890,
  "avatar": "https://pbs.twimg.com/profile_images/...",
  "banner": "https://pbs.twimg.com/profile_banners/...",
  "website": "https://apify.com",
  "location": "San Francisco, CA",
  "joined": "January 2024",
  "scrape_date": "2024-10-24T12:00:00.000Z"
}
```

## Tweet output

```json
{
  "type": "tweet",
  "username": "@apify",
  "fullname": "Apify",
  "text": "Excited to announce our new scraping features!",
  "tweet_url": "https://x.com/apify/status/123456",
  "tweet_id": "123456",
  "date": "Oct 24, 2024 · 12:00 PM UTC",
  "hashtags": ["#webscraping", "#automation"],
  "mentions": ["@user1", "@user2"],
  "urls": ["https://example.com"],
  "stats": {
    "comments": 12,
    "retweets": 34,
    "quotes": 5,
    "likes": 156
  },
  "media": [
    { "type": "image", "url": "https://pbs.twimg.com/media/...", "thumbnail": "https://pbs.twimg.com/media/..." }
  ],
  "is_retweet": false,
  "is_reply": false,
  "is_quoted": false,
  "author": {
    "username": "@apify",
    "fullname": "Apify",
    "avatar": "https://pbs.twimg.com/...",
    "verified": true
  },
  "scrape_date": "2024-10-24T12:00:00.000Z"
}
```

## Field reference — profile

| Field | Type | Description |
|---|---|---|
| `type` | `string` | Always `"profile"` |
| `username` | `string` | Twitter handle |
| `fullname` | `string` | Display name |
| `bio` | `string` | Profile biography |
| `followers` | `integer` | Follower count |
| `following` | `integer` | Following count |
| `tweets` | `integer` | Total tweet count |
| `likes` | `integer` | Total likes given |
| `avatar` | `string` | Profile image URL |
| `banner` | `string` | Banner image URL |
| `website` | `string` | Profile website link |
| `location` | `string` | Profile location |
| `joined` | `string` | Account join date |
| `scrape_date` | `string` | ISO timestamp of when data was scraped |

## Field reference — tweet

| Field | Type | Description |
|---|---|---|
| `type` | `string` | `"tweet"`, `"profile_search_tweet"`, etc. |
| `username` | `string` | Tweet author handle |
| `text` | `string` | Full tweet text |
| `tweet_url` | `string` | Direct link to tweet |
| `date` | `string` | Publication date |
| `hashtags` | `string[]` | Hashtags used |
| `mentions` | `string[]` | Users mentioned |
| `stats.likes` | `integer` | Like count |
| `stats.retweets` | `integer` | Retweet count |
| `stats.comments` | `integer` | Reply count |
| `stats.quotes` | `integer` | Quote tweet count |
| `media` | `object[]` | Attached images/videos |
| `is_retweet` | `boolean` | Whether it's a retweet |
| `is_reply` | `boolean` | Whether it's a reply |

See also: [Input Parameters](Input-Parameters) · [Python Quick Start](Python-Quick-Start)