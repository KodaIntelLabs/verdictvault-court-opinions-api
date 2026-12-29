# VerdictVault — U.S. Court Opinions API

**Real U.S. federal court opinions in clean JSON.** By Koda Intelligent Labs LLC.

- Website: https://autonomous-data-fact-4wwx.bolt.host
- RapidAPI (free tier): https://rapidapi.com/lefaverdakota5/api/us-corporate-records
  (legacy slug retained for endpoint stability; data served is court opinions)

## What you get
CourtListener-sourced opinion records with case name, court, docket number, dates filed/argued, citation, precedential status, integrity score, and a source/provenance URL on every record.

Status Dec 29, 2026: **189 opinions indexed and growing** via rate-limit-respecting harvests. Honest scope: a growing curated dataset, not a complete archive of U.S. case law, not legal advice, not affiliated with CourtListener / Free Law Project. Verify critical records at the source URL.

## Quick start
Subscribe free on RapidAPI, then:

```bash
curl "https://us-corporate-records.p.rapidapi.com/getCourtOpinions?limit=5" \
  -H "X-RapidAPI-Key: YOUR_KEY" \
  -H "X-RapidAPI-Host: us-corporate-records.p.rapidapi.com"
```

Parameters: `search` (partial case name), `status`, `limit` (default 100, max 1000), `offset`, `format` (`json`|`csv`).

## Pricing (RapidAPI)
| Plan | Price | Requests/mo |
|---|---|---|
| Basic | $0 | 100 |
| Pro | $15 | 10,000 |
| Ultra | $75 | 50,000 |
| Mega | $150 | 150,000 |

## Use cases
Legal-tech prototypes, AI/RAG research corpora, compliance monitoring, newsroom tools, citation lookup.

## Roadmap / growth plan
Weekly: harvest more courts/date windows within CourtListener limits, publish dataset changelog, SEO/content posts, API-directory listings, pricing experiments based on real usage. Planned: bulk dataset export, new-opinion alerts/webhooks, full-text search. No revenue guarantees — metrics will be reported honestly as they come.

## Attribution
Data sourced from CourtListener, a project of Free Law Project. This product is not affiliated with or endorsed by them.
