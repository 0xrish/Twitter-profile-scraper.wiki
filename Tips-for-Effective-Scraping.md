# Tips for Effective Scraping

- **Start small** — set `maxItems` to 20–50 on your first run to test the configuration before scaling up.
- **Use engagement filters** — filter by `minLikes` or `minRetweets` to focus on high-quality, viral content.
- **Combine include and exclude filters** — use both to precisely target the content you want (e.g. include media, exclude replies).
- **Set date ranges** — always specify `startDate` and `endDate` for large data collection to avoid over-scraping.
- **Enable residential proxy** — for the most reliable results, especially at scale.
- **Let it run in parallel** — the Actor processes multiple handles in parallel for faster results automatically.
- **Trust the retry logic** — failed requests are automatically retried with exponential backoff, so transient errors resolve themselves.

See also: [Input Parameters](Input-Parameters) · [Getting Started](Getting-Started)