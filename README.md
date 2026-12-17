# EU Jobs, ATS Career Sites & TED Tenders — MCP server

[![eurojobdata/career-site-jobs](https://apify.com/actor-badge?actor=eurojobdata/career-site-jobs)](https://apify.com/eurojobdata/career-site-jobs) [![eurojobdata/greenhouse-ashby-lever-jobs](https://apify.com/actor-badge?actor=eurojobdata/greenhouse-ashby-lever-jobs)](https://apify.com/eurojobdata/greenhouse-ashby-lever-jobs) [![eurojobdata/eu-tender-calendar](https://apify.com/actor-badge?actor=eurojobdata/eu-tender-calendar)](https://apify.com/eurojobdata/eu-tender-calendar) [![eurojobdata/website-tech-seo-ai-audit](https://apify.com/actor-badge?actor=eurojobdata/website-tech-seo-ai-audit)](https://apify.com/eurojobdata/website-tech-seo-ai-audit) [![eurojobdata/app-store-intelligence](https://apify.com/actor-badge?actor=eurojobdata/app-store-intelligence)](https://apify.com/eurojobdata/app-store-intelligence)

One MCP endpoint that gives an AI agent five data tools, served by the official [Apify MCP server](https://mcp.apify.com):

| Tool | What it returns |
|---|---|
| [`eurojobdata/career-site-jobs`](https://apify.com/eurojobdata/career-site-jobs) | Job postings from employer career sites on 15 ATS platforms (Personio, softgarden, d.vinci, Recruitee, JOIN, Teamtailor, Greenhouse, Ashby, Lever, SmartRecruiters and more), filtered by keyword, country and ATS. Refreshed daily. |
| [`eurojobdata/greenhouse-ashby-lever-jobs`](https://apify.com/eurojobdata/greenhouse-ashby-lever-jobs) | Tech and startup jobs from Greenhouse, Ashby and Lever boards. |
| [`eurojobdata/eu-tender-calendar`](https://apify.com/eurojobdata/eu-tender-calendar) | EU public tenders from TED by sector and country, with deadlines as an `.ics` calendar. |
| [`eurojobdata/website-tech-seo-ai-audit`](https://apify.com/eurojobdata/website-tech-seo-ai-audit) | Tech stack (CMS, analytics, ATS, mail provider), SEO basics and `llms.txt` check for a list of domains. |
| [`eurojobdata/app-store-intelligence`](https://apify.com/eurojobdata/app-store-intelligence) | Apple App Store search, app details, top charts and reviews (filter by star rating). |

## Connect

Endpoint (streamable HTTP):

```
https://mcp.apify.com/?tools=eurojobdata/career-site-jobs,eurojobdata/greenhouse-ashby-lever-jobs,eurojobdata/eu-tender-calendar,eurojobdata/website-tech-seo-ai-audit,eurojobdata/app-store-intelligence
```

Clients with MCP OAuth support can sign in with an Apify account. Otherwise send your Apify API token as `Authorization: Bearer <token>`.

Claude Code:

```bash
claude mcp add --transport http eu-jobs-tenders "https://mcp.apify.com/?tools=eurojobdata/career-site-jobs,eurojobdata/greenhouse-ashby-lever-jobs,eurojobdata/eu-tender-calendar,eurojobdata/website-tech-seo-ai-audit,eurojobdata/app-store-intelligence"
```

Cursor / other JSON configs:

```json
{
  "mcpServers": {
    "eu-jobs-tenders": {
      "url": "https://mcp.apify.com/?tools=eurojobdata/career-site-jobs,eurojobdata/greenhouse-ashby-lever-jobs,eurojobdata/eu-tender-calendar,eurojobdata/website-tech-seo-ai-audit,eurojobdata/app-store-intelligence",
      "headers": { "Authorization": "Bearer <APIFY_TOKEN>" }
    }
  }
}
```

## Pricing

Each tool is pay-per-result on Apify and bills to your own Apify account; current prices are on each tool's Store page. New Apify accounts get a monthly free usage credit.

## Registry

Also listed on [Glama](https://glama.ai/mcp/connectors/io.github.currymatician/eu-jobs-tenders). Related: [EU ATS company directory](https://github.com/currymatician/eu-ats-company-directory), a free CSV of 10,000+ employers and the ATS behind their career site.

Published to the [official MCP Registry](https://registry.modelcontextprotocol.io) as `io.github.currymatician/eu-jobs-tenders` by the workflow in `.github/workflows/publish-mcp.yml` (GitHub OIDC, no stored secrets).
