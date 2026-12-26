# PrizeTrail API

PrizeTrail (https://getprizetrail.com) is an independent, hand-checked index of sweepstakes, giveaways, and free samples from Taiwan and worldwide. Every listing states the prize, organizer, eligible countries, entry deadline, and last-verified date, and links to the organizer's official entry page. Select your country and listings you cannot enter are hidden.

As of 2026-12-23: 168 active listings, 112 enterable from Taiwan, verified daily. Offers requiring shipping fees, payment cards, or ID numbers are excluded as an anti-scam policy.

## Free JSON API

No API key required. Rate limit: 60 requests/minute per IP. CORS open.

- List sweepstakes: `GET https://getprizetrail.com/api/v1/sweepstakes?country=TW`
- Filters: `category`, `ending_within_days`, `q`, `include_expired`, `limit`, `offset`
- Single listing: `GET https://getprizetrail.com/api/v1/sweepstakes/<slug>`
- Full docs: https://getprizetrail.com/api-docs
- Public data page (counts by country and category): https://getprizetrail.com/data

Example:

```bash
curl "https://getprizetrail.com/api/v1/sweepstakes?country=TW&ending_within_days=7"
```

## About

- Website: https://getprizetrail.com
- Languages: English, Traditional Chinese, Japanese, Vietnamese, Indonesian, Thai
- Product Hunt: https://www.producthunt.com/products/prizetrail

PrizeTrail is not the organizer of any listed sweepstakes and does not enter on users' behalf. Eligibility and deadlines follow each organizer's official rules.

## Build your own verified listing site
PrizeTrail was built and is operated with AI agents. The generalized workflow — draft-review collection, country eligibility filtering, public agent API, GEO checklists — plus a runnable Cloudflare Worker + D1 code skeleton is available as the [AI Agent Verified Listing Site Kit](https://payhip.com/b/UI79v) (US$24, English + Traditional Chinese).
