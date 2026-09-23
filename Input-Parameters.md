# Input Parameters

Configure the scraper through the Apify Console input form or pass JSON directly via the API.

| Field | Type | Description |
|---|---|---|
| `twitterHandles` | `string[]` | Twitter usernames to scrape (with or without `@`) |
| `twitterUrls` | `string[]` | Direct profile URLs (e.g. `https://x.com/elonmusk`) |
| `includeReplies` | `boolean` | Include reply tweets in results |
| `mediaOnly` | `boolean` | Scrape only tweets with images or videos |
| `maxItems` | `integer` | Max tweets to collect (`0` = unlimited) |
| `searchTerms` | `string[]` | Keywords to search for within tweets (supports AND/OR) |
| `startDate` | `string` | Filter tweets from this date (`YYYY-MM-DD`) |
| `endDate` | `string` | Filter tweets up to this date (`YYYY-MM-DD`) |
| `minLikes` | `integer` | Minimum likes threshold |
| `minReplies` | `integer` | Minimum replies threshold |
| `minRetweets` | `integer` | Minimum retweets threshold |
| `nsfwContent` | `boolean` | Enable NSFW/sensitive media (auto-routes through US/CA residential proxy) |
| `proxyConfiguration` | `object` | Proxy settings (auto-configured for NSFW mode) |

## Example input

```json
{
  "twitterHandles": ["elonmusk", "apify"],
  "includeReplies": false,
  "mediaOnly": false,
  "maxItems": 100,
  "searchTerms": ["AI research"],
  "startDate": "2024-01-01",
  "endDate": "2024-12-31",
  "minLikes": 50
}
```

## Notes

- You can pass `twitterHandles` and `twitterUrls` together — the Actor de-duplicates targets automatically.
- Combine `includeReplies: false` with `mediaOnly: true` to pull only original media tweets, excluding thread replies.
- Always set `startDate`/`endDate` on large collections to avoid over-scraping and to keep runs fast.

See also: [Output Format](Output-Format) · [Tips for Effective Scraping](Tips-for-Effective-Scraping)