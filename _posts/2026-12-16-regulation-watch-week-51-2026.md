---
published: true
layout: post
title: 'Regulation Watch: Week 51, 2026'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/regulation-watch.png
date: 2026-12-16 22:50:00 +0000
author: Kin Lane
tags:
  - Regulation
  - Regulation Watch
  - Artificial Intelligence
  - Kin Score
---

Each week I read what the AI, API and data bills I am watching ask of the APIs we depend on, and then I check whether those APIs are ready. This week covers December 10 to December 16, across 140 bills in the US Congress, US states, the UK, Canada and the EU. Bills are previews until they are law: nothing here moves a Kin Score until it is enacted, but it tells you what is coming.

## What moved

Nothing we track changed stage this week.

## New on the watch (140)

- [CREATE AI Act of 2026](https://www.congress.gov/bill/119th-congress/house-bill/2385) — Received in the Senate and Read twice and referred to the Committee on Commerce, Science, and Transportation. (2026-12-16)
- [LIFT AI Act](https://www.congress.gov/bill/119th-congress/house-bill/5584) — Received in the Senate and Read twice and referred to the Committee on Commerce, Science, and Transportation. (2026-12-16)
- [Connected Vehicle Security Act of 2026](https://www.congress.gov/bill/119th-congress/house-bill/8730) — Read the second time. Placed on Senate Legislative Calendar under General Orders. Calendar No. 773. (2026-12-16)
- [CREATE AI Act](https://www.congress.gov/bill/119th-congress/senate-bill/4441) — Read twice and referred to the Committee on Commerce, Science, and Transportation. (2026-12-16)
- [Stop Medical Deepfakes Act](https://www.congress.gov/bill/119th-congress/house-bill/11337) — Referred to the House Committee on Energy and Commerce. (2026-12-16)
- [MEASURES Act](https://www.congress.gov/bill/119th-congress/house-bill/11452) — Referred to the House Committee on Transportation and Infrastructure. (2026-12-16)
- [To establish independent oversight of artificial intelligence, duties for developers and deployers, protections for individuals affected by ](https://www.congress.gov/bill/119th-congress/house-bill/11453) — Referred to the Committee on Energy and Commerce, and in addition to the Committees on Oversight and Government Reform, and Science, Space, and Technology, for a period to be subsequently determined by the Speaker, in each case for consideration of such provisions as fall within the jurisdiction of the committee concerned. (2026-12-16)
- [CLAIM Act](https://www.congress.gov/bill/119th-congress/house-bill/11312) — Referred to the House Committee on the Judiciary. (2026-12-16)
- [ASSIST Act of 2026](https://www.congress.gov/bill/119th-congress/house-bill/11305) — Referred to the House Permanent Select Committee on Intelligence. (2026-12-16)
- [Examining Educational Redlining in Lending Act](https://www.congress.gov/bill/119th-congress/house-bill/11376) — Referred to the House Committee on Financial Services. (2026-12-16)
- [Small Business Artificial Intelligence Advancement Act](https://www.congress.gov/bill/119th-congress/house-bill/3679) — Received in the Senate and Read twice and referred to the Committee on Commerce, Science, and Transportation. (2026-12-15)
- [Flood Risk Information and Transparency Act](https://www.congress.gov/bill/119th-congress/house-bill/11330) — Referred to the House Committee on Financial Services. (2026-12-15)
- [BRIDGE AI Act](https://www.congress.gov/bill/119th-congress/house-bill/11055) — Referred to the House Committee on Homeland Security. (2026-12-15)
- [Contracting Integrity Act](https://www.congress.gov/bill/119th-congress/house-bill/11413) — Referred to the House Committee on Oversight and Government Reform. (2026-12-15)
- [To advance artificial intelligence safety and mitigate catastrophic risk through development of common standards for artificial intelligence](https://www.congress.gov/bill/119th-congress/house-bill/11406) — Referred to the Committee on Foreign Affairs, and in addition to the Committee on Science, Space, and Technology, for a period to be subsequently determined by the Speaker, in each case for consideration of such provisions as fall within the jurisdiction of the committee concerned. (2026-12-15)
- …and 125 more in the daily digests

*1 of 7 daily digests on file for this week.*

## Catalogued and still moving

In the regulations catalog and tracked daily by bill id. Introduced bills are preview only, never scored.

- **[EU Digital Omnibus](https://digital-strategy.ec.europa.eu/en/policies/digital-omnibus)** — European Union, *partially-in-force* (as of 2026-12-16)
- **[Protecting Privacy and Consumer Data Act (Bill C-36)](https://www.canada.ca/en/innovation-science-economic-development.html)** — Canada, *introduced* (as of 2026-12-16)
- **[Safe Social Media Act (Bill C-34)](https://www.canada.ca/en/canadian-heritage/services/safe-social-media-act.html)** — Canada, *committee* (as of 2026-12-16)
- **[TRACE Act (H.R. 11301)](https://www.congress.gov/bill/119th-congress/house-bill/11301)** — United States (federal), *introduced* (as of 2026-12-16)
- **[UK Cyber Security and Resilience Bill](https://www.gov.uk/government/collections/cyber-security-and-resilience-bill)** — United Kingdom, *passed* (as of 2026-12-16)

## What the bills ask for

From the full text of 103 of 140 bills, the duties placed on providers, ranked by how many jurisdictions ask:

| Obligation | Stage of inference | Jurisdictions | Bills |
|---|---|---|---|
| Protect minors, verify age | input | 8 | 13 |
| Impact or risk assessment | operation | 6 | 12 |
| Disclose that the user is dealing with AI | output | 5 | 15 |
| Purpose limitation and protection of collected data | input | 5 | 11 |
| Evaluate, test, red-team the model | operation | 5 | 6 |
| Interoperable, machine-readable access | access | 4 | 9 |
| Appeal, human review, or correct the data | decision | 4 | 8 |
| Detect and escalate self-harm or crisis | output | 4 | 4 |
| Biometric data, likeness, impersonation | input | 4 | 4 |
| Label or watermark synthetic content | output | 3 | 5 |

## How ready the APIs are

Of 13,178 providers on apis.io that expose inference:

- publish an AI-transparency notice: **23**
- publish age assurance: **3**
- publish a training-data summary: **2**
- publish a route to appeal or correct: **47**
- publish a privacy policy: 9,973 (75.7%)

These are what our catalog has found, so they are floors. A hand check of 30 well-known AI providers on 16 December found more on their own pages: 23 publish a data-request route, 6 an AI-transparency commitment (C2PA, SynthID or a disclosure), 3 a training-data summary, and 1 a real age-assurance mechanism. The gap is partly ours: we are teaching the harvest to look on safety pages, help centers and model cards.

In their API contracts, of 3,579 inference providers with an OpenAPI: 8 mention C2PA content credentials, 37 flag AI-generated output, 20 carry a disclosure field; 846 name the model in the response.

---

*Regulation Watch is generated each Monday from Congress.gov, Open States, the UK Parliament Bills API, LEGISinfo and EUR-Lex, joined to the [apis.io catalog](https://apis.io/regulations/). Want to run the same watch yourself? The [AI legislation watch skill](https://apievangelist.com/2026/12/16/tuning-into-ai-regulation-with-an-agent-skill/) walks you through it.*
