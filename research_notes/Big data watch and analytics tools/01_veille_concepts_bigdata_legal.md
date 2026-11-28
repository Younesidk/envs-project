# Veille (information watch) in the Big Data era: concepts, typologies, methodology, legal and ethical framework

*Research notes, compiled 28 November 2026. For an L3 project on "les outils de veille et analyse de données dans le big data". English text, with French terms in parentheses. Every sourced claim has a link. Items marked **[background]** come from general domain knowledge and were **not** re-checked against a source in this session. Verify them before citing in graded work.*

---

## 1. What is "veille", how do the English terms map to it, and how does it relate to "intelligence économique"?

### Takeaway
"Veille" is the continuous, iterative, active monitoring of an organisation's environment to anticipate change (AFNOR XP X50-053, 1998). "Intelligence économique" (IE, Martre report 1994) is the wider umbrella: coordinated search, processing and distribution of useful information, plus protection and influence. Veille is the information-gathering core of IE. The English terms roughly line up as follows: environmental scanning ≈ veille environnementale/stratégique; technology watch ≈ veille technologique; competitive intelligence (CI) ≈ veille concurrentielle plus analysis; strategic/economic intelligence ≈ intelligence économique; OSINT = intelligence produced from open sources, originally a military and government discipline.

### Cited Findings
**AFNOR XP X50-053 (veille standard)**
- AFNOR XP X50-053, dated April 1998, is titled "Prestations de veille – Prestations de veille et prestations de mise en place d'un système de veille". AFNOR's catalogue lists it as **cancelled ("Standard Cancelled")**. Flag this as outdated if you cite it, although its definition is still the one most quoted in French courses. — [AFNOR Boutique, XP X50-053](https://www.boutique.afnor.org/fr-fr/norme/xp-x50053/prestations-de-veille-prestations-de-veille-et-prestations-de-mise-en-place-dun-systeme-de-veille/fa047502/15855); [English catalogue page](https://www.boutique.afnor.org/en-gb/standard/xp-x50053/watch-services-watch-services-and-watch-system-introduction-services/fa047502/15855)
- Definition attributed to the standard (secondary citation): veille is "une activité continue et en grande partie itérative visant à une surveillance active de l'environnement technologique, commercial, etc., pour en anticiper les évolutions". — [Weka, "Typologie de la veille"](https://www.weka.fr/administration-locale/base-documentaire/management-strategique-de-l-information-t2-wk330/typologie-de-la-veille-sl6305118/presentation-generale-des-differents-types-de-veille-nv17801122491.html) (this session saw a search summary, not the full standard text)
- In 2004, six years after launch, the standard was still "expérimentale" and practitioners were reluctant to apply it. It was described as unique of its kind in Europe. The same paper diagrams the standard's process: defining surveillance axes, then identifying sources, and so on. — [Kengen, VSST 2004 (PDF)](https://atlas.irit.fr/PIE/VSST/Actes-VSST2004-Toulouse/B-60-KENGEN.pdf)
- A 2012 Master's thesis reproduces the "Processus de veille selon la norme AFNOR XP X 50-053" diagram. It is useful if you need a figure. — [Fumery, M2 PRISME 2012, DUMAS (PDF)](https://dumas.ccsd.cnrs.fr/dumas-01690769/file/M2PRISME_2012_FUMERY.pdf)
- AFNOR also publishes **FD X50-052**, "Management de l'innovation – Management de l'intelligence stratégique". It is the more recent AFNOR document on strategic intelligence (innovation-management series). — [AFNOR, FD X50-052](https://www.boutique.afnor.org/en-gb/standard/fd-x50052/innovation-management-strategic-intelligence-management/fa167461/37515)

**Martre report (1994) and intelligence économique**
- The Commissariat général du Plan working group "Intelligence économique et stratégie des entreprises", chaired by Henri Martre, published its report in 1994. — [vie-publique.fr, rapport Martre](https://www.vie-publique.fr/rapport/29146-intelligence-economique-et-strategie-des-entreprises)
- The definition: IE is "l'ensemble des actions coordonnées de recherche, de traitement et de distribution, en vue de son exploitation, de l'information utile aux acteurs économiques". The report adds that these actions are carried out legally, with the protection needed to preserve the company's assets. — [vie-publique.fr](https://www.vie-publique.fr/rapport/29146-intelligence-economique-et-strategie-des-entreprises); [full report PDF (Temis)](https://temis.documentation.developpement-durable.gouv.fr/docs/Temis/0055/Temis-0055176/16385.pdf)
- The report says IE means going beyond partial activities ("le dépassement des actions partielles désignées par les vocables de documentation, de veille, de protection…") toward a strategic intention that includes influence. In other words, veille is one component of IE. — [Sénat, rapport d'information n° 872 (2022-2023)](https://www.senat.fr/rap/r22-872/r22-8722.html)
- The Sénat says the Martre definition "demeure" the most referenced in France, and notes that **France has no legislative definition of IE**. — [Sénat r22-872](https://www.senat.fr/rap/r22-872/r22-8722.html)
- Intellectual origin: Harold Wilensky (1967, *Organizational Intelligence*) first described economic intelligence as knowledge production serving an organisation's economic and strategic goals, collected legally and from open sources. — [Sénat r22-872](https://www.senat.fr/rap/r22-872/r22-8722.html)
- A scholarly history of the French IE concept. — [Archivesic, "Le concept français d'intelligence économique" (HAL)](https://archivesic.ccsd.cnrs.fr/sic_00646467/document)
- Later state milestone: the 2003 Carayon report, "Intelligence économique, compétitivité et cohésion sociale". — [vie-publique.fr PDF 034000484](https://medias.vie-publique.fr/data_storage_s3/rapport/pdf/034000484.pdf)

**Current French state organisation (SISSE)**
- The **SISSE** (Service de l'information stratégique et de la sécurité économiques), part of the Direction générale des Entreprises (DGE, Bercy), detects, characterises and handles threats to the national economy, and designs the policy for protecting France's economic interests. — [entreprises.gouv.fr, SISSE](https://www.entreprises.gouv.fr/fr/securite-economique/service-de-l-information-strategique-et-de-la-securite-economiques-sisse)
- The SISSE was created in 2016 by merging an interministerial delegation (Matignon) with Bercy's IE coordination service. Regional delegates (DISSE) work under the regional prefects. — [entreprises.gouv.fr, "Protéger les entreprises"](https://www.entreprises.gouv.fr/la-direction-generale-des-entreprises/nos-missions/proteger-les-entreprises-et-leconomie-francaise)
- The SISSE recorded **three times more economic-security alerts in 2025 than in 2020**. — [entreprises.gouv.fr, "Sécurité économique : un dispositif renforcé"](https://www.entreprises.gouv.fr/la-dge/actualites/securite-economique-un-dispositif-renforce-pour-mieux-anticiper-les-menaces)
- Practical tools: the guide "La sécurité économique au quotidien" (29 fiches) and the self-diagnostic **Diagseco**. — [DGE, 29e fiche](https://www.entreprises.gouv.fr/la-dge/actualites/guide-de-la-securite-economique-publication-dune-29e-fiche); [Diagseco](https://www.entreprises.gouv.fr/fr/securite-economique/diagseco-outil-diagnostic-securite-economique-entreprise)

**Competitive intelligence (SCIP)**
- SCIP was founded in 1986 as the Society of Competitive Intelligence Professionals. It was later renamed Strategic and Competitive Intelligence Professionals, and reportedly renamed again in April 2023 to the Strategic Consortium of Intelligence Professionals. Sources disagree on the current name. — [Wikipedia, Competitive intelligence](https://en.wikipedia.org/wiki/Competitive_intelligence)
- Commonly cited SCIP-style definition: CI is "the legal and ethical collection and analysis of information regarding the capabilities, vulnerabilities, and intentions of business competitors". SCIP stresses that CI is not espionage. — [Wikipedia, Competitive intelligence](https://en.wikipedia.org/wiki/Competitive_intelligence); [Quirk's glossary, SCIP](https://www.quirks.com/glossary/society-of-competitive-intelligence-professionals-scip)
- Academics note that CI lacks one empirically validated definition. Madureira et al. (2021) propose a "unified view / modular definition". — [Madureira et al., NOVA repository (PDF)](https://run.unl.pt/bitstream/10362/125753/1/Competitive_intelligence_unified_view_modular_definition.pdf)

**OSINT**
- US definition (House of Representatives / ODNI, 2011 wording): OSINT is intelligence "produced from publicly available information that is collected, exploited, and disseminated in a timely manner to an appropriate audience for the purpose of addressing a specific intelligence requirement". The definition is still debated. — [Wikipedia, Open-source intelligence](https://en.wikipedia.org/wiki/Open-source_intelligence); [DTIC, "Defining Second Generation OSINT" (RAND for DoD)](https://apps.dtic.mil/sti/html/trecms/AD1053555/index.html)
- NATO's scope extends to unclassified information with limited public distribution. Academics (Coulthart and others) add legality and validation. Raw "open-source information" (OSINF) differs from OSINT, which is the processed product. — [Cambridge Core article](https://www.cambridge.org/core/product/21122432399ECB8078BF0D89A76D0586/core-reader)
- IBM's industry definition: the process of gathering and analysing publicly available information to assess threats, make decisions or answer specific questions. — [IBM Think, What is OSINT?](https://www.ibm.com/think/topics/osint)

### Inferences
- A useful nested model for the student's report: **veille (monitoring/collection) ⊂ intelligence économique (veille + analysis + protection/sécurité économique + influence/lobbying)**. CI is the Anglo-Saxon near-equivalent of "veille concurrentielle + analyse". "Strategic intelligence" is the closest English match to IE as a whole.
- Since about 2016, French state vocabulary has moved from "intelligence économique" toward "**sécurité économique**" and "**information stratégique**", as the SISSE's name shows. The student should mention this terminology shift.
- Since the AFNOR standard is cancelled, write "définition historique de l'AFNOR (XP X50-053, 1998, norme annulée)" rather than implying it is a current norm.

### Gaps
- The verbatim text of XP X50-053 (paywalled, cancelled) was not consulted. The definition above is quoted through secondary sources.
- No official SCIP web page with its current definition was fetched. The quoted SCIP definition comes via secondary sources.
- No single official SISSE definition of "intelligence économique" was found on entreprises.gouv.fr.
- **[background]** Common English terms not sourced here: "environmental scanning" (Aguilar, 1967, *Scanning the Business Environment*), "market intelligence" (customer and market-focused, often overlaps with veille commerciale). Verify before citing.

---

## 2. Types of veille: scope and typical sources

### Takeaway
The classic French typology (Martinet & Ribault, 1988/89) has four types modelled on Porter's five forces: technological, competitive, commercial and environmental. Practitioners have since split out regulatory/legal, societal, image/e-réputation, patent, scientific and financial watch. Each type is defined mainly by its object and its typical sources.

### Cited Findings
- Martinet & Ribault, *La Veille technologique, concurrentielle et commerciale : sources, méthodologie, organisation* (Éditions d'Organisation, 1988, reprinted 1989), distinguish **four types modelled on Porter's five forces**: veille technologique (substitutes plus industry competition), veille concurrentielle (potential entrants plus industry competition), veille commerciale (suppliers and customers) and veille environnementale (everything else). — [Marchesnay review, Revue internationale PME, Érudit (PDF)](https://www.erudit.org/fr/revue/ipme/1988/v1/n3-4/1007889ar.pdf); [Univ. Nantes catalogue record](https://nantilus.univ-nantes.fr/vufind/Record/PPN001397826)
- This book is one of the works that inspired designers of French veille systems. — [Documentation et bibliothèques, 1997, Érudit (PDF)](https://www.erudit.org/fr/revue/documentation/1997/v43/n2/1033078ar.pdf)
- A literature review and field study on technology watch (ENSSIB). — [ENSSIB, "Veille technologique : revue de la littérature et étude de terrain"](https://www.enssib.fr/bibliotheque-numerique/documents/1379-veille-technologique-revue-de-la-litterature-et-etude-de-terrain.pdf)
- Weka's practitioner typology covers the different types of veille (stratégique, technologique, juridique/réglementaire, concurrentielle, image, etc.). — [Weka, Présentation générale des différents types de veille](https://www.weka.fr/administration-locale/base-documentaire/management-strategique-de-l-information-t2-wk330/typologie-de-la-veille-sl6305118/presentation-generale-des-differents-types-de-veille-nv17801122491.html)

**Synthesis table** (scope descriptions are standard textbook content and **[background]** where not tied to a source above):

| Type (FR) | Covers | Typical sources (Big Data era) |
|---|---|---|
| Veille technologique | Techniques, R&D, emerging technologies, standards, substitutes | Patents (Espacenet, Google Patents, INPI), scientific literature (HAL, arXiv, Scopus, OpenAlex), standards bodies, GitHub, tech press, trade shows |
| Veille scientifique | Research output, labs, researchers, funding | HAL, arXiv, PubMed, Web of Science/Scopus, OpenAlex, conference proceedings |
| Veille brevets (patent watch) | Patent filings, freedom to operate, competitors' IP strategy | EPO Espacenet, WIPO PATENTSCOPE, USPTO, INPI, Lens.org |
| Veille concurrentielle | Competitors' products, pricing, hiring, strategy, financials | Competitor websites, job ads, press releases, annual reports, price scraping, app stores, social media |
| Veille commerciale / marketing | Customers, prospects, suppliers, market trends, demand | CRM and internal sales data, reviews, social listening, marketplace data, search trends (Google Trends) |
| Veille stratégique | Cross-cutting, anticipation of discontinuities, weak signals | All of the above plus foresight reports, think tanks |
| Veille réglementaire / juridique | Laws, regulations, case law, standards and compliance | Légifrance, EUR-Lex, JORF/OJEU, CNIL, regulators' sites, AFNOR/ISO |
| Veille sociétale / environnementale (PESTEL) | Political, economic, social, technological, environmental and legal context; ESG | Government statistics, open data (data.gouv.fr, Eurostat), NGOs, media |
| Veille image / e-réputation | What is said about a brand, company or person online | Social networks, forums, review sites, news, influencers (social listening tools) |
| Veille financière | Markets, investors, M&A, funding rounds, solvency | Stock exchanges, filings (Infogreffe, SEC EDGAR), Crunchbase-type databases, financial news |
| Veille géopolitique / sécurité économique | Country risk, sanctions, foreign interference, supply chains | OSINT, sanctions lists, government alerts (SISSE) |

### Inferences
- In the Big Data era the boundaries between types blur because one platform (for example a media-monitoring or social-listening suite) can feed several types at once. A better way to classify is by **object** (what is watched) × **source type** × **time horizon** (operational vs strategic).
- E-réputation and social listening are the types most changed by Big Data (huge volume, real time, unstructured, personal data). That makes them the most exposed to GDPR (see section 6).

### Gaps
- No single authoritative source (AFNOR or government) gives a current official typology beyond Martinet & Ribault. Later typologies (e.g. Jakobiak, Lesca) were not fetched in this session.
- The table's source lists are illustrative **[background]**, not drawn from one cited source.

---

## 3. The veille / intelligence cycle, push vs pull, and weak signals (Ansoff)

### Takeaway
Veille is organised as a cycle: define needs (ciblage, "axes de surveillance"), identify sources (sourcing), collect, process and analyse, disseminate (diffusion), then use and feed back. The cycle is inherited from the military "intelligence cycle" and was taken up by SCIP and AFNOR. Ansoff's 1975 "weak signals" concept explains why veille must look at faint, ambiguous early cues. It is also where Big Data and AI promise the most, and where false positives are most common.

### Cited Findings
- The AFNOR XP X50-053 process starts with **defining surveillance axes** and **identifying sources**, then moves on to collection, processing and diffusion. — [Kengen, VSST 2004](https://atlas.irit.fr/PIE/VSST/Actes-VSST2004-Toulouse/B-60-KENGEN.pdf); [Fumery 2012, Figure 1](https://dumas.ccsd.cnrs.fr/dumas-01690769/file/M2PRISME_2012_FUMERY.pdf)
- The SCIP intelligence cycle runs planning and direction → collection → processing/analysis → dissemination → feedback. — [Umbrex, "SCIP Intelligence Cycle"](https://umbrex.com/resources/frameworks/competitive-intelligence-frameworks/scip-intelligence-cycle/) (search summary only)
- OSINT doctrine uses the same chain: information "collected, exploited, and disseminated… to address a specific intelligence requirement". The requirement (the need) comes first. — [Wikipedia, OSINT](https://en.wikipedia.org/wiki/Open-source_intelligence)
- **Ansoff (1975)**, "Managing Strategic Surprise by Response to Weak Signals", *California Management Review* 18(2), pp. 21–33. It offers a framework and procedure for firms in turbulent environments to plan for strategic surprise by responding to weak signals. — [CMR Berkeley](https://cmr.berkeley.edu/1975/02/18-2-managing-strategic-surprise-by-response-to-weak-signals)
- Ansoff's concept is linked to the 1973 oil shock. Firms were surprised because they waited for strong, certain information. — [MIT Sloan Management Review, "How to Read and Respond to Weak Digital Signals"](https://sloanreview.mit.edu/article/how-to-read-and-respond-to-weak-digital-signals)
- A systematic literature review finds that the weak-signal concept still lacks a settled definition and needs more conceptual clarity. — [Revisiting Ansoff's weak signals, Univ. Strathclyde](https://pureportal.strath.ac.uk/en/publications/revisiting-ansoffs-weak-signals-a-systematic-literature-review/)
- A strategic early-warning system detects weak signals (possible discontinuities) so the organisation can react in advance. — [Wikipedia, Strategic early warning system](https://en.wikipedia.com/wiki/Strategic_early_warning_system) (the article itself is flagged as having quality issues)

### Inferences
- **Recommended cycle for the student (6 steps, FR/EN)**: (1) Expression des besoins / ciblage (needs definition, key intelligence topics, keywords); (2) Sourcing / identification des sources (source mapping, reliability rating); (3) Collecte / surveillance (manual, RSS, alerts, APIs, crawlers, scrapers); (4) Traitement et analyse (cleaning, dedup, classification, NLP, synthesis, validation); (5) Diffusion (newsletters, dashboards, alerts, reports, adapted to each recipient); (6) Exploitation / feedback (decision, evaluation, redefining needs). **[background]**, consistent with the sources above.
- **Push vs pull [background]**. *Pull*: the user actively searches for information when needed (search engines, database queries). *Push*: information is sent automatically to the user once a profile or query is set (alerts, RSS, newsletters, notifications). Veille tools mostly automate "push", but over-pushing causes infobesity. Some authors also use the terms for the *diffusion* step: pushing deliverables to decision makers vs making them available on a portal.
- Big Data and AI let machines handle steps 3–4 at scale (anomaly detection, trend and novelty detection, topic modelling). They do not replace step 1 (defining needs) or the human sense-making needed to interpret weak signals. A weak signal is ambiguous by definition, so algorithms raise candidates and humans judge.

### Gaps
- No primary SCIP or AFNOR document describing the cycle was fetched. The cycle comes from secondary or search-summary sources.
- No authoritative source for the push/pull distinction was found in this session. It is treated as **[background]**.
- Ansoff's own wording of "weak signal" was not retrieved (paywalled). Only the bibliographic data and secondary descriptions are cited.

---

## 4. What is Big Data (3V→5V→7V), data and source types, and how it changes veille

### Takeaway
Big Data was first framed by Doug Laney's 3Vs (Volume, Velocity, Variety, META Group 2001) and formalised by Gartner. It was later extended to 5Vs (+Veracity, +Value) and sometimes 7Vs (+Variability, +Visualisation). For veille, Big Data means a move from a few curated sources read by a human to **massive, heterogeneous, mostly unstructured, real-time flows** that need automated collection, NLP/ML and, since 2023, LLM-based summarisation. Veracity (source reliability) becomes the central problem.

### Cited Findings
- **Gartner definition**: "Big data is high-volume, high-velocity and/or high-variety information assets that demand cost-effective, innovative forms of information processing that enable enhanced insight, decision making, and process automation." — [Gartner eBook "What Big Data Means for Business" (Laney, LeHong, Lapkin), via SlideShare](https://pt.slideshare.net/jyrki_m/gartner-ebook-on-big-data); [TechTarget, Big data](https://www.techtarget.com/searchdatamanagement/definition/big-data)
- The **3Vs** come from Doug Laney's 2001 META Group research note ("3D Data Management"). Gartner later acquired META Group; sources give 2004 or 2005. Laney did not originally attach the 3Vs to the term "Big Data". — [TechTarget, Big data](https://www.techtarget.com/searchdatamanagement/definition/big-data); [IEEE TechNav, Big data definitions](https://technav.ieee.org/topic/big-data-definitions/)
- **IBM's 5Vs**: *Volume* (amount of data); *Velocity* (rate at which data flows in, e.g. real-time social media, high-frequency trading); *Variety* (many formats, including unstructured text, images, video); *Veracity* (accuracy and reliability, since big data "can contain noise or errors, which can lead to poor decision-making"); *Value* (real-world benefits). — [IBM Think, What is big data?](https://www.ibm.com/think/topics/big-data)
- TechTarget and Teradata give similar 5V definitions and sometimes add a 6th V, **Variability**. — [TechTarget, 5 V's of big data](https://www.techtarget.com/searchdatamanagement/definition/5-Vs-of-big-data); [Teradata, 5 V's](https://www.teradata.com/Glossary/What-are-the-5-V-s-of-Big-Data)
- Weak digital signals: digital data streams let organisations detect early weak signals, but they bring noise and interpretation challenges. — [MIT Sloan Management Review](https://sloanreview.mit.edu/article/how-to-read-and-respond-to-weak-digital-signals)

**Data types [background], standard textbook content**
- *Structured*: fixed schema, rows and columns (SQL tables, financial data, CRM, patent bibliographic fields).
- *Semi-structured*: self-describing tags but flexible schema (JSON from APIs, XML, RSS/Atom feeds, HTML, logs, e-mail headers).
- *Unstructured*: no predefined model (news articles, social posts, PDFs, reports, images, video, podcasts). Commonly estimated at about 80% of enterprise data. That figure is widely repeated but rarely traceable to a primary study, so treat it with care.

**Source types for Big Data veille [background]**: the open web (sites, blogs, forums), social media (X, LinkedIn, Reddit, TikTok, YouTube), news and press agencies, patents, scientific publications, open data (data.gouv.fr, Eurostat, INSEE), public registries (company filings, tenders like BOAMP/TED), internal data (CRM, ERP, sales, support tickets, intranet), IoT/sensor data, the deep web (databases behind forms) and dark web (cyber-threat intelligence).

### Inferences
How Big Data concretely changes veille (synthesis):
1. **Scale and coverage**: from tens of hand-picked sources to millions of documents per day. Crawlers, APIs and scrapers replace bookmarks.
2. **Unstructured data**: most valuable veille material is text or media, so NLP is required: named-entity recognition (companies, people, places), sentiment analysis, topic modelling, classification, translation, deduplication and clustering.
3. **Real time**: velocity makes alerting and crisis detection (e-réputation, bad buzz, cyber threats) near-instant. Monitoring moves from periodic newsletters to dashboards and streaming alerts.
4. **Automation and AI**: ML ranks relevance and detects anomalies and trends. Since 2023, LLMs (generative AI) summarise, answer questions over corpora (RAG) and draft veille bulletins. Agentic AI tools that browse and compile reports are emerging (2025–2026). The risks are hallucination, missing sources, and copyright/TDM issues (section 6).
5. **Internal + external fusion**: Big Data platforms (data lakes) let firms cross internal data (sales, CRM) with external veille data. This blurs the line between veille, business intelligence (BI) and data analytics.
6. **Veracity as the bottleneck**: more sources means more noise, misinformation, bots and AI-generated content. Source evaluation, once a manual librarian skill, now needs to be built into pipelines (source scoring, provenance, fact-checking).
7. **Role shift**: the "veilleur" becomes curator, analyst and data-literate translator. Collection is automated, while defining needs, analysis and interpretation remain human.

### Gaps
- No primary source was fetched for the 7V (or 10V) extensions. They appear in many blogs with inconsistent lists (Variability, Visualisation, Validity, Volatility...), so present them as "various authors add…" without a single citation.
- No reliable statistic on the size of the "datasphere" in 2026 was gathered (IDC estimates exist but were not fetched).
- No academic study quantifying LLM adoption in veille departments was found in this session.

---

## 5. Big Data analytics pipeline and the four categories of analytics

### Takeaway
The generic Big Data value chain runs collection → ingestion → storage → processing → analysis → visualisation → decision. It maps closely onto the veille cycle (sourcing/collection → processing/analysis → diffusion → decision). Analytics are commonly ordered by Gartner's "analytic ascendancy model": descriptive (what happened), diagnostic (why), predictive (what will happen), prescriptive (what should we do).

### Cited Findings
- Gartner analyst Peter Krensky describes: descriptive = what happened; diagnostic = how/why it happened; predictive = what will happen; prescriptive = what should be done. — [DestinationCRM](https://www.destinationcrm.com/Articles/ReadArticle.aspx?ArticleID=116832)
- Diagnostic analytics tools include drill-downs, correlation analysis, cohort comparisons, segmentation and hypothesis testing. Prescriptive analytics recommends the best course of action. — [ThoughtSpot, analytics maturity model](https://www.thoughtspot.com/data-trends/analytics/what-is-an-analytics-maturity-model)
- An adoption statistic attributed to Gartner (2017): 74% of organisations had descriptive capabilities, 34% diagnostic, 11% predictive and 1% prescriptive. **Secondhand and dated**, so do not present it as current. — [Towards AI, analytics maturity model](https://pub.towardsai.net/the-analytics-maturity-model-how-to-know-where-your-data-team-actually-stands-24953688f57d)
- Gartner's 2022 guidance says to pick the right mix of predictive and prescriptive capabilities based on the problem, rather than treating the stages as a strict ladder. — [Gurobi-hosted Gartner report](https://www.gurobi.com/misc/lp/all/predictive-prescriptive-analytics-better-decision-making)
- Big Data analytics is described as the combination of machine learning and cloud computing. — [arXiv 1601.03115, "Big Data Analytics = Machine Learning + Cloud Computing"](https://arxiv.org/pdf/1601.03115)

**Pipeline stages with typical veille tooling [background]** (useful for the student's later tools inventory):

| Stage | What happens | Example technologies |
|---|---|---|
| Collection / sourcing | Crawling, scraping, APIs, RSS, alerts, data purchase | Scrapy, BeautifulSoup, Selenium/Playwright, Apify; Google Alerts, Feedly, Talkwalker, Brandwatch, Meltwater; official APIs |
| Ingestion | Moving data into the platform, batch or streaming | Apache Kafka, NiFi, Airbyte, Logstash |
| Storage | Data lake / warehouse / search index | HDFS, S3-type object storage, PostgreSQL, MongoDB, Elasticsearch/OpenSearch, Snowflake/BigQuery; vector DBs for RAG |
| Processing | Cleaning, dedup, normalisation, enrichment | Apache Spark, Hadoop MapReduce (now legacy), pandas, dbt |
| Analysis | Statistics, text mining/NLP, ML, LLMs | Python (scikit-learn, spaCy, Hugging Face), R, KNIME, LLM APIs |
| Visualisation / diffusion | Dashboards, alerts, newsletters, reports | Power BI, Tableau, Kibana, Grafana, Looker Studio; newsletter tools |
| Decision / feedback | Action, KPI follow-up, refining needs | — |

### Inferences
- Applied to veille: *descriptive* = media-volume dashboards and share of voice; *diagnostic* = why sentiment dropped (root cause on posts); *predictive* = trend forecasting, technology-maturity curves from patent counts, churn signals; *prescriptive* = recommended responses (e.g. crisis playbooks, pricing moves).
- Hadoop is now largely legacy in new deployments, replaced by Spark and cloud lakehouses. Flag this if course material presents Hadoop as state of the art **[background]**.

### Gaps
- Gartner's original ascendancy-model publication (around 2012) was not accessed. All descriptions are secondary.
- No authoritative standard (ISO/NIST) for the pipeline stages was fetched. NIST SP 1500 (Big Data Interoperability Framework) would be a good primary reference to check.

---

## 6. Legal and ethical framework: GDPR, scraping, databases, TDM, AI Act, US cases, robots.txt, OSINT ethics

### Takeaway
In France/EU, web scraping for veille is **not prohibited in principle**, but it sits under several overlapping regimes. (1) **GDPR**: any personal data needs a legal basis (usually legitimate interest), minimisation, information and the right to object. The CNIL's June 2025 scraping guidance requires respecting robots.txt/CAPTCHAs and excluding sensitive sites. (2) **Database sui generis right** (Directive 96/9, CPI L.341-1 ff.): substantial extraction of a database can infringe. Leboncoin won against a scraper (CA Paris 2021, Cass. 2022). (3) **Contract/ToS**: enforceable even for unprotected databases (CJEU Ryanair 2015). (4) **Copyright TDM exceptions** (DSM Directive arts 3–4): free for research; for commercial use, allowed unless the rightholder opted out in machine-readable form. (5) **AI Act** (Reg. 2024/1689, amended by the 2026 Digital Omnibus, Reg. 2026/1744) for AI-powered monitoring tools. In the US, *hiQ v. LinkedIn* ended with scraping found to breach LinkedIn's user agreement ($500k consent judgment, 2022).

### Cited Findings
**GDPR and the CNIL's scraping guidance**
- On **19 June 2025** the CNIL published AI "fiches pratiques" on legitimate interest and a focus sheet on collection by **moissonnage (web scraping)**. Scraping "n'est pas interdit par principe" but needs case-by-case analysis and safeguards, and usually relies on legitimate interest (GDPR art. 6(1)(f)). — [CNIL, Focus intérêt légitime – collecte par moissonnage](https://www.cnil.fr/fr/focus-interet-legitime-collecte-par-moissonnage); [CNIL, recommandations intérêt légitime](https://cnil.fr/fr/recommandations-developpement-ia-interet-legitime); [English version](https://cnil.fr/en/legal-basis-legitimate-interest-focus-sheet-measures-implement-case-data-collection-web-scraping)
- **Mandatory measures** (minimisation, GDPR art. 5(1)(c)): define precise collection criteria in advance; exclude unnecessary data categories with filters; exclude site types structurally containing such data (e.g. sites mainly used by minors); delete irrelevant data immediately; **exclude sites that oppose scraping via robots.txt or CAPTCHA**. Without this, processing "ne pourra pas entrer dans les attentes raisonnables des personnes". — [CNIL focus moissonnage](https://www.cnil.fr/fr/focus-interet-legitime-collecte-par-moissonnage)
- **Sensitive data** (GDPR art. 9): filter it out automatically. Incidental, residual collection despite safeguards is not illegal in itself, but it must be deleted immediately once identified. "Manifestly made public" needs an explicit, informed act by the person. — [CNIL focus moissonnage](https://www.cnil.fr/fr/focus-interet-legitime-collecte-par-moissonnage)
- **Sites to exclude by default**: particularly intrusive sites (pornography, health forums), sites revealing a lot about individuals (genealogy), sites opposing scraping via technical or legal means (including ToS). Collection should be limited to data accessible **without an account**. Private profiles and groups are excluded. — [CNIL focus moissonnage](https://www.cnil.fr/fr/focus-interet-legitime-collecte-par-moissonnage)
- **Transparency and objection**: publicise the collection widely (articles, social media), publish an updated **list of scraped sites**, offer a prior, discretionary right to object (e.g. "liste repoussoir"), and pseudonymise or anonymise immediately after collection. — [CNIL focus moissonnage](https://www.cnil.fr/fr/focus-interet-legitime-collecte-par-moissonnage)
- The CNIL also lists publisher-side opt-out signals beyond robots.txt: ai.txt, **TDMRep**, "noai" meta tags, "do-not-train" registries, IP blocking. — [CNIL focus moissonnage](https://www.cnil.fr/fr/focus-interet-legitime-collecte-par-moissonnage)
- A CNIL webinar (2 April 2026) on legitimate interest for web scraping, and the CNIL's ongoing EDPB work on scraping for generative AI. — [CNIL, revoir le webinaire](https://cnil.fr/fr/revoir-le-webinaire-developpement-ia-webscraping-base-legale-interet-legitime); [CNIL, IA : poursuite des travaux](https://www.cnil.fr/fr/intelligence-artificielle-la-cnil-poursuit-ses-travaux)
- Summary of the public consultation on the fiches (June 2025). — [CNIL synthèse des contributions (PDF)](https://www.cnil.fr/sites/cnil/files/2025-06/synthese_des_contributions_fiches_ia_interet_legitime.pdf)
- Law-firm analysis of the CNIL scraping guidance. — [Hogan Lovells](https://www.hoganlovells.com/fr/publications/development-of-an-ai-system-cnil-issues-guidelines-regarding-collection-of-data-via-web-scraping)
- GDPR primary text. — [EUR-Lex, Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj)

**Database sui generis right (EU and France)**
- **CJEU, CV-Online Latvia v Melons, C-762/19, 3 June 2021**: a specialised search engine that copies and indexes all or a substantial part of a freely accessible database (job ads) can be an "extraction" and "re-utilisation" under art. 7 of Directive 96/9. It infringes only if it **adversely affects the maker's investment**, which the national court must verify. The ruling distinguishes *Innoweb* (C-202/12, meta-search engine). — [SCL summary](https://www.scl.org/12290-cjeu-search-engine-copying-of-databases-infringes-sui-generis-right-where-it-adversely-affects-database-maker-investment/); [Bird & Bird](https://www.twobirds.com/en/insights/2021/uk/cv-online-latvia-cjeu-complicates-the-enforcement-of-database-rights); [Clifford Chance](https://cliffordchance.com/expertise/services/intellectual-property/global-ip-updates/2021/q4/cv-online-latvia-v-melons.html)
- **France, Leboncoin v Entreparticuliers**: CA Paris, 2 Feb 2021 (n° 17/17688) held that scraping real-estate ads from leboncoin.fr infringed LBC's sui generis right in its "immobilier" sub-database. The extractor's purpose is irrelevant. **Cour de cassation, 1re civ., 5 Oct 2022, n° 21-16.307** largely upheld it: a producer that invested in obtaining, verifying or presenting contents is protected, and sub-databases can be protected separately. — [CMS, arrêt Leboncoin](https://cms.law/en/fra/news-information/arret-leboncoin-web-scraping-droit-sui-generis-sur-les-bases-de-donnees); [Dalloz actualité, Civ. 1re 5 oct. 2022](https://www.dalloz-actualite.fr/document/civ-1re-5-oct-2022-fs-b-n-21-16307); [Le Monde du Droit](https://www.lemondedudroit.fr/decryptages/73843-protection-site-leboncoin-fr-web-scraping-donnees.html)
- A reported damages award of about €70,000 against Entreparticuliers is **unconfirmed** (blog source only). — [DS Avocats / Archimag (PDF)](https://www.dsavocats.com/mailing/webscraping-non-autorise-leboncoin-jousset-gravereaux-archimag-21-04-2021.pdf)
- **CJEU, Ryanair v PR Aviation, C-30/14, 15 Jan 2015**: when a database is protected neither by copyright nor by the sui generis right, the Database Directive's mandatory user rights (arts 6(1), 8, 15) do not apply, so the owner **can contractually restrict use, including screen scraping, through its terms and conditions**. This is subject to national contract law, and binds only those who agreed. — [Pinsent Masons Out-Law](https://www.pinsentmasons.com/out-law/news/website-operators-can-prohibit-screen-scraping-of-unprotected-data-via-terms-and-conditions-says-eu-court-in-ryanair-case); [Kluwer Copyright Blog](https://legalblogs.wolterskluwer.com/copyright-blog/ryanair-ltd-v-pr-aviation-bv-contracts-rights-and-users-in-a-low-cost-database-law/); [IPPT judgment text (PDF)](https://www.ippt.eu/sites/ippt/files/2015/IPPT20150115_ECJ_Ryanair_v_PR_Aviation.pdf)
- Database Directive primary text. — [EUR-Lex, Directive 96/9/EC](https://eur-lex.europa.eu/eli/dir/1996/9/oj)

**Copyright: text and data mining (TDM) exceptions, DSM Directive 2019/790**
- **Art. 3**: TDM for **scientific research** by research organisations and cultural heritage institutions, with lawful access. Rightholders cannot opt out. **Art. 4**: a general TDM exception for **anyone, including commercial use**, on lawfully accessible works, **unless the rightholder has expressly reserved rights "in an appropriate manner, such as machine-readable means"** for content made publicly available online. — [legislation.gov.uk, Dir. 2019/790 art. 4](https://www.legislation.gov.uk/eudr/2019/790/article/4); [Kluwer Copyright Blog, TDM arts 3 and 4](https://legalblogs.wolterskluwer.com/copyright-blog/the-new-copyright-directive-text-and-data-mining-articles-3-and-4/); [EUR-Lex, Directive (EU) 2019/790](https://eur-lex.europa.eu/eli/dir/2019/790/oj)
- There is **no generally recognised standard** for machine-readable reservation. Robots.txt, TDMRep and meta tags are all used. German case law (Hamburg courts, *Kneschke v LAION*) links "machine-readable" to automated processability, and one ruling accepted a clear natural-language statement. The Commission has consulted on opt-out protocols. — [Open Future, best practices for opt-out (PDF)](https://openfuture.eu/wp-content/uploads/2023/09/Best-_practices_for_optout_ML_training.pdf); [Garrigues, machine-readable opt-out](https://www.garrigues.com/en_GB/garrigues-digital/ai-and-copyright-machine-readable-machine-actionable-opt-out-tdm-question); [Oxford Business Law Blog, Dec 2025](https://blogs.law.ox.ac.uk/oblb/blog-post/2025/12/ai-and-redefinition-law-code-future-legal-intention-under-article-4-dsm)

**EU AI Act**
- The AI Act (Regulation (EU) 2024/1689) has been amended by the **Digital Omnibus on AI, Regulation (EU) 2026/1744**: provisional deal on 7 May 2026, Council approval on 29 June 2026, published in the OJ on 24 July 2026, **in force from 27 July 2026**. — [White & Case](https://www.whitecase.com/insight-alert/eu-ai-omnibus-enters-force-amending-ai-act); [Lewis Silkin](https://www.lewissilkin.com/insights/2026/07/27/the-digital-omnibus-on-ai-enters-into-force-today); [European Parliament position TA-10-2026-0198 (PDF)](https://data.europarl.europa.eu/distribution/doc/TA-10-2026-0198_en.pdf)
- New dates: stand-alone **high-risk (Annex III)** obligations move from 2 Aug 2026 to **2 Dec 2027**. High-risk AI embedded in regulated products moves to **2 Aug 2028**. Marking of AI-generated content gets a grace period to **2 Dec 2026** for systems already on the market. Other transparency obligations still apply from 2 Aug 2026. The Omnibus adds a new art. 5 prohibition (nudifier apps / AI-generated CSAM). — [Gibson Dunn](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement-postponed-high-risk-deadlines-and-other-key-changes/); [Hogan Lovells](https://www.hoganlovells.com/en/publications/eu-legislators-agree-to-delay-for-highrisk-ai-rules); [Orrick, July 2026](https://www.orrick.com/ja-JP/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes)
- **Outdated-information flag**: any course material from before mid-2026 that gives 2 Aug 2026 as the high-risk deadline is now wrong.
- AI Act primary text. — [EUR-Lex, Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)

**United States: hiQ Labs v. LinkedIn**
- After years of litigation over the CFAA (Ninth Circuit rulings in 2019 and 2022 that scraping *public* data likely isn't "unauthorized access" under the CFAA), the district court ruled in **November 2022** that LinkedIn's user agreement ban on scraping and fake profiles was enforceable, and that hiQ breached it. — [Morgan Lewis](https://www.morganlewis.com/blogs/sourcingatmorganlewis/2022/12/linkedin-v-hiq-landmark-data-scraping-suit-provides-guidance-to-data-scrapers-and-web-operators); [Wikipedia, hiQ Labs v. LinkedIn](https://en.wikipedia.com/wiki/HiQ_Labs_v._LinkedIn)
- **December 2022 settlement**: a consent judgment of **$500,000** against hiQ, a permanent injunction to stop scraping, and deletion of all scraped data, code and algorithms. The court approved it around 8 Dec 2022. No binding appellate precedent came out of the settlement. — [Proskauer New Media Law](https://newmedialaw.proskauer.com/2022/12/08/hiq-and-linkedin-reach-proposed-settlement-in-landmark-scraping-case/); [MediaPost](https://www.mediapost.com/publications/article/380493/web-scraper-agrees-to-pay-linkedin-500000-destr.html); [ZwillGen, lessons learned](https://www.zwillgen.com/alternative-data/hiq-v-linkedin-wrapped-up-web-scraping-lessons-learned/)

### Inferences
- **Practical compliance checklist for a veille/scraping project (France/EU)**:
  1. Prefer official APIs, RSS and open-data portals over scraping.
  2. Read and respect ToS (Ryanair, hiQ) and robots.txt/CAPTCHAs (CNIL).
  3. Don't extract a substantial part of a protected database or repeatedly extract insubstantial parts (sui generis: CV-Online, Leboncoin).
  4. For copyrighted content mined commercially, check TDM opt-outs (DSM art. 4).
  5. If personal data is involved (social listening, OSINT on people, HR or prospect veille): name a legal basis (legitimate interest + balancing test), minimise, filter sensitive data, inform, honour objections, set retention periods, and run a **DPIA** where processing is large-scale or systematic (GDPR art. 35 **[background]**).
  6. If an AI system is used, check AI Act classification. Most veille tools are not high-risk, but tools used for employment decisions or profiling may be, and transparency duties for AI-generated content apply.
- **robots.txt [background]**: robots.txt is standardised as IETF **RFC 9309** (2022, "Robots Exclusion Protocol", [rfc-editor.org/rfc/rfc9309](https://www.rfc-editor.org/rfc/rfc9309)). The RFC itself says it is not a form of access authorisation. Legally it is not binding by itself, but the CNIL treats ignoring it as defeating "reasonable expectations" under GDPR, and it can work as a DSM art. 4 machine-readable opt-out. So in the EU it now carries legal weight indirectly.
- **AI Act specifics relevant to veille [background, verify article numbers on EUR-Lex]**: art. 5(1)(e) prohibits creating or expanding facial-recognition databases through untargeted scraping of facial images from the internet or CCTV, which matters for OSINT on people. Art. 53(1)(c) requires general-purpose AI model providers to have a copyright policy that respects DSM art. 4(3) opt-outs.
- **France-specific [background]**: DSM arts 3–4 were transposed into the Code de la propriété intellectuelle (arts L.122-5-3 and L.342-3 4°) by ordonnance n° 2021-1518 of 24 Nov 2021. Fraudulent access to or extraction from an automated data processing system (STAD) can be a criminal offence under Code pénal arts 323-1 ff. Collection of personal data by "fraudulent, unfair or unlawful means" is penalised by Code pénal art. 226-18. Verify on Légifrance.
- **Ethics of OSINT and social listening**: legal ≠ ethical. Key principles are proportionality and necessity, purpose limitation (no function creep from brand monitoring to surveillance of individuals or employees), avoiding deception (no fake profiles, which is exactly what hiQ was found liable for), protecting vulnerable people and minors, transparency about methods, and respecting SCIP's "not espionage" line (no pretexting, no bribery, no intrusion). The Martre definition itself requires legality ("dans des conditions de légalité"), and Wilensky's original IE concept specifies legally collected open-source information. — [Sénat r22-872](https://www.senat.fr/rap/r22-872/r22-8722.html); [Wikipedia, Competitive intelligence](https://en.wikipedia.org/wiki/Competitive_intelligence)
- **Enforcement precedent [background, not re-verified this session]**: the CNIL fined Clearview AI €20 million in October 2022 for scraping facial images without a legal basis. It is a strong cautionary example for OSINT tools.

### Gaps
- The full verbatim text of DSM art. 4, the AI Act articles and the GDPR articles was not fetched in this session. Article numbers marked [background] should be checked on EUR-Lex.
- The CNIL's English scraping page may have been updated on 5 Jan 2026 (seen in search metadata). The changes, if any, were not verified.
- No French case law specifically on scraping for *veille* purposes (as opposed to competing databases) was found.
- The status of a possible "GDPR Digital Omnibus" amendment (Commission proposal of late 2025 touching personal-data definitions and legitimate interest for AI) was **not checked**. Verify whether it has been adopted by late 2026, since it could change the GDPR analysis.
- No information was gathered on the Data Act (Reg. 2023/2854, applicable since Sept 2025), which may matter for IoT data sources.

---

## 7. Key challenges: infobesity, source reliability, data quality, bias, cost, skills

### Takeaway
Big Data makes the classic veille problem worse: the scarce resource is no longer information but **attention and trust**. The main challenges are information overload (infobésité), source reliability and veracity (now including AI-generated content), data quality, algorithmic and selection bias, tool cost and vendor lock-in, legal risk, and the skills gap between documentalists and data scientists.

### Cited Findings
- Veracity: big data "can contain noise or errors, which can lead to poor decision-making". — [IBM Think, What is big data?](https://www.ibm.com/think/topics/big-data)
- Weak digital signals come with noise and are hard to tell apart from irrelevant fluctuation. Interpretation is a managerial challenge, not only a technical one. — [MIT Sloan Management Review](https://sloanreview.mit.edu/article/how-to-read-and-respond-to-weak-digital-signals)
- Adoption drops sharply from descriptive to prescriptive analytics (secondhand Gartner 2017 figures: 74% → 1%). This suggests skills and maturity barriers. — [Towards AI](https://pub.towardsai.net/the-analytics-maturity-model-how-to-know-where-your-data-team-actually-stands-24953688f57d)
- AFNOR's veille standard was little applied by professionals, which shows that formalising and measuring veille quality has long been difficult. — [Kengen, VSST 2004](https://atlas.irit.fr/PIE/VSST/Actes-VSST2004-Toulouse/B-60-KENGEN.pdf)
- Economic-security threats are rising (SISSE alerts tripled 2020→2025). The protective side of IE (information security, insider risk, foreign interference) is a growing concern alongside collection. — [entreprises.gouv.fr](https://www.entreprises.gouv.fr/la-dge/actualites/securite-economique-un-dispositif-renforce-pour-mieux-anticiper-les-menaces)

### Inferences
- **Infobesity [background]**: the term "infobésité" (information overload, popularised by Alvin Toffler's *Future Shock*, 1970) is a standard topic in French veille courses. Countermeasures are tight needs definition (ciblage), source curation, filtering/ranking algorithms, summarisation, and deliverables tailored to the audience.
- **Source reliability**: use a source-evaluation grid (authority, accuracy, objectivity, currency, coverage), or the intelligence-community **Admiralty code** (source reliability A–F × information credibility 1–6) **[background]**. In 2026 this means also checking for synthetic or AI-generated content, deepfakes, bots and coordinated disinformation campaigns.
- **Bias**: selection bias (only what's online and in indexed languages), platform bias (APIs closing or getting expensive, e.g. X/Twitter API pricing changes in 2023 **[background]**), algorithmic bias in sentiment models (sarcasm, French slang, minority languages), confirmation bias in analysts, and LLM hallucination or source omission.
- **Cost**: commercial social-listening and media-monitoring suites carry significant subscription costs **[background, no pricing verified]**. Open-source stacks (Python, Elastic, Kafka) reduce licence cost but need engineering skills. Hidden costs include API fees, storage/compute and compliance (DPIA, legal review).
- **Skills**: the 2026 veilleur needs hybrid skills: documentation/information science, domain knowledge, data literacy (SQL/Python), NLP/LLM tool use, legal awareness (GDPR, IP) and communication.

### Gaps
- No primary study quantifying information overload in companies was retrieved (figures often attributed to IDC or Gartner were not verified).
- No current (2025–2026) survey of French companies' veille practices was found (e.g. by ADBS, CCI or AFNOR). Searching for one would strengthen the project's context section.
- No verified pricing data for veille tools was collected. That belongs in the tools-comparison research notes.
