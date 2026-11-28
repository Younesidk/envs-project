# Analytics, BI/Visualization, Machine Learning and Text-Mining/NLP Tools for Big Data in an Information-Watch (Veille) Context

> Scope note for the report writer: prices and market positions marked **[verified 2026-11]** were checked against live sources in this research session. Items marked **[official site, not re-verified]** come from the project's official page and long-standing, widely documented facts (license, owner, purpose) but their current pricing was not re-checked this session. Treat exact prices as indicative and tell the reader to check the vendor page.

---

## 1. BI & data visualization tools (incl. Gartner Magic Quadrant leaders)

### Takeaway
The commercial BI market is led by Microsoft Power BI, Salesforce Tableau and Google Looker (all Leaders in both the 2025 and the June 2026 Gartner Magic Quadrant), while open-source tools (Superset, Metabase, Grafana, OpenSearch Dashboards) and free web tools (Tableau Public, Looker Studio, Datawrapper, Flourish) give a student a no-cost path to the same core functions. For veille, the choice is mainly: desktop/enterprise BI for structured KPIs, Kibana/OpenSearch/Grafana for live monitoring of collected streams, and Gephi/D3/Flourish for network and storytelling visuals.

### Cited Findings

**Gartner Magic Quadrant for Analytics & BI (ABI) Platforms**
- 2025 edition published 16 June 2025; 13 vendors evaluated: Alibaba Cloud, AWS, Domo, GoodData, Google, IBM, Incorta, Microsoft, Oracle, Pyramid Analytics, Qlik, Salesforce (Tableau), SAP — [Gartner abstract](https://www.gartner.com/en/documents/6576602)
- 2025 Leaders confirmed by vendor announcements: Microsoft (18th consecutive year; "furthest on Completeness of Vision and highest on Ability to Execute", per Microsoft), Google/Looker (2nd year), Oracle (2nd year) — [Microsoft Fabric blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/forward/ba-p/5174132); [Google Cloud](https://cloud.google.com/resources/content/looker-gartner-magic-quadrant); [Oracle press release](https://www.oracle.com/ae/news/announcement/oracle-named-leader-in-2025-gartner-magic-quadrant-for-analytics-and-business-intelligence-platforms-2025-06-23/)
- **2026 edition** published 29 June 2026 (analysts Anirudh Ganeshan, Edgar Macari, Christopher Long); 18 vendors incl. Microsoft, Oracle, SAP, IBM, Databricks, Sigma. Gartner frames the market as "moving toward agentic AI, governed semantics and AI-augmented decision support" — [Gartner abstract 2026](https://www.gartner.com/en/documents/8062933); [Google Cloud blog, 2 Jul 2026](https://cloud.google.com/blog/products/business-intelligence/looker-in-2026-gartner-analytics-and-bi-platforms-mq); [Bismart](https://blog.bismart.com/en/microsoft-leader-gartner-magic-quadrant-analytics-bi-2026)
- 2026 Leaders confirmed by vendors: Microsoft (19th consecutive year per Bismart), Google (3rd consecutive year), Salesforce/Tableau (claims 14 consecutive years) — [Bismart](https://blog.bismart.com/en/microsoft-leader-gartner-magic-quadrant-analytics-bi-2026); [Google Cloud blog](https://cloud.google.com/blog/products/business-intelligence/looker-in-2026-gartner-analytics-and-bi-platforms-mq); [Tableau](https://www.tableau.com/asset/gartner-magic-quadrant)
- A Dutch trade outlet headlined the 2026 MQ as "Microsoft and Google lead, Databricks big surprise" (page not fully retrievable; the exact Databricks placement could not be confirmed) — [Dutch IT Channel, 7 Jul 2026](https://www.dutchitchannel.nl/news/755010/gartner-bi-2026-microsoft-en-google-leiden-databricks-grote-verrassing)
- Microsoft reports >20 million Power BI semantic models in use and positions "Fabric IQ" to make them context for AI agents — [Bismart](https://blog.bismart.com/en/microsoft-leader-gartner-magic-quadrant-analytics-bi-2026)

**Pricing facts verified this session**
- Power BI Pro rose from $10 to $14/user/month and Premium Per User (PPU) from $20 to $24 on 1 April 2025 — the first increase in ~10 years [verified 2026-11] — [The Register](https://theregister.com/2025/04/02/microsoft_power_bi_hikes/); [Microsoft Power BI blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/Important-update-to-Microsoft-Power-BI-pricing/ba-p/5174341); [Neowin](https://www.neowin.net/amp/microsoft-announces-first-power-bi-price-increase-in-10-years/)
- Copilot in Power BI requires an organisational capacity: paid Fabric F2+ or Power BI Premium P1+; a Pro or PPU licence alone is not sufficient; region restrictions apply — [Microsoft Learn: Fabric Copilot capacity](https://learn.microsoft.com/en-us/fabric/enterprise/fabric-copilot-capacity); [Microsoft Learn: enable Copilot in Power BI](https://learn.microsoft.com/en-gb/power-BI/create-reports/copilot-enable-power-bi); [Fabric blog: AI for all paid SKUs](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/Copilot-and-AI-Capabilities-will-be-accessible-to-all-paid-SKUs/ba-p/5172881)
- Tableau Creator: $75/user/month (Standard, billed annually), $115 (Enterprise); Standard includes Tableau Cloud, Tableau Pulse and Tableau Data Apps [verified 2026-11] — [Tableau pricing](https://www.tableau.com/pricing); [Tableau Teams & Orgs](https://tableau.com/pricing/teams-orgs)
- Tableau Next (agentic analytics on Salesforce Data 360 / Agentforce) is sold with role-based Consumer/Creator licences, annual contract, price via sales; a Tableau+ bundle combines Tableau Cloud+ and Tableau Next. Salesforce says consumption (Flex Credit) charges no longer apply to queries/agentic analytics, while Tableau's own page still mentions Flex credits for some AI features — **sources conflict** — [Salesforce Tableau Next pricing](https://www.salesforce.com/analytics/pricing/tableau-next/); [Tableau pricing](https://www.tableau.com/pricing)
- Qlik Cloud Analytics: Starter from $300/month (user-based, 10 GB fixed capacity); Standard priced on analysed-data capacity (no public list price found); Premium from $2,750/month (adds AutoML "Qlik Predict"); Qlik Answers (GenAI assistant) included in Standard/Premium/Enterprise per English help docs — [Qlik pricing](https://www.qlik.com/us/pricing); [Qlik Help: subscription options](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Introduction/subscription-options-analytics.htm)

**Comparison table: main BI platforms**

| Tool | Owner / license | Free / student option | Pricing (indicative) | Learning curve | Strengths | Weaknesses | URL |
|---|---|---|---|---|---|---|---|
| Microsoft Power BI | Microsoft, proprietary | Power BI Desktop free (Windows); free account cannot share | Pro $14, PPU $24 /user/month [verified]; Copilot needs F2+/P1 capacity | Low–medium (DAX/Power Query harder) | MQ Leader, Excel/M365/Fabric integration, huge community | Desktop Windows-only; sharing requires paid licence; Copilot cost | [powerbi.microsoft.com](https://powerbi.microsoft.com) |
| Tableau (Salesforce) | Salesforce, proprietary | Tableau Public (free, workbooks public); free academic licences via Tableau for Students/Teaching programmes [official site, not re-verified] | Creator $75 (Std) / $115 (Ent) per user/month [verified] | Medium | Best-in-class visual exploration, Pulse, Tableau Next agents | Expensive; Tableau Public data is public | [tableau.com/pricing](https://www.tableau.com/pricing) |
| Qlik Sense / Qlik Cloud Analytics | Qlik, proprietary | Trial; Qlik Academic Program for students [official site, not re-verified] | Starter from $300/mo; Premium from $2,750/mo [verified] | Medium (associative engine, load script) | Associative engine, AutoML, Qlik Answers | Capacity-based pricing is opaque | [qlik.com/pricing](https://www.qlik.com/us/pricing) |
| Looker / Looker Studio | Google, proprietary | Looker Studio free (web); Looker Studio Pro paid [official site, not re-verified] | Looker (enterprise) via sales | Looker Studio low; Looker/LookML high | LookML semantic layer, Gemini agents, BigQuery native | Looker (core) costly; Studio limited modelling | [cloud.google.com/looker](https://cloud.google.com/looker) |
| Apache Superset | Apache Software Foundation, Apache 2.0 | Fully free, self-hosted (Preset offers SaaS) | Free | Medium (SQL, Docker deploy) | 40+ SQL DBs, scales with Druid/ClickHouse, no licence fees | Self-hosting/ops burden | [superset.apache.org](https://superset.apache.org) [official site, not re-verified] |
| Metabase | Metabase Inc., AGPL (open-source edition) + paid cloud/Pro | Open-source edition free | Cloud plans paid | Low (question builder, no SQL needed) | Easiest self-service tool for non-technical users | Fewer advanced viz; Pro features paid | [metabase.com](https://www.metabase.com) [official site, not re-verified] |
| Redash | Open source (BSD-2), acquired by Databricks 2020, now community-maintained | Free self-host | Free | Low–medium (SQL) | Simple SQL-to-dashboard | Slower development since acquisition | [redash.io](https://redash.io) / [GitHub](https://github.com/getredash/redash) [official site, not re-verified] |
| Grafana | Grafana Labs, AGPLv3 (OSS) + Grafana Cloud | OSS free; Grafana Cloud free tier | Cloud paid tiers | Medium | Time-series & real-time dashboards, alerting, many data sources | Not designed for ad-hoc business BI | [grafana.com](https://grafana.com) [official site, not re-verified] |
| Kibana / OpenSearch Dashboards | Elastic (Elastic License/SSPL, AGPL option added 2024) / OpenSearch (Apache 2.0, Linux Foundation) | Both self-hostable free | Elastic Cloud paid | Medium | Full-text search + dashboards over collected documents (ideal for veille corpora), log analytics | Requires running Elasticsearch/OpenSearch cluster | [elastic.co/kibana](https://www.elastic.co/kibana); [opensearch.org](https://opensearch.org) [official site, not re-verified] |

**Comparison table: visualization libraries & storytelling tools**

| Tool | Type / license | Purpose & key features | Learning curve | Strengths / weaknesses | URL |
|---|---|---|---|---|---|
| Apache ECharts | JS library, Apache 2.0 | Declarative charts incl. graphs, maps, large-data rendering (Canvas/WebGL) | Medium | Rich chart catalogue, performant / JSON configs get verbose | [echarts.apache.org](https://echarts.apache.org) |
| D3.js | JS library, ISC | Low-level data-driven DOM/SVG manipulation; any custom viz | High | Unlimited flexibility / steep learning, slow to build | [d3js.org](https://d3js.org) |
| Plotly / Dash | Python/R/JS, MIT (Dash Enterprise paid) | Interactive charts; Dash builds web analytics apps in Python | Low (Plotly Express) – medium (Dash) | Interactive out of the box / complex apps need callbacks knowledge | [plotly.com](https://plotly.com) |
| Streamlit | Python, Apache 2.0 (Snowflake-owned) | Turn Python scripts into data apps; free Community Cloud hosting | Low | Fastest prototype of a veille dashboard / limited layout control | [streamlit.io](https://streamlit.io) |
| Gephi | Desktop, open source (GPL/CDDL) | Network visualization & analysis (ForceAtlas2 layout, modularity communities, centrality) | Medium | Standard for co-occurrence/co-citation maps / desktop only, Java, large graphs heavy | [gephi.org](https://gephi.org) |
| Flourish | Web SaaS (Canva-owned) | Templates for animated/storytelling charts, maps, network graphs, bar-chart races | Low | Free public plan; private projects paid | [flourish.studio](https://flourish.studio) |
| Datawrapper | Web SaaS (Berlin) | Clean, accessible charts, maps, tables for newsrooms; free plan | Very low | Publication-quality in minutes / limited interactivity, small data | [datawrapper.de](https://www.datawrapper.de) |

(Licences/ownership in the two tables above for open-source and SaaS tools: [official site, not re-verified] unless marked.)

### Inferences
- For an L3 student, a realistic zero-cost stack is: Power BI Desktop or Tableau Public (classroom dashboards), Looker Studio (Google Sheets/GA sources), Metabase/Superset (open-source SQL dashboards), Gephi + VOSviewer (networks), Datawrapper/Flourish (publication charts).
- The 2026 MQ framing ("agentic AI, governed semantics") suggests the differentiator among leaders is no longer chart quality but semantic layers that AI agents can query reliably.
- Kibana/OpenSearch Dashboards are the most "veille-native" BI tools because they combine full-text search over crawled documents with dashboards.

### Gaps
- Full 2026 MQ placement (Challengers/Visionaries/Niche; whether Qlik, Oracle, SAP, Databricks are Leaders) could not be verified — Gartner and the Dutch article returned HTTP 403; only vendor self-reports were available.
- Current Looker Studio Pro, Metabase Cloud, Grafana Cloud, Flourish and Datawrapper plan prices were not re-verified this session.
- Tableau's July 2026 "agentic analytics pricing updates" blog was not retrievable (403).

---

## 2. Programming ecosystems and notebooks (Python, R, SQL, Julia; Jupyter, Colab, Databricks, Kaggle)

### Takeaway
Python is the dominant language for data analysis and NLP (~58% of all developers in the 2025 Stack Overflow survey, +7 points year-on-year), with R remaining strong in statistics/scientometrics (tidyverse, Shiny, bibliometrix) and SQL being universal for querying stored veille data. Notebooks (Jupyter, Colab, Kaggle, Databricks) are the standard work environment; Colab and Kaggle give students free GPUs.

### Cited Findings
- Stack Overflow Developer Survey 2025: Python used by ~57.9–58% of respondents, up ~7 percentage points from 2024 — the largest jump of any major language; among people learning to code Python reached 71.8% (66.4% in 2024) — [Stack Overflow Survey 2025 – Technology](https://survey.stackoverflow.co/2025/technology/); [InfoWorld](https://www.infoworld.com/article/4031673/); [ByteIota](https://byteiota.com/python-adoption-jumps-7-points-stack-overflow-2025-survey/)
- Python is used about as much for data analysis (48%) as for web development (46%) per a secondary write-up of Python usage data — [The Register](https://www.theregister.com/software/2025/08/19/python-usage-growing-while-foundation-struggles-for-funds/937983); see also [JetBrains: Why is Python so popular](https://blog.jetbrains.com/pycharm/2025/10/why-is-python-so-popular)

**Ecosystem table**

| Ecosystem / tool | Purpose | Key features | License / cost | Learning curve | Strengths / weaknesses | URL |
|---|---|---|---|---|---|---|
| pandas | Tabular data manipulation | DataFrame, I/O (CSV, Excel, SQL, JSON), group-by, time series | BSD-3, free | Low–medium | De facto standard / single-core, memory-bound | [pandas.pydata.org](https://pandas.pydata.org) |
| Polars | Fast DataFrames (Rust) | Lazy evaluation, multi-threaded, Arrow memory, streaming for larger-than-RAM data | MIT, free | Medium (expression API) | Often much faster than pandas / smaller ecosystem | [pola.rs](https://pola.rs) |
| NumPy | Numerical arrays | N-d arrays, linear algebra, vectorisation | BSD-3 | Low–medium | Foundation of the stack | [numpy.org](https://numpy.org) |
| scikit-learn | Classical ML | Classification, regression, clustering, TF-IDF vectorizers, pipelines | BSD-3 | Medium | Consistent API, excellent docs / no deep learning, no GPU | [scikit-learn.org](https://scikit-learn.org) |
| PySpark (Apache Spark) | Distributed Big Data processing | DataFrames/SQL on clusters, MLlib, Structured Streaming | Apache 2.0 | Medium–high | Scales to TB/PB / cluster overhead for small data | [spark.apache.org](https://spark.apache.org) |
| Jupyter (Notebook/Lab) | Interactive notebooks | Code + text + charts; kernels for Python, R, Julia | BSD-3 | Low | Reproducible exploration / hidden-state pitfalls, weak versioning | [jupyter.org](https://jupyter.org) |
| R + tidyverse | Statistics, data wrangling, ggplot2 | dplyr, tidyr, ggplot2, readr; CRAN packages (bibliometrix, quanteda, tidytext) | GPL, free | Medium | Strongest in statistics/academic social science / less used in production | [tidyverse.org](https://www.tidyverse.org) |
| R Shiny | Web apps in R | Reactive dashboards without JS | GPL-3 (shinyapps.io free tier) | Medium | Quick interactive apps for R users | [shiny.posit.co](https://shiny.posit.co) |
| SQL (PostgreSQL, DuckDB, BigQuery…) | Querying structured data | Joins, aggregations, window functions | Varies (PostgreSQL & DuckDB free) | Low–medium | Universal, every BI tool speaks SQL | [duckdb.org](https://duckdb.org) |
| Julia | High-performance scientific computing | JIT-compiled, multiple dispatch, DataFrames.jl, Flux.jl | MIT | Medium–high | Speed near C / small community and package ecosystem | [julialang.org](https://julialang.org) |
| Google Colab | Hosted Jupyter | Free tier with GPU/TPU (usage-limited), Gemini assistant, Drive integration; Pro paid | Free / paid | Very low | Zero install / sessions time out, resource limits | [colab.research.google.com](https://colab.research.google.com) |
| Kaggle Notebooks | Hosted notebooks + datasets + competitions | Free weekly GPU/TPU quota, public datasets | Free | Low | Learning by example / public by default | [kaggle.com](https://www.kaggle.com) |
| Databricks notebooks | Lakehouse notebooks on Spark | Multi-language, Delta Lake, MLflow, Unity Catalog, AI assistant; free edition for learners | Paid (consumption); free edition | Medium | Enterprise Big Data standard / cost, vendor lock-in | [databricks.com](https://www.databricks.com) |

(Table entries other than the Stack Overflow figures: [official site, not re-verified].)

### Inferences
- For a veille project, a typical pipeline is: collection (scrapers/APIs/RSS) → pandas/Polars cleaning → spaCy/Transformers NLP → BERTopic/clustering → storage in SQL/Elasticsearch → dashboard in Streamlit/Superset/Power BI.
- Polars and DuckDB let a single laptop process tens of millions of rows, often making a Spark cluster unnecessary for student-scale "Big Data".

### Gaps
- Kaggle "State of Data Science and ML" survey: no recent (2024–2026) edition was found/verified this session; the last widely cited one is 2022 — not checked.
- Exact Colab free-tier GPU quotas and Databricks Free Edition terms not re-verified.

---

## 3. Data science / ML platforms (libraries, low-code tools, MLOps, cloud ML)

### Takeaway
Three families coexist: (1) code libraries (scikit-learn, TensorFlow, PyTorch, XGBoost/LightGBM, Spark MLlib, H2O); (2) visual/low-code workflow tools well suited to non-programmers in veille (KNIME, Orange, Altair AI Studio/RapidMiner, Dataiku, Alteryx, Weka, SAS, SPSS); (3) MLOps and cloud platforms (MLflow, SageMaker, Vertex AI, Azure ML). KNIME and Orange are the best free visual entry points for an L3 student.

### Cited Findings
- KNIME Analytics Platform is open source under GPLv3 (with an exception allowing proprietary extensions via the node API); KNIME states users are never required to buy KNIME Business Hub — everything can be done in the free Analytics Platform [verified 2026-11] — [KNIME open-source story](https://www.knime.com/open-source-story)
- KNIME Community Hub: free Personal plan; Team plan reported from ~$99/month for 3 users (G2) vs €250/month (TrustRadius) — **aggregators conflict**; KNIME Business Hub "starts at $39,900/year (€35,000/year)" — [KNIME Hub pricing](https://hub.knime.com/site/pricing); [KNIME pricing](https://tech.knime.org/pricing); [G2](https://www.g2.com/products/knime-analytics-platform/pricing); [TrustRadius](https://www.trustradius.com/products/knime-analytics-platform/reviews/pros-and-cons)
- Qlik Premium adds AutoML ("Qlik Predict"), illustrating ML embedded inside BI — [Qlik Help](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Introduction/subscription-options-analytics.htm)

**Comparison table: ML libraries and platforms** ([official site, not re-verified] for licence/pricing)

| Tool | Category | Purpose & key features | License / pricing (free/student) | Learning curve | Strengths | Weaknesses | URL |
|---|---|---|---|---|---|---|---|
| scikit-learn | Library | Classical ML, preprocessing, model selection | BSD-3, free | Medium | Reference API, docs | No deep learning/GPU | [scikit-learn.org](https://scikit-learn.org) |
| Spark MLlib | Distributed library | ML on Spark clusters (classification, clustering, ALS, feature pipelines) | Apache 2.0 | High | Scale | Fewer algorithms than sklearn | [spark.apache.org/mllib](https://spark.apache.org/mllib/) |
| TensorFlow / Keras | Deep learning | Neural networks, TF Serving, TFLite; Keras 3 multi-backend | Apache 2.0 | High | Production deployment tooling | Losing research share to PyTorch | [tensorflow.org](https://www.tensorflow.org) |
| PyTorch | Deep learning | Dynamic graphs, basis of Hugging Face ecosystem; Linux Foundation (PyTorch Foundation) | BSD-style | High | Dominant in research & NLP | Requires coding & GPU | [pytorch.org](https://pytorch.org) |
| XGBoost / LightGBM | Gradient boosting | Top performance on tabular data | Apache 2.0 / MIT | Medium | Accuracy, speed | Tuning required, less interpretable | [xgboost.ai](https://xgboost.ai); [LightGBM](https://lightgbm.readthedocs.io) |
| H2O.ai (H2O-3, Driverless AI) | AutoML | Distributed in-memory ML, AutoML; H2O-3 open source, Driverless AI commercial | Apache 2.0 / commercial | Medium | AutoML ease | Enterprise features paid | [h2o.ai](https://h2o.ai) |
| KNIME | Visual workflows | Drag-and-drop nodes for ETL, ML, text processing, web/RSS reading, Python/R integration | GPLv3 free [verified] | Low–medium | Free, huge node library incl. Text Processing ext. | UI heavy, large workflows slow | [knime.com](https://www.knime.com) |
| Altair AI Studio (ex-RapidMiner) | Visual workflows | Drag-and-drop ML, AutoModel, text mining extension; RapidMiner acquired by Altair (2022), Altair acquired by Siemens (2025) | Commercial; free/educational licences offered | Low–medium | Mature, education programme | Licensing changes after acquisitions | [altair.com/altair-ai-studio](https://altair.com/altair-ai-studio) |
| Dataiku | Collaborative DS platform | Visual + code recipes, AutoML, GenAI/LLM Mesh, governance; free edition for small use | Commercial; Free Edition | Medium | Bridges analysts & data scientists | Enterprise price | [dataiku.com](https://www.dataiku.com) |
| Alteryx | Analytic process automation | Drag-and-drop data prep/blending, spatial, predictive tools; taken private 2024 | Commercial; SparkED free education programme | Low–medium | Business-analyst friendly | Expensive | [alteryx.com](https://www.alteryx.com) |
| Orange Data Mining | Visual workflows (Univ. Ljubljana) | Widgets for ML, viz, Text add-on (preprocessing, topic modeling, sentiment, word clouds) | GPL, free | Very low | Best teaching tool, text add-on suits veille | Not for very large data | [orangedatamining.com](https://orangedatamining.com) |
| Weka (Univ. Waikato) | Desktop ML workbench | Classic algorithms, Explorer GUI, Java API | GPL, free | Low | Pedagogical | Dated UI, small data | [ml.cms.waikato.ac.nz/weka](https://ml.cms.waikato.ac.nz/weka/) |
| SAS (Viya) | Enterprise analytics | Statistics, ML, text analytics; SAS OnDemand for Academics free | Commercial; free academic cloud | Medium–high | Regulated industries, robustness | Cost, proprietary language | [sas.com](https://www.sas.com) |
| IBM SPSS Statistics / Modeler | Statistics / visual ML | Menu-driven stats; Modeler visual streams incl. text analytics | Commercial; student licences | Low | Social-science standard | Cost, limited for Big Data | [ibm.com/spss](https://www.ibm.com/spss) |
| MLflow | MLOps | Experiment tracking, model registry, deployment, LLM evaluation/tracing | Apache 2.0 (Databricks-led) | Medium | Vendor-neutral standard | Requires infra | [mlflow.org](https://mlflow.org) |
| Amazon SageMaker | Cloud ML | Managed notebooks, training, deployment, Studio; unified with data/analytics in SageMaker Unified Studio | Pay-as-you-go; free tier | High | Scale, AWS integration | Cost complexity | [aws.amazon.com/sagemaker](https://aws.amazon.com/sagemaker/) |
| Google Vertex AI | Cloud ML | AutoML, training, Model Garden (Gemini & open models), agent builder | Pay-as-you-go; trial credits | High | Gemini/BigQuery integration | Cost | [cloud.google.com/vertex-ai](https://cloud.google.com/vertex-ai) |
| Azure Machine Learning | Cloud ML | Designer (low-code), AutoML, MLOps, Azure AI Foundry for LLMs | Pay-as-you-go; Azure for Students credit | High | Microsoft/Fabric integration | Cost | [azure.microsoft.com/products/machine-learning](https://azure.microsoft.com/products/machine-learning) |

### Inferences
- For veille work by non-programmers, KNIME (free, with Text Processing and RSS/web nodes) and Orange (free, Text add-on with topic modelling) are the most realistic platforms; Dataiku/Alteryx/SAS dominate corporate settings.
- Cloud ML platforms are increasingly converging into "AI + data" suites (SageMaker Unified Studio, Vertex AI Agent Builder, Azure AI Foundry), mirroring the BI convergence seen in Fabric and Tableau Next.

### Gaps
- Current Altair AI Studio licensing after the Siemens acquisition, Dataiku Free Edition limits, and Alteryx education terms were not verified this session.
- No 2025–2026 usage-share survey for ML frameworks (PyTorch vs TensorFlow) was retrieved.

---

## 4. Text mining & NLP for veille: techniques and tools

### Takeaway
Veille text analysis chains classic steps (tokenization → normalisation → TF-IDF/keywords → NER → sentiment → topic modelling/clustering → co-occurrence networks → trend and weak-signal detection) with newer embedding/LLM methods (semantic search, BERTopic, RAG, summarisation, knowledge graphs). Open-source Python libraries (spaCy, Hugging Face, BERTopic, Sentence-Transformers) cover nearly all needs; French corpora are best served by CamemBERT/FlauBERT and French textometry tools (IRaMuTeQ, Tropes, CorTexT).

### Cited Findings

**Techniques (definitions for the report)**
- **Tokenization & preprocessing**: splitting text into tokens (words/subwords), lowercasing, stop-word removal, lemmatisation/stemming — prerequisites for every method below (standard; see [spaCy linguistic features](https://spacy.io/usage/linguistic-features)) [official doc, not re-verified]
- **TF-IDF**: weights a term by its frequency in a document times the log-inverse of the number of documents containing it, highlighting distinctive terms; used for keyword extraction, search ranking and as features for classifiers ([scikit-learn TfidfVectorizer](https://scikit-learn.org/stable/modules/feature_extraction.html#tfidf-term-weighting)) [official doc, not re-verified]
- **Topic modelling — BERTopic**: embeds documents with a pre-trained transformer, reduces dimensionality, clusters with HDBSCAN (density-based), then extracts topic words with a *class-based TF-IDF* that treats each cluster as one concatenated document; topics can be merged iteratively; reported as coherent and competitive with LDA and other models [verified] — [Grootendorst 2022, arXiv:2203.05794](https://arxiv.org/abs/2203.05794); [full text](https://arxiv.org/pdf/2203.05794)
- **Topic modelling — LDA** (Blei, Ng & Jordan 2003): probabilistic model where documents are mixtures of topics and topics are distributions over words; implemented in Gensim and scikit-learn ([Gensim LdaModel](https://radimrehurek.com/gensim/models/ldamodel.html)) [official doc, not re-verified]. BERTopic paper positions itself against such classical models — [arXiv:2203.05794](https://arxiv.org/abs/2203.05794)
- **Weak-signal detection**: weak signals are defined as information on current/past developments that helps anticipate (technological) change under uncertainty. A 2022 study mined European Patent Office abstracts with keyword-based text mining (keyword frequency/growth → weak vs strong signals) and word2vec to cluster weak-signal keywords; patents linked to weak signals were more likely to be high-impact — [Open Research Europe / PMC10445809](https://pmc.ncbi.nlm.nih.gov/articles/PMC10445809)
- The EU Joint Research Centre (TIM / weak-signals work) detects emerging technologies by text mining + clustering + scientometric indicators on Scopus publications; its 2021 report lists 93 weak signals — [JRC report](https://publications.jrc.ec.europa.eu/repository/bitstream/JRC129501/kjna31171enn_1.pdf); [EC Knowledge4Policy – TIM Trends](https://knowledge4policy.ec.europa.eu/text-mining/tim-trends_en)
- A 2022 paper combines BERT-based keyword extraction, deep learning and weak-signal analysis with expert validation for early detection of emerging technologies — [arXiv:2205.05449](https://arxiv.org/pdf/2205.05449)
- A business-intelligence architecture using text mining over heterogeneous documents to flag present-day discrete changes that may announce larger shifts (weak signals for BI) — [AI Communications, 10.3233/AIC-190625](https://journals.sagepub.com/doi/10.3233/AIC-190625)
- Other techniques to describe (standard definitions, no single source fetched this session): **keyword extraction** (TF-IDF, RAKE, YAKE, KeyBERT); **NER** (persons, organisations, places, products — key for competitor/actor tracking); **sentiment analysis** (lexicon-based or transformer classifiers — e-reputation monitoring); **clustering** (k-means, HDBSCAN on embeddings — grouping similar news); **classification** (supervised tagging of articles by theme/relevance); **summarisation** (extractive or LLM abstractive — automated newsletters); **co-occurrence network analysis** (terms/actors appearing together → graph in Gephi/VOSviewer, communities = themes); **semantic search with embeddings** (vector similarity rather than keyword match, via Sentence-Transformers + vector DB); **RAG** (retrieval-augmented generation: retrieve relevant documents from the watch corpus, then have an LLM answer with citations); **knowledge graphs** (entities + relations extracted from text, queried for actor/technology links).

**NLP library comparison** ([official site, not re-verified] for licences)

| Tool | Purpose | Key features | License / cost | Learning curve | Strengths | Weaknesses | URL |
|---|---|---|---|---|---|---|---|
| NLTK | Teaching/classic NLP | Tokenizers, stemmers, corpora, WordNet, VADER sentiment | Apache 2.0 | Low | Pedagogical, many corpora | Slow, dated for production | [nltk.org](https://www.nltk.org) |
| spaCy (Explosion) | Industrial NLP pipelines | Tokenization, POS, lemmatisation, NER, dependency parsing; French models (fr_core_news_*); transformer pipelines; spacy-llm | MIT | Medium | Fast, production-ready, good French support | Fewer research models than HF | [spacy.io](https://spacy.io) |
| Gensim | Topic modelling & vectors | LDA, LSI, word2vec, doc2vec, streaming large corpora | LGPL-2.1 | Medium | Memory-efficient for large corpora | Less maintained vs transformers | [radimrehurek.com/gensim](https://radimrehurek.com/gensim/) |
| Hugging Face Transformers | Pre-trained transformer models | 1M+ models on Hub, pipelines for NER, sentiment, zero-shot, summarisation, translation | Apache 2.0 | Medium–high | State of the art, French models | GPU often needed | [huggingface.co/docs/transformers](https://huggingface.co/docs/transformers) |
| Sentence-Transformers (SBERT) | Sentence embeddings | Semantic similarity, search, clustering; multilingual models | Apache 2.0 | Medium | Basis of semantic search & BERTopic | Model choice matters | [sbert.net](https://www.sbert.net) |
| BERTopic | Neural topic modelling | Embeddings + UMAP + HDBSCAN + c-TF-IDF; dynamic topics over time, LLM topic labels, visualisations | MIT | Medium | Topics over time → trend detection | Stochastic results, outlier topic | [maartengr.github.io/BERTopic](https://maartengr.github.io/BERTopic/) |
| Stanza (Stanford) | Multilingual NLP | Neural pipelines for 70+ languages (tokenization, POS, NER, parsing) | Apache 2.0 | Medium | Linguistic accuracy, many languages | Slower than spaCy | [stanfordnlp.github.io/stanza](https://stanfordnlp.github.io/stanza/) |
| CamemBERT | French language model (RoBERTa-based, Inria/Facebook AI, 2020) | Fine-tune for French NER, classification, sentiment | MIT (model card) | High | Strong French baseline | Needs fine-tuning | [huggingface.co/almanach/camembert-base](https://huggingface.co/almanach/camembert-base) |
| FlauBERT | French BERT (CNRS/Univ. Grenoble, 2020) + FLUE benchmark | French classification/NLU | Open (model card) | High | Alternative French model | Less used than CamemBERT | [huggingface.co/flaubert](https://huggingface.co/flaubert) |
| LangChain / LlamaIndex | LLM application frameworks | Document loaders, chunking, vector stores, RAG pipelines, agents | MIT | Medium–high | Fast RAG prototyping over watch corpora | Abstractions change quickly | [langchain.com](https://www.langchain.com); [llamaindex.ai](https://www.llamaindex.ai) |
| OpenAI / Anthropic (Claude) / Mistral APIs | Hosted LLMs | Summarisation, classification, extraction, translation, embeddings (OpenAI, Mistral), agents; Mistral is French, offers open-weight models | Pay per token | Low (API) | Zero-training NLP, multilingual | Cost, data-privacy (GDPR), hallucinations | [platform.openai.com](https://platform.openai.com); [docs.anthropic.com](https://docs.anthropic.com); [docs.mistral.ai](https://docs.mistral.ai) |

**French/academic textometry and corpus tools**

| Tool | Purpose / method | License / cost | Learning curve | Notes | URL |
|---|---|---|---|---|---|
| IRaMuTeQ (Pierre Ratinaud, LERASS Toulouse) | R/Python interface for textometry: Reinert descending hierarchical classification, similarity analysis, word clouds, specificities | GPL, free | Medium | Very popular in French social sciences; requires specific corpus formatting | [iramuteq.org](http://www.iramuteq.org) |
| Tropes | Semantic/cognitive-discursive analysis (style, scenario, semantic classes), French & English | Free | Low | Windows; older software | [tropes.fr](https://www.tropes.fr) |
| Voyant Tools (Sinclair & Rockwell) | Web-based reading & analysis: frequencies, trends, collocates, KWIC, word clouds | Free, open source (GPL) | Very low | Zero install; good quick exploration | [voyant-tools.org](https://voyant-tools.org) |
| Sphinx (Le Sphinx) | Survey + lexical/text analysis (Sphinx iQ), French vendor | Commercial (academic offers) | Low–medium | Common in French business schools/marketing | [lesphinx.eu](https://www.lesphinx.eu) |
| CorTexT Manager | See section 5 (text + scientometrics web platform) | Free web app | Medium | French research infrastructure | [cortext.net](https://www.cortext.net/) |

(Table above: [official site, not re-verified].)

### Inferences
- Topic modelling over time (BERTopic "topics over time", or keyword-growth indicators as in the EPO study) is the practical bridge between NLP and weak-signal detection: a weak signal ≈ a low-frequency term/topic with high growth rate.
- RAG over a curated watch corpus is now the most direct way to "ask questions" of a veille base, but outputs must cite retrieved sources to limit hallucinations — an important caveat for students.
- For French corpora, combining spaCy fr models (NER), CamemBERT-based classifiers and multilingual Sentence-Transformers embeddings is a defensible open-source choice; IRaMuTeQ remains expected in French academic methodology.

### Gaps
- No primary academic survey specifically on text mining for *corporate competitive intelligence* (vs technology foresight) was retrieved; the cited weak-signal studies are patent/science-policy oriented.
- Hugging Face model-card licence details for CamemBERT/FlauBERT were not fetched this session (marked from prior knowledge of official pages).
- Current API pricing for OpenAI/Anthropic/Mistral was deliberately not included (changes frequently; not verified).

---

## 5. Scientometrics/bibliometrics & patent analytics

### Takeaway
Science and technology watch relies on a small set of specialised, mostly free tools: VOSviewer (maps), CiteSpace (burst detection/time-slicing), Bibliometrix/Biblioshiny (R, full bibliometric analysis), Gephi (custom networks), CorTexT Manager (French web platform mixing NLP and scientometrics) and The Lens (free patent + scholarly search with analytics).

### Cited Findings
- CorTexT started in 2008 (IFRIS, then LABEX SITES), was carried by INRA SenS (2010–2014) and by the LISIS laboratory since 2015; hosted at Université Gustave Eiffel [verified] — [Université Gustave Eiffel – platforms](https://plateformes.univ-gustave-eiffel.fr/en/detailed-view/cortext-platform); [cortext.net](https://www.cortext.net/)
- CorTexT covers scientometrics, social network analysis, NLP and spatial analysis, grouped in the online CorTexT Manager; users upload datasets to analyse texts and metadata (authors, categories, citations, places, dates) — [Reflexscience, Univ. Gustave Eiffel](https://reflexscience.univ-gustave-eiffel.fr/en/read/articles/cortext-a-platform-for-researchers-in-the-humanities-and-social-sciences); [médialab Sciences Po](https://www.medialab.sciences-po.fr/en/tools/cortext)
- Supported inputs include Web of Science, Scopus, PubMed, Istex full texts and RIS; >1,000 authors have published citing CorTexT Manager since 2016 (LISIS's own figure, <10% of its user base) — [LISIS training deck 2024](https://docs.cortext.net/trainings/cortext-lisis-2024/cortext-manager-lisis-v06.pdf)
- JRC combines text mining, clustering and scientometric indicators on Scopus to find emerging technologies — [JRC](https://publications.jrc.ec.europa.eu/repository/bitstream/JRC129501/kjna31171enn_1.pdf)
- Patents as weak-signal source (EPO abstracts) — [PMC10445809](https://pmc.ncbi.nlm.nih.gov/articles/PMC10445809)

| Tool | Purpose / key features | License / cost | Learning curve | Strengths / weaknesses | URL |
|---|---|---|---|---|---|
| VOSviewer (CWTS, Leiden; van Eck & Waltman) | Co-authorship, co-citation, bibliographic coupling and term co-occurrence maps from WoS/Scopus/Dimensions/Lens/OpenAlex files | Free | Low | Easiest bibliometric maps / limited statistics | [vosviewer.com](https://www.vosviewer.com) |
| CiteSpace (Chaomei Chen, Drexel) | Time-sliced co-citation networks, citation-burst detection (Kleinberg), emerging trends | Free (basic) | Medium–high | Explicitly built for emerging-trend detection / dense UI | [citespace.podia.com](https://citespace.podia.com) |
| Bibliometrix / Biblioshiny (Aria & Cuccurullo, 2017, J. Informetrics) | Full bibliometric workflow in R; Biblioshiny web GUI: performance analysis, thematic maps, thematic evolution, three-field plots | GPL, free | Low (Biblioshiny) – medium (R) | Comprehensive, reproducible / R install required | [bibliometrix.org](https://www.bibliometrix.org) |
| Gephi | General network analysis/visualisation of exported co-occurrence graphs | Open source, free | Medium | Flexible / manual work | [gephi.org](https://gephi.org) |
| The Lens (Cambia) | Free search over 150M+ patents and 250M+ scholarly works, analytics dashboards, citation linking patent↔science | Free for public/non-commercial; paid institutional | Low | Free patent analytics / advanced features need account | [lens.org](https://www.lens.org) |
| CorTexT Manager | Web platform: term extraction, heterogeneous network maps, topic modelling, geospatial, dynamics ("Sankey" tubes) | Free web app (account) | Medium | French, research-grade, combines NLP & scientometrics [verified scope] | [cortext.net](https://www.cortext.net/) |

(Licences/features other than CorTexT: [official site, not re-verified].)

### Inferences
- A standard L3 bibliometric watch exercise: export records from Scopus/WoS/Lens/OpenAlex → Biblioshiny for indicators → VOSviewer for term co-occurrence maps → CiteSpace bursts for emerging topics.
- CorTexT is a strong French-institution reference to cite in an ENVS/veille project because it is publicly available and developed by a French public research lab.

### Gaps
- The Lens record counts and CiteSpace licensing (it moved to a paid "advanced" model at some point) were not re-verified this session.
- Commercial patent analytics (PatSnap, Orbit Intelligence by Questel, Derwent) were outside this scope and not researched.

---

## 6. Real-time analytics & dashboards for monitoring

### Takeaway
Continuous veille on streams (news, social media, logs) uses a search/time-series store plus a live dashboard: Elasticsearch/OpenSearch + Kibana/OpenSearch Dashboards, Prometheus/InfluxDB + Grafana, or Apache Druid/ClickHouse + Superset, fed by streaming engines (Kafka, Spark Structured Streaming, Flink).

### Cited Findings
- Grafana: open-source (AGPLv3) observability/time-series dashboards with alerting and many data-source plugins; free Grafana Cloud tier — [grafana.com](https://grafana.com) [official site, not re-verified]
- Kibana: dashboarding/exploration on Elasticsearch; Elastic added AGPLv3 as a licence option in 2024 alongside the Elastic License/SSPL; OpenSearch Dashboards is the Apache-2.0 fork under the Linux Foundation's OpenSearch Software Foundation — [elastic.co/kibana](https://www.elastic.co/kibana); [opensearch.org](https://opensearch.org) [official site, not re-verified]
- Apache Druid: real-time OLAP database for sub-second queries on streaming data (native Kafka/Kinesis ingestion), commonly paired with Superset — [druid.apache.org](https://druid.apache.org); [superset.apache.org](https://superset.apache.org) [official site, not re-verified]
- Spark Structured Streaming provides stream processing using the DataFrame API — [Spark docs](https://spark.apache.org/docs/latest/streaming/index.html) [official doc, not re-verified]
- Microsoft Fabric "Real-Time Intelligence" (Eventstreams, Eventhouse/KQL, real-time dashboards, Activator alerts) integrates streaming into the Power BI/Fabric stack — [Microsoft Learn: Real-Time Intelligence](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/overview) [official doc, not re-verified]

| Stack | Ingestion | Store | Dashboard | Best veille use | Cost |
|---|---|---|---|---|---|
| Elastic / OpenSearch | Logstash, Beats, crawlers (e.g., via Python) | Elasticsearch / OpenSearch (full-text index) | Kibana / OpenSearch Dashboards | Searching & tracking keywords in news/social corpora, alerts on spikes | Free self-host; cloud paid |
| Grafana stack | Prometheus, Loki, InfluxDB, SQL | Time-series DBs | Grafana | Monitoring indicators over time (mention counts, prices) | Free OSS; cloud free tier |
| Druid + Superset | Kafka / Kinesis | Apache Druid | Superset | High-volume event analytics with SQL | Free (Apache) |
| Microsoft Fabric RTI | Eventstreams | Eventhouse (KQL) | Real-time dashboards / Power BI | Enterprise Microsoft environments | Fabric capacity (paid) |

### Inferences
- For a student veille dashboard, OpenSearch (Docker) + OpenSearch Dashboards or a Streamlit app over a periodically refreshed SQLite/DuckDB file are the lowest-cost "near real-time" options.

### Gaps
- No benchmarks or adoption statistics for these monitoring stacks were gathered; licence details are from official sites, not re-verified this session.

---

## 7. Trends 2024–2026: GenAI copilots, natural-language querying, AI agents, augmented analytics

### Takeaway
Between 2024 and 2026 every major BI vendor added a generative-AI layer — Copilot in Power BI/Fabric, Tableau Pulse and Tableau Next/Agentforce agents, Gemini in Looker with conversational/BI agents, Qlik Answers — and Gartner's 2026 MQ explicitly evaluates the market on "agentic AI, governed semantics and AI-augmented decision support". The practical lesson: AI answers are only as reliable as the governed semantic layer beneath them.

### Cited Findings
- Gartner 2026 ABI MQ framing: market "moving toward agentic AI, governed semantics and AI-augmented decision support" — [Gartner abstract](https://www.gartner.com/en/documents/8062933) via [Bismart](https://blog.bismart.com/en/microsoft-leader-gartner-magic-quadrant-analytics-bi-2026)
- **Microsoft**: Copilot in Power BI available on paid Fabric F2+ / Premium P1+ capacities (not Pro/PPU alone); Microsoft positions >20M semantic models + Fabric IQ as AI context infrastructure — [Microsoft Learn](https://learn.microsoft.com/en-us/fabric/enterprise/fabric-copilot-capacity); [Fabric blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/Copilot-and-AI-Capabilities-will-be-accessible-to-all-paid-SKUs/ba-p/5172881); [Bismart](https://blog.bismart.com/en/microsoft-leader-gartner-magic-quadrant-analytics-bi-2026)
- Conflict: Fabric blog says Fabric *Copilot Capacity* (centralised billing) still requires F64, while other docs say F2/P1 — **unresolved** — [Fabric blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/Updates-to-Fabric-Copilot-Capacity/ba-p/5172772); [Microsoft Learn](https://learn.microsoft.com/en-us/fabric/enterprise/fabric-copilot-capacity)
- **Google Looker (2026)**: Looker BI agents for natural-language querying of LookML models; dashboard agents; integration with Gemini Enterprise; managed MCP server and Conversational Analytics API to expose the semantic layer to external AI tools (PayPal reportedly scaled conversational analytics to 3,000+ users via Claude Desktop + Looker MCP); Visualization Assistant and Insight Assistant; LookML Agent (VS Code) generating models from BigQuery/AlloyDB; powered by Gemini 3 — [Google Cloud blog, Jul 2026](https://cloud.google.com/blog/products/business-intelligence/looker-in-2026-gartner-analytics-and-bi-platforms-mq)
- **Salesforce Tableau**: Tableau Pulse included in Tableau Standard; Tableau Next = agentic analytics platform with Consumer/Creator roles consuming "agentic experiences", included in some Agentforce editions — [Tableau pricing](https://www.tableau.com/pricing); [Salesforce Tableau Next pricing](https://www.salesforce.com/analytics/pricing/tableau-next/)
- **Qlik**: Qlik Answers generative-AI assistants (questions over indexed documents) included in Standard/Premium/Enterprise; Qlik Predict AutoML in Premium/Enterprise — [Qlik Help](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Introduction/subscription-options-analytics.htm)
- Bismart argues certified data, lineage and validated metrics determine whether AI answers are reliable — [Bismart](https://blog.bismart.com/en/microsoft-leader-gartner-magic-quadrant-analytics-bi-2026)

| Vendor | GenAI / agent feature | What it does | Access requirement |
|---|---|---|---|
| Microsoft Power BI / Fabric | Copilot, Fabric IQ, data agents | NL report generation, DAX help, Q&A over semantic models | Paid Fabric F2+ / P1+ capacity |
| Salesforce Tableau | Tableau Pulse; Tableau Next / Agentforce | Automated metric insights & digests; agentic analytics | Pulse in Standard; Next via role licences/Agentforce |
| Google Looker | Gemini in Looker, BI & dashboard agents, Conversational Analytics API, MCP server | NL querying grounded in LookML; agents in dashboards and external AI clients | Looker licence (Gemini features) |
| Qlik | Qlik Answers, Qlik Predict | GenAI Q&A over documents; AutoML | Standard+ / Premium+ |

### Inferences
- MCP servers and conversational APIs (Looker) indicate BI semantic layers are becoming back-ends for general AI assistants, so a veille analyst may query dashboards from an LLM chat rather than open a BI tool.
- Because Copilot requires capacity licences, students on free/Pro accounts generally cannot use Power BI Copilot; free alternatives are LLM chat assistants plus Python notebooks (Colab's Gemini assistant).

### Gaps
- Specific GA dates for Tableau Agent / Tableau Next features and Gemini-in-Looker pricing were not verified.
- No independent (non-vendor) evaluation of NL-query accuracy in BI copilots was found this session.
