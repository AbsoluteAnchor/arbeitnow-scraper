[Arbeitnow Scraper](https://apify.com/muscular_quadruplet/arbeitnow-scraper?fpr=data)

# Arbeitnow Job Scraper

Fast and reliable scraper for **Arbeitnow** job board. Uses the official JSON API - no browser needed = cheap & fast.

## Features

- **Lightning fast** - API-based, no browser overhead
- **Remote filter** - Get only remote jobs with one click
- **Pagination support** - Automatically handles multiple pages
- **Search by keywords** - Filter jobs by any keyword
- **EU/German focus** - Great for European job market research
- **Cost effective** - Minimal compute usage

## Output Example

```
{
  "title": "Senior Software Engineer",
  "company": "TechStartup GmbH",
  "location": "Berlin",
  "remote": true,
  "url": "https://www.arbeitnow.com/jobs/...",
  "jobId": "senior-software-engineer-berlin-123456",
  "posted": 1705312800,
  "tags": ["Remote", "IT", "Engineering"],
  "searchKeyword": "developer",
  "scrapedAt": "2026-01-16T12:00:00.000Z"
}
```

## Input Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `keywords` | array | Keywords to search for (e.g., "developer", "marketing"). Leave empty for all jobs. |
| `maxItems` | number | Maximum jobs to collect (default: 100, max: 1000) |
| `includeDescription` | boolean | Include full job description (increases output size) |
| `remoteOnly` | boolean | Only include remote jobs |

## Use Cases

- **EU Job Market Research** - Analyze German/European job trends
- **Remote Job Aggregation** - Build remote job boards
- **Recruitment Automation** - Feed jobs into your ATS
- **Market Intelligence** - Track hiring patterns in EU
- **Career Portals** - Power your job search platform

## Integrations

Export data to:

- JSON, CSV, Excel, XML
- Google Sheets
- Webhooks
- Make (Integromat)
- Zapier

## Cost

This actor uses **minimal compute** because it relies on Arbeitnow's JSON API instead of browser automation. Typical run costs less than $0.01 for 100 jobs.

## Why Arbeitnow?

Arbeitnow is a popular job board in Germany and Europe with:

- Strong tech job listings
- Many remote opportunities
- Quality company profiles
- Free API access

## Support

Having issues? [Open an issue](https://github.com/flowbot-company/apify-actors/issues) or contact us.

---

Built with care by [flowbot.company](https://flowbot.company)

## Usage with AI (MCP)

Connect to [mcp.apify.com](https://mcp.apify.com) and use natural language:

- "Scrape data using Arbeitnow Scraper"
- "Get results from Arbeitnow Scraper"
- "Run Arbeitnow Scraper with default settings"