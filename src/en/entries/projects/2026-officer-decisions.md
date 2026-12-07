---
title: Publishing council officer decisions
organization: Local government
location: London, UK
start: 2026-08-01
end: 2026-12-04
---

A London local authority must publish its officers’ decisions with a complete legal written record, and wanted to reduce reliance on a legacy committee-management product. As Technical Lead and Architect — the sole engineer, working with AI coding agents — I was responsible for:

- Designing the service: approval in Microsoft 365, publication on Cloudflare Workers, D1 and R2, with 14 architecture decision records.
- Separating read and write services, restricting ingestion to the council network and keeping data in the EU.
- Rejecting incomplete legal records and keeping internal approval data out of the public copy.
- Automating quality: about 320 tests, 98–100% line coverage, contract and accessibility checks.

**Scale:** 300 decisions a year (720 headroom) · 500 requests an hour at peak · 24–97 ms p95 in local load tests · 0% errors at 500 virtual users.
**Outcome:** first production release in December 2026 after 79 pull requests in about 3.5 months; platform running cost about $69 a year.
