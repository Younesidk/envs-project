# Data Collection & Ingestion Tools for Big Data Monitoring (Veille) and Analytics

> **Reading key.** Items tagged **[V]** were checked against a live web source during this research session (late November 2026). Untagged items cite the official project or vendor page, and the descriptions come from documentation known as of mid-2026. They are very likely still accurate, but re-check GitHub stars, prices and versions before you quote them in a deliverable. Prices change often, so treat every price as indicative.

---

## 1. Web scraping libraries & frameworks (code-based)

### Takeaway
For a student project, the default Python stack is still **Requests/HTTPX + BeautifulSoup/lxml** for static pages. Use **Scrapy** for structured multi-page crawls, **Playwright** for JavaScript-heavy sites, and **trafilatura** to extract clean article text. Since 2024, "LLM-ready" scrapers that output Markdown for RAG/LLM pipelines have become a distinct category (**Firecrawl**, AGPL-3.0, managed API plus self-hosted option; **Crawl4AI**, Apache-2.0, pure Python). They are popular, but they add cost or complexity that a classic monitoring pipeline often does not need.

### Cited Findings

| Tool | Purpose / how it works | Language | License | Strengths | Weaknesses | Veille use case | URL |
|---|---|---|---|---|---|---|---|
| **Requests** (+ HTTPX as async alternative) | HTTP client that sends GET/POST, handles sessions, headers and cookies. Does not parse HTML or run JS. | Python | Apache-2.0 | Simplest possible start, ubiquitous | No JS rendering, synchronous (HTTPX/aiohttp give async) | Polling RSS feeds, JSON endpoints, static news pages | https://requests.readthedocs.io / https://www.python-httpx.org |
| **BeautifulSoup 4** | HTML/XML parse tree navigated with CSS selectors or find(). Uses html.parser, lxml or html5lib as backend | Python | MIT | Forgiving with broken HTML, beginner-friendly | Slower than raw lxml, parsing only | Extracting titles/dates/links from a list of monitored pages | https://www.crummy.com/software/BeautifulSoup/ |
| **lxml** | C-based (libxml2/libxslt) parser with XPath and CSS selectors | Python | BSD-3 | Very fast, full XPath 1.0 | Less tolerant API, compiled dependency | High-volume parsing, XML/RSS/sitemaps | https://lxml.de |
| **Scrapy** | Asynchronous crawling framework (Twisted). Spiders yield requests and items, which then pass through middlewares, item pipelines and feed exports (JSON/CSV/S3). Built-in throttling (AutoThrottle), robots.txt obedience and caching | Python | BSD-3 (maintained by Zyte) | Production-grade, concurrency, huge ecosystem (scrapy-playwright, Scrapy Cloud) | Learning curve, no JS by default | Scheduled crawl of 50–5,000 competitor/news pages with deduplicated item pipeline | https://scrapy.org / https://github.com/scrapy/scrapy |
| **Selenium** | Drives real browsers through the W3C WebDriver protocol (Grid for parallelism). Originally built for testing | Java, Python, JS, C#, Ruby… | Apache-2.0 | Mature, many languages, real browser | Slow, heavy, easy for anti-bot systems to fingerprint | Legacy JS sites, sites needing login/clicks | https://www.selenium.dev |
| **Playwright** | Microsoft browser-automation library driving Chromium, Firefox and WebKit. Auto-waits, network interception, headless mode | Node/TS, Python, Java, .NET | Apache-2.0 | Modern, fast, reliable waits, multi-browser | Heavier than HTTP scraping, still detectable | Scraping SPAs (React/Vue), infinite scroll, screenshots for evidence | https://playwright.dev / https://github.com/microsoft/playwright |
| **Puppeteer** | Google's Node library controlling Chrome/Chromium through the DevTools Protocol (Firefox support through WebDriver BiDi) | Node/TS | Apache-2.0 | Tight Chrome integration, PDF/screenshot generation | Mostly JS ecosystem, Chrome-centric | JS-site scraping in Node pipelines | https://pptr.dev |
| **Crawlee** | Apify's crawling and scraping framework that unifies HTTP (Cheerio/BeautifulSoup) and browser (Playwright/Puppeteer) crawlers. Has request queues, autoscaling, proxy rotation and session/fingerprint management | Node/TS and Python (Crawlee for Python, 2024) | Apache-2.0 | Built-in anti-blocking helpers, deploys to Apify | Younger Python version | Robust crawls of sites with mild anti-bot protection | https://crawlee.dev / https://github.com/apify/crawlee |
| **Colly** | Fast callback-based scraping framework in Go (OnHTML, OnRequest). Supports rate limits and parallelism | Go | Apache-2.0 | Single-binary speed, low memory | Go-only, no JS | High-throughput crawler in a Go stack | https://go-colly.org / https://github.com/gocolly/colly |
| **trafilatura** | Main-text and metadata extraction (title, author, date) from HTML. Also handles feeds and sitemaps discovery, with output in TXT/JSON/XML/Markdown | Python | Apache-2.0 (relicensed from GPL in v1.8) | Benchmark-leading article-extraction quality, used in academic corpora | Extraction only, no JS | Turning scraped news pages into clean text for NLP/sentiment | https://trafilatura.readthedocs.io / https://github.com/adbar/trafilatura |
| **newspaper4k** | Maintained fork of the abandoned newspaper3k. Article download, parse, NLP keywords/summary | Python | MIT | One-call article objects, Google News helper | Smaller community, quality varies by site | Quick news-article ingestion prototype | https://github.com/AndyTheFactory/newspaper4k |
| **Firecrawl** **[V]** | API that takes URL(s) and returns clean Markdown/JSON. Endpoints for scrape, crawl, map, search and LLM "extract". Handles JS and proxies | TypeScript service; SDKs Python/Node | Self-hosted repo **AGPL-3.0**; managed cloud is commercial | LLM-ready output, very popular (estimates range ~140k–195k GitHub stars, figures conflict) | Credit costs, AGPL constraints for SaaS reuse | Feeding monitored pages into an LLM summariser/RAG | https://www.firecrawl.dev / https://github.com/firecrawl/firecrawl — [openalternative](https://openalternative.co/compare/crawl4ai/vs/firecrawl), [Apify blog](https://blog.apify.com/crawl4ai-vs-firecrawl/) |
| **Crawl4AI** **[V]** | Async Python crawler built on Playwright. Outputs LLM-friendly Markdown and supports CSS/XPath/LLM extraction strategies | Python | Apache-2.0 | Free, local, no API key, ~62k–87k stars (sources conflict) | You run the browsers and proxies yourself | Self-hosted LLM-ready crawling on a student budget | https://github.com/unclecode/crawl4ai — [openalternative](https://openalternative.co/compare/crawl4ai/vs/firecrawl), [Bright Data blog](https://brightdata.com/blog/ai/crawl4ai-vs-firecrawl.md) |
| Other LLM-oriented scrapers | **ScrapeGraphAI** (LLM-graph-based extraction, Python, MIT); **Jina Reader** (prefix `r.jina.ai/` to get Markdown); **browser-use** / **Stagehand** (LLM agents driving browsers) | Python / TS | Mostly MIT / Apache; Jina has a commercial API | Natural-language extraction, resilient to layout changes | Slower, token cost, non-deterministic | Extracting fields from heterogeneous sites without writing selectors | https://github.com/ScrapeGraphAI/Scrapegraph-ai · https://jina.ai/reader · https://github.com/browser-use/browser-use · https://github.com/browserbase/stagehand |

- **[V] Firecrawl pricing (late 2026):** the free plan gives 1,000 credits/month with no card required. The entry "Hobby" plan is about $16–19/month for ~5,000 credits. Third-party sources conflict on the higher tiers (Standard ~$83, Growth/Business ~$333, Scale ~$599/month). — [Firecrawl pricing](https://www.firecrawl.dev/pricing); [eesel.ai](https://www.eesel.ai/blog/firecrawl-pricing); [costbench](https://www.costbench.com/compare/apify-vs-firecrawl/)
- **[V]** Firecrawl is positioned as a managed API with a self-hostable OSS core. Crawl4AI is a library for developers building their own pipelines. Both produce LLM-ready Markdown. — [Apify blog](https://blog.apify.com/crawl4ai-vs-firecrawl/); [Firecrawl vs Crawl4AI](https://www.firecrawl.dev/alternatives/firecrawl-vs-crawl4ai)
- **[V]** One aggregator estimates that 500k pages cost ~$250 DIY with Crawl4AI versus $333/month managed with Firecrawl. This is a single unverified source. — [openalternative](https://openalternative.co/compare/crawl4ai/vs/firecrawl)

### Inferences
- A sensible L3 architecture uses an HTTP client and trafilatura for ~80% of news/blog sources, with Playwright as a fallback only for JS-rendered pages, because browser scraping is roughly 10× more resource-intensive and easier to detect.
- Scrapy is the best fit if the project must show "Big Data" characteristics (concurrency, pipelines, feed export to S3/Kafka). The scrapy-playwright plugin covers JS pages within the same framework.
- Note the AGPL licence before building a public service on self-hosted Firecrawl. Crawl4AI (Apache-2.0) is legally simpler.

### Gaps
- Exact current GitHub star counts were not verified directly on GitHub. Aggregator figures diverge widely (Firecrawl 142k vs 195k), so check github.com before citing.
- No independent benchmark from 2026 comparing extraction quality of trafilatura vs newspaper4k vs LLM extractors was retrieved.

---

## 2. No-code / SaaS scraping platforms

### Takeaway
SaaS scrapers fall into three groups:
- **Visual point-and-click tools:** Octoparse, ParseHub, WebScraper.io, Browse AI.
- **Developer platforms or marketplaces:** Apify, Zyte.
- **Proxy and unblocking infrastructure plus datasets:** Bright Data, ScraperAPI.

Diffbot is an outlier. It uses computer vision/ML to extract structured entities automatically and sells a Knowledge Graph. Most have a free tier that is enough for a student prototype.

### Cited Findings

| Platform | What it is / how it works | Model & pricing (indicative) | Strengths | Weaknesses | Veille use case | URL |
|---|---|---|---|---|---|---|
| **Apify** **[V]** | Cloud platform running "Actors" (serverless scrapers, thousands pre-built in Apify Store, e.g. Google Maps, Instagram, TikTok scrapers). SDK in JS/Python, built on Crawlee. Scheduling, datasets, webhooks, API | Commercial cloud (Crawlee is OSS). **Free plan: $5 prepaid usage/month** (~3,300 simple fetches); paid plans up to ~$999/month; Actors billed per event or compute unit | Huge ready-made catalogue, API-first, integrates with n8n/Make/Zapier | Costs can climb with browser Actors; quality of community Actors varies | Scheduled social/news/review scraping without maintaining infrastructure | https://apify.com — [Apify vs Firecrawl](https://blog.apify.com/firecrawl-vs-apify/), [Capterra](https://www.capterra.com/p/150854/Apify/pricing/) |
| **Octoparse** | Desktop and cloud point-and-click scraper with templates, cloud extraction, scheduling, IP rotation | Freemium; paid Standard/Professional tiers (see page) | No code, templates for popular sites | Windows/Mac client, limited logic, vendor lock-in | Non-programmers monitoring e-commerce prices or listings | https://www.octoparse.com/pricing |
| **ParseHub** | Desktop visual scraper handling JS, AJAX and pagination. Runs on ParseHub servers | Free (limited projects/pages), paid tiers | Handles dynamic sites visually | Slower runs, limited free tier | Small one-off data collection | https://www.parsehub.com/pricing |
| **WebScraper.io** | Chrome/Firefox extension that builds "sitemaps" (selector graphs). Cloud version adds scheduling, proxies, API | Extension free; Cloud subscription plans | Free for local use, easy | Browser-bound locally, fragile selectors | Students quickly prototyping a scraper | https://webscraper.io/pricing |
| **Bright Data** | Largest proxy network (residential/mobile/ISP/datacenter), Web Unlocker, Scraping Browser, SERP API, ready-made datasets and marketplace | Commercial, pay-as-you-go per GB / per 1k requests / per record | Scale, unblocking, datasets | Expensive, ethical scrutiny of residential proxies | Large-scale price/brand monitoring on heavily protected sites | https://brightdata.com/pricing |
| **Zyte** (ex-Scrapinghub) | Company behind Scrapy. **Zyte API** (unblocking, headless rendering, AI extraction of products/articles), Scrapy Cloud hosting | Commercial; pay per request, tiered by site difficulty | Native Scrapy integration, automatic extraction | Pricing varies by site difficulty | Hosting and unblocking Scrapy spiders in production | https://www.zyte.com/pricing/ |
| **ScraperAPI** | Proxy/unblocking API: send a URL, it handles proxies, CAPTCHAs and JS rendering, and returns HTML or structured endpoints | Commercial, credit-based, free trial | Very simple integration with Requests | Less control, credits multiply on hard sites | Making a Requests/BS4 script robust to blocking | https://www.scraperapi.com/pricing/ |
| **Browse AI** | No-code "robots" trained by recording clicks. Monitors pages for changes and sends alerts. Integrations with Sheets/Zapier | Freemium, credit-based | Built-in **change monitoring** and alerting | Limited complex logic | Competitor-website change detection (a classic veille need) | https://www.browse.ai/pricing |
| **Diffbot** | AI/computer-vision extraction APIs (Article, Product, Discussion…) plus a web-scale **Knowledge Graph** and Natural Language API | Commercial (free/trial tier for limited use) | No selectors needed, entity-rich data | Costly at scale, black-box | Entity and organisation monitoring, news knowledge graph | https://www.diffbot.com/pricing/ |

- **[V]** Apify's pricing differs structurally from Firecrawl. Each plan includes prepaid platform usage, and each Actor charges per event or compute unit. One guide suggests Firecrawl credits are competitive under ~500k pages/month while Apify compute units scale better for millions of lightweight pages or heavy anti-bot needs. — [use-apify.com](https://use-apify.com/blog/firecrawl-pricing-2026); [Apify blog](https://blog.apify.com/firecrawl-vs-apify/)

### Inferences
- For a veille project, **Browse AI or a scheduled Apify Actor** can stand in for a hand-written scraper on difficult sites. The academically more valuable path is still a custom Scrapy/Playwright pipeline, because it shows understanding of the mechanics.
- Proxy/unblocking SaaS (Bright Data, ScraperAPI, Zyte API) only matters once anti-bot measures block a polite crawler. Using them to get around a site's explicit refusal raises legal and ethical issues (see section 8).

### Gaps
- Current exact prices for Octoparse, ParseHub, WebScraper.io, Bright Data, Zyte, ScraperAPI, Browse AI and Diffbot were not re-verified in this session. Use the pricing URLs given.
- I found no reliable source on court outcomes for SaaS scraping vendors (e.g. Bright Data vs Meta/X) in this session. This is a gap for the legal section.

---

## 3. Large-scale crawlers & web archives

### Takeaway
Few student projects need to *run* a web-scale crawler. It is usually smarter to *consume* open web-scale datasets:
- **Common Crawl:** petabytes of WARC data, free on AWS.
- **Wayback Machine:** CDX API for historical snapshots.
- **GDELT:** global news events, updated every 15 minutes.

The Apache crawlers are all alive:
- **Nutch** is active.
- **StormCrawler** became an Apache top-level project in June 2025.
- **Heritrix** remains the archival-grade crawler of the Internet Archive.

### Cited Findings

| Tool / dataset | Purpose / how it works | Language / format | License / access | Status (late 2026) | Veille use case | URL |
|---|---|---|---|---|---|---|
| **Apache Nutch** | Batch web crawler built on Hadoop MapReduce (inject → generate → fetch → parse → updatedb). Pluggable parsing (Tika) and indexing to Solr/Elasticsearch | Java | Apache-2.0 | Active Apache TLP (Nutch was the origin of Hadoop) | Building a domain-specific search index of thousands of sites | https://nutch.apache.org |
| **Apache StormCrawler** **[V]** | SDK for building low-latency, **continuous/streaming** crawlers on Apache Storm. Modules for URL frontier, OpenSearch/Solr, WARC | Java | Apache-2.0 | **Graduated to Apache TLP, announced 3 June 2025** (incubation started 19 March 2024) | Continuous re-crawling of news sites for near-real-time monitoring | https://stormcrawler.apache.org — [ASF announcement](https://news.apache.org/foundation/entry/the-apache-software-foundation-announces-two-new-top-level-projects), [Incubator page](https://incubator.apache.org/projects/stormcrawler.html) |
| **Heritrix 3** | Internet Archive's archival crawler. Writes WARC files and is configured through Spring beans with a web UI | Java | Apache-2.0 | Maintained by Internet Archive | Archiving a corpus of sites for longitudinal study | https://github.com/internetarchive/heritrix3 |
| **Common Crawl** | Non-profit that publishes regular (roughly monthly) crawls of billions of pages as WARC (raw), WAT (metadata) and WET (text). Includes a URL index (CDX) and columnar index (Parquet, queryable with Athena/Spark/DuckDB) | WARC/Parquet on AWS S3 Open Data | Free (Common Crawl Terms of Use) | Active | Historical analysis of how a topic is covered across the web; building NLP corpora | https://commoncrawl.org · https://index.commoncrawl.org |
| **Internet Archive / Wayback Machine** | 800B+ archived pages. **CDX Server API** (list captures of a URL), **Availability API**, "Save Page Now" | HTTP APIs | Free, rate-limited | Active | Proving when a web page changed; recovering deleted content | https://web.archive.org · https://archive.org/developers/ |
| **GDELT Project** | Monitors broadcast, print and web news worldwide in 100+ languages. Event Database (CAMEO-coded events), Global Knowledge Graph (themes, persons, organisations, tone), updated **every 15 minutes**. Available as raw CSV dumps, DOC/GEO/TV APIs and **Google BigQuery** | CSV/JSON, BigQuery | Free/open for research | Active (GDELT 2.0) | Country/topic risk monitoring, media-tone dashboards, event detection | https://www.gdeltproject.org · https://api.gdeltproject.org/api/v2/doc/doc |

### Inferences
- For a Big Data module, **GDELT on BigQuery** (SQL over billions of rows, with a free tier) or **Common Crawl Parquet indexes with DuckDB/Spark** give real "volume" without the ethics and maintenance burden of crawling.
- Running Nutch or StormCrawler is justified only if the project's point *is* the crawler. Otherwise Scrapy is lighter.

### Gaps
- I did not re-verify current Common Crawl crawl sizes or Internet Archive capture counts for 2026, nor whether Internet Archive APIs fully recovered after the October 2024 cyberattack. The figure "800B+" is approximate and should be checked on archive.org.
- GDELT's update cadence (15 min) and language coverage come from the project site and were not re-fetched.

---

## 4. Data APIs commonly used for monitoring

### Takeaway
The social-media API landscape has closed up sharply since 2023:
- **X** is now **pay-per-use** ($0.005 per post read, cap 3M reads/month, enterprise for more).
- **Reddit** requires **explicit approval** for every new API client (Responsible Builder Policy, Nov 2025).
- **Meta killed CrowdTangle** (14 Aug 2024) for a vetted, academic-only Content Library.
- **Google's Custom Search JSON API is closed to new customers** and ends on **1 Jan 2027**.

The open exceptions are **Bluesky** (free, unauthenticated firehose/Jetstream), **Mastodon**, news-event datasets (GDELT) and open-data/scholarly APIs (OpenAlex, World Bank, Eurostat, data.gouv.fr, EPO OPS).

### Cited Findings

**Social media APIs**
- **[V] X/Twitter API:** "pay-per-usage pricing with no subscriptions". You buy credits in the Developer Console. Listed rates are **Post read $0.005/resource, User read $0.010, Post create $0.015/request, Post create with URL $0.200, Owned reads $0.001**. Pay-per-use plans are **capped at 3 million Post reads per monthly billing cycle**, higher volume requires Enterprise (no public price), and resources are deduplicated within a 24-hour UTC window. — [X docs – Pricing](https://docs.x.com/x-api/getting-started/pricing)
- **[V]** X began testing pay-per-use in October 2025 — [TechCrunch](https://techcrunch.com/2025/10/21/x-is-testing-a-pay-per-use-pricing-model-for-its-api/). Pay-per-use replaced the $200/month Basic entry plan — [Open Terms Archive](https://opentermsarchive.org/en/memos/x-replaces-its-dollar200-entry-level-api-plan-with-a-pay-per-use-model/); [heise](https://heise.de/-11169806). Legacy Basic ($200/mo) and Pro ($5,000/mo) are no longer offered to new sign-ups and the free tier has been discontinued, according to [Postproxy](https://www.postproxy.dev/blog/x-api-pricing-2026/). Blotato reports legacy Basic moved to pay-per-use after 1 June 2026 ([Blotato](https://www.blotato.com/blog/twitter-api-pricing)); this is single-source. Enterprise estimates of ~$42k+/month are unofficial.
- **[V] Reddit API:** Since the **Responsible Builder Policy (November 2025)**, new Data API clients need Reddit's explicit approval before accessing any data. Commercial use requires written approval and a contract, and there is no public rate card. The often-cited **$0.24 per 1,000 calls** is the 2023 announced rate. — [data365](https://data365.co/blog/reddit-api-pricing); [redditapis.com](https://www.redditapis.com/blogs/reddit-data-api-2026). One source claims that on 30 Sep 2026 Reddit announced public Data API access ends in March 2027. This is **unconfirmed** and the sources have commercial interests — [redditapis.com](https://www.redditapis.com/blogs/reddit-api-pricing-2026).
- **YouTube Data API v3:** free with a Google Cloud project. The default quota is **10,000 units/day**, and a `search.list` call costs 100 units while simple reads cost 1. Quota increases go through an audit form. — https://developers.google.com/youtube/v3/getting-started · https://developers.google.com/youtube/v3/determine_quota_cost
- **[V] Meta – CrowdTangle shutdown:** Meta shut down CrowdTangle on **14 August 2024**, citing EU DSA data-access requirements. Its replacement, the **Meta Content Library (MCL)** and Content Library API, is restricted to academic and non-profit researchers vetted through **ICPSR (University of Michigan)**, which excludes most newsrooms. Only "several hundred" researchers were let in, compared with tens of thousands of CrowdTangle users. The API runs only in a Meta-provided or approved virtual clean room, with export limits. — [TechCrunch](https://techcrunch.com/2024/08/15/meta-shut-down-crowdtangle-a-tool-for-tracking-disinformation-heres-how-its-replacement-compares); [NPR](https://www.npr.org/2024/08/14/nx-s1-5074143/meta-shutters-tool-used-to-fight-disinformation-despite-outcry/page/2); [Tech Policy Press](https://techpolicy.press/researchers-consider-the-impact-of-metas-crowdtangle-shutdown); [Social Media Lab](https://socialmedialab.ca/2024/03/25/a-first-look-at-metas-new-content-library-and-content-library-api/). Official page: https://transparency.meta.com/researchtools/meta-content-library
- **[V] Bluesky / AT Protocol:** The raw **firehose** is the protocol's event stream, and **anyone can connect without authentication**. It is binary (CBOR/CAR). **Jetstream** consumes the firehose from a Relay and re-streams it as **plain JSON over a WebSocket**, filterable by collection (e.g. `app.bsky.feed.post`) or by repository (DID). Bluesky's guidance is to use the raw firehose only if you need every record or must verify repository state, and Jetstream "for nearly everything else". Jetstream is not formally part of the protocol. An August 2026 announcement describes **Jetstream v2 with network replay** and a new SDK. — [atproto.com – Introducing Jetstream](https://atproto.com/blog/jetstream); [Bluesky docs – firehose](https://docs.bsky.app/docs/advanced-guides/firehose); [atproto – Streaming data](https://atproto.com/guides/streaming-data); [bsky.network Jetstream docs](https://bsky.network/docs/jetstream)
- **Mastodon API:** REST and WebSocket streaming API exposed per instance (decentralised). Public timelines and hashtags are often readable without auth, and default rate limits are 300 requests per 5 minutes per account/IP. There is no global firehose, so coverage depends on the instances you query. — https://docs.joinmastodon.org/api/ · https://docs.joinmastodon.org/api/rate-limits/

**News APIs**

| API | Model | Free tier | Paid (indicative) | Notes | URL |
|---|---|---|---|---|---|
| **NewsAPI.org** **[V]** | Aggregated headlines/articles from ~150k sources (metadata + snippet, not full text) | Developer: $0, **100 req/day, 24-h delay, 1-month history, dev only (no staging/production)** | Business **$449/month**, 250k req/month, real time, 5-year search | Free tier legally unusable for a public product | https://newsapi.org/pricing — [geekflare](https://geekflare.com/guides/global-news-api/), [apicostcalc](https://apicostcalc.com/newsapi.html) |
| **GNews** **[V]** | News search API | 100 req/day, 12-h delay, non-commercial | ~€49.99/month (1,000 req/day) | — | https://gnews.io/pricing — [apidog](https://apidog.com/blog/free-news-api/) |
| **Mediastack** **[V]** | apilayer news API (REST/JSON) | Sources conflict: 100 or 500 calls/month | From ~$9.99–24.99/month (sources conflict) | Verify on site | https://mediastack.com/pricing |
| **Event Registry / NewsAPI.ai** | Full-text news with event clustering, entity/concept annotation, sentiment, 60+ languages | Limited trial tokens | Token-based commercial plans | Strong for event-level veille | https://newsapi.ai · https://eventregistry.org |
| **GDELT DOC 2.0 API** | Free full-text-indexed news search (last 3 months), timelines, tone | Free | — | See section 3 | https://api.gdeltproject.org/api/v2/doc/doc |

**Search APIs**
- **[V] Google Custom Search JSON API:** "This API is not available for new customers". Existing customers have until **1 January 2027**, when the service is discontinued. Google points to **Vertex AI Search** (site-restricted, up to 50 domains), and there is no self-serve full-web option for new customers. — [Google developers overview](https://developers.google.com/custom-search/v1/overview?hl=en); [Bright Data](https://brightdata.com/blog/web-data/google-search-api); [Brave](https://brave.com/learn/google-api-shutdown/). Sources conflict on the closure date: Jan 20 2026 per [Apify blog](https://blog.apify.com/google-custom-search-api-alternative/), versus 2025 per [Octoparse](https://www.octoparse.com/blog/google-official-search-api).
- **SerpAPI:** commercial API that scrapes and parses Google/Bing/Baidu/YouTube results into JSON, with a small free monthly quota and paid plans. Alternatives include the Brave Search API, Bright Data SERP API and Firecrawl `/search`. — https://serpapi.com/pricing · https://brave.com/search/api/

**Open data, scholarly and patent APIs**

| Source | Access | Notes | URL |
|---|---|---|---|
| **data.gouv.fr** | Free REST API (datasets, resources). French public data under Licence Ouverte/Etalab 2.0 | Also api.gouv.fr catalogue of State APIs | https://www.data.gouv.fr/fr/apidoc/ · https://api.gouv.fr |
| **Eurostat** | Free SDMX 2.1/3.0 and JSON-stat APIs, bulk download | Python: `eurostat`, `pandasdmx`/`sdmx1` | https://ec.europa.eu/eurostat/web/user-guides/data-browser/api-data-access |
| **World Bank** | Free Indicators API v2 (JSON/XML), ~16k+ indicators | Python: `wbgapi` | https://datahelpdesk.worldbank.org/knowledgebase/articles/889392 |
| **OpenAlex** | Open catalogue of scholarly works, authors, institutions, topics. REST API and full snapshot (CC0). Replaces Microsoft Academic Graph | Ideal for scientific/technology watch (bibliometrics) | https://openalex.org · https://docs.openalex.org |
| **EPO OPS (Open Patent Services)** | REST API to EPO data (bibliographic, family, legal status, full text). Free registration with a weekly fair-use quota (historically 4 GB/week), paid above | Core for technology/patent watch | https://www.epo.org/en/searching-for-patents/data/web-services/ops |

### Inferences
- Budget for a student: **X** at $0.005/read means 100k posts cost ~$500, which is unrealistic for most L3 projects. **Bluesky Jetstream** (free, real-time JSON) is the best social stream to demonstrate a streaming pipeline (WebSocket → Kafka → storage → dashboard).
- Free tiers of NewsAPI/GNews forbid production use. For a public demo, GDELT DOC API or RSS feeds with trafilatura are legally cleaner and free.
- Any project relying on Google Custom Search must migrate before 1 Jan 2027 (Brave Search API, SerpAPI, or SearXNG self-hosted).
- For EU researchers, DSA Article 40 vetted-researcher access is the emerging legal route to platform data, replacing goodwill tools like CrowdTangle.

### Gaps
- Could not confirm the claimed Reddit Data API sunset (March 2027) from an official Reddit source. Treat it as rumour until r/redditdev or redditinc.com confirms.
- OpenAlex's 2025–2026 changes to API-key requirements or premium pricing, if any, were not verified. Check docs.openalex.org.
- Current EPO OPS free quota and SerpAPI free-tier size were not re-verified.
- Changes to MCL access after 2024 (e.g. extension to journalists or DSA-driven changes) were not researched.

---

## 5. Ingestion, streaming & messaging

### Takeaway
**Apache Kafka** remains the de facto event-streaming backbone. **Kafka 4.0 (March 2025)** removed ZooKeeper entirely (KRaft only) and introduced early-access "Queues for Kafka". **Confluent was acquired by IBM (closed 17 March 2026, ~$11B).**

The main options around it:
- **Redpanda:** a Kafka-API-compatible, ZooKeeper-free C++ alternative.
- **Pulsar and RabbitMQ:** different trade-offs.
- **Managed cloud equivalents:** Kinesis, Pub/Sub, Event Hubs.

On the collection edge, **Fluent Bit/Vector/Logstash** ship logs and events, **NiFi** offers visual flow-based routing, and **Debezium** does change data capture.

Two legacy Hadoop tools have different fates:
- **Sqoop was retired to the Apache Attic in 2021.**
- **Flume was not retired.** It moved under Apache Logging Services in 2023, but is little used for new projects.

### Cited Findings

| Tool | Purpose / how it works | Language | License / pricing | Status | Veille use case | URL |
|---|---|---|---|---|---|---|
| **Apache Kafka** **[V]** | Distributed, partitioned, replicated commit log. Producers write to topics, consumer groups read with offsets, data is retained for replay. Ecosystem: Kafka Connect (source/sink connectors), Kafka Streams | Java/Scala | Apache-2.0 | **4.0 (18 Mar 2025)** is the first major release running entirely without ZooKeeper (KRaft default). 3.9 is the bridge release. Queues (KIP-932, share groups) were early access in 4.0, preview in 4.1, and production-ready in 4.2 per later notes | Buffer between scrapers/API collectors and processing (Spark/Flink) and storage | https://kafka.apache.org — [4.0 announcement](https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/), [InfoQ](https://www.infoq.com/news/2025/04/kafka-4-kraft-architecture), [AWS blog](https://aws.amazon.com/blogs/big-data/announcing-in-place-zookeeper-to-kraft-cluster-upgrades-for-amazon-msk/) |
| **Confluent** (Platform / Cloud) **[V]** | Commercial Kafka distribution and fully managed Confluent Cloud (Schema Registry, ksqlDB, Flink, 120+ connectors) | — | Commercial; Cloud usage-based (free trial credits) | **IBM completed acquisition 17 Mar 2026**, $31/share cash, ~$11B EV; announced Dec 2025 | Managed Kafka without operations | https://www.confluent.io — [IBM newsroom](https://newsroom.ibm.com/2026-03-17-ibm-completes-acquisition-of-confluent,-making-real-time-data-the-engine-of-enterprise-ai-and-agents) |
| **Apache Pulsar** | Pub/sub and queue in one. Compute (brokers) is separated from storage (Apache BookKeeper), with native multi-tenancy, geo-replication and tiered storage | Java | Apache-2.0 | Active TLP (StreamNative commercial) | Multi-tenant streaming at scale | https://pulsar.apache.org |
| **RabbitMQ** | Message broker (AMQP 0-9-1, AMQP 1.0, MQTT, STOMP) with exchanges/queues routing. Also "Streams" for log-style replay | Erlang | MPL-2.0 (Broadcom/VMware Tanzu commercial) | Active | Task queues between scraper workers (e.g. with Celery) | https://www.rabbitmq.com |
| **Redpanda** | Kafka-API-compatible streaming engine in C++ (thread-per-core, Raft, no ZooKeeper/JVM). Includes Redpanda Connect (ex-Benthos) | C++ | Community Edition source-available (BSL 1.1); Enterprise/Cloud commercial | Active | Lightweight single-binary Kafka for a laptop or student cluster | https://www.redpanda.com · https://github.com/redpanda-data/redpanda |
| **Amazon Kinesis Data Streams / Firehose** | Managed streams (shards or on-demand). Firehose delivers to S3/Redshift/OpenSearch | — | Pay per shard-hour/GB | Active | Serverless ingestion on AWS | https://aws.amazon.com/kinesis/ |
| **Google Cloud Pub/Sub** | Global managed pub/sub, push/pull, at-least-once (exactly-once option). BigQuery subscriptions | — | Pay per TiB (free tier 10 GiB/month) | Active | Streaming into BigQuery for GDELT-style analytics | https://cloud.google.com/pubsub |
| **Azure Event Hubs** | Managed event ingestion with a **Kafka-protocol endpoint**, Capture to Blob/ADLS | — | Throughput/Processing units | Active | Kafka-compatible ingestion on Azure | https://azure.microsoft.com/products/event-hubs |
| **Apache NiFi** | Visual, flow-based dataflow tool (processors, connections, back-pressure, **data provenance**). Originated at the NSA. NiFi 2.x adds Python processors and requires Java 21 | Java | Apache-2.0 (Cloudera DataFlow commercial) | Active TLP | Drag-and-drop pipeline: GetHTTP/InvokeHTTP → transform → PutKafka/PutS3 with lineage | https://nifi.apache.org |
| **Apache Flume** **[V]** | Agent-based log collection (source → channel → sink) into HDFS/HBase | Java | Apache-2.0 | **Not retired.** Became part of Apache **Logging Services** in Nov 2023. Low activity and largely superseded by Kafka Connect/Fluent Bit | Legacy Hadoop log ingestion only | https://logging.apache.org/flume/ — [Logging Services blog](https://logging.apache.org/blog/2023/11/17/flume-joins-logging-services.html) |
| **Apache Sqoop** **[V]** | Bulk import/export between RDBMS and HDFS/Hive via MapReduce | Java | Apache-2.0 | **Retired.** Board voted 16 Jun 2021 to terminate, moved to **Apache Attic** (July 2021). Cloudera still ships it in CDP | Do not use for new projects; use Spark JDBC, Airbyte or Debezium | [Attic page](https://attic.apache.org/projects/sqoop.html) — [Microsoft migration guide](https://learn.microsoft.com/en-us/azure/architecture/guide/hadoop/apache-sqoop-migration) |
| **Logstash** | Elastic's server-side pipeline (input → filter (grok, mutate) → output). Part of the ELK stack | JRuby/Java | Elastic License 2.0 / SSPL, plus AGPLv3 option since 2024 | Active | Parsing logs or scraped JSON into Elasticsearch/OpenSearch | https://www.elastic.co/logstash |
| **Fluentd** | Unified logging layer with 500+ plugins, JSON-based routing | Ruby/C | Apache-2.0, **CNCF graduated** | Active | Cloud-native log aggregation | https://www.fluentd.org |
| **Fluent Bit** | Lightweight C log/metric/trace processor and forwarder (edge, Kubernetes) | C | Apache-2.0 (CNCF, under Fluentd umbrella) | Very active | Low-footprint collection agent | https://fluentbit.io |
| **Vector** | High-performance observability pipeline (sources → transforms (VRL) → sinks), by Datadog | Rust | MPL-2.0 | Active | Routing events to Kafka/ClickHouse/S3 | https://vector.dev |
| **Debezium** | **Change Data Capture**: reads database transaction logs (Postgres WAL, MySQL binlog, MongoDB, Oracle, SQL Server) and emits row-level change events, usually through Kafka Connect, Debezium Server or the embedded engine | Java | Apache-2.0 (Red Hat-sponsored) | Active | Streaming changes from an app database (e.g. tracked items) into analytics | https://debezium.io |

### Inferences
- For an L3 demo of the "velocity" V of Big Data, a typical stack is Bluesky Jetstream or a scraper → **Redpanda or Kafka in KRaft mode (single Docker container)** → Spark Structured Streaming/Flink or a Python consumer → database/Elasticsearch → dashboard. KRaft-only Kafka 4.x makes local setup much simpler than the old ZooKeeper-based tutorials.
- Many textbooks and online courses still teach Flume/Sqoop. Note that Sqoop is in the Attic and Flume is effectively legacy, and justify modern replacements (Kafka Connect, Debezium, Airbyte).
- The IBM-Confluent and Fivetran-dbt consolidations (see section 6) suggest that open-source cores (Apache Kafka, dbt Core) are the safer choice for long-term skills.

### Gaps
- Whether Debezium's governance moved to a foundation (e.g. Commonhaus) in 2024–2025 was not verified.
- Current Redpanda licence specifics (BSL change dates) and Logstash's exact licence options were not re-verified this session.
- NiFi latest 2.x version number not verified.

---

## 6. ELT/ETL & data integration

### Takeaway
Since ~2020, ELT has replaced classic ETL: tools *load* raw data into a warehouse or lakehouse first and *transform* in SQL afterwards, with **dbt**. Open-source options are **Airbyte** (connector platform), **dlt** (Python library), **Meltano** (Singer-based) and **Apache Hop** (visual ETL, fork of Kettle). Commercial leaders are **Fivetran** (merged with **dbt Labs, completed 1 June 2026**) and **Informatica** (acquired by Salesforce). **Talend Open Studio was discontinued on 31 January 2024**, and a community fork, **Talaxie**, continues it.

### Cited Findings

| Tool | Purpose / how it works | Language | License / pricing | Status | Veille use case | URL |
|---|---|---|---|---|---|---|
| **Airbyte** | ELT platform with hundreds of source/destination connectors (APIs, DBs, files), a Connector Builder (low-code YAML/UI), incremental sync and CDC. Self-host (Docker/K8s, `abctl`) or Cloud | Java/Python (connectors any language via Docker protocol) | Core under **Elastic License v2**; many connectors MIT; Cloud credit/volume-based; free self-hosted | Very active | Syncing APIs (GitHub, RSS, Google Sheets, social APIs) into Postgres/BigQuery | https://airbyte.com · https://github.com/airbytehq/airbyte |
| **Fivetran** **[V]** | Fully managed ELT with 500+ connectors and automatic schema handling. Priced by **Monthly Active Rows (MAR)** | — | Commercial (free tier for low MAR) | **Completed merger with dbt Labs on 1 June 2026** (announced Oct 2025, all-stock). Combined company "Fivetran + dbt Labs", George Fraser CEO, Tristan Handy President, 100k+ data teams | Enterprise-grade SaaS ingestion without operations | https://www.fivetran.com — [Fivetran press release](https://www.fivetran.com/press/fivetran-dbt-labs-complete-merger-to-create-the-data-infrastructure-for-trusted-ai-agents), [TechTarget](https://www.techtarget.com/data-technologies/news/366643590/Fivetran-DBT-Labs-complete-merger-to-form-data-layer-for-AI) |
| **Meltano** | CLI/"DataOps" framework around the **Singer** spec (taps → targets), with the MeltanoHub connector registry | Python | MIT | Active, community-maintained | Code-first, Git-versioned ELT | https://meltano.com · https://hub.meltano.com |
| **dlt (dlthub)** | Python library: `pip install dlt`. Turns any Python generator or REST API into a normalised, schema-evolving load into DuckDB/Postgres/BigQuery/Snowflake/files, with incremental loading and a declarative REST API source | Python | Apache-2.0 (dltHub commercial platform on top) | Very active | **Ideal for students:** write the API/scraper in Python, then `dlt` handles schema, incremental state and loading | https://dlthub.com · https://github.com/dlt-hub/dlt |
| **Talend Open Studio** **[V]** | Eclipse-based visual ETL that generated Java code | Java | Was Apache/GPL | **Discontinued 31 Jan 2024** by Qlik (announced Nov 2023). No patches; installers no longer distributed. Community fork **Talaxie** | Avoid for new work | [Qlik page](https://www.qlik.com/us/products/talend-open-studio) — [Rivery](https://rivery.io/data-learning-center/talend-open-studio-was-discontinued-what-you-need-to-know/), [Le Monde Informatique](https://www.lemondeinformatique.fr/publi_info/lire-fin-de-talend-open-studio-quels-changements-pour-les-entreprises-1021.html) |
| **Pentaho Data Integration (Kettle)** | Visual ETL (Spoon designer, transformations/jobs) by Hitachi Vantara | Java | Developer/Community edition plus commercial Enterprise | Active (commercial focus) | Classic visual ETL in older enterprise courses | https://pentaho.com |
| **Apache Hop** | "Hop Orchestration Platform", a fork and rewrite of Kettle. Visual pipelines/workflows, runs locally or on Spark/Flink/Dataflow through Apache Beam | Java | Apache-2.0 | Active Apache TLP | Free open-source alternative to Talend/Pentaho for visual ETL | https://hop.apache.org |
| **Informatica** (IDMC, PowerCenter) | Enterprise data-integration, quality and MDM suite (cloud IDMC) | — | Commercial (IPU consumption pricing) | Salesforce announced the acquisition in May 2025 (see Gaps) | Large-enterprise context only | https://www.informatica.com |
| **AWS Glue** | Serverless Spark/Python ETL, Data Catalog, crawlers that infer schemas, Glue Studio visual editor | Python/Scala (PySpark) | Pay per DPU-hour | Active | Cataloguing and transforming scraped data in S3 | https://aws.amazon.com/glue/pricing/ |
| **Azure Data Factory** | Managed orchestration/ETL with 90+ connectors, mapping data flows (Spark) and Copy activity. Also part of Microsoft Fabric Data Factory | — | Pay per activity run / DIU-hour | Active | Azure-centric pipelines | https://azure.microsoft.com/products/data-factory |
| **dbt** (Core / Cloud / Fusion) | The "T" of ELT: SELECT-based SQL models compiled into tables/views in the warehouse. Tests, docs, lineage, Jinja macros | SQL + Jinja (Core in Python; new Fusion engine in Rust) | **dbt Core Apache-2.0**; dbt Cloud commercial; Fusion source-available | Now part of Fivetran (see above) | Turning raw scraped/API tables into clean, tested analytics marts | https://www.getdbt.com · https://github.com/dbt-labs/dbt-core |

- **[V]** Qlik said existing Talend Open Studio software "will continue to operate but without ongoing maintenance and security patches", and Qlik support staff stopped providing installers. — [Qlik community](https://community.qlik.com/t5/Installing-and-Upgrading/Download-Talend-Open-Studio/m-p/2470340); [Rivery](https://rivery.io/data-learning-center/talend-open-studio-was-discontinued-what-you-need-to-know/)

### Inferences
- The lightest modern stack for a student veille project is **Python collector → dlt → DuckDB/Postgres → dbt Core → dashboard (Metabase/Superset/Streamlit)**, all free and local. Airbyte is worth it when many SaaS connectors are needed.
- Talend skills from older courses should be translated to **Apache Hop** (same visual paradigm, open source).
- The Fivetran–dbt merger is worth watching. dbt Core remains Apache-2.0, but future innovation appears to be going into the Fusion engine and the commercial platform.

### Gaps
- Salesforce–Informatica: the deal was announced May 2025 and is reportedly completed (Nov 2025), but this was not verified in this session.
- Exact current Airbyte connector count, Airbyte Cloud pricing and Fivetran MAR free-tier thresholds were not verified.
- Meltano's current ownership/governance (2024–2025 changes) was not verified.

---

## 7. Workflow orchestration & low-code automation

### Takeaway
Orchestrators schedule and monitor multi-step pipelines (collect → load → transform → alert):
- **Apache Airflow** (3.0 released April 2025) is the industry standard.
- **Dagster** (asset-centric) and **Prefect** (Pythonic, dynamic) are the modern Python alternatives.
- **Kestra** (declarative YAML) and **Mage** (notebook-style) are newer.
- **Luigi** is in maintenance mode.

For veille automation without heavy code, **n8n** (fair-code, self-hostable for free), **Node-RED** and **Huginn** (open-source "IFTTT" agents for monitoring) are strong. **Zapier/Make** are convenient but paid SaaS.

### Cited Findings

| Tool | Purpose / how it works | Language | License / pricing | Strengths | Weaknesses | Veille use case | URL |
|---|---|---|---|---|---|---|---|
| **Apache Airflow** | DAGs of tasks defined in Python, scheduler and executors (Local/Celery/K8s), web UI, hundreds of provider operators. **Airflow 3.0 (Apr 2025)** adds a new React UI, DAG versioning, Task SDK/remote execution and event-driven scheduling (assets) | Python | Apache-2.0; managed: AWS MWAA, GCP Cloud Composer, Astronomer | Industry standard, huge ecosystem | Heavy to run locally, scheduler overhead | Daily DAG: scrape → load → dbt run → email/Slack digest | https://airflow.apache.org |
| **Dagster** | Asset-based orchestration ("software-defined assets"), with lineage, type checks, partitions and sensors | Python | Apache-2.0; Dagster+ cloud commercial | Data-aware, great local dev UI, dbt integration | Different mental model | Modelling each monitored source as an asset with freshness policies | https://dagster.io · https://github.com/dagster-io/dagster |
| **Prefect** | Python-native flows/tasks with decorators, dynamic workflows, retries, caching. Prefect 3 is open source | Python | Apache-2.0; Prefect Cloud freemium | Minimal boilerplate, easy start | Fewer built-in integrations than Airflow | Turning an existing scraping script into a scheduled, retried flow in minutes | https://www.prefect.io · https://github.com/PrefectHQ/prefect |
| **Luigi** | Spotify's batch pipeline library (tasks with `requires()`/`output()` targets) | Python | Apache-2.0 | Simple dependency resolution | **Maintenance mode**, no built-in scheduler | Legacy only | https://github.com/spotify/luigi |
| **Mage** | Notebook-like UI for building pipelines (blocks in Python/SQL/R), streaming and batch | Python | Apache-2.0 (Mage Pro commercial) | Friendly UI for students | Smaller community | Interactive pipeline building | https://www.mage.ai · https://github.com/mage-ai/mage-ai |
| **Kestra** | Declarative **YAML** orchestration, event-driven (webhooks, file, Kafka triggers), with 600+ plugins and a UI editor | Java (tasks in any language) | Apache-2.0; Enterprise commercial | Language-agnostic, event triggers | Younger ecosystem | Event-driven veille flows (new RSS item → enrich → notify) | https://kestra.io · https://github.com/kestra-io/kestra |
| **n8n** **[V]** | Node-based workflow automation (400+ integrations, HTTP Request node, cron, webhooks, AI-agent nodes, code nodes in JS/Python) | TypeScript | **Sustainable Use License (fair-code, not OSI open source, created 2022)**: free to self-host for internal use, not to resell as a hosted service. `.ee.` files are under an Enterprise licence. Cloud tiers roughly €20–24 (Starter) / ~$50–60 (Pro) / ~$800 (Business)/month; figures conflict | Self-host free, visual and code-friendly, popular for veille/RSS/AI summarisation | Licence restrictions for SaaS resale; SSO/Git versioning only in paid tiers | RSS + scraping → LLM summary → Notion/Slack/email newsletter | https://n8n.io — [n8n licence docs](https://docs.n8n.io/n8n-community-license/sustainable-use-license), [Activepieces](https://www.activepieces.com/blog/n8n-license-fair-code-community-enterprise-2026), [dev.to teardown](https://dev.to/beton/n8n-pricing-teardown-2026-4oa) |
| **Zapier** | SaaS automation ("Zaps": trigger → actions) with 7,000+ app integrations | — | Commercial, freemium, task-based | Easiest, largest catalogue | Costly at volume, limited logic, no self-hosting | Simple alerts (new Google Alert / RSS → email) | https://zapier.com/pricing |
| **Make** (ex-Integromat) | Visual scenario builder with routers, iterators and data mapping | — | Commercial, freemium, operations/credits-based | Cheaper and more flexible than Zapier | SaaS only | Multi-step veille scenarios with branching | https://www.make.com/en/pricing |
| **Node-RED** | Flow-based, browser-based programming for IoT/events (MQTT, HTTP, WebSocket nodes) | Node.js | Apache-2.0 (OpenJS Foundation) | Free, lightweight, great for streams | Less suited to large data | Real-time stream handling (e.g. Jetstream WebSocket → filter → DB) | https://nodered.org |
| **Huginn** | Self-hosted "agents" that watch websites, RSS and APIs, detect changes and send digests (an open-source IFTTT) | Ruby on Rails | MIT | Built for monitoring: WebsiteAgent, RssAgent, digest/email agents | Older stack, slower development | Website change detection and daily digest email | https://github.com/huginn/huginn |

- **[V]** n8n Community Edition "operates under n8n's Sustainable Use License — neither MIT, Apache, nor OSI-approved". Sources **disagree** on whether hosting n8n for clients is allowed without a commercial agreement. Read the licence text before any commercial use. — [Activepieces](https://www.activepieces.com/blog/n8n-license-fair-code-community-enterprise-2026); [SSD Nodes](https://www.ssdnodes.com/learn/n8n-sustainable-use-license-explained); [n8n docs](https://docs.n8n.io/n8n-community-license/sustainable-use-license)

### Inferences
- For an L3 project:
  - **Prefect or Dagster** give a professional orchestration layer with the least setup.
  - **Airflow** is the safest CV keyword, and Airflow 3's assets make it more data-aware.
  - **n8n self-hosted** is the fastest way to deliver a working veille workflow (collection, LLM summary, newsletter) and can complement a coded pipeline.
- Huginn and Browse AI are the most monitoring-specific tools in this list (change detection plus alerts).

### Gaps
- Latest Airflow 3.x minor version, Dagster/Prefect release numbers and current star counts were not verified this session.
- Official n8n pricing page not fetched. The cloud prices above conflict across third-party sources.

---

## 8. Best practices & constraints (rate limiting, robots.txt, anti-bot, proxies, ethics/legal, data quality, deduplication, scheduling)

### Takeaway
Responsible collection means the following:
- Prefer official APIs, feeds and open datasets.
- Respect **robots.txt (RFC 9309)** and terms of service.
- Throttle requests and identify your bot.
- Avoid personal data or minimise it under the **GDPR**.
- Remember that the EU text-and-data-mining exceptions (DSM Directive Art. 3/4) let rights-holders **opt out** in machine-readable form.

Technically, robust pipelines are **idempotent, incremental, deduplicated and monitored**. Anti-bot systems (Cloudflare, DataDome, Akamai) increasingly block automated and AI crawlers by default, so escalating to residential proxies should be a conscious, justified decision.

### Cited Findings
- **robots.txt** was standardised as **RFC 9309 (Robots Exclusion Protocol, IETF, September 2022)**. It is advisory, not access control, and `Crawl-delay` is not part of the standard. — https://www.rfc-editor.org/rfc/rfc9309.html
- **Scrapy built-ins** for politeness: `ROBOTSTXT_OBEY`, `DOWNLOAD_DELAY`, `CONCURRENT_REQUESTS_PER_DOMAIN`, **AutoThrottle** (adapts delay to server latency), HTTP cache. — https://docs.scrapy.org/en/latest/topics/autothrottle.html · https://docs.scrapy.org/en/latest/topics/settings.html
- **API rate limits:**
  - X caps pay-per-use at 3M post reads/month and lets you set a spending limit per cycle. — [X docs](https://docs.x.com/x-api/getting-started/pricing) **[V]**
  - YouTube allows 10,000 units/day by default. — https://developers.google.com/youtube/v3/determine_quota_cost
  - Mastodon allows 300 requests/5 min by default. — https://docs.joinmastodon.org/api/rate-limits/
- **Bluesky Jetstream** filtering by collection/DID reduces bandwidth compared with the full firehose, a good example of filtering at the source. — [atproto.com](https://atproto.com/blog/jetstream) **[V]**
- **EU copyright – TDM:** Directive (EU) 2019/790 (DSM) **Art. 3** allows text and data mining for research organisations. **Art. 4** allows TDM for any purpose unless rights-holders have reserved rights "in an appropriate manner, such as machine-readable means". — https://eur-lex.europa.eu/eli/dir/2019/790/oj
- **GDPR applies to scraped personal data** (names, handles, posts). CNIL has published guidance on web scraping, including for AI training under legitimate interest (2025). — https://www.cnil.fr/fr/technologies/intelligence-artificielle-ia (CNIL AI recommendations hub)
- **DSA Article 40** creates a vetted-researcher data-access regime for very large online platforms. Meta cited DSA requirements when replacing CrowdTangle. — [TechCrunch](https://techcrunch.com/2024/08/15/meta-shut-down-crowdtangle-a-tool-for-tracking-disinformation-heres-how-its-replacement-compares) **[V]**; regulation text https://eur-lex.europa.eu/eli/reg/2022/2065/oj
- **Anti-bot trend:** Cloudflare announced in July 2025 that it blocks AI crawlers by default for new domains and launched "Pay per crawl". — https://blog.cloudflare.com/content-independence-day-no-ai-crawl-without-compensation/
- **Data quality and deduplication techniques** (from tool docs):
  - X deduplicates billed resources within 24 h **[V]** ([X docs](https://docs.x.com/x-api/getting-started/pricing)).
  - Scrapy's default `RFPDupeFilter` drops repeated request fingerprints (https://docs.scrapy.org/en/latest/topics/settings.html#dupefilter-class).
  - dlt supports `merge` write disposition with primary keys for idempotent upserts (https://dlthub.com/docs/general-usage/incremental-loading).
  - trafilatura has built-in duplicate-segment detection (https://trafilatura.readthedocs.io).

**Checklist for a monitoring pipeline (synthesised from the above sources):**

| Concern | Practice | Tools |
|---|---|---|
| Source choice | API/RSS/open dataset > scraping; check ToS | GDELT, OpenAlex, Jetstream, RSS |
| Politeness | Obey robots.txt, identify User-Agent with contact, 1 req/s/domain baseline, back off on 429/503 (honour `Retry-After`) | Scrapy AutoThrottle, `tenacity`/`backoff` libs |
| Anti-bot | Try a headless browser only when needed; residential proxies only if legally justified | Playwright, Crawlee, Zyte API/ScraperAPI |
| Incrementality | Store last-seen IDs/timestamps/ETags; conditional GET (`If-Modified-Since`) | dlt incremental, Airbyte incremental sync |
| Deduplication | URL canonicalisation, content hashing (SHA-256), near-duplicate detection (SimHash/MinHash) | `datasketch` (MinHash LSH), Scrapy dupefilter |
| Data quality | Schema validation, null/date checks, freshness tests | dbt tests, Great Expectations / Soda, Pydantic |
| Scheduling & observability | Cron-like schedules, retries, alerting on failures | Airflow, Prefect, Dagster, Kestra, n8n |
| Legal & ethics | Minimise personal data, pseudonymise handles, document purpose (GDPR Art. 5), respect TDM opt-outs | — |

### Inferences
- For an academic veille project, the strongest defence of a collection design is: official APIs and open datasets first, polite scraping of public non-personal content second, and documented ethical/GDPR reasoning. Explicitly avoid bypassing paywalls and logins.
- Free real-time social data is now scarce (X paid, Reddit gated, Meta research-only), so Bluesky, Mastodon and GDELT are the pragmatic sources for a "social listening" demo in 2026–2027.

### Gaps
- No primary legal source was fetched on recent scraping case law (e.g. hiQ v. LinkedIn final outcome, Meta/X v. Bright Data 2024 rulings, Ryanair cases in the EU). The legal section here is intentionally brief and not legal advice.
- The specific CNIL guidance page on scraping and legitimate interest (2025) was not fetched. The URL given is the CNIL AI hub, so locate the exact fiche there.
- The Cloudflare July 2025 announcement URL was not re-fetched this session.
