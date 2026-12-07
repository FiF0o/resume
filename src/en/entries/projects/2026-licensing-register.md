---
title: Modernising a public licensing register
organization: Local government
location: London, UK
start: 2026-04-01
end: 2026-11-30
---

A London local authority must publish its premises licences and licensing applications online; its register ran on an end-of-life CMS widget, slow and without search. As Technical Lead and Solution Architect, I was responsible for:

- Designing an edge-first architecture (Next.js on Cloudflare Workers, D1, R2) where public requests never reach internal systems.
- Building a nightly ingestion job that loads only approved fields, quarantines bad rows and swaps data in atomically.
- Rebuilding search and detail pages on GOV.UK patterns, targeting WCAG 2.2 AA.
- Delivering with AI coding agents behind strict gates: about 1,180 unit and 105 browser tests, security scans in CI.

**Scale:** about 30,500 records · 122,193 rows loaded nightly · sized for 78,000 page views a day · 335 ms p95 on the deployed test environment.
**Outcome:** about 80 pull requests in 7 months; production data loads live since November 2026, public launch pending security sign-off; estimated running cost about £13 a month per environment.
