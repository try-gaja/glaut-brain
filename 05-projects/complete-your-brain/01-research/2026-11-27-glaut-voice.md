---
status: emergent
scope: company
description: "Glaut voice evidence from 45 public sources"
last-reviewed: 2026-11-27
tags: [research, onboarding]
related: []
---

# Glaut, voice from public sources

Fetched 2026-11-27, 45 sources. English only. Site pages read as raw HTML with curl (Webflow, server rendered). Colours and typefaces counted from the compiled stylesheet, the scraper's branding output kept as a cross-check. The company's ads were not read in this run (the narrative file was not opened for it). Follower counts below are audience sizes as shown by the source on the date of the read, not performance claims.

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

### Logo
- Logo file used in the header: a lowercase wordmark "glaut" in dark purple with a pink asterisk after the t, PNG 1034 x 536, RGBA, on a transparent ground, alt text "Glaut logo" · observed (the file was downloaded and viewed) · https://cdn.prod.website-files.com/65bd57f97ae819ec48160896/65c3acbd69afb1d16a4f45a5_glaut-def-logo.png · curl, 2026-11-27. Smaller renditions of the same file at 500 and 800 px wide (`-p-500.png`, `-p-800.png`) are in the same folder.
- Favicon, 32 x 32 PNG: https://cdn.prod.website-files.com/65bd57f97ae819ec48160896/65bfcfd79520b0454effb25d_favicon.png; touch icon: https://cdn.prod.website-files.com/65bd57f97ae819ec48160896/65bfd053a5cd74322644b984_webclip.png · observed · https://www.glaut.com/ (head)
- No SVG of the Glaut mark in the HTML. The only `.svg` files named logo are a third party's (`elma_logo.svg`, a client) and an award badge (`Breaktrhough Logo (3).svg`, the ESOMAR award) · observed · https://www.glaut.com/
- The wordmark's two colours were read by eye from the file, not measured pixel by pixel: a very dark violet and a bright pink. The stylesheet carries `#190041` (59 uses) and `#ff6392` as the closest values · observed · https://www.glaut.com/ and the stylesheet below.
- Press kit or brand page: none. `/press`, `/brand-kit` and `/about` return 404 · observed · https://www.glaut.com/press, /brand-kit, /about. The sitemap lists no brand or press route · observed · https://glaut.com/sitemap.xml

### Colours
Stylesheet: https://cdn.prod.website-files.com/65bd57f97ae819ec48160896/css/glaut.webflow.shared.715874a39.css (554,740 characters), every hex counted by frequency, and the CSS custom properties read, 2026-11-27, curl · observed.

| Hex | Literal count | Defined as | Used through the variable | Role read from the file |
|---|---|---|---|---|
| `#16013e` | 14 | `--blue` | 290 | dark violet, the most used colour of the site (headings, dark sections, secondary button text) |
| `#190041` | 59 | none | none | dark violet, the most repeated literal; `#180041` appears 18 times beside it, `#16013e` 14 |
| `#ff6392` | 13 | `--pink`, `--secondary-blue`, `--gradient` | 49 and 73 | brand pink, primary button background, links |
| `#f289e4` | 29 | `--border-pink` | 4 | lighter magenta pink, borders and accents |
| `#fbd8e5` | 12 | `--soft-pink-grade` | none counted | soft pink tint |
| `#0015da` | 17 | `--dark-blue` | 3 | saturated blue, minor |
| `#0050bd` | 10 | none | none | blue, minor |
| `#5990ff` | none | `--main-pink` (the name says pink, the value is a blue) | 9 | blue |
| `#050719` | 27 | none | none | near-black |
| `#fff` | 227 | `--waves-library--white` | | background |
| `#000` | 78 | | | black, utilities |
| `#f7f7f7` | | `--greyoff`, `--beige` | | off-white background |
| `#fafafa`, `#e4e4e7`, `#e4ebf3` | 33, 56, 26 | | | neutral greys |

- Cross-check, the scraper's branding format on the home page: primary `#FF6392`, secondary `#16013E`, accent `#FF6392`, background `#FFFFFF`, text `#16013E`, link `#FF6392`, button primary `#FF6392` with white text and radius 30px, button secondary `#F8F8F8` with `#16013E` text and radius 30px, base unit 4, border radius 16px, colour scheme light, confidence 0.78 on colours · observed · https://www.glaut.com/ · Firecrawl scrape, branding format. It agrees with the stylesheet on the two main colours and shows none the file lacks; the heading size it returned for h1 (12px) is the first h1 of the navigation, not the hero.
- Design system: the property names `--flowui-component-library--*`, `--untitled-ui--*`, `--waves-library--*` and `--colors--muted-foreground` show Webflow component libraries (Flowui, Untitled UI, Waves) imported into the stylesheet; the brand colours live in the site's own variables (`--blue`, `--pink`, `--secondary-blue`) and are used through them · observed · the stylesheet above. The names are misleading: `--main-pink` holds a blue and `--secondary-blue` holds the pink.

### Typefaces
- The Webflow font loader on the home page: `WebFont.load({ google: { families: ["Montserrat:100,100italic,200,200italic,300,300italic,400,400italic,500,500italic,600,600italic,700,700italic,800,800italic,900,900italic","Playfair Display:300,400,500,600,700","Poppins:300,400,500,600,700"] } })` · observed · https://www.glaut.com/ (head, raw HTML)
- Used in the stylesheet: `font-family: Poppins, sans-serif` 205 times, `var(--main-font)` 111 times with `--main-font: Poppins, sans-serif`, Montserrat 12 times, Playfair Display 2 times, a system stack 10 times, Arial 2 times · observed · the stylesheet. Poppins is the brand typeface; Montserrat and Playfair Display are loaded and almost unused. Scraper cross-check: heading and body Poppins · observed · https://www.glaut.com/ (Firecrawl branding).
- The logo's letterforms are a geometric grotesque with a double-storey `a` and a single-storey `g`, not Poppins; no typeface of the logo is named anywhere · observed (the file was viewed).

### Do and do not, Voice principles, Checklist before publishing
- No published voice rules, brand guide or style guide: no page, no section, no footer line states how Glaut should sound. Not found (see below).
- Self-description that works as a principle, stated by the CEO about the research program: "As researchers, you don't need hype. You need evidence." · said · https://www.glaut.com/research. "The ambition is not to hype AI, but to rebuild how we ask questions" · said · https://www.research-live.com/article/opinion/aimoderated-interviews-explained-how-conversational-research-delivers-highqualitative-data-at-scale/id/5140923 (2025-07-14, quoted in the company file).
- Research program values, 4 headed lines, each with a short second line: "01. Evidence over Assumptions / We test before we tell."; "02. Experimentation as Method / We design studies to learn, not to confirm."; "03. Inclusion by design / Research should reach everyone."; "04. Collaboration as Validation / We believe rigorous research is collective work." · said · https://www.glaut.com/research
- What the copy avoids and does: it names the method by its acronym ("AIMI") and defines it once in plain words; it states limits openly, "Human presence still produced a stronger connection in the controlled comparison." and "Not automatically." (blog, below) · said · https://glaut.com/post/ai-interviewer-rapport-emotional-connection

Not found: a brand guide, a logo usage rule, a list of words to avoid, a boilerplate, a press kit.

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md

**Main tagline**
- Home hero: "Where modern researchers do their boldest work" · said · https://www.glaut.com/
- Home title and Open Graph title: "Glaut | The research operating system for researchers" · said · https://www.glaut.com/ (meta, og:title)
- Description line, meta and Open Graph: "Collect data with AI-moderated interviews and move from analysis (coding, crosstabs) to report in days. Trusted by IPSOS, Kantar, and top agencies." · said · https://www.glaut.com/
- Footer line (already in the company file): "The AI-native research platform for modern researchers. Deliver insights 5x deeper, 20x faster with AI-moderated voice interviews and agentic analysis, in 50+ languages." · said · https://www.glaut.com/

**Public phrase**
- LinkedIn company record, the About: "Glaut, an AI-powered customer research software for large-scale research projects... Glaut is the agentic layer for customer research: data collection -> analysis -> reporting -> intelligence." · said · https://www.linkedin.com/company/glaut-market-research (search-index copy, read 2026-11-27)
- LinkedIn company record, the category line: "Glaut is a research operating system that provides AI-moderated interviews and surveys, as well as data protection and fraud prevention solutions for agencies, research firms, and scaleups." · said · same URL
- CEO headline, the line he signs with: "CEO at Glaut: AI for market research agencies | YC W17 | McKinsey" · said · https://linkedin.com/in/matteocera
- The same record gives three contact lines at the end of the About (a demo link and a general inbox); a general business inbox only, noted as the company's own CTA · said · same URL

**Website headlines**, each H1 and the line under it as published, 2026-11-27, curl · said:

| Page | Headline | Line under it or next heading |
|---|---|---|
| https://www.glaut.com/ | "Where modern researchers do their boldest work" | "The agentic operating system for the research workflow"; "The AI-native market research platform for fast, in-depth insights"; "Meet the next-gen evolution of research"; "AI-powered research, with the control researchers need" |
| https://www.glaut.com/market-research-agencies | "Delegate the grind. Become the advisor your clients can't replace" | "Glaut gives you time back to focus on your clients, move faster, and sell more projects"; "The complete platform for AI-powered research"; "Purpose-built for researchers"; "Built to integrate, not disrupt"; "Quality control by design" |
| https://www.glaut.com/in-house-research-teams | "One expert researcher, the capacity of a full team" | "A complete workflow for researchers who already know what good looks like"; "You own the methodology, Glaut handles the operational drag"; closing "Unlock insights faster. Test smarter." |
| https://www.glaut.com/scaleup | "Fast customer research for hyper-growth teams" | "Customer research has always been too slow and too expensive"; "Glaut captures real customer insights in 5 days, at a fraction of the cost of a research agency"; "Brief Monday → Decide Friday"; "Ask Glaut anything" |
| https://www.glaut.com/intelligence | "Delegate the Grunt Work. Own the Judgment." | "Analysis is where research time disappears."; "Turn weeks of analysis and reporting in days, on a single platform"; "An analysis system built around how researchers actually work."; "The agents work for you"; "You approve and craft."; "Bring your own data" |
| https://www.glaut.com/ai-moderated-interviews | "Run surveys and AI-moderated interviews in one platform" | "Built for complex fieldwork"; "How data collection works in Glaut"; "Three layers of protection, fully under your control"; "Two ways to collect data with Glaut" |
| https://www.glaut.com/quality | "Bad data doesn't wait until fieldwork ends. Neither do we." | "Everything you need to trust your data"; "A full suite of quality controls"; "Research agencies trust Glaut to protect every study" |
| https://www.glaut.com/report | "Craft the final story where the data lives" | "Automate the grind, own the final output"; "Your assistant, inside your report" |
| https://www.glaut.com/integrations | "Your research stack, supercharged" | "Built to integrate smoothly with any survey software"; "Glaut integrations work at any research stage" |
| https://www.glaut.com/customers/customers | "How top research teams scale depth with Glaut" | "Want to capture authentic feedback and turn it into strategic action?"; "Glaut is secure by design" |
| https://www.glaut.com/research | "Research on Research" | "As researchers, you don't need hype. You need evidence." |
| every page, closing block | "Where deeper data become auditable insights" | "From raw data to the final report. With findings you can defend in any boardroom." (variant on Intelligence, Report, Integrations) |

- Recurring phrases across pages, all said · https://www.glaut.com/ and the pages above: "Delegate the grind / Delegate the grunt work. Own the judgment."; "Every insight is compliant and defensible" (the home, Intelligence, AIMI and Integrations pages carry the identical H1); "Trusted by leading teams across the globe" (home, agencies, in-house, AIMI, Report, Integrations, Customers: the same block on seven pages); "Where deeper data become auditable insights" (the identical closing H2 on at least eleven pages); "Brief → Insight in 1 day*" (agencies and in-house pages).
- Two wordings of the same label: the same product is "AI-moderated interviews (AIMI)" in headings and "AIME" in two button and card texts of the AIMI page ("embed AIME as an add-on"), and "AIMIs" in the CEO's posts; "Glaut Intelligence" and "the analysis workflow" name the same thing · observed · https://www.glaut.com/ai-moderated-interviews and https://www.glaut.com/intelligence
- Button texts, per surface, all said · https://www.glaut.com/: "Try Glaut", "See Glaut in action", "Book a demo", "Request a demo", "Try Glaut for free", "Schedule a free demo", "Request Access", "Try the interview", "Read more", "We answer all your questions here", "Read the paper", "Watch the webinar", "Submit your proposal", "Read the latest case studies with facile.it".
- Section labels and navigation: "Who's it for" (Agencies, Scaleups, In-house team, Success stories), "USE CASES" (Brand Perception, Experience (CX, EX, PX), Market exploration, Creative asset testing, Product and concept test, Political polling) · said · https://www.glaut.com/

Not found: a tagline on a page of its own, a headline of the ads (not read in this run).

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md

What they publish about, grouped from the 2026 posts of the CEO and the company page, the blog and the Resource hub (all read below). The grouping is a reading of what recurs, kept short; the counts are of posts read in this run, not of everything published.

- **Group A, the evidence on the method (Research on Research).** Posts and articles that report an independent study and its numbers: Mannheim (39% more words, 36% more unique themes), Human Highway (+30% verbosity, voice +132% words), Curtin (rapport, disclosure, biometrics), Nottingham (41 to 71 words, +75%), Responsive Research (sample source), Columbia and Wharton (cited paper). At least 14 of the 2026 posts read: 2026-02-10, 2026-03-24, 2026-05-07, 2026-05-12, 2026-06-16, 2026-06-18, 2026-09-30, 2026-10-01, 2026-10-02, 2026-10-07, 2026-10-09, 2026-10-14, 2026-11-11 is a product post (see B) and 2026-09-15 a reshare of a respondent-burden study · said · https://www.linkedin.com/posts/matteocera_bits-of-research-14-does-it-matter-who-activity-7510961497309683714--ady and the URLs in the next section. The Resource hub's own articles of 2026-08 and 2026-09 follow it, each a question: "Do AI-Moderated Interviews Introduce Thematic Bias?", "Why Participants and Researchers Rate AI Interviews Differently", "How to Validate AI-Generated Research Findings" · said · https://glaut.com/resource-hub (the hub prints the dates 2026-08-12, 2026-09-21 and 2026-09-22)
- **Group B, the product and its launches.** "Glaut Intelligence is live!" (2026-06-10), "Glaut MCP is live!" (2026-11-11), the changelog posts (2026-02-12: loops, editable translations, navigate back and forth) · said · https://www.linkedin.com/posts/matteocera_glaut-intelligence-is-live-how-do-you-activity-7470491704748298240-n57P, https://www.linkedin.com/posts/matteocera_glaut-mcp-is-live-build-run-analyze-ai-moderated-activity-7526362168355782656-LxCU, https://www.linkedin.com/posts/matteocera_whats-new-in-glaut-activity-7427746643023687682-lKV6
- **Group C, the customers' studies and the events.** Zymetria at Greenbook IIEX Europe (2026-06-16), 5,834 EU citizens in 6 countries (2026-09-21), the webinar with Nottingham on 2026-06-25, Greenbook and MRII podcasts of 2026-07-30 and 2026-08-01, the MRS conference talk "The End of the Structured Survey?" · said · https://www.linkedin.com/posts/matteocera_zymetria-compared-aimis-with-cawi-in-their-activity-7472550178839908354-iyEx, https://www.linkedin.com/posts/matteocera_future-nostalgia-europes-unfinished-song-activity-7507728953449611265-TwEF, https://www.mrs.org.uk/event/conferences/how-are-ai-tools-changing-social-research-a-joint-gsr-sra-and-mrs-half-day-conference
- **Group D, the CEO as a person.** Two posts outside the product: how to run operations by letting each member pick the work (2026-07-30, 6 reactions) and a short Italian post, "I contenuti di Ciao Elsa dovrebbero essere insegnati a scuola." (2026-08-14, 64 reactions, the most reacted of the posts read) · said · https://www.linkedin.com/posts/matteocera_the-default-way-to-manage-operations-is-to-activity-7488677597611155457-jMBh and https://www.linkedin.com/posts/matteocera_i-contenuti-di-ciao-elsa-dovrebbero-essere-activity-7493918327568916483-i8sZ
- **Group E, the category argument.** "'qual at scale' it's the wrong name for AI-moderated interviews... I think it's an oxymoron" (2026-05-08), "In 2023, we called AIMI what we thought could eventually replace CAWI or CATI." (2026-03-24, on Anthropic's 81,000-person study), "Insightful study that confirms the hypothesis behind killing video interviews at Glaut." (2026-09-15) · said · https://www.linkedin.com/posts/matteocera_this-is-why-i-think-qual-at-scale-its-activity-7458532059423297536-mi4d, https://www.linkedin.com/posts/matteocera_what-81000-people-want-from-ai-activity-7442180771227926529-FTcM, https://www.linkedin.com/posts/matteocera_insightful-study-that-confirms-the-hypothesis-activity-7505530394897743873-jgwi
- Blog topics, from the sitemap slugs (over 40 `/post/` and 20 `/content-hub/` pages): AIMI against surveys and against human moderation, probing depth, rapport, voice against text, validation against exploratory research, methodological limits, use cases (pharma, political polling, employer branding, mystery shopping, hearing-aid research, creative asset testing, customer experience), coding open-ended responses, comparisons with Displayr, Qualz and Yasna, a glossary, an AI code of standards · observed · https://glaut.com/sitemap.xml

Not found: a content-pillars statement, a content calendar, a newsletter (no subscribe form or newsletter page on the home, the Resource hub or the Research page, and none in the sitemap; the demo form lists "Mail Newsletter" as an answer to "How did you hear about us?", see company file).

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md

Angles that recur inside the groups above, each argued more than once in the posts read:

- AI probing lifts the answer: "AIMIs lead to +50% longer responses and +25% more ideas/concepts compared to traditional surveys, due to personalized probing." (2026-05-07); "Adding one AI follow-up raised average response length from 41 to 71 words" (2026-10-14); "The majority of insights (62% avg.) are generated by dynamic follow-ups, not the first prompt." (company page, 2026-05-12) · said · https://www.linkedin.com/posts/matteocera_glaut-research-on-research-activity-7458097282425643008-oamJ, https://www.linkedin.com/posts/matteocera_bits-of-research-on-research-about-ai-moderated-activity-7516063892796579842-lgDu, https://www.linkedin.com/posts/glaut-market-research_ai-moderated-interviews-are-a-new-research-activity-7459860038426439680-YK9W
- Humans keep the rapport, AI matches on disclosure: "Human moderators still foster stronger emotional connections, but when it comes to disclosure, trust, and comfort, AI-moderated interviews perform at the same level." (2026-02-10); "Humans still win on rapport!" (2026-10-02); "Use human moderation when emotional connection is important. Use AI moderation when scale, consistency, and disclosure matter." · said · https://www.linkedin.com/posts/matteocera_human-moderators-still-foster-stronger-emotional-activity-7427003459721359361-NS-c, https://www.linkedin.com/posts/matteocera_bits-of-research-24-humans-still-win-activity-7511705057688731648-I6yz
- Voice beats text: "21% voice responses, 79% chat" (2026-09-21); "Voice vs. Text... voice responses were 236% longer, 138% more varied, and 28% richer in themes than text." (Research page, Oct 2025); Human Highway's "voice effect... 132% increase in word count" · said · https://www.glaut.com/research
- Data quality by design: "Bad data doesn't wait until fieldwork ends. Neither do we."; "Fraud blocked by design, not by detection"; gibberish "from 10% to 0%" (Mannheim, restated by the Head of Research in the ASC talk of 2026-06-07) · said · https://www.glaut.com/quality and https://www.youtube.com/watch?v=ljhBUIli47U
- The analysis layer takes the grunt work: "Glaut Intelligence is an agentic analysis layer that takes on the grunt work in days (analysis plan -> coding -> crosstabs -> reporting) while experienced researchers review, approve, and own the judgment layer." · said · https://www.linkedin.com/posts/matteocera_glaut-intelligence-is-live-how-do-you-activity-7470491704748298240-n57P
- Respondent burden and video: "Requests that involve sharing even more personal data (government ID or video recording) rank 3x more burdensome" ; "Probably 80-90% of the times, video is just not needed." (2026-09-15) · said · https://www.linkedin.com/posts/matteocera_insightful-study-that-confirms-the-hypothesis-activity-7505530394897743873-jgwi
- Who publishes the series: "Bits of research #1/4" to "#4/4" (2026-09-30, 2026-10-02, 2026-10-07, 2026-10-09) on the Curtin study, then a new "Bits of research on research about AI-moderated interviews #1/4" (2026-10-14) on the Nottingham study. The first four are the series; the second series restarted at #1/4 with a different study and no later part was found in the read · said · https://www.linkedin.com/posts/matteocera_bits-of-research-24-humans-still-win-activity-7511705057688731648-I6yz, https://www.linkedin.com/posts/matteocera_bits-of-research-34-what-the-body-says-activity-7513496076402704385-NW5n, https://www.linkedin.com/posts/matteocera_bits-of-research-44-what-actually-drives-activity-7514237619669590016-96FT

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md

What each surface asks of the reader at the end, and what is given away:

- The CEO's research posts end by pointing to the paper or the webinar, often in the first comment: "Link to paper in the comments!" (2026-09-30), "Link in the comments!" (2026-10-02), "To read the full study, see the link in the comments or contact me if you want to discuss the findings" (2026-02-10), "Registrations in the 1st comment" (2026-06-18) · said · URLs above.
- The CEO's product posts end by asking for a conversation, not a click: "Curious to try it? Drop a comment or DM me" (2026-11-11) · said · https://www.linkedin.com/posts/matteocera_glaut-mcp-is-live-build-run-analyze-ai-moderated-activity-7526362168355782656-LxCU. The Intelligence launch ends "Check it out here:" with a shortened link (2026-06-10) · said.
- The company page's research posts end "Link in the first comment." and "Read the full paper - Link in the comments." (2025-12-09, 2025-12-16) and "Here's the recording of the first live session" (2026-05-12) · said · https://www.linkedin.com/posts/glaut-market-research_open-ended-answers-how-much-do-people-actually-activity-7406646451591880704-jf5J and https://www.linkedin.com/posts/glaut-market-research_ai-moderated-interviews-are-a-new-research-activity-7459860038426439680-YK9W
- The company page's own bio asks three things in the About: "Want to know more? Check out our Research on Research", "You can book a Demo here", "Or email us" · said · https://www.linkedin.com/company/glaut-market-research
- The site asks the same action under several verbs: demo ("Book a demo" on the home, in-house and quality pages, "Request a demo" on agencies, scaleup, Report, AIMI and Customers, "Schedule a free demo" as the closing button on every page), trial ("Try Glaut", "Try Glaut for free", "Try the interview"), access ("Request Access" on Intelligence, AIMI add-on, Integrations, Report) · said · https://www.glaut.com/ and the pages above.
- Giveaways stated by the company: the six research papers, "The full paper is available on glaut.com/research (no contact form required)"; "free access to the AIMI platform and covering panel costs" for independent researchers who run a study; the live webinars ("Watch the webinar"); "Try the interview" as an interactive demo per use case; a sample size calculator; a glossary, a 2026 step-by-step guide, a whitepaper, "25 questions researchers are asking in 2025" · said · https://www.glaut.com/research, https://www.linkedin.com/posts/glaut-market-research_research-on-researchaimis-vs-surveys-activity-7404093727998132224-LYGF and the sitemap https://glaut.com/sitemap.xml
- Third-party formats the company appears in: ASC conference talk by the Head of Research "Static Online Surveys vs AI-Moderated Interviews" (29:41, uploaded 2026-06-07 on the Association for Survey Computing's own YouTube channel, 0 views at the time of the read) · reported · https://www.youtube.com/watch?v=ljhBUIli47U; "AI Club-July 2025: Getting Started with AI-Moderated Interviews" · reported · https://www.youtube.com/watch?v=ncIF4c4_-Zo; Insight Platforms "Glaut in 60 Seconds" explainer · reported · https://www.insightplatforms.com/explainer-videos/glaut-in-60-seconds/
- Cadence of the posts read, CEO page: 2026-02-10, 02-12, 03-24, 05-07, 05-08, 06-10, 06-16, 06-18, 07-01 (reshared), 07-30, 08-14, 09-15 (reshared), 09-21, 09-30, 10-01, 10-02, 10-07, 10-09, 10-14, 11-11. The last four weeks of October held no post in the index read; a burst of seven posts in 15 days (09-30 to 10-14) is the one series · observed · https://linkedin.com/in/matteocera (search-index copy of 2026-11-12) and the post URLs. The company page: 2025-06-09, 2025-12-09, 2025-12-16, 2026-05-12, 2026-08-01 (reshared), 2026-09-21 (reshared); the index copy shows the page "Reshared" more than it posts · observed · https://www.linkedin.com/company/glaut-market-research
- Audience sizes, as shown by the sources and not as performance: the company page "Linkedin Followers: 2,266" (search-index copy, read 2026-11-27) · reported · https://www.linkedin.com/company/glaut-market-research; the CEO page shows "2 246 abonnés" on a post of 2026-02-12 (the count as printed in a French-language copy) · reported · https://www.linkedin.com/posts/matteocera_whats-new-in-glaut-activity-7427746643023687682-lKV6. The two figures are 20 apart and may belong to the same page or to two different pages; not settled here. Reactions per post read on the CEO page range from 4 to 64, 24 on the MCP launch, 16 on the EU citizens post · reported · https://linkedin.com/in/matteocera.

Not found: the company page's posts of 2026 beyond the six above (the index returned few), any post read on the page after 2026-09-21, a newsletter, the YouTube channel's own videos (see below).

## Voice, by surface (what repeats and what differs)

- The site is short and declarative: imperatives and paired contrasts ("Delegate the grind. Become the advisor your clients can't replace"; "Bad data doesn't wait until fieldwork ends. Neither do we."; "Brief Monday → Decide Friday"), and numbered steps with an arrow (→) and a time claim ("Brief → Insight in 1 day*") · observed · https://www.glaut.com/market-research-agencies and https://www.glaut.com/scaleup
- The blog is slower and hedged, built from questions as headings and one-line answers: "Can AI moderation provide enough rapport and emotional connection?", answered by "AI moderation can provide a comfortable and trusted interview experience, but it does not yet reproduce the same emotional connection as a human interviewer." and "Does lower rapport reduce analytical value? Not automatically." · said · https://glaut.com/post/ai-interviewer-rapport-emotional-connection (2026-08-27). It cites the study, the figure and the limit, and carries "SUMMARISE WITH AI" and a table of contents.
- The CEO's research posts follow one shape: a question or a claim, the researcher named with the institution, the figure with its statistic ("t(58) = 1.12, p =.27"), a "Method note.", the source with the journal status ("Manuscript in second round of revision, International Journal of Market Research"), then "Link to paper in the comments!" · said · https://www.linkedin.com/posts/matteocera_bits-of-research-14-does-it-matter-who-activity-7510961497309683714--ady
- The CEO's other posts are short and personal and open with the news in four words: "It's 1 year I was waiting to post this!" (2026-05-07), "Glaut MCP is live!" , "Glaut Intelligence is live!", "Zymetria compared AIMIs with CAWI in their study on AI disinformation." · said · URLs above. The "is live!" and arrow-list (→) shape recurs on both launch posts.
- He writes first person plural for the company ("We finally put our money where our mouth is", "we plan to do many more") and first person singular for his own view ("I think it's an oxymoron", "I am discovering a new way") · said · https://www.linkedin.com/posts/matteocera_glaut-research-on-research-activity-7458097282425643008-oamJ. On the company page the voice is third person plural and impersonal: "Our call for researchers is continuously open for new studies that test (and challenge) AIMI as a new methodology 👀" · said.
- Emoji: used on the older posts (🧠 🌍 🎯 😁 in the 2025-01-20 post, 🔹 on the 2025-12-09 post, 👀 on the company reply, 🩷 in a commenter's line) and absent from every 2026 research post read · observed · URLs above.
- The CEO says one thing in two registers: on the site "AI-moderated interviews (AIMI)" as a product, and in a 2026-07-30 podcast episode and the 2026-05-08 post as "an evolution of survey methodology" and "'qual at scale'... an oxymoron", so the category label the site uses ("AI-native market research platform", "research operating system") and the one he argues for ("an evolution of survey methodology") are not the same · said · https://insights-innovators.captivate.fm/episode/beyond-the-hype-real-evidence-from-ai-moderated-research-with-matteo-cera
- A block of copy word for word on several surfaces: "Every insight is compliant and defensible" (4 pages), "Trusted by leading teams across the globe" (7 pages), "Where deeper data become auditable insights" (11 or more pages), "Delegate the grunt work, own the judgment" (home, Intelligence); the Research page's opening "As researchers, you don't need hype. You need evidence." and the CEO's "The ambition is not to hype AI" make the same argument in two registers · said.

## Who publishes, and as what

- Matteo Cera, CEO: posts as himself on his own page and speaks for the company at the same time (every post read is either a product launch, a study, a customer project or a view on the category; two are personal). He credits a named colleague in the research posts: "Thanks to Veronica V. to lead this efforta and to Elena C. to bring it to the public" · said · https://www.linkedin.com/posts/matteocera_glaut-research-on-research-activity-7458097282425643008-oamJ
- The company page: reshares more than it writes (the 2026 entries seen are 2026-05-12 original, 2026-08-01 and 2026-09-21 reshared) and replies to the CEO's posts as "Glaut" · observed · https://www.linkedin.com/company/glaut-market-research
- Elena: authors the blog and the Resource hub entries ("AUTHOR Elena") and the ESOMAR post · said · https://glaut.com/resource-hub and https://www.glaut.com/content-hub/glaut-wins-esomar-award-for-breakthrough-research-methodology
- Veronica Valli, Head of Research: presents the evidence on stage and in webinars (ASC talk 2026-06-07; the Nottingham webinar with the professor on 2026-06-25); authors the Voice vs Text paper (Oct 2025) · said · https://www.youtube.com/watch?v=ljhBUIli47U and https://www.glaut.com/research
- Giovanni del Gallo and Niccolo Valerio, who left in 2026 (company file): no post of theirs about Glaut in 2026 was in the read; Valerio had reshared a company post of 2025-05-29 · observed · company file.
- Roles the record names, one line each (for the Founder viewpoints): a CEO (the company's voice and the category argument), a Head of Research (studies and webinars), a marketing and growth person (blog, awards, public pieces), a Founding Software Engineer, and open Founding BDR and Account Executive roles; nobody in engineering or sales posts in the read · observed · https://linkedin.com/in/alebatistella and https://glaut.notion.site/ (company file)

## Podcasts, talks and YouTube

- The YouTube channel: the site's footer links `https://www.youtube.com/@GlautCom` (and `https://www.youtube.com/glaut` in a second link) · observed · https://www.glaut.com/ (raw HTML). Both returned 404 or not found to the scraper and to Exa, so the channel's own video titles were not read. The channel's contents are not found; the company file listed the channel as not opened.
- Videos about Glaut on other channels, titles as published: "Static Online Surveys vs AI-Moderated Interviews by Veronica Valli , Head of Research, Glaut" (ASC, 2026-06-07); "AI Club-July 2025: Getting Started with AI-Moderated Interviews"; "AI-Moderated Interviews: What UX Teams Should Know" (a Short); "Glaut in 60 Seconds - AI Interviews" · reported · https://www.youtube.com/watch?v=ljhBUIli47U, https://www.youtube.com/watch?v=ncIF4c4_-Zo, https://www.youtube.com/shorts/O1qBWgWMVOI, https://www.insightplatforms.com/explainer-videos/glaut-in-60-seconds/
- The CEO's own spoken summary, episode blurb with timestamps "Big Question Setup", "Why Not Qual at Scale", "Richer Data KPIs", "Voice vs Text Findings" (MRII Insights & Innovators, 2026-07-30) · reported · https://insights-innovators.captivate.fm/episode/beyond-the-hype-real-evidence-from-ai-moderated-research-with-matteo-cera
- Conference title of his talk: "The End of the Structured Survey? Evidence, Limits and Opportunities of AI-Moderated Interviews in Public Opinion Research" · said · https://www.mrs.org.uk/event/conferences/how-are-ai-tools-changing-social-research-a-joint-gsr-sra-and-mrs-half-day-conference

Not found: the newsletter, the YouTube channel's own uploads, the company's ad copy (not read here), a brand guide, a press kit, a founder voice statement in the founders' words.

## Conflicts
- LinkedIn company page address: the site's footer links "https://www.linkedin.com/company/glaut-ai-moderated-interviews/" and "https://www.linkedin.com/company/glaut" (two footer links on the home), while the About record and the posts the index returned are under "https://www.linkedin.com/company/glaut-market-research" (the third address, already in the company file); not settled, the index has the posts only under the last one · https://www.glaut.com/ against https://www.linkedin.com/company/glaut-market-research
- YouTube channel: the home links "https://www.youtube.com/@GlautCom" and "https://www.youtube.com/glaut"; both returned not found in this run (https://www.glaut.com/)
- Brand colour naming: the stylesheet names `--main-pink: #5990ff` (a blue) and `--secondary-blue: #ff6392` (a pink), against the scraper's reading of `#FF6392` as primary and `#16013E` as secondary; the values agree, the names do not (https://www.glaut.com/ stylesheet against Firecrawl branding output)
- Dark violet: `#190041` (59 literal uses, 18 for `#180041`) against `#16013e` (14 literal uses plus 290 through `--blue`, the colour the scraper reports as secondary and text); the two differ by a few units and may be one colour in two values (https://cdn.prod.website-files.com/65bd57f97ae819ec48160896/css/glaut.webflow.shared.715874a39.css). Which one the logo uses was not measured.
- Category label: the site's "research operating system" and "AI-native market research platform" (https://www.glaut.com/) against the CEO's "an evolution of survey methodology" (https://insights-innovators.captivate.fm/episode/beyond-the-hype-real-evidence-from-ai-moderated-research-with-matteo-cera, 2026-07-30) and the host's "a new category of qualitative methodology" (https://talkinginsights.buzzsprout.com/1381276/episodes/18342464-the-future-of-surveys-engagement-and-personalization-esomar-best-of-the-year, 2025-12-12)
- Follower count: "Linkedin Followers: 2,266" (https://www.linkedin.com/company/glaut-market-research) against "2 246 abonnés" in a copy of a CEO post (https://www.linkedin.com/posts/matteocera_whats-new-in-glaut-activity-7427746643023687682-lKV6); different pages or a count 8 months apart, not settled
- AIMI name: "AIMI" (headings, posts) against "AIME" ("embed AIME as an add-on", https://www.glaut.com/ai-moderated-interviews) and "AMI" in an auto-transcript of the ASC talk (a speech-to-text garble, https://www.youtube.com/watch?v=ljhBUIli47U)
- Mannheim result: "+39% more words" (company page, 2025-12-09, and the Research page) against "129% more words, on average" (CEO, 2025-07-14, on Glaut's own first internal study; https://www.research-live.com/article/opinion/aimoderated-interviews-explained-how-conversational-research-delivers-highqualitative-data-at-scale/id/5140923). Two different studies; the numbers are not the same measure
- "AI-moderated interview" versus the product: the home describes "AI-moderated voice interviews" (https://www.glaut.com/) while the posts report "21% voice responses, 79% chat" for the 5,834-respondent project (https://www.linkedin.com/posts/matteocera_future-nostalgia-europes-unfinished-song-activity-7507728953449611265-TwEF)

## Outside the checklist
- Research on Research program: six independent studies listed with dates, an open call for researchers ("Submit your proposal"), free platform access for them, the title "Glaut Research" and a four-value statement · said · https://www.glaut.com/research · narrative, audience
- The company explicitly dropped video interviews: "the hypothesis behind killing video interviews at Glaut", and the AIMI page's "no avatar, no video" · said · https://www.linkedin.com/posts/matteocera_insightful-study-that-confirms-the-hypothesis-activity-7505530394897743873-jgwi · narrative
- A founder talk and a quote on the market: "Anthropic just ran the largest AIMI project we know about." (a study of 81,000 people, 2026-03-24) · said · https://www.linkedin.com/posts/matteocera_what-81000-people-want-from-ai-activity-7442180771227926529-FTcM · competitors, narrative
- Glaut MCP connects to "ChatGPT, Claude, Claude Code, Cursor and other AI assistants" with example prompts in quotes · said · https://www.linkedin.com/posts/matteocera_glaut-mcp-is-live-build-run-analyze-ai-moderated-activity-7526362168355782656-LxCU · product features, company file
- The AIMI blog post states a definition and a limit: "They should not be confused with synthetic respondents, because the answers come from recruited people." · said · https://www.glaut.com/post/what-is-an-ai-moderated-interview (2026-08-27) · category, narrative
- A researcher cohort's view that "AI probes often failed to develop emotional nuance or elevate weak input" is published on Glaut's own blog next to the claims, so the company's blog states its method's limits in its own words · said · https://glaut.com/post/ai-interviewer-rapport-emotional-connection · narrative
- A reshared Greenbook podcast post on the company page, "AI-moderated research is moving beyond the hype. But what does the evidence actually say?" · reported · https://www.linkedin.com/posts/glaut-market-research_activity-7489300880383512576-2EJF · narrative
- ESOMAR award badge on the home (file `Breaktrhough Logo (3).svg`, the filename carries a typo) · observed · https://www.glaut.com/ · narrative
- Respondent-side wording: the interview demo button "Try the interview" on every use case and the question shown on the home, "When you think about salty snacks, what are the first products or brands that come to your mind?" · said · https://www.glaut.com/ · product
- Events named: Greenbook IIEX Europe, Amsterdam, 2026-06-23, 4:00 to 4:30 pm; Glaut and Nottingham webinar 2026-06-25; MRS, GSR and SRA conference in London · said · https://www.linkedin.com/posts/matteocera_zymetria-compared-aimis-with-cawi-in-their-activity-7472550178839908354-iyEx · audience, funnel
- Customer logo strip on the home carries client names including Volvo and Mondadori in the HTML file names (`Client-Logos-volvo.png`, `Client-Logos-mondadori.png`); Volvo is not in the company file's logo-strip list from the alt text, which does not name it · observed · https://www.glaut.com/ (raw HTML) · audience; the logo file name is the only mention, a leftover image or a hidden logo; not settled

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://www.glaut.com/ | curl | 178573 | yes |
| https://www.glaut.com/market-research-agencies | curl | 58920 | yes |
| https://www.glaut.com/in-house-research-teams | curl | 58699 | yes |
| https://www.glaut.com/scaleup | curl | 88903 | yes |
| https://www.glaut.com/intelligence | curl | 173896 | yes |
| https://www.glaut.com/ai-moderated-interviews | curl | 125196 | yes |
| https://www.glaut.com/quality | curl | 77207 | yes |
| https://www.glaut.com/report | curl | 68553 | yes |
| https://www.glaut.com/integrations | curl | 49474 | yes |
| https://www.glaut.com/customers/customers | curl | 51961 | yes |
| https://www.glaut.com/use-cases/use-cases | curl | 53675 | yes |
| https://www.glaut.com/research | curl | 71860 | yes |
| https://www.glaut.com/glaut-research | curl | 71860 | yes (same page as /research) |
| https://glaut.com/resource-hub | curl | 130083 | yes |
| https://glaut.com/post/ai-interviewer-rapport-emotional-connection | curl | 72283 | yes |
| https://glaut.com/post/ai-vs-human-interview-probing-depth | curl | 74339 | yes, fetched, not quoted |
| https://glaut.com/sitemap.xml | curl | 20680 | yes |
| https://cdn.prod.website-files.com/65bd57f97ae819ec48160896/css/glaut.webflow.shared.715874a39.css | curl | 554740 | yes |
| https://cdn.prod.website-files.com/65bd57f97ae819ec48160896/65c3acbd69afb1d16a4f45a5_glaut-def-logo.png | curl | image 1034 x 536 | yes |
| https://cdn.prod.website-files.com/65bd57f97ae819ec48160896/65bfcfd79520b0454effb25d_favicon.png | curl | image 32 x 32 | yes |
| https://www.glaut.com/press, /brand-kit, /about | curl | 27855 each | no (404 page) |
| https://www.glaut.com/ | Firecrawl scrape, branding format | JSON | yes |
| https://www.youtube.com/@GlautCom/videos | Firecrawl scrape | 140 | no (404) |
| https://www.youtube.com/@GlautCom, https://www.youtube.com/glaut | Exa fetch | 0 | no (CRAWL_NOT_FOUND) |
| Exa search, CEO LinkedIn posts of 2026 (about 12 posts and the CEO profile index copy) | Exa search | excerpts | yes |
| Exa search, company LinkedIn page and its posts (6 posts, the company record) | Exa search | excerpts | yes |
| Exa search, more CEO posts Jul to Nov 2026 (Bits of research series, 8 more posts, MRII podcast, Greenbook reshare) | Exa search | excerpts | yes |
| Exa search, YouTube, webinars and newsletter (ASC talk with transcript, MRS conference, glaut.com blog pages) | Exa search | excerpts | yes |
| Firecrawl search, Glaut YouTube channel videos | Firecrawl search | excerpts | yes |
