---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/01-identity/identity.md]]

- [ ] Is Glaut, Inc. in Texas the legal entity, with the team working from Milan?
- [ ] Is the team about 12 people, as the LinkedIn record read on 2026-11-27 says?
- [ ] Is 1M ARR, as a co-founder's profile states, still the right revenue figure?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Does Matteo Cera lead alone since Giovanni del Gallo and Niccolò Valerio left in 2026?
- [ ] Is Phil Sergenti, a founder until 2024-04 by his profile, part of the founding story?

### [[01-foundations/03-offer/packaging.md]]

- [ ] Is the platform sold per project after a one-time onboarding module, as the DIY page says?
- [ ] Is the surveys add-on in Decipher or Medallia priced apart from the full platform?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is an agency project priced on completed interviews, as the €5,000 scaleup study is?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Are independent agencies of 5 to 100 people the buyers you win first?
- [ ] Are Ipsos and Kantar customers, or security references only, as the customers page reads?
- [ ] Is BVA Doxa, now Ipsos Doxa, still a customer?

### [[01-foundations/02-audience/02-segments/03-scaleups-deciding-without-a-researcher.md]]

- [ ] Has a scaleup bought the €5,000 study, though no scaleup is named on the site?

### [[01-foundations/02-audience/01-icp/exclusion-rules.md]]

- [ ] In pharma studies, does Glaut report adverse events respondents mention within one business day?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [ ] Is a Decipher, Medallia or Qualtrics stack with a named panel your best sign of a fit?

### [[02-wiki/01-product-marketing/01-context/02-personas/research-manager/profile.md]]

- [ ] Research manager is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/agency-owner/profile.md]]

- [ ] Agency owner is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/insights-manager/profile.md]]

- [ ] Insights manager is our reading of who buys: is it right, and what would you change?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Can "5x deeper, 20x faster" be shown with the baseline and the sample behind it?
- [ ] Is the home's 86% completion an average over all studies, rather than Facile.it's TV test?
- [ ] What do the home's "98 hours saved" count: per study, per researcher or per year?

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Are Outset, Conveo and Displayr the competitors you meet, with no other to research by name?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
