# Veille (Information Monitoring / Watch) Tools: Catalog by Category (status as of late November 2026)

> **How to read these notes.** Each section covers one category. Comparison tables give *what it does, key features, data sources, AI features, pricing model, target users, strengths/weaknesses, URL*. Facts I checked in this session (acquisitions, shutdowns, prices) have their own inline source. Where a table cell rests only on the vendor's own site (linked in the URL column) and was **not** re-checked this session, it is labelled *(vendor site)* or listed under **Gaps**. Prices change often. Treat any price without a dated source as indicative only.
>
> Legend for pricing model: **Free**, **Freemium** (free tier + paid plans), **Paid-SMB** (public self-serve price), **Enterprise** (quote only).

---

## 1. Free / basic alerting & aggregation (alerts, RSS readers, RSS generators, Google News/Trends)

### Takeaway
A student can build a working veille system for free. Use Google Alerts or Talkwalker Alerts to capture keywords, an RSS reader (Feedly, Inoreader, NewsBlur) to aggregate feeds, and RSS.app or Inoreader to make feeds for sites that have none. The big recent change is that **Netvibes' standalone web service was retired on 2 June 2025**, so the classic French "Netvibes dashboard" is gone. Feedly and Inoreader now sell AI layers on top of RSS.

### Cited Findings

**Status changes (verified)**
- **Netvibes.com retired as a standalone service.** Dassault Systèmes' landing page states that Netvibes.com "has been retired as a standalone service" and that NETVIBES continues as a Dassault Systèmes brand (business intelligence / 3DEXPERIENCE). Wikipedia reports an April 2025 announcement with retirement on **2 June 2025** — [Dassault Systèmes landing page](https://www.3ds.com/landing-netvibes/); [Wikipedia – Netvibes](https://en.wikipedia.org/wiki/Netvibes); French coverage: [Next.ink "Netvibes, c'est fini"](https://next.ink/186516/netvibes-cest-fini/). Background: Dassault bought Netvibes in February 2012 — [TechCrunch 2012](https://techcrunch.com/2012/02/08/remember-netvibes-its-finally-acquired-by-engineering-giant-dassault-systemes).
- **Feedly AI products and prices.** Feedly's help docs list Threat Intelligence, Market Intelligence, Biopharma Research and Competitive Intelligence as advanced features of the Pro+/Enterprise tiers, along with AI Feeds and RSS Builder — [Feedly docs – plan differences](https://docs.feedly.com/article/140-what-is-the-difference-between-feedly-basic-pro-and-teams). Capterra lists **Feedly for Market Intelligence at ~$14,400/year (flat)** — [Capterra – Feedly Market Intelligence](https://www.capterra.com/p/10019968/Feedly-Market-Intelligence/). It lists **Feedly for Threat Intelligence at ~$19,200/year** — [Capterra – Feedly Threat Intelligence](https://www.capterra.com/p/10019973/Feedly-for-Threat-Intelligence/), with the same figure on [Software Advice](https://www.softwareadvice.com/product/449808-feedly-for-threat-intelligence). G2 shows consumer **Pro at ~$6/month** — [G2 – Feedly pricing](https://www.g2.com/products/feedly-news-reader/pricing).
- **Inoreader pricing.** Third-party 2026 summaries give **Pro at ~$7.50/month billed annually ($90/yr), or $9.99/month billed monthly**. A free plan remains. Pro includes rules, monitoring feeds, newsletter ingestion, API access, and at least hourly refresh. One reviewer reports a "Mentions AI" feature added to Pro in Sept 2026 — [readless.app – Inoreader pricing 2026](https://www.readless.app/blog/inoreader-pricing-2026); [PricingSaaS – Inoreader](https://pricingsaas.com/companies/inoreader); official page: [inoreader.com/pricing](https://inoreader.com/pricing) (not opened; aggregator sources disagree on some details).
- **Talkwalker Alerts** is still listed as **free** in 2026 roundups. It covers news, blogs, forums and X/Twitter in 22 languages, delivers by email or RSS, and has no dashboard or sentiment analysis — [Talkwalker Alerts page](https://www.talkwalker.com/alerts); [Brand24 – Google Alerts alternatives (Apr 2026)](https://brand24.com/blog/google-alerts-alternative/); [Syncly – free listening 2026](https://syncly.app/blog/social-searcher-alternatives-free-budget-listening-in-2026). No official statement guarantees it stays free after the Hootsuite takeover (see §3).

**Catalog table**

| Tool | What it does / key features | Sources covered | AI features | Pricing model | Target users | Strengths / weaknesses | URL |
|---|---|---|---|---|---|---|---|
| **Google Alerts** | Sends keyword alerts by email or RSS. Supports operators (quotes, `site:`, `-`) and lets you set frequency, language and region | Google web + Google News index | None | Free | Everyone; the usual starting tool | + Free, quick to set up, RSS output. − Recall is patchy and opaque, no social media, no analytics *(widely reported in alternatives roundups, e.g. [Brand24](https://brand24.com/blog/google-alerts-alternative/))* | https://www.google.com/alerts |
| **Talkwalker Alerts** | Free alternative to Google Alerts, with email or RSS digests | News, blogs, forums, X/Twitter; 22 languages ([Talkwalker](https://www.talkwalker.com/alerts)) | None in the free tool | Free | Students, SMEs, PR | + Free, adds some social and forum coverage. − No dashboard or sentiment; its future under Hootsuite is unclear | https://www.talkwalker.com/alerts |
| **Feedly** (+ AI "Leo", Market Intelligence, Threat Intelligence) | RSS/news reader with boards, AI Feeds, an RSS Builder for sites without feeds, newsletters, and team sharing | RSS, news sites, blogs, newsletters, Reddit/X via feeds, plus curated sources in Feedly's Market and Threat Intelligence products | **Leo / Feedly AI** prioritises, deduplicates, summarises and filters by topic or "AI model" (e.g. product launches, funding, CVEs, threat actors) *(vendor site)* | Freemium: Free, Pro (~$6/mo per G2), Pro+, Enterprise. Market Intel ~$14.4k/yr; Threat Intel ~$19.2k/yr (Capterra) | Individuals up to CTI/CI teams | + Polished, strong AI filtering, good for cyber-threat intelligence. − The best AI features sit behind expensive tiers; the free plan is capped at around 100 sources *(vendor docs)* | https://feedly.com |
| **Inoreader** | Power-user RSS reader with rules, filters, tags, "monitoring feeds" (keyword searches across your sources), web-page-to-feed, newsletter ingestion, and an API | RSS, newsletters, web pages, social feeds, podcasts | AI summaries and translation; "Intelligence" add-on lets you bring your own AI key ([readless.app](https://www.readless.app/blog/inoreader-pricing-2026)) | Freemium; Pro ~$7.50/mo yearly | Professional veilleurs, librarians, researchers | + Very strong rules and automation, cheaper than Feedly. − The interface is dense and takes time to learn | https://www.inoreader.com |
| **NewsBlur** | Open-source RSS reader with "intelligence trainer" (like or dislike authors, tags, words), shared stories, and text view | RSS | Training-based filtering (not generative AI) | Freemium (premium ~$36/yr *(vendor site, unverified)*) | Individuals, open-source fans | + Open source, can be self-hosted. − Small team, dated UI | https://newsblur.com |
| **RSS.app** | Builds RSS feeds from sites without one (news sites, social profiles, Google News searches); embeddable widgets | Web pages, YouTube, Reddit, some social sources | AI-assisted feed generation *(vendor site)* | Freemium | Marketers, students | + Gives feeds to sites that have none. − Social scraping can break when platforms change their APIs | https://rss.app |
| **FeedReader / Feeder / other readers** | Simple RSS readers (desktop or browser extension) | RSS | Minimal | Free / freemium | Individuals | + Lightweight. − Little collaboration | https://feeder.co ; https://www.feedreader.com |
| **Other RSS generators** (FetchRSS, PolitePol, RSS-Bridge, Feed43, "Politepol") | Turn an HTML page into a feed (point-and-click or self-hosted) | Web pages | None | Free / freemium; RSS-Bridge is open source | Technical veilleurs | + Cheap and flexible. − Break when the page layout changes | https://fetchrss.com ; https://github.com/RSS-Bridge/rss-bridge |
| **Netvibes** | *(Historic)* Dashboard and RSS aggregator, widely used in French veille training | — | — | **Standalone service retired 2 June 2025** | — | Mention only in a historical note | https://www.3ds.com/landing-netvibes/ |
| **Google News** | Aggregated news. You can follow topics or sources, and searches can be turned into RSS | News publishers | Algorithmic clustering and personalisation | Free | Everyone | + Broad coverage. − Ranking is opaque and personalised | https://news.google.com |
| **Google Trends** | Relative search interest over time and by region; related queries; "trending now" | Google Search, YouTube, News, Shopping queries | — | Free | Marketers, journalists, students | + Free demand signal. − Shows relative indexes (0–100), not absolute volumes | https://trends.google.com |

**Read-later / "Pocket alternatives" (capture step)**
- **Pocket (Mozilla) shut down on 8 July 2025.** Data export was possible until 8 October 2025, and data was then deleted — [TechCrunch, 27 May 2025](https://techcrunch.com/2025/05/27/read-it-later-app-pocket-is-shutting-down-here-are-the-best-alternatives); [AlternativeTo](https://alternativeto.net/news/2025/5/after-17-years-mozilla-is-shutting-down-the-popular-bookmarking-tool-pocket-and-fakespot).
- Alternatives most often recommended: **Instapaper** (independent of Pinterest since 2018), **Readwise Reader** (read-later combined with highlight review), **Raindrop.io** (bookmark manager with a free tier), **Wallabag** (open source, ~€14/yr hosted), **Matter**, **mymind** — [TechCrunch](https://techcrunch.com/2025/05/27/read-it-later-app-pocket-is-shutting-down-here-are-the-best-alternatives); [9to5Mac](https://9to5mac.com/2025/05/28/pocket-read-it-later-alternatives/); [TechRadar](https://www.techradar.com/computing/websites-apps/pocket-shuts-down-today-heres-how-to-get-your-data-before-the-app-closes-plus-the-3-best-alternatives).

### Inferences
- With Netvibes gone, Inoreader is the closest replacement for French veille courses that built "tableaux de bord" on Netvibes: it offers dashboards, rules and public sharing.
- Feedly's prices show the market splitting in two. Cheap consumer readers sit at under $10/month. AI "intelligence" products sell for five figures a year, which puts them in the same bracket as French veille platforms (§4).

### Gaps
- I did not open Feedly's own pricing page, so I have no official current Pro+ price. NewsBlur's premium price is unverified.
- Omnivore (an open-source read-later app) is reported to have shut down in late 2024. I did not verify this in this session.
- The long-term free status of Talkwalker Alerts under Hootsuite is not confirmed by any official statement.

---

## 2. Website change monitoring

### Takeaway
Change detectors watch a given page (competitor price list, regulation page, job board, tender portal) and alert you to changes. **Visualping** and **Distill.io** lead the consumer and SMB end, and both have free tiers. In France, **KB Crawl** is the long-standing professional option (§4).

### Cited Findings
- **Visualping free plan:** 150 checks/month across 5 pages, checks at most hourly, 1 user, no credit card required. Paid **Personal 1K costs $14/month billed monthly, or $120/yr (~$10/mo)** — [Visualping pricing](https://visualping.io/pricing?plan=free); [Visualping – pricing explained](https://visualping.io/blog/visualping-pricing-explained). Older reviews quote different prices — [TechRadar review](https://www.techradar.com/pro/visualping-web-content-monitoring-review).
- **Distill.io free plan:** 25 monitors (5 cloud plus local browser monitors), 1,000 cloud checks/month, 2 devices, 30 email alerts/month. Local monitors only run while the browser is open. Paid plans start at ~$15/month (sources disagree) — [Distill pricing](https://distill.io/pricing/); [TechRadar Distill review](https://www.techradar.com/reviews/distillio-web-content-monitoring).

| Tool | What it does / key features | AI features | Pricing model | Target users | Strengths / weaknesses | URL |
|---|---|---|---|---|---|---|
| **Visualping** | Visual or text diff of whole pages or selected areas; email, Slack or Teams alerts; "business" plans for teams | AI summaries of what changed and "important change" filtering *(vendor site)* | Freemium (150 checks/mo free; from ~$10–14/mo) | Marketers, compliance, legal, students | + Very easy to use. − The free quota is small | https://visualping.io |
| **Distill.io** | Browser extension plus cloud. Monitors CSS/XPath elements, supports conditions (e.g. price < X), and alerts by SMS, email or webhook | Limited | Freemium (25 monitors free; from ~$15/mo) | Power users, e-commerce price watch | + Generous free tier, fine-grained element selection. − Free monitors depend on the local browser | https://distill.io |
| **ChangeTower** | Cloud change monitoring with archiving and compliance/audit history | — | Freemium/paid *(vendor site)* | Compliance, legal | + Archives page versions. − Less known | https://changetower.com |
| **Wachete** | Monitors pages, including password-protected or dynamic ones; exports to RSS or Excel | — | Freemium *(vendor site)* | SMEs | + Can turn monitored changes into RSS. − Dated UI | https://www.wachete.com |
| **PageCrawl.io**, **Hexowatch**, **ChangeDetection.io** (open source) | Alternatives; ChangeDetection.io can be self-hosted | Some offer AI summaries | Free (open source) / freemium | Technical users | + Self-hosting means no quotas. − Needs setup | https://changedetection.io ; https://pagecrawl.io |

### Inferences
- For an L3 project, Distill's free tier covers ~5 cloud monitors, which is enough to watch a handful of competitor pages. Visualping's 150 checks/month comes to about one daily check on 5 pages.

### Gaps
- I did not verify ChangeTower's and Wachete's current pricing or AI features.

---

## 3. Enterprise media monitoring & social listening

### Takeaway
This segment has consolidated into a few groups. **Cision** (owns Brandwatch and Falcon.io), **Meltwater** (owns Linkfluence/Radarly, Klear, Owler), **Hootsuite** (owns Talkwalker), **Onclusive** (owns Digimind, rebranded "Onclusive Social" in Oct 2024), **Ipsos** (owns Synthesio) and **Sprinklr**. Mid-market and SMB tools (Brand24, Mention, Awario, YouScan, Agorapulse, Sprout Social) publish self-serve prices from roughly $30 to $1,500/month. Enterprise suites are quote-only and usually cost five to six figures a year.

### Cited Findings — consolidation timeline (verified dates)

| Date | Deal | Source |
|---|---|---|
| Aug 31, 2018 (announced) | **Mynewsdesk** (NHST Media Group) acquires **Mention** (Paris); undisclosed price | [Mynewsdesk press release](https://www.mynewsdesk.com/mynewsdesk/pressreleases/mynewsdesk-acquires-mention-to-create-a-global-leader-in-real-time-web-and-social-listening-2669701); [TechCrunch](https://techcrunch.com/?p=1702391) |
| Oct 30, 2018 | **Ipsos** acquires **Synthesio** (Paris/NY), "over USD 50 million" cash; Synthesio keeps its brand as a stand-alone unit | [Ipsos press release](https://www.ipsos.com/en/node/472411); [Research Live](https://www.research-live.com/article/news/ipsos-buys-social-listening-firm-synthesio-/id/5045472) |
| Jan 2019 | **Cision** acquires **Falcon.io** (social media management) | [TechCrunch](https://techcrunch.com/2019/01/03/pr-management-firm-cision-is-acquiring-falcon-io-to-expand-into-social-media-marketing) |
| Feb 2021 (announced) → **Jun 1, 2021 (closed)** | **Cision** acquires **Brandwatch**, combined with Falcon.io | [Cision blog Feb 2021](https://www.cision.com/2021/02/back-to-the-future-of-pr-and-marketing-cision-acquires-brandwatch/); [Brandwatch – deal closed](https://www.brandwatch.com/blog/falcon-cision-deal-closed/) |
| Mar 17, 2021 | **Meltwater** agrees to acquire **Linkfluence** (French social listening, Radarly product); price = 2× 2020 revenue, 50% cash / 50% shares | [Meltwater press release](https://meltwater.com/en/about/press-releases/meltwater-announces-agreement-to-acquire-linkfluence) |
| Apr 14, 2021 | **Meltwater** agrees to acquire **Klear** (influencer marketing), $17.8M | [Meltwater press release](https://meltwater.com/en/about/press-releases/meltwater-announces-agreement-to-acquire-klear) |
| Jun 18, 2021 | **Meltwater** acquires **Owler** (company information), $24.5M | [Meltwater press release](https://www.meltwater.com/en/press-releases/meltwater-acquires-business-information-company-owler) |
| Jul 20, 2022 | **Onclusive** (STG-owned) acquires **Digimind** (French social listening, ~700 clients) | [Research Live](https://www.research-live.com/article/news/onclusive-acquires-digimind/id/5101432); [Digimind news](https://www.digimind.com/en/news/digimind-joins-onclusive) |
| Oct 2024 | **Digimind rebranded "Onclusive Social"** after full integration | [Malay Mail / Media Outreach, 29 Oct 2024](https://www.malaymail.com/news/money/mediaoutreach/2024/10/29/digimind-rebrands-as-onclusive-social-marking-full-integration-with-onclusive-to-transform-global-media-intelligence/336310); [CB News](https://www.cbnews.fr/node/88275) |
| Apr 8, 2024 (announced; expected close Q2 2024) | **Hootsuite** acquires **Talkwalker** from Marlin Equity Partners | [Hootsuite press release](https://www.hootsuite.com/newsroom/press-releases/hootsuite-agrees-to-acquire-talkwalker); [Tech.eu](https://tech.eu/2024/04/08/hootsuite-acquires-ai-powered-social-listening-solution-talkwalker/); [Loyens & Loeff](https://www.loyensloeff.com/fr/insights/news--events/news/hootsuite-acquires-talkwalker-from-marlin-equity-partners/) |
| Earlier Meltwater deals | Wrapidity (Oxford spin-out), Algo, DataSift, DeepReason.ai (~$7.3M) | [TechCrunch – Algo](https://techcrunch.com/2017/08/29/meltwater-acquires-algo-an-ai-based-news-and-data-tracker/?ncid=rss); [Research Live – DeepReason](https://www.research-live.com/article/news/meltwater-acquires-oxford-university-ai-spinoff-deepreason/id/5092652) |

- After the Talkwalker deal, Hootsuite sells **"Hootsuite Listening, powered by Talkwalker"** as an Enterprise add-on. Standalone Talkwalker customers do not get Hootsuite access, and Hootsuite says it has "no plans to shut down" Talkwalker technology. Talkwalker's Luxembourg office became the European HQ — [Hootsuite – Talkwalker page](https://www.hootsuite.com/it/talkwalker); [Hootsuite press release](https://www.hootsuite.com/newsroom/press-releases/hootsuite-agrees-to-acquire-talkwalker).
- One third-party comparison says Talkwalker is now marketed inside Hootsuite under an AI brand (e.g. "Lumen by Talkwalker") with custom quotes — [BrandMentions](https://brandmentions.com/talkwalker-alternative) *(unverified, secondary)*.
- **Brand24 pricing:** five plans, starting with Individual at **$199/month** and rising to ~$1,499/month (annual). MCP (Model Context Protocol) support is included on all plans — [Capterra – Brand24](https://www.capterra.com/p/149054/Brand24/pricing/); [Brand24 pricing file](https://brand24.com/pricing.md); [AuthorityTech, Jan 2026](https://authoritytech.io/blog/brand24-alternatives-2026). A competitor cites $149/month billed annually — conflicting.
- **Awario pricing:** sources disagree. Starter is listed at $29, $39 or $49/month, Pro at ~$74–149/month, Enterprise at ~$399/month — [G2](https://www.g2.com/products/awario/pricing); [PricingSaaS](https://pricingsaas.com/companies/awario).

**Catalog table**

| Tool (owner) | What it does / key features | Data sources | AI features | Pricing model | Target users | Strengths / weaknesses | URL |
|---|---|---|---|---|---|---|---|
| **Meltwater** (Meltwater NV) | Media monitoring, social listening (incl. ex-Linkfluence **Radarly**), media contacts database, influencer marketing (Klear), consumer intelligence, reporting | Online news, print and broadcast (via partners), social, podcasts, forums, reviews | Generative-AI assistant ("Mira"), summaries, sentiment, spike detection *(vendor site)* | Enterprise (quote; usually five figures/yr *(G2/Capterra reviews, not verified)*) | PR, comms, marketing teams in large companies and agencies | + Very broad coverage, one suite. − Expensive, annual contracts, reviews complain about sales tactics *(widely reported, unverified)* | https://www.meltwater.com |
| **Cision** (incl. **Brandwatch**, Falcon.io, PR Newswire) | PR suite (CisionOne): media database, distribution, monitoring; Brandwatch Consumer Research for social listening; Falcon for publishing | News, broadcast, social (Brandwatch has a large historical archive), forums, reviews | Brandwatch "Iris" AI, image recognition, AI summaries *(vendor site)* | Enterprise | Large comms and marketing teams | + Brandwatch is a reference tool for deep social analytics. − Complex, costly | https://www.cision.com ; https://www.brandwatch.com |
| **Talkwalker** (Hootsuite since 2024) | Social listening and media monitoring, image/logo recognition, video and podcast listening, consumer intelligence | 150M+ sources claimed by vendor; social, news, blogs, forums, broadcast | "Blue Silk" AI, image recognition, AI summaries *(vendor site)* | Enterprise; also as a Hootsuite Enterprise add-on | Brands, agencies | + Strong visual listening. − Product roadmap uncertain after the merger | https://www.talkwalker.com |
| **Hootsuite Listening** | Social media management plus listening (basic, or Talkwalker-powered) | Social networks, web | OwlyWriter AI, Talkwalker AI | Paid-SMB to Enterprise | SMB to enterprise social teams | + Publishing and listening in one tool. − Advanced listening only as a pricey add-on | https://www.hootsuite.com |
| **Sprinklr** | "Unified CXM" suite: listening, care, marketing, research | 30+ social channels, news, reviews, forums | Sprinklr AI+ (generative AI on top of proprietary models) *(vendor site)* | Enterprise | Fortune-500 customer-experience teams | + End-to-end suite. − Heavy and costly | https://www.sprinklr.com |
| **Onclusive** (incl. **Onclusive Social**, ex-**Digimind**) | Media monitoring, PR measurement, social listening (Digimind tech, Paris roots) | News, print, broadcast, social | AI-based sentiment and summaries *(vendor site)* | Enterprise | PR/comms, French and international brands | + Strong in France and Europe, PR measurement. − Products still being integrated | https://onclusive.com ; https://www.digimind.com |
| **Synthesio** (Ipsos) | Social listening and consumer insights, combined with Ipsos research | Social, forums, reviews, news | AI for consumer opinion analysis ([Ipsos FR](https://www.ipsos.com/fr-fr/synthesio-lance-une-ia-pour-comprendre-lopinion-des-consommateurs-sur-les-medias-sociaux)) | Enterprise | Market research, insights teams | + Research methodology on top of data. − Less of a PR tool | https://www.synthesio.com |
| **Linkfluence / Radarly** | Now part of Meltwater (see above) | — | — | — | — | Gone as a separate vendor | https://www.meltwater.com |
| **Mention** (Mynewsdesk / NHST) | Real-time web and social mention monitoring; reports; publishing | Web, news, blogs, forums, X, Facebook, Instagram, YouTube, Reddit *(vendor site)* | AI sentiment and summaries *(vendor site)* | Paid-SMB (trial) | SMEs, agencies, startups | + Simple, French origin. − Shallower than enterprise suites | https://mention.com |
| **Brand24** (Poland) | Mention tracking, sentiment, "reach", influencer scores, alerts | Social, news, blogs, podcasts, forums, reviews, newsletters | AI Brand Assistant, anomaly detection, emotion analysis, **MCP support** ([Brand24](https://brand24.com/pricing.md)) | Paid-SMB, from **$199/mo** ([Capterra](https://www.capterra.com/p/149054/Brand24/pricing/)) | SMBs, marketers | + Easy, good value, modern AI. − Expensive for individuals; limited history | https://brand24.com |
| **Awario** | Web and social listening, Boolean search, lead discovery ("social selling") | Social, news, blogs, web | AI summaries/insights *(vendor site)* | Paid-SMB, ~$29–49/mo entry (sources conflict) | Small businesses, freelancers | + Cheapest real listening tool. − Smaller index | https://awario.com |
| **YouScan** (Ukraine) | Social media intelligence with strong **visual insights** (logo and scene recognition) | Social, forums, reviews, messengers | "Insights Copilot" generative AI *(vendor site)* | Enterprise / quote | Consumer brands, CPG | + Image analytics. − Quote-only pricing | https://youscan.io |
| **Agorapulse** (France) | Social media management (publishing, inbox, reporting) with basic listening | Main social networks | AI writing assistant | Paid-SMB (free tier for small use *(vendor site)*) | SMBs, agencies | + French company, strong inbox. − Listening is basic | https://www.agorapulse.com |
| **Sprout Social** (Listening add-on) | Social management plus Listening add-on (topics, sentiment, competitive analysis) | Social networks, some web | AI Assist, sentiment | Paid-SMB/Enterprise; Listening as paid add-on | Mid-market social teams | + Excellent UX. − Per-seat pricing gets expensive | https://sproutsocial.com |

### Inferences
- The industry is moving from "monitoring" towards "consumer/market intelligence" suites with generative-AI assistants. Each consolidated group (Cision+Brandwatch, Hootsuite+Talkwalker, Onclusive+Digimind, Meltwater+Linkfluence) now sells monitoring, listening, PR and analytics as a single package.
- Two of the main French social-listening scale-ups (Linkfluence, Digimind) and Synthesio are now owned by foreign or financial groups (Meltwater, STG/Onclusive, Ipsos — Ipsos is French). This is a useful point for an L3 discussion of sovereignty in economic intelligence.

### Gaps
- Enterprise prices (Meltwater, Cision, Talkwalker, Sprinklr, YouScan, Onclusive) are not public. I found no reliable figures in this session.
- Meltwater's 2023–2026 acquisitions: my search found no dated deals after 2021–2023 (DeepReason's date was not confirmed).
- No official confirmation of a Talkwalker rename ("Lumen") or of any end-of-life plan.
- I did not verify the current status of Mention's ownership (still Mynewsdesk/NHST?).

---

## 4. French / European professional veille platforms, press databases, and competitive & market intelligence (CI/MI)

### Takeaway
French veille platforms (Sindup, KB Crawl/KB Suite, AMI Software, Curebot, Cikisi, Qwam, Digimind/Onclusive) cover the whole veille cycle: sourcing, collection, analysis, dissemination. They are aimed at the public sector and large companies, priced on quote, and increasingly sell **"sovereign" generative AI** (e.g. KB Crawl using Mistral). Press archives (Europresse, Factiva, LexisNexis Newsdesk) supply licensed content. Anglo-American CI platforms (AlphaSense, Crayon, Klue, Kompyte, Contify, Valona, CB Insights, Crunchbase, Owler) cover competitor and market intelligence. The sector is consolidating here too: **ChapsVision bought Qwam and Geotrend, and Sinequa in Nov 2024; AlphaSense bought Tegus in 2024; Semrush bought Kompyte in 2022; Adobe completed its purchase of Semrush on 28 April 2026.**

### Cited Findings
- **Sindup:** French enterprise veille platform with a strong public-sector presence. A comparison site rates it as pricier than the market average, notes ~€100/month as a reference point, and finds no user reviews on major platforms (May 2026). It integrates with Microsoft 365 and Zapier — [La Fabrique du Net – Sindup](https://www.lafabriquedunet.fr/logiciel/sindup); vendor: https://www.sindup.com.
- **Curebot:** collaborative veille and dissemination (automatic newsletters, portals, reports) for e-reputation, PR and comms teams; price on request — [La Fabrique du Net – Curebot](https://www.lafabriquedunet.fr/logiciel/curebot); vendor: https://www.curebot.com.
- **Cikisi:** modular web-watch platform (Belgium) for SMEs and mid-caps. A 2026 comparison notes it is not covered by Forrester or Gartner and publishes no SOC 2 or ISO 27001 certification — [Codeur.com comparison, Apr 2026](https://www.codeur.com/comparatif/outil-veille-concurrentielle); vendor: https://www.cikisi.com.
- **KB Crawl / KB Suite:** made by **KB Crawl SAS** (formerly BEA Conseil). It started as a web-page monitoring tool, and KB Suite now covers the whole cycle (crawler, pilot, platform modules). The vendor bought **iScope** and chose **Mistral** generative AI to help analysts with analysis ("IA générative souveraine"). Prices on request — [Archimag tag KB Crawl](https://www.archimag.com/tags/kb-crawl); [Presse Agence – rachat iScope](https://presseagence.fr/rueil-malmaison-kb-crawl-sas-officialise-le-rachat-discope/); [Appvizer – KB Suite](https://www.appvizer.fr/marketing/intelligence-eco/kb-suite); vendor: https://www.kbcrawl.net. (The brief calls it "KB Crawl (BCS)". The vendor's legal name found here is KB Crawl SAS.)
- **ChapsVision** (French data/AI group) acquired **QWAM Content Intelligence** (NLP / veille, founded 2007) — [ChapsVision](https://www.chapsvision.com/?p=22840); [ActuIA](https://www.actuia.com/index.php/actualite/chapsvision-annonce-lacquisition-de-qwam-content-intelligence/). It acquired **Geotrend** (economic and competitive intelligence) in March 2024 and **Sinequa** (enterprise search/RAG) in **November 2024**, together with a US$90M funding round, to strengthen its ArgonOS platform — [Business Wire, 18 Nov 2024](https://www.businesswire.com/news/home/20241118794850/en/ChapsVision-Strengthens-AI-Capabilities-With-Sinequa-Acquisition-and-Completes-New-US90M-Funding-Round); [KMWorld](https://www.kmworld.com/Articles/News/News/$90M-fuels-ChapsVisions-acquisition-of-AI-powered-search-vendor-Sinequa-166902.aspx).
- **Valona Intelligence** is the former **M-Brain** (Helsinki), renamed in September 2023. It later merged with A-INSIGHTS. **Comintelli** (Intelligence2day + "Telli" AI) is a separate competitor that rebranded on 6 October 2025. The brief's "Valona (ex-Comintelli)" is **incorrect**: Valona is ex-M-Brain — [Valona – M-Brain is now Valona](https://valonaintelligence.com/news/m-brain-is-now-valona-in-global-rebrand); [Business Wire Sept 2023](https://www.businesswire.com/news/home/20230912678029/en); [Comintelli rebrand (Inderes)](https://www.inderes.fi/releases/comintelli-repositions-for-the-age-of-ai-with-new-brand-and-website).
- **AlphaSense** agreed on 10–11 June 2024 to buy **Tegus** (expert-call transcripts) for **$930M** and raised $650M at a $4B valuation. The deal closed on **8 July 2024** — [Axios](https://www.axios.com/pro/fintech-deals/2024/06/11/alphasense-buys-private-market-rival-tegus-930m); [StreetInsider/PR Newswire](https://www.streetinsider.com/PRNewswire/AlphaSense+Completes+Acquisition+Of+Tegus/23440388.html); [Fortune](https://fortune.com/2024/06/10/ai-research-firm-alphasense-to-buy-rival-tegus-only-months-after-filing-patent-lawsuit/).
- **Semrush → Kompyte:** announced on 28 Feb 2022; Kompyte (Austin) is an AI-driven CI and sales-enablement tool tracking competitor sites, ads and social; 88% of its users were in sales organisations; average ARR ~$20k per customer — [Semrush IR](https://investors.semrush.com/news/news-details/2022/Semrush-To-Acquire-Kompyte-Enhance-Competitive-Intelligence-And-Sales-Enablement-Capabilities/default.aspx); [Search Engine Land](https://searchengineland.com/semrush-acquires-kompyte-upsell-to-customers-381535).
- **Meltwater → Owler** (June 2021, $24.5M) — see §3 table.

**Catalog table — French/European veille platforms**

| Tool (country) | What it does | Sources | AI features | Pricing | Target users | Strengths / weaknesses | URL |
|---|---|---|---|---|---|---|---|
| **Sindup** (FR) | Full-cycle veille SaaS: sourcing, alerts, collaborative analysis, newsletters, portals | Web, news, social, RSS, premium press via partners | AI summaries/classification *(vendor site)* | Enterprise (pricier than market average per La Fabrique du Net) | Public sector, large companies, CCI, ARD | + French, good dissemination tools. − Few public reviews | https://www.sindup.com |
| **KB Crawl / KB Suite** (FR) | Deep-web page monitoring and crawling, plus a full veille platform (KB Platform) | Websites, including the hidden web and forms, databases | Mistral-based "sovereign" gen-AI for analysis ([Archimag](https://www.archimag.com/tags/kb-crawl)) | Enterprise (quote) | Economic intelligence cells, defence, industry | + Powerful surveillance of hard-to-reach sources. − Technical, on-premise heritage | https://www.kbcrawl.net |
| **AMI Software / AMI Enterprise Intelligence** (FR, Montpellier) | Veille and market-intelligence platform: collection, semantic analysis, knowledge base, newsletters | Web, press, patents, internal docs | NLP/semantic analysis, gen-AI assistants *(vendor site)* | Enterprise | Large companies, public sector | + Mature, strong semantic layer. − Quote-only, complex | https://www.amisw.com |
| **Qwam** (FR; ChapsVision) | NLP / text analytics and veille ("Qwam Content Intelligence") | Web, press, internal content | NLP, entity extraction | Enterprise | Large companies, public sector | + NLP expertise. − Being absorbed into the ChapsVision platform | https://www.chapsvision.com |
| **Curebot** (FR) | Collaborative veille: bookmarklet capture, AI sorting, newsletters, portals | Web, RSS, social, newsletters | AI tagging and summaries *(vendor site)* | Quote | Comms, PR, e-reputation | + Collaborative, easy to use. − Less suited to deep sourcing | https://www.curebot.com |
| **Cikisi** (BE) | Modular web veille | Web, news, social | AI filtering/summaries *(vendor site)* | Quote | SMEs, mid-caps | + Modular. − No published security certifications ([Codeur](https://www.codeur.com/comparatif/outil-veille-concurrentielle)) | https://www.cikisi.com |
| **Digimind / Onclusive Social** (FR→UK/US) | See §3 | | | | | | https://www.digimind.com |
| **Wiztrust** (FR) | **Not a veille tool.** Certifies press releases and corporate disclosures with blockchain to fight fake news | — | — | Enterprise | Listed companies, IR | Belongs to "information integrity", not watch *(vendor site)* | https://www.wiztrust.com |
| **Pressedd** (FR) | French press monitoring (press review) service | French print/online press | — | Quote | Comms departments | Current status not verified this session | https://www.pressedd.fr |

**Catalog table — press & business databases**

| Tool | What it does | Sources | AI features | Pricing | Target users | Strengths / weaknesses | URL |
|---|---|---|---|---|---|---|---|
| **Europresse** (CEDROM-SNi) | Archive of French and international press; press reviews; alerts | Thousands of newspapers and magazines (licensed full text) | Limited | Institutional subscription, **usually free to students through the university library (BU)** | Students, journalists, documentalists | + Best source for licensed French press. − Interface is dated | https://www.europresse.com |
| **Factiva** (Dow Jones) | Global business news database with alerts, company/industry pages, licensed content | 30k+ sources incl. WSJ, FT, Reuters *(vendor claims)* | "Factiva Smart Summary" gen-AI on licensed content *(vendor site)* | Enterprise / institutional | Corporate libraries, finance, CI | + Licensed, so legal to reuse internally. − Expensive | https://www.dowjones.com/professional/factiva/ |
| **LexisNexis Newsdesk / Nexis+ AI** | Media monitoring and news research on Nexis content | News, legal, company data | Nexis+ AI (gen-AI) *(vendor site)* | Enterprise | Comms, legal, compliance | + Very broad licensed archive. − Costly | https://www.lexisnexis.com/en-us/products/newsdesk.page |
| **Kantar Media** | Media and audience measurement and ad monitoring. **Kantar Media was sold to H.I.G. Capital (2024–25)** *(not verified this session)* | TV, radio, ads | — | Enterprise | Advertisers, agencies | — | https://www.kantarmedia.com |

**Catalog table — competitive & market intelligence (CI/MI)**

| Tool | What it does | Sources | AI features | Pricing | Target users | Strengths / weaknesses | URL |
|---|---|---|---|---|---|---|---|
| **AlphaSense** (+ Tegus) | AI market-intelligence search engine | Broker research, filings, earnings calls, expert transcripts (Tegus), news | Gen-AI search, "Smart Summaries", deep research agents *(vendor site)* | Enterprise | Finance, corporate strategy, consulting | + Unique premium content. − Very expensive | https://www.alpha-sense.com |
| **Crayon** | Tracks competitor websites, pricing, messaging and reviews; battlecards for sales | Web, reviews, social, news, internal intel | AI summarisation and importance scoring *(vendor site)* | Enterprise | Product marketing / CI teams | + Strong on automated collection. − Quote-only | https://www.crayon.co |
| **Klue** | CI enablement: battlecards, win/loss, Salesforce/Slack integration | Web, news, internal field intel | AI ("Compete Agent") summaries *(vendor site)* | Enterprise | B2B SaaS sales/PMM | + Sales enablement. − B2B-tech focus | https://klue.com |
| **Kompyte** (Semrush → Adobe) | Automated competitor tracking (web, ads, social), battlecards | Web, ads, social | AI insights | Quote | Sales/marketing | + Part of Semrush ecosystem. − Future under Adobe unclear | https://www.kompyte.com |
| **Contify** (India/US) | AI market and competitive intelligence platform with newsletters | News, company sites, regulatory, social | NLP tagging, gen-AI summaries *(vendor site)* | Enterprise | Corporate CI teams | + Customisable taxonomy. − Less known in France | https://www.contify.com |
| **Valona Intelligence** (FI; ex-M-Brain) | Market and competitive intelligence platform plus analyst services | News, industry sources, A-INSIGHTS datasets | AI summaries/assistant | Enterprise | Large industrial companies | + Platform plus human analysts | https://valonaintelligence.com |
| **Comintelli Intelligence2day** (SE) | MI platform, "Telli" AI workflow layer | News, internal | Gen-AI (Telli) | Enterprise | Corporate MI | + Knowledge-management heritage | https://www.comintelli.com |
| **CB Insights** | Data on private companies, funding and M&A; tech-market maps | Funding databases, news, patents, earnings | AI analyst / gen-AI Q&A *(vendor site)* | Enterprise | Strategy, VC, corporate innovation | + Startup and market maps. − Pricey | https://www.cbinsights.com |
| **Crunchbase** | Database of companies, funding rounds, people; alerts | Crowdsourced and partner data | AI predictions (e.g. funding/acquisition likelihood) *(vendor site)* | Freemium (limited free; Pro/Business paid) | Students, sales, VC | + Accessible free tier. − Data quality varies | https://www.crunchbase.com |
| **Owler** (Meltwater) | Crowdsourced company profiles, competitor news alerts ("Daily Snapshot") | News, crowdsourced data | — | Freemium | SMB sales, students | + Free competitor news. − Data less reliable | https://www.owler.com |

### Inferences
- French veille platforms now compete less on collection and more on **sovereignty** (EU hosting, Mistral models, SecNumCloud-type arguments) and on dissemination workflows. Generalist LLM tools (§8) increasingly handle the analysis step.
- For L3 students, **Europresse (via the BU)** and **Factiva** (if the school subscribes) are the realistic professional sources. Enterprise CI tools are out of reach, except through free trials.

### Gaps
- I did not verify AMI Software's current ownership or any acquisition by ChapsVision. My search found nothing linking AMI to ChapsVision.
- Kantar Media's sale to H.I.G. Capital, Europresse's current parent (CEDROM-SNi ownership), and Pressedd's status were not verified.
- Sindup's exact pricing: the "~€100/month" figure is a market-reference figure from La Fabrique du Net, **not** a Sindup list price (the page could not be fetched: HTTP 403).
- Crayon and Klue news (acquisitions, prices) were not found in this session.

---

## 5. Patent & scientific watch platforms

### Takeaway
Patent and scientific watch has strong **free public infrastructure**: Espacenet (EPO), Google Patents, WIPO Patentscope and Lens.org for patents; Google Scholar, Semantic Scholar, OpenAlex, arXiv and Dimensions (free tier) for publications. Commercial suites (Orbit/Questel, PatSnap, Derwent/Clarivate, Scopus/Elsevier, Web of Science/Clarivate) add curated data, analytics and, since 2024–25, **generative-AI assistants** (Scopus AI, Web of Science Research Assistant). AI discovery tools (Elicit, Consensus, ResearchRabbit, Connected Papers) are the fastest-changing part. **Litmaps acquired ResearchRabbit in May 2025** and relaunched it in October 2025.

### Cited Findings
- **Web of Science Research Assistant** (Clarivate gen-AI) launched in **September 2024**, after testing that began in December 2023. Clarivate announced **"Web of Science Research Intelligence"** in May 2026 — [Clarivate blog](https://clarivate.com/academia-government/blog/web-of-science-research-assistant-elevates-discovery-with-responsible-ai/); [Clarivate – new features](https://clarivate.com/academia-government/blog/advancing-research-with-ai-new-features-in-the-web-of-science-research-assistant/).
- **Scopus AI** is a paid gen-AI add-on to Scopus. University libraries were rolling out Scopus AI and the WoS Research Assistant in 2024–2025 (e.g. "now available" from April 2025 at one library). Some institutions preferred Scopus AI after trials — [SMU Library](https://library.smu.edu.sg/topics-insights/scopus-ai-now-available); [University of Helsinki](https://www.helsinki.fi/en/helsinki-university-library/follow-news-0/web-science-research-assistant-and-scopus-ai-available-university-helsinki-community); [Aalto](https://www.aalto.fi/en/news/feedback-requested-for-new-ai-tools-scopus-ai-and-web-of-science-research-assistant).
- **ResearchRabbit**: Litmaps (New Zealand) acquired it in **May 2025** (reported on 8 May 2025, financed with a ~$1M round). The combined user base is >2 million. The new ResearchRabbit launched on **30 October 2025** with premium features — [IT Brief NZ](https://itbrief.co.nz/story/litmaps-acquires-researchrabbit-raises-1-million-for-ai); [ResearchRabbit release note](https://www.researchrabbit.ai/releases/welcome-to-the-new-researchrabbit); [Aaron Tay analysis](https://aarontay.substack.com/p/researchrabbits-2025-revamp-iterative). One analyst calls it a "partnership (reported as acquisition)".

**Patent watch**

| Tool (operator) | What it does / features | Coverage | AI features | Pricing | Target users | Strengths / weaknesses | URL |
|---|---|---|---|---|---|---|---|
| **Espacenet** (European Patent Office) | Patent search, families (INPADOC), legal status, CPC classification, machine translation, query export | 150M+ patent documents from 100+ countries *(EPO claims)* | Patent Translate (machine translation) | Free | Students, SMEs, IP professionals | + Official and free. − Few alerts or analytics (use the "My patents list" feature) | https://worldwide.espacenet.com |
| **Google Patents** | Full-text patent search with prior art, including non-patent literature from Google Scholar | 100+ patent offices | Semantic similarity / "similar documents"; machine translation | Free | Everyone | + Fast, full text. − No saved alerts or analytics | https://patents.google.com |
| **WIPO Patentscope** | PCT applications plus national collections; CLIR cross-lingual search; RSS alerts | PCT + 70+ national offices *(WIPO claims)* | WIPO Translate, cross-lingual search | Free | IP students, researchers | + PCT reference, has alerts. − Interface is complex | https://patentscope.wipo.int |
| **Lens.org** (Cambia, non-profit) | Patents linked to scholarly works; collections; alerts; analytics | 150M+ patent records + 270M+ scholarly works *(vendor claims)* | — (open analytics) | Free for public use; paid institutional/commercial | Researchers, tech-transfer offices | + Links patents to science, free alerts. − Commercial use needs a licence | https://www.lens.org |
| **Orbit Intelligence** (Questel, FR) | Professional patent search and analytics, landscaping, monitoring, IP portfolio management | FamPat families, global coverage | "Sophia" AI, semantic search *(vendor site)* | Enterprise | IP departments, patent attorneys | + French leader, strong analytics. − Costly | https://www.questel.com |
| **PatSnap** (SG/CN) | Innovation intelligence: patents, R&D, chemistry/bio data | Patents, literature, market | **Eureka** gen-AI R&D agent *(vendor site)* | Enterprise | Corporate R&D | + AI-native. − Data sovereignty concerns (Chinese ownership) | https://www.patsnap.com |
| **Derwent Innovation** (Clarivate) | Curated Derwent World Patents Index (DWPI) with rewritten abstracts; analytics | Global patents with DWPI enhancement | AI search and summaries *(vendor site)* | Enterprise | Large IP teams | + DWPI quality. − Very costly | https://clarivate.com/products/ip-intelligence/ |
| **INPI data / base brevets** (FR) | French patents and trademarks | France | — | Free | French SMEs, students | + National source | https://data.inpi.fr |

**Scientific watch**

| Tool | What it does | Coverage | AI features | Pricing | Target users | Strengths / weaknesses | URL |
|---|---|---|---|---|---|---|---|
| **Google Scholar** (+ alerts) | Academic search, citation alerts, "My library", author profiles | Very broad, including grey literature | Ranking only | Free | Everyone | + Free alerts on queries and citations. − Opaque, no bulk export | https://scholar.google.com |
| **Scopus** (Elsevier) + **Scopus AI** | Curated abstract and citation database; alerts; analytics; Scopus AI gen-AI summaries | ~100M records *(vendor claims)* | Scopus AI (paid add-on) | Institutional subscription | Universities, researchers | + Curated, bibliometrics. − Paywalled | https://www.scopus.com |
| **Web of Science** (Clarivate) + Research Assistant | Citation index, JCR, alerts; gen-AI assistant since Sept 2024 | Core Collection, curated | WoS Research Assistant | Institutional | Universities | + Historical depth. − Paywalled | https://www.webofscience.com |
| **Semantic Scholar** (Ai2) | Free AI-powered search; TLDR summaries; research feeds; API | 200M+ papers *(vendor claims)* | TLDRs, "Semantic Reader", recommendation feeds | Free | Researchers, students | + Free API, recommendation feeds. − Weaker on humanities | https://www.semanticscholar.org |
| **OpenAlex** (OurResearch) | Open catalogue of scholarly works, authors, institutions, concepts; successor to Microsoft Academic Graph | 250M+ works *(vendor claims)* | Topic classification | Free (CC0); premium API options | Bibliometricians, data scientists | + Fully open data, ideal for big-data projects. − Raw data, needs processing | https://openalex.org |
| **Dimensions** (Digital Science) | Publications, grants, patents, clinical trials, policy documents linked together | Broad linked research data | Dimensions AI assistant *(vendor site)* | Freemium (free web app; paid analytics) | Research managers | + Links grants to patents. − Full features are paid | https://www.dimensions.ai |
| **arXiv** (Cornell) | Preprint server; daily email/RSS listings per category | Physics, math, CS, quantitative biology, quantitative finance, statistics, EE, economics | — | Free | Researchers, AI watch | + Earliest signal for AI/CS research. − Not peer-reviewed | https://arxiv.org |
| **HAL** (CCSD, FR) | French open archive; alerts | French research output | — | Free | French academics | + National open-science infrastructure | https://hal.science |
| **Connected Papers** | Visual graph of related papers built from one seed paper | Semantic Scholar data | Similarity graph | Freemium (a few graphs/month free) | Students starting a literature review | + Very visual. − Limited free use | https://www.connectedpapers.com |
| **ResearchRabbit** (Litmaps since May 2025) | Citation-network discovery, collections, alerts | Semantic Scholar / OpenAlex data | Recommendations; premium tier since Oct 2025 | Freemium (premium added 2025) | Students, researchers | + Easy discovery. − Business model changed after acquisition | https://www.researchrabbit.ai |
| **Litmaps** | Citation maps plus monitoring alerts for new papers | OpenAlex/Crossref | Recommendations | Freemium | Researchers | + Monitoring alerts | https://www.litmaps.com |
| **Elicit** | AI research assistant: finds papers, extracts data into tables, systematic-review workflows, research reports | Semantic Scholar corpus | LLM extraction and summaries | Freemium | Researchers, analysts | + Data extraction. − Paid limits | https://elicit.com |
| **Consensus** | AI search engine answering questions from peer-reviewed papers ("Consensus Meter") | Semantic Scholar corpus | LLM synthesis, deep search | Freemium | Students, health and science | + Answers cite papers. − Risk of oversimplifying | https://consensus.app |

### Inferences
- OpenAlex plus Lens.org (free APIs) is the best basis for a big-data-oriented L3 project on scientific or patent watch, because both allow bulk download and analysis.
- AI assistants on licensed databases (Scopus AI, WoS Research Assistant) are a direct institutional answer to general chatbots. They are generating "grounded" answers only from curated indexes.

### Gaps
- Coverage figures (records counts) above come from vendor claims I recall but did not re-verify this session.
- Questel, PatSnap and Derwent AI product names and pricing were not verified this session.
- Microsoft Academic was retired at the end of 2021 (OpenAlex is its successor). This comes from background knowledge, not verified this session.

---

## 6. SEO / web / market watch (digital competitive intelligence)

### Takeaway
SEO suites double as **digital competitive-watch tools**: competitor traffic, keywords, ads, backlinks and tech stacks. The major 2025–26 event is **Adobe's acquisition of Semrush**, announced in November 2025 (~$1.9B) and **completed on 28 April 2026**. Semrush is being folded into Adobe's "CX Enterprise" around "brand visibility in AI search" (GEO, or Generative Engine Optimization).

### Cited Findings
- **Adobe completed its acquisition of Semrush on 28 April 2026.** It is presented as strengthening Adobe CX Enterprise with search, generative engine optimization (GEO) and agentic-search capabilities. Announced Nov 2025 at ~US$1.9B equity value (secondary source) — [Adobe newsroom](https://news.adobe.com/news/2026/04/adobe-completes-semrush-acquisition); [Business Wire](https://www.businesswire.com/news/home/20260428367638/en/); [DesignRush](https://news.designrush.com/adobe-completes-semrush-acquisition-ai-search-visibility).
- Semrush's first non-search acquisition was **Kompyte (2022)** — see §4 — [Wikipedia – Semrush](https://en.wikipedia.org/wiki/Semrush).

| Tool | What it does | Data | AI features | Pricing | Target users | Strengths / weaknesses | URL |
|---|---|---|---|---|---|---|---|
| **Semrush** (Adobe since Apr 2026) | Keyword research, competitor traffic and keywords, ads, backlinks, ".Trends" market analysis, AI-search visibility tracking (AI Toolkit) | Clickstream panels, crawlers, SERP data | AI visibility / GEO tracking, AI writing *(vendor site)* | Paid-SMB (Pro/Guru/Business; free limited account) | Marketers, SEO, CI | + All-in-one suite. − Expensive; changes coming under Adobe | https://www.semrush.com |
| **Ahrefs** (SG) | Backlinks, keywords, site audit, content explorer, "Brand Radar" for AI mentions | Own crawler (very large link index) | Brand Radar (tracks mentions in AI assistants), AI content helper *(vendor site)* | Paid-SMB (some free webmaster tools) | SEO professionals | + Best-in-class link data. − Credit-based pricing is costly | https://ahrefs.com |
| **Similarweb** (IL; NYSE: SMWB) | Website and app traffic estimates, market share, audience, referral and keyword data | Panel, ISP, public and direct-measurement data | AI agents/insights *(vendor site)* | Freemium (free basic site lookup); enterprise plans | Strategy, investors, marketing | + Market-level view. − Estimates are less accurate for small sites | https://www.similarweb.com |
| **BuiltWith** | Detects website technology stacks and their history; lead lists | Web crawl | — | Freemium (free lookups; paid lists) | Sales, CI, students | + Free lookups for tech watch | https://builtwith.com |
| **Wappalyzer** | Browser extension for technology detection | Web | — | Freemium | Developers, students | + Instant results | https://www.wappalyzer.com |
| **SpyFu** | Competitor PPC/SEO keyword history | SERP/ads data | — | Paid-SMB (low cost) | SMB marketers | + Cheap, long ad history. − US-centric | https://www.spyfu.com |
| **Meta Ad Library / Google Ads Transparency Center** | Public libraries of active ads by advertiser | Meta, Google ads | — | Free | Everyone | + Free ad watch | https://www.facebook.com/ads/library ; https://adstransparency.google.com |

### Inferences
- "GEO / AI visibility" (how often a brand appears in answers from ChatGPT, Gemini or Perplexity) has become a new watch field for 2025–26. SEO vendors (Semrush/Adobe, Ahrefs Brand Radar) and listening vendors are both moving into it.

### Gaps
- I did not re-verify 2026 list prices for Semrush, Ahrefs, Similarweb or SpyFu.

---

## 7. OSINT tools (open-source intelligence)

### Takeaway
OSINT tools focus on **investigation** (people, domains, infrastructure, social accounts) rather than continuous watch. They matter for security, journalism and due diligence. Most are free or open source. Maltego and Hunchly are the main commercial ones. Legal and ethical limits (GDPR in France) are essential when teaching them.

| Tool | What it does | Data sources | AI features | Pricing | Target users | Strengths / weaknesses | URL |
|---|---|---|---|---|---|---|---|
| **Maltego** (DE) | Link analysis graph; "transforms" pull data from many sources | DNS, WHOIS, social, breach and threat-intel data via hubs | AI-assisted investigations *(vendor site)* | Freemium (Community Edition limited) → Pro/Enterprise | Cyber investigators, journalists | + Visual link analysis. − Learning curve, paid data hubs | https://www.maltego.com |
| **SpiderFoot** | Automated OSINT scanner (200+ modules) for domains, IPs, emails | DNS, WHOIS, search engines, breach DBs, Shodan | — | Open source (free); commercial "HX" version acquired by Intel 471 *(not verified)* | Pentesters, CTI | + Automation, free. − Noisy results | https://github.com/smicallef/spiderfoot |
| **Shodan** | Search engine for internet-connected devices and services (banners, ports, vulnerabilities); monitoring alerts | Internet-wide scans | — | Freemium (one-time membership, paid API plans) | Security, researchers | + Unique IoT/infrastructure visibility | https://www.shodan.io |
| **Censys** | Similar internet-asset search and attack-surface management | Internet scans, certificates | AI assistant *(vendor site)* | Freemium/Enterprise | Security | + Certificate data | https://censys.com |
| **theHarvester** | Command-line tool collecting emails, subdomains, hosts and names from public sources | Search engines, PGP servers, DNS, APIs | — | Free (open source, in Kali Linux) | Pentesters | + Quick reconnaissance | https://github.com/laramies/theHarvester |
| **OSINT Framework** | Web directory (tree) of free OSINT resources by category | Links to other tools | — | Free | Beginners | + Good map of the field. − Some links are dead | https://osintframework.com |
| **Hunchly** | Browser extension that automatically captures and timestamps every page visited during an investigation | Web pages visited | — | Paid (annual licence) | Investigators, journalists | + Evidence chain of custody | https://hunch.ly |
| **Bellingcat Online Investigation Toolkit** | Curated toolkit (open source) | Links | — | Free | Journalists, students | + Maintained by practitioners | https://bellingcat.gitbook.io/toolkit |

### Gaps
- No OSINT-specific verification was done this session (SpiderFoot/Intel 471 ownership, Maltego pricing tiers). Descriptions rest on vendor and project pages.

---

## 8. Curation, capitalisation & dissemination tools

### Takeaway
After collection, veilleurs **curate** (select, annotate), **capitalise** (store in a searchable knowledge base) and **disseminate** (newsletters, portals). Free or freemium tools cover all three: Raindrop.io and Diigo for bookmarking, Pearltrees and Scoop.it for curated public collections, Notion and Obsidian for knowledge bases, and Substack, Mailchimp, Brevo, Sendinblue or Curebot/Sindup newsletters for dissemination. Pocket's 2025 shutdown (§1) shows the risk of depending on one tool and why the ability to export data matters.

| Tool | What it does | AI features | Pricing | Target users | Strengths / weaknesses | URL |
|---|---|---|---|---|---|---|
| **Raindrop.io** | Bookmark manager: collections, tags, full-text search (Pro), permanent copies, sharing | AI suggestions/tagging (Pro) *(vendor site)* | Freemium (Pro ~$3/mo *(vendor site, unverified)*) | Students, veilleurs | + Clean UI; a main Pocket replacement ([TechCrunch](https://techcrunch.com/2025/05/27/read-it-later-app-pocket-is-shutting-down-here-are-the-best-alternatives)). − Collaboration limited | https://raindrop.io |
| **Diigo** | Social bookmarking with highlights and annotations, groups | — | Freemium | Educators, researchers | + Annotation. − Product is ageing | https://www.diigo.com |
| **Pearltrees** (FR) | Visual collections ("pearls") of links, files and notes; widely used in French education | — | Freemium; "Pearltrees Éducation" offers | Teachers, students | + French, visual. − Niche | https://www.pearltrees.com |
| **Scoop.it** (FR) | Topic curation pages; historically a veille-dissemination favourite. The business moved towards B2B content curation | AI curation suggestions *(vendor site)* | Freemium | Marketers, educators | Current product status not verified this session | https://www.scoop.it |
| **Notion** | All-in-one workspace: databases for veille sheets, web clipper, sharing, wikis | **Notion AI** (Q&A over the workspace, summaries, AI agents) | Freemium (AI included in Business plans *(vendor site)*) | Students, teams | + Very flexible databases. − Cloud-only, can get messy | https://www.notion.com |
| **Obsidian** | Local-first Markdown knowledge base with links, graph view, plugins (RSS, web clipper) | AI via community plugins | Free for personal use; paid Sync/Publish | Power users, researchers | + Data stays local and portable. − Collaboration limited | https://obsidian.md |
| **Zotero** | Reference manager with web connector, groups, notes, RSS feeds | Plugins (AI summaries) | Free (open source); paid storage | Students, researchers | + Standard for academic veille, free | https://www.zotero.org |
| **Readwise Reader** | Read-later app plus highlights, RSS, newsletters; "Ghostreader" AI | GPT-based Ghostreader | Paid (trial) | Knowledge workers | + Merges reading and capture | https://readwise.io/read |
| **Newsletter tools**: Substack, Mailchimp, Brevo (FR, ex-Sendinblue), Revue (*closed by Twitter in 2023*), Beehiiv | Disseminate veille digests | AI writing assistants | Freemium | Veilleurs disseminating | Brevo is French and GDPR-friendly | https://substack.com ; https://www.brevo.com ; https://www.beehiiv.com |
| **Automation**: Zapier, Make, n8n, IFTTT | Glue between RSS, alerts and Slack/Notion/email; LLM summarisation steps | LLM nodes (OpenAI, Mistral, Claude) | Freemium; n8n can be self-hosted | Technical veilleurs | + Lets you build your own AI veille pipeline (e.g. RSS → LLM summary → newsletter) | https://zapier.com ; https://www.make.com ; https://n8n.io |

### Gaps
- Not verified this session: Scoop.it's current status, Raindrop's Pro price, Notion's AI packaging in 2026, and the Revue shutdown (Twitter closed Revue in January 2023, from memory).

---

## 9. AI-era veille tools (2024–2026) and how they change the market

### Takeaway
Since December 2024, **"Deep Research" agents** (Google Gemini, OpenAI ChatGPT, Perplexity, later Anthropic Claude) can turn a question into a sourced, multi-page synthesis in minutes. This automates the *analysis/synthesis* step of the veille cycle, which used to be manual. Incumbents responded by adding gen-AI assistants and agents (Feedly Leo/AI, Meltwater, Brandwatch, Talkwalker, Brand24 with MCP, Scopus AI, WoS Research Assistant, Factiva, AlphaSense). They are also consolidating, and repositioning around **licensed or proprietary data, sovereignty, and continuous monitoring**, which one-shot LLM research does not provide.

### Cited Findings
- **Google Gemini Deep Research** launched on **11 December 2024**, first available to paid Gemini Advanced users — [summary of launch coverage via search; see OpenAI/TechCrunch comparisons](https://techcrunch.com/2025/02/15/perplexity-launches-its-own-freemium-deep-research-product/).
- **OpenAI deep research** was announced on **2 February 2025** as an agent that "uses reasoning to synthesize large amounts of online information and complete multi-step research tasks". It started with Pro users and reached Plus users on 25 February 2025. It scored 26.6% on Humanity's Last Exam (vendor-reported) — [OpenAI – Introducing deep research](https://openai.com/index/introducing-deep-research/); [Bloomberg](https://www.bloomberg.com/news/articles/2025-02-03/openai-releases-ai-agent-aimed-at-speeding-up-online-research).
- **Perplexity Deep Research** launched on **14–15 February 2025** as freemium: free users get limited daily queries and Pro users unlimited. It completes most tasks in under 3 minutes and scored 21.1% on Humanity's Last Exam (vendor-reported) — [TechCrunch](https://techcrunch.com/2025/02/15/perplexity-launches-its-own-freemium-deep-research-product/); [Simon Willison](https://simonwillison.net/2025/Feb/16/introducing-perplexity-deep-research/).
- Incumbent AI integrations confirmed this session: Feedly AI Feeds and Market/Threat Intelligence ([Feedly docs](https://docs.feedly.com/article/140-what-is-the-difference-between-feedly-basic-pro-and-teams)); **Brand24 MCP support on all plans** ([Brand24](https://brand24.com/pricing.md)); KB Crawl using **Mistral** ([Archimag](https://www.archimag.com/tags/kb-crawl)); Web of Science Research Assistant (Sept 2024) and Scopus AI ([Clarivate](https://clarivate.com/academia-government/blog/web-of-science-research-assistant-elevates-discovery-with-responsible-ai/)); Comintelli "Telli AI" ([Inderes](https://www.inderes.fi/releases/comintelli-repositions-for-the-age-of-ai-with-new-brand-and-website)); Adobe/Semrush built around "agentic AI brand visibility" ([Adobe](https://news.adobe.com/news/2026/04/adobe-completes-semrush-acquisition)); ChapsVision buying Sinequa for RAG ([Business Wire](https://www.businesswire.com/news/home/20241118794850/en/ChapsVision-Strengthens-AI-Capabilities-With-Sinequa-Acquisition-and-Completes-New-US90M-Funding-Round)).

**AI veille assistants — catalog**

| Tool | What it does for veille | Sources | Pricing model | Strengths / weaknesses | URL |
|---|---|---|---|---|---|
| **Perplexity** (Search, Deep Research, Spaces, scheduled tasks) | Answer engine with citations; Deep Research reports; "Spaces" for topic collections | Live web, some academic and finance sources | Freemium (Pro paid) | + Fast, citations by default. − Source quality varies; publisher-licensing disputes | https://www.perplexity.ai |
| **ChatGPT search / deep research / scheduled tasks / agent** (OpenAI) | Web search with citations; deep research reports; scheduled tasks can act as recurring watch | Live web, uploaded files, connectors | Freemium (Plus/Pro/Team/Enterprise) | + Strongest synthesis. − Can hallucinate citations; not continuous monitoring by default | https://chatgpt.com |
| **Gemini Deep Research** (Google) | Multi-step research reports; integrates Google Workspace | Google Search index, Drive/Gmail | Freemium (Google AI plans) | + Google index, Workspace export | https://gemini.google.com |
| **Claude Research** (Anthropic) | Agentic web plus connected-tools research with citations (launched in 2025 *(from background knowledge, not verified this session)*) | Web, Google Workspace, connectors (MCP) | Paid plans (Pro/Max/Team/Enterprise) | + Long-context analysis, MCP connectors | https://claude.ai |
| **Microsoft Copilot (Researcher agent)** | Research agent across the web and M365 data | Web plus tenant data | M365 Copilot licence | + Combines internal and external sources | https://copilot.microsoft.com |
| **Mistral Le Chat** (FR) | Chat plus web search and research mode; European alternative | Web, AFP news partnership *(not verified this session)* | Freemium | + European/sovereign. − Smaller ecosystem | https://chat.mistral.ai |
| **Feedly AI / Leo** | Continuous AI filtering of feeds (see §1) | RSS + Feedly sources | Pro+/Enterprise | + Continuous, structured | https://feedly.com/ai |
| **NotebookLM** (Google) | Grounded Q&A, summaries and "audio overviews" over your own collected sources | User-uploaded sources | Free / Google AI plans | + Answers only from your own corpus, which suits the capitalisation step | https://notebooklm.google |

### Inferences
- **How the market is changing (synthesis of the findings above):**
  1. **Collection is becoming a commodity.** Any LLM with web search can find news. What vendors defend is *licensed or premium data* (Factiva, AlphaSense/Tegus, Brandwatch's social archive, Scopus/WoS) and *hard-to-reach sources* (KB Crawl's deep-web crawling).
  2. **Analysis is being automated.** Deep-research agents and in-product assistants generate syntheses. The human veilleur's role moves towards framing questions, validating sources, and checking for hallucinations and bias.
  3. **Continuous vs one-shot.** LLM deep research is mostly *one-shot*, while veille is *continuous*. Hybrid set-ups are appearing: scheduled tasks, MCP connectors (Brand24), automation pipelines (n8n/Make with LLM steps).
  4. **Consolidation and platformisation.** M&A in 2018–2026 (Cision–Brandwatch, Hootsuite–Talkwalker, Onclusive–Digimind, Meltwater–Linkfluence, AlphaSense–Tegus, ChapsVision–Sinequa, Adobe–Semrush) builds suites that bundle data with AI.
  5. **New watch object: AI answers themselves.** "AI visibility / GEO" tracking (Semrush/Adobe, Ahrefs Brand Radar) means watching what LLMs say about a brand.
  6. **Sovereignty argument in France/EU.** Mistral-based features (KB Crawl) and the French group ChapsVision position themselves as European alternatives.

### Gaps
- No independent, quantitative study of how many veille professionals have adopted LLM deep research was found this session (ADBS/Archimag surveys not retrieved).
- I did not confirm Claude Research's launch date, the Mistral–AFP partnership, or Microsoft Researcher agent details this session.
- Gemini Deep Research's 11 Dec 2024 date comes from search-result summaries rather than Google's own blog post.

### Cross-category gaps & methodological notes (for the report writer)
- **Verification scope.** These were verified this session from primary or reputable sources: the Netvibes retirement; the Pocket shutdown; Hootsuite–Talkwalker; Cision–Brandwatch (closed 1 Jun 2021); the Meltwater 2021 deals (Linkfluence, Klear, Owler); Onclusive–Digimind (Jul 2022) and the Onclusive Social rebrand (Oct 2024); Ipsos–Synthesio (Oct 2018); Mynewsdesk–Mention (Aug 2018); Semrush–Kompyte (Feb 2022); Adobe–Semrush (closed 28 Apr 2026); AlphaSense–Tegus (closed 8 Jul 2024); ChapsVision–Qwam/Geotrend/Sinequa; Valona = ex-M-Brain; Litmaps–ResearchRabbit (May 2025); the Deep Research launch dates; and the prices of Visualping, Distill, Brand24, Awario, Inoreader and Feedly's intelligence products.
- **Not verified this session:** most per-tool feature details marked *(vendor site)*, enterprise prices, the status of Scoop.it, Pressedd, Kantar Media and Europresse ownership, AMI Software ownership, SpiderFoot ownership, and Omnivore's shutdown.
- **Brief corrections:** "Valona (ex-Comintelli)" is wrong, since Valona is ex-M-Brain and Comintelli is a separate competitor. "Wiztrust" is a press-release certification tool, not a veille tool. "Meltwater Radarly" is accurate: Radarly was Linkfluence's product, which Meltwater bought in 2021. Netvibes should be presented as **discontinued (June 2025)**.
- The French comparison sites La Fabrique du Net, Codeur and Digitiz may carry sponsored rankings. Their pages also returned HTTP 403 to automated fetching, so I relied on search snippets.
- Useful French veille references to cite in the report (not fetched this session): Actulligence (https://www.actulligence.com), Outils Froids (https://outilsfroids.net), Archimag (https://www.archimag.com), ADBS (https://www.adbs.fr).
