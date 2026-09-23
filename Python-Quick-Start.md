# Python Quick Start

```python
from apify_client import ApifyClient

# Initialize the ApifyClient with your Apify API token
# Replace '<YOUR_API_TOKEN>' with your token.
client = ApifyClient("<YOUR_API_TOKEN>")

# Prepare the Actor input
run_input = {
    "twitterHandles": ["figma"],
    "twitterUrls": None,
    "includeReplies": None,
    "mediaOnly": None,
    "maxItems": 20,
    "email": None,
    "searchTerms": None,
    "startDate": None,
    "endDate": None,
    "location": None,
    "minLikes": None,
    "minReplies": None,
    "minRetweets": None,
    "contentInclude": None,
    "onlyVerified": None,
    "onlyLinks": None,
    "onlyQuotes": None,
    "excludeReplies": None,
    "excludeRetweets": None,
    "excludeMedia": None,
    "excludeLinks": None,
    "nsfwContent": None,
    "useResidentialProxy": None,
    "proxyConfiguration": {
        "useApifyProxy": True,
        "apifyProxyGroups": ["RESIDENTIAL"],
    },
    "maxRetries": None,
}

# Run the Actor and wait for it to finish
run = client.actor("mikolabs/Twitter-X-Profile-Scraper").call(run_input=run_input)

# Fetch and print Actor results from the run's dataset
print(f"Check your data here: https://console.apify.com/storage/datasets/{run.default_dataset_id}")
for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item)

# Learn more: https://docs.apify.com/api/client/python/docs/quick-start
```

## Other ways to run it

- **Apify Console** — no code required, use the input form directly.
- **REST API** — call the Actor's run endpoint from any language.
- **Integrations** — Make (Integromat), Zapier, Google Sheets, Slack, and more via the Apify platform. Schedule recurring runs, set up webhooks, or access results via the REST API.

Resources:
- [Apify Documentation](https://docs.apify.com/)
- [Python SDK Documentation](https://docs.apify.com/sdk/python/)
- [Apify API Reference](https://docs.apify.com/api)
- [Integration with Make, Zapier, and other apps](https://apify.com/integrations)

See also: [Input Parameters](Input-Parameters) · [Output Format](Output-Format)