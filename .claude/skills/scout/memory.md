---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-27 | company | home, buyer pages, FAQ, customers, customer stories, changelog, quality, intelligence | curl -sL raw HTML: Webflow, server-rendered, the FAQ accordions in the raw HTML | none |
| 2026-11-27 | company | founders' profiles, press, funding, podcasts | Exa search and fetch; Firecrawl search and one scrape of the Notion careers page | the three LinkedIn company URLs, 403 to curl and not found on Exa |
| 2026-11-27 | competitors | Outset, Conveo and Glaut pages | curl -sL raw HTML, about 54 reads | trust.conveo.ai 24 characters; glaut.com/alternatives not found |
| 2026-11-27 | competitors | displayr.com home and pricing | Firecrawl scrape after a curl 403 | displayr.com 403 to curl |
| 2026-11-27 | competitors | third-party comparisons, funding, reviews | Exa search and fetch | none |
| 2026-11-27 | audience | customer stories, customers' homes, job ads on boards | curl -sL raw HTML; Exa search for job ads and company sizes | the Mondadori story not found; restworld, thepaak, epiccreative, altuminsights and licensingresearch refused or Cloudflare; 2020inc a Wix error; pipelinx redirects to another site |
| 2026-11-27 | audience deep | trade bodies, GRIT, G2, regulators, job ads | Exa search and one fetch; Firecrawl search on reddit.com gives excerpts only | Reddit threads: Firecrawl refuses the site, Exa fetch returns not available |
| 2026-11-27 | narrative | Glaut's comparison pages, papers, stories | curl -sL raw HTML, about 48 reads | two pages 403; app.glaut.com a script shell |
| 2026-11-27 | narrative | Meta Ad Library | Playwright | none |
| 2026-11-27 | narrative | LinkedIn Ad Library | Chrome, after Playwright met a Cloudflare 403 | Playwright 403 |
| 2026-11-27 | voice | home stylesheet, logo, favicon, blog | curl -sL raw HTML and CSS; Firecrawl branding as a cross-check | YouTube channel URLs 404 to Firecrawl and Exa; no press kit at /press or /brand-kit |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
