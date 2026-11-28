# Big Data Storage & Processing Technologies (Hadoop, engines, NoSQL/search, lakehouse, cloud platforms) — status late 2026

> Method note for the report writer: facts tagged **[verified]** were confirmed through web searches run on 2026-11-28 (the URL is the page that the search surfaced). Untagged facts are well-established background facts, cited to the official project/vendor page; they were not re-fetched this session, so exact version numbers there should be treated with slight caution. Market figures from secondary blogs are flagged.

---

## 1. Hadoop ecosystem — what is still relevant and what is legacy/retired in 2026

### Takeaway
Hadoop's *ideas* (distributed file system + moving compute to data + commodity clusters) survive everywhere, but the on-premise Hadoop stack has largely been displaced by cloud object storage (S3/ADLS/GCS) + Spark/Trino + open table formats. In 2026, HDFS, YARN, Hive (mainly its Metastore), HBase, ZooKeeper and Impala are still maintained; MapReduce and Pig are legacy; Sqoop (2021) and Oozie (2025) are officially retired to the Apache Attic.

### Cited Findings
**Origins**
- Hadoop is an open-source reimplementation of Google's GFS (2003) and MapReduce (2004) papers; MapReduce = map phase (key/value emission) + shuffle/sort + reduce phase, writing intermediate results to disk — [Dean & Ghemawat, MapReduce (OSDI 2004)](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/); [Apache Hadoop](https://hadoop.apache.org/)
- Hadoop is still actively released: 3.4.0 (17 Mar 2024, 2,888 fixes/improvements; S3A connector moved to AWS SDK v2), 3.4.1 (dropped S3 Select, deprecated WASB in favour of ABFS), 3.4.2 (29 Aug 2025) **[verified]** — [Hadoop 3.4.0 release](https://hadoop.apache.org/release/3.4.0.html); [Hadoop 3.4.1 release notes](https://hadoop.apache.org/docs/r3.4.1/hadoop-project-dist/hadoop-common/release/3.4.1/RELEASENOTES.3.4.1.html); [Hadoop 3.4.2 release](https://hadoop.apache.org/release/3.4.2.html). A 3.4.3 release-notes file and a docs tree for r3.5.0 exist on mirrors/the site, but release dates were not confirmed — [3.4.3 notes mirror](https://ftp.kaist.ac.kr/apache/hadoop/core/hadoop-3.4.3/RELEASENOTES.md)
- Note the cloud focus of recent Hadoop work (S3A, ABFS connectors): Hadoop's code is now often used as a *client library to object stores* rather than as an on-prem cluster — inference supported by the 3.4.x release notes above **[verified]**.

**Component-by-component status table (late 2026)**

| Component | Role | Language | License | Status 2026 |
|---|---|---|---|---|
| **HDFS** | Distributed block-replicated file system (NameNode metadata + DataNodes, 3x replication default) | Java | Apache 2.0 | Maintained; still used on-prem (banks, telcos, gov), but object storage is the default for new builds — [Hadoop docs](https://hadoop.apache.org/docs/current/) |
| **MapReduce** | Disk-based batch processing model | Java | Apache 2.0 | **Legacy** — superseded by Spark/Tez; still shipped in Hadoop — [Hadoop docs](https://hadoop.apache.org/docs/current/) |
| **YARN** | Cluster resource manager (ResourceManager + NodeManagers) | Java | Apache 2.0 | Maintained; but Kubernetes is the default scheduler for new Spark/Flink deployments — [Hadoop docs](https://hadoop.apache.org/docs/current/) |
| **Hive** | SQL-on-Hadoop (HiveQL → Tez/MapReduce); **Hive Metastore (HMS)** is the de-facto legacy catalog | Java | Apache 2.0 | Active: Hive 4.0 GA in 2024 with Iceberg integration; HMS still widely used as catalog — [Apache Hive](https://hive.apache.org/). Spark 4.1 added support for Hive Metastore 4.1 **[verified]** — [Spark 4.1.0 release notes](https://spark.apache.org/releases/spark-release-4.1.0.html) |
| **HBase** | Wide-column NoSQL on HDFS (BigTable clone) | Java | Apache 2.0 | Maintained, niche — [Apache HBase](https://hbase.apache.org/). Hadoop 3.4.2 dropped HBase v1 timeline-service support **[verified]** — [Hadoop 3.4.2 notes](https://hadoop.apache.org/docs/r3.4.2/hadoop-project-dist/hadoop-common/release/3.4.2/RELEASENOTES.3.4.2.html) |
| **Pig** | Pig Latin dataflow scripting → MapReduce | Java | Apache 2.0 | **Legacy** (very low activity; replaced by Spark) — [Apache Pig](https://pig.apache.org/) |
| **ZooKeeper** | Distributed coordination (config, leader election, locks) | Java | Apache 2.0 | Maintained, but its biggest user Kafka removed the dependency (Kafka 4.0 = KRaft only) — [Apache ZooKeeper](https://zookeeper.apache.org/); [Kafka 4.0 announcement](https://kafka.apache.org/blog) |
| **Oozie** | XML workflow scheduler for Hadoop jobs | Java | Apache 2.0 | **RETIRED** Feb 2025, moved to Attic Apr 2025 **[verified]** — [Apache Attic: Oozie](https://attic.apache.org/projects/oozie.html). Replaced by Apache Airflow, Dagster, Prefect |
| **Sqoop** | Bulk RDBMS ↔ HDFS transfer | Java | Apache 2.0 | **RETIRED** June 2021, Attic July 2021 **[verified]** — [Apache Attic: Sqoop](https://attic.apache.org/projects/sqoop.html). Replaced by Spark JDBC, Kafka Connect/Debezium (CDC), Airbyte, Fivetran |
| **Ambari** | Cluster provisioning/monitoring UI | Java/JS | Apache 2.0 | Was moved to the Attic and then **reinstated** by the community (per Attic board minutes) **[verified]** — [ASF board minutes: Attic](https://whimsy.apache.org/board/minutes/Attic.html); low relevance (Cloudera uses Cloudera Manager) |
| **Impala** | MPP low-latency SQL engine (C++), originally Cloudera | C++/Java | Apache 2.0 | Active mainly inside Cloudera CDP — [Apache Impala](https://impala.apache.org/) |
| **Cloudera CDP** | Commercial distribution (merged with Hortonworks 2019), hybrid/multi-cloud "data platform", Iceberg-centred | — | Commercial | Private company since 2021 (KKR/CD&R buyout); repositioned around "open data lakehouse" on Iceberg and hybrid/sovereign cloud — [Cloudera](https://www.cloudera.com/); Cloudera blog on Iceberg as enterprise standard **[verified]** — [Cloudera blog](https://www.cloudera.com/blog/business/the-iceberg-wave-how-an-open-format-became-an-enterprise-standard.html) |

### Inferences
- For an L3 course: teach HDFS/MapReduce/YARN as the *conceptual foundation* (data locality, replication, shuffle, fault tolerance), but present Spark + object storage + Iceberg/Delta as the current practice.
- The Hive *Metastore* outlived Hive-the-engine: it is the ancestor of today's catalogs (AWS Glue, Unity Catalog, Apache Polaris).
- Retirement pattern: tools tightly coupled to MapReduce (Sqoop, Oozie, Pig) die first; tools that are general-purpose (ZooKeeper, HBase, Hive Metastore) linger.

### Gaps
- No reliable 2025–2026 quantitative data found on Hadoop cluster decline (number of installations, Cloudera revenue — Cloudera is private and does not publish results).
- Exact current status of Pig (any 2025 release?) and Ambari 3.x not verified.

---

## 2. Distributed processing engines (Spark, Flink, Storm, Beam, Kafka Streams, Dask, Ray, Polars, DuckDB, Trino/Presto, Druid, Pinot, ClickHouse)

### Takeaway
Apache Spark remains the dominant general-purpose engine (batch + micro-batch streaming + ML), now at 4.1 with a new low-latency Real-Time Mode and declarative pipelines; Apache Flink 2.x is the reference for true event-at-a-time streaming; Storm is legacy. A strong 2024–2026 trend is "small big data" on a single node (DuckDB, Polars) and real-time OLAP stores (ClickHouse, Druid, Pinot) beside federated SQL engines (Trino).

### Cited Findings
**Apache Spark**
- In-memory distributed engine (RDD → DataFrame/Dataset API), driver + executors, DAG scheduler, Catalyst optimizer, runs on YARN, Kubernetes, standalone; APIs in Scala, Java, Python (PySpark), SQL, R; Apache 2.0. Modules: Spark SQL, Structured Streaming, MLlib, GraphX (GraphX is effectively in maintenance; GraphFrames is the DataFrame-based alternative) — [Apache Spark](https://spark.apache.org/)
- Spark 4.0 (2025): ANSI SQL mode on by default, VARIANT type for semi-structured data, SQL scripting, Spark Connect (thin client/server), Python Data Source API — [Spark 4.0.0 release notes](https://spark.apache.org/releases/spark-release-4.0.0.html)
- Spark 4.1.0: second 4.x release, >1,800 Jira tickets, >230 contributors; headline features **Spark Declarative Pipelines (SDP)** (declare datasets/queries, Spark manages ordering, parallelism, checkpoints, retries) and **Real-Time Mode in Structured Streaming** (first official support for continuous sub-second latency) **[verified]** — [Spark 4.1.0 release](https://spark.apache.org/releases/spark-release-4.1.0.html); [Databricks: Introducing Apache Spark 4.1](https://www.databricks.com/blog/introducing-apache-sparkr-41)
- Spark 4.1 also: GA SQL Scripting, VARIANT shredding, recursive CTEs, approximate sketch functions, Spark ML on Spark Connect Python client GA; preview of GEOGRAPHY/GEOMETRY/TIME types **[verified]** (via Databricks session listings, secondary) — [Databricks DAIS session](https://www.databricks.com/dataaisummit/session/whats-new-apache-sparktm-41); 4.1.1 is a security/correctness maintenance release — [Spark 4.1.1](https://spark.apache.org/releases/spark-release-4.1.1.html)
- Managed clouds lag upstream: Amazon EMR Serverless announced Spark 4.0.1 (preview) in Nov 2025 **[verified]** — [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2025/11/amazon-emr-serverless-apache-spark)
- 96.4% of respondents in a Jan-2026 Iceberg-practitioner survey use Spark with Iceberg (self-selected sample, directional) **[verified]** — [2025 State of the Apache Iceberg Ecosystem](https://datalakehousehub.com/blog/2026-02-state-of-the-apache-iceberg-ecosystem/)

**Apache Flink**
- Stateful stream processor (true per-event processing, event time, watermarks, exactly-once via distributed snapshots/checkpoints); JobManager + TaskManagers; Java/Scala, SQL/Table API, PyFlink; Apache 2.0; batch treated as bounded stream — [Apache Flink](https://flink.apache.org/)
- Flink 2.0 (2025) introduced **disaggregated state management**: remote DFS/object store as primary state storage, local disk as cache (ForSt state store, async state APIs) for cloud-native elasticity; described as partially complete/beta in 2.0 **[verified]** — [VLDB 2025 paper](https://vldb.org/pvldb/volumes/18/paper/Disaggregated%20State%20Management%20in%20Apache%20Flink%202.0); [Flink 2.0 release notes](https://apache.googlesource.com/flink/+show/master/docs/content/release-notes/flink-2.0.md); [Flink 2.0 release wiki](https://cwiki.apache.org/confluence/display/FLINK/2.0+Release)
- Commercial: Confluent (Confluent Cloud for Apache Flink), Ververica (original creators, Alibaba-owned), AWS Managed Service for Apache Flink — [Ververica: Flink 2.0](https://www.ververica.com/blog/embracing-the-future-apache-flink-2-0)

**Other engines (summary)**
- **Apache Storm**: first popular stream processor (Twitter, 2011); spouts/bolts topologies, at-least-once; still an Apache project but **legacy/declining** — [Apache Storm](https://storm.apache.org/)
- **Apache Beam**: unified programming model (not an engine); pipelines run on "runners" (Google Cloud Dataflow, Flink, Spark); Java, Python, Go; Apache 2.0 — [Apache Beam](https://beam.apache.org/)
- **Kafka Streams**: Java *library* (no cluster) for stream processing on Kafka topics, exactly-once, state stores; Apache 2.0. Kafka 4.0 (2025) removed ZooKeeper (KRaft mode only) — [Kafka Streams docs](https://kafka.apache.org/documentation/streams/); [Kafka blog](https://kafka.apache.org/blog)
- **Dask**: parallel Python (pandas/NumPy-like API on clusters); BSD-3 — [Dask](https://www.dask.org/)
- **Ray**: distributed Python framework for AI/ML (tasks, actors; Ray Data, Train, Serve); Apache 2.0; created at UC Berkeley RISELab, commercialised by Anyscale; used by OpenAI, Uber etc. per Anyscale — [Ray](https://www.ray.io/)
- **Polars**: DataFrame library in Rust (Apache Arrow memory, lazy query optimizer, multithreaded); Python/Rust; MIT — [Polars](https://pola.rs/)
- **DuckDB**: embedded in-process columnar OLAP SQL database ("SQLite for analytics"), reads Parquet/CSV/JSON/Iceberg/Delta directly, from Python/R/CLI; MIT; 1.0 released 2024 — [DuckDB](https://duckdb.org/)
- **Trino** (ex-PrestoSQL, renamed 2020) / **Presto** (Meta → Linux Foundation): federated MPP SQL query engines with connectors (Hive/Iceberg/Delta, RDBMS, Kafka, Elasticsearch…); no storage of their own; Java; Apache 2.0. Amazon Athena is built on Trino/Presto — [Trino](https://trino.io/); [Presto](https://prestodb.io/); [Amazon Athena](https://aws.amazon.com/athena/)
- **Apache Druid** (real-time OLAP, segment-based, sub-second slice-and-dice; Imply), **Apache Pinot** (user-facing real-time analytics, LinkedIn/Uber; StarTree), **ClickHouse** (columnar OLAP DBMS from Yandex, C++, Apache 2.0; ClickHouse Inc.; very popular for logs/observability) — [Druid](https://druid.apache.org/); [Pinot](https://pinot.apache.org/); [ClickHouse](https://clickhouse.com/)

**Comparison table — streaming engines**

| | Apache Spark (Structured Streaming) | Apache Flink | Apache Storm | Kafka Streams |
|---|---|---|---|---|
| Model | Micro-batch (+ new Real-Time Mode in 4.1) | Native event-at-a-time | Native event-at-a-time (tuples) | Library, per-record |
| Latency | ~100 ms–seconds (sub-second with RTM) | milliseconds | milliseconds | milliseconds |
| Batch | Excellent (primary strength) | Yes (bounded streams) | No | No |
| State / guarantees | Checkpointed state, exactly-once (with idempotent sinks) | Large managed state, exactly-once, event time & watermarks; disaggregated state in 2.x | At-least-once (Trident for exactly-once, legacy) | Exactly-once within Kafka |
| Languages | Scala, Java, Python, SQL, R | Java, SQL, Python | Java (+ multi-lang) | Java/Scala |
| Deploy | YARN, K8s, Databricks, EMR, Dataproc, Fabric | YARN, K8s, Confluent, AWS MSF | Own cluster (Nimbus/Supervisors, ZooKeeper) | Inside your app |
| Status 2026 | Dominant | Streaming leader | Legacy | Active, Kafka-centric |

Sources: [Spark](https://spark.apache.org/), [Spark 4.1.0](https://spark.apache.org/releases/spark-release-4.1.0.html), [Flink](https://flink.apache.org/), [Storm](https://storm.apache.org/), [Kafka Streams](https://kafka.apache.org/documentation/streams/)

**Comparison table — "small big data" vs cluster vs query engines**

| Tool | Type | Scale | Best for |
|---|---|---|---|
| pandas | Single-thread DataFrame | < RAM | Exploration |
| Polars | Multithreaded Rust DataFrame | Up to ~100s of GB on one machine (streaming engine) | Fast ETL in Python |
| DuckDB | Embedded OLAP SQL | Single machine, larger-than-RAM spill | SQL on Parquet files, notebooks, student projects |
| Dask / Ray | Distributed Python | Cluster | Python-native scale-out, ML (Ray) |
| Spark | Distributed engine | TB–PB cluster | Heavy ETL, ML, streaming |
| Trino | Federated SQL | Cluster, no storage | Interactive SQL across many sources |
| ClickHouse / Druid / Pinot | Real-time OLAP stores | Cluster | Sub-second dashboards, logs, user-facing analytics |

Sources: [Polars](https://pola.rs/), [DuckDB](https://duckdb.org/), [Dask](https://www.dask.org/), [Ray](https://www.ray.io/), [Trino](https://trino.io/), [ClickHouse](https://clickhouse.com/)

### Inferences
- Spark's 4.1 Real-Time Mode narrows the historical latency gap with Flink; Flink 2.x's disaggregated state narrows Spark's elasticity advantage — the two are converging.
- For a student "veille" project (thousands to millions of articles/tweets), DuckDB/Polars on a laptop are usually sufficient; Spark is justified only for multi-GB/TB data or for learning purposes (e.g., in Databricks Free Edition).

### Gaps
- No reliable independent market-share data for streaming engines found in this session.
- Current DuckDB, Polars, Flink and Ray version numbers as of Nov 2026 not verified (check project sites).

---

## 3. NoSQL & search databases (MongoDB, Cassandra, HBase, Redis, Neo4j, Elasticsearch/OpenSearch, Solr, vector DBs)

### Takeaway
NoSQL families map to access patterns: document (MongoDB), wide-column (Cassandra, HBase), key-value/in-memory (Redis/Valkey), graph (Neo4j — relationship/network analysis for intelligence work), search (Elasticsearch/OpenSearch/Solr) and vector (Milvus, Qdrant, Weaviate, pgvector, Pinecone — semantic search/RAG). Licensing turbulence (Elastic 2021→AGPL 2024; Redis 2024→AGPL 2025) is a key 2021–2025 storyline; both returned to an OSI open-source licence but forks (OpenSearch, Valkey) persist under foundations.

### Cited Findings
**Licensing timeline**
- Elastic moved Elasticsearch/Kibana from Apache 2.0 to SSPL/Elastic License (2021), which triggered AWS's OpenSearch fork; in late Aug 2024 Elastic added **AGPLv3** as a third licence option (effective with 8.16) **[verified]** — [Elastic: "Elasticsearch is open source. Again!"](https://www.elastic.co/blog/elasticsearch-is-open-source-again); [InfoQ](https://www.infoq.com/news/2024/09/elastic-open-source-agpl)
- Sept 2024: AWS transferred OpenSearch to the Linux Foundation, which created the **OpenSearch Software Foundation** **[verified]** — [TechCrunch](https://techcrunch.com/2024/09/16/aws-brings-opensearch-under-the-linux-foundation-umbrella); [The New Stack](https://thenewstack.io/aws-transfers-opensearch-to-the-linux-foundation/)
- Redis moved from BSD to RSALv2/SSPLv1 in 2024 (spawning the Linux Foundation **Valkey** fork); Redis 8 (GA 1 May 2025) added **AGPLv3** as a tri-licence option and merged Redis Stack modules (JSON, Time Series, Query Engine, vector sets) into "Redis Open Source" **[verified]** — [Redis blog: AGPLv3](https://redis.io/blog/agplv3/); [The Register](https://www.theregister.com/2025/05/01/redis_returns_to_open_source/); [The Stack](https://www.thestack.technology/redis-reverts-to-open-source/)
- Critics call AGPL "halfway" open (most restrictive popular OSS licence) — Percona's Peter Zaitsev, quoted by [InfoQ](https://www.infoq.com/news/2025/05/redis-agpl-license) **[verified]**
- MongoDB has used SSPL (not OSI-approved) since 2018 — [MongoDB licensing FAQ](https://www.mongodb.com/legal/licensing/community-edition)

**Popularity data**
- Stack Overflow 2025 survey: PostgreSQL is the most-used database (secondary sources report ~55.6% of all respondents / ~58% of professionals; figures differ by sub-population), followed by MySQL, SQLite, SQL Server; Redis reported as gaining users (≈5th) **[verified, secondary — conflicting figures]** — [Stack Overflow Survey 2025 – Technology](https://survey.stackoverflow.co/2025/technology/); [I-Programmer](https://i-programmer.info/news/99-professional/18213-what-does-stack-overflows-survey-tell-us.html); [EDB blog](https://enterprisedb.com/blog/postgresqls-incredible-trip-top-developers-0)
- DB-Engines 2026: Oracle still #1 (score ≈1123 in Aug 2026), SQL Server #3; Redis reported to have risen to 6th in 2026 (secondary report). DB-Engines measures *popularity* (searches, jobs, Q&A mentions), not installations **[verified, secondary]** — [DB-Engines ranking](https://db-engines.com/en/ranking); [Wikipedia: DB-Engines ranking](https://en.wikipedia.org/wiki/DB-Engines_ranking); [Redgate Simple Talk 2026](https://www.red-gate.com/simple-talk/databases/what-are-the-top-database-platforms-in-2026-a-look-at-the-latest-data/)

**NoSQL & search summary table**

| System | Model | Architecture (short) | Lang. | License (2026) | Typical users / use | Strengths | Weaknesses |
|---|---|---|---|---|---|---|---|
| **MongoDB** | Document (BSON/JSON) | Replica sets + sharding; Atlas cloud; Atlas Vector Search | C++ | SSPL (Community) / commercial | Web apps, content, catalogs | Flexible schema, dev-friendly, aggregation pipeline | SSPL not OSI; joins limited |
| **Cassandra** | Wide-column | Masterless ring (Dynamo-style), tunable consistency, LSM storage; 5.0 added SAI indexes & vector search | Java | Apache 2.0 | Netflix, Apple, Discord-scale write-heavy time-series | Linear write scalability, multi-DC HA | Query-driven modeling, no joins, eventual consistency |
| **HBase** | Wide-column on HDFS | RegionServers + HMaster + ZooKeeper | Java | Apache 2.0 | Legacy Hadoop shops | Strong consistency, random R/W on HDFS | Operational complexity; declining |
| **Redis / Valkey** | In-memory key-value + structures (+ vectors) | Single-threaded core, replication, Redis Cluster | C | Redis: RSALv2/SSPL/AGPLv3; Valkey: BSD | Caching, sessions, queues, rate limiting, real-time leaderboards | Sub-ms latency | RAM-bound cost; durability trade-offs |
| **Neo4j** | Property graph | Native graph storage, Cypher (GQL ISO standard 2024), Graph Data Science library | Java | Community GPLv3 / Enterprise commercial; AuraDB cloud | Fraud detection, investigative journalism (ICIJ Panama Papers), knowledge graphs, intelligence/link analysis | Multi-hop relationship queries, visualisation (Bloom) | Horizontal scaling harder than KV stores |
| **Elasticsearch** | Search engine / document store on Lucene | Shards + replicas across nodes; inverted index; aggregations; dense-vector kNN | Java | SSPL / Elastic License / AGPLv3 | Logs, SIEM, site search, monitoring, veille | Full-text relevance, near-real-time, rich aggregations | Memory hungry; not a primary transactional DB |
| **OpenSearch** | Fork of ES 7.10 | Same architecture; OpenSearch Dashboards | Java | Apache 2.0 (Linux Foundation) | AWS OpenSearch Service users | Truly open governance | Feature divergence from Elastic |
| **Apache Solr** | Search engine on Lucene | SolrCloud (ZooKeeper-coordinated) | Java | Apache 2.0 | Libraries, e-commerce, enterprise search | Mature, open governance | Smaller momentum than ES/OpenSearch |

Sources: [MongoDB](https://www.mongodb.com/), [Cassandra](https://cassandra.apache.org/), [HBase](https://hbase.apache.org/), [Redis licences](https://redis.io/community/licenses/), [Valkey](https://valkey.io/), [Neo4j](https://neo4j.com/), [ICIJ & Neo4j (Panama Papers)](https://neo4j.com/blog/analyzing-panama-papers-neo4j/), [ISO/IEC 39075 GQL](https://www.iso.org/standard/76120.html), [Elastic licensing FAQ](https://www.elastic.co/pricing/faq/licensing), [OpenSearch](https://opensearch.org/), [Solr](https://solr.apache.org/)

**Vector databases (semantic search, RAG)**

| System | Type | Lang. | License | Notes |
|---|---|---|---|---|
| **Milvus** (Zilliz) | Distributed vector DB | Go/C++ | Apache 2.0 (LF AI & Data) | Billion-scale, many index types (HNSW, IVF, DiskANN) |
| **Qdrant** | Vector DB | Rust | Apache 2.0 | Payload filtering, good single-node performance |
| **Weaviate** | Vector DB w/ hybrid (BM25+vector) search | Go | BSD-3 | Built-in vectorizer modules |
| **pgvector** | PostgreSQL extension | C | PostgreSQL licence | Vectors next to relational data; "just use Postgres" trend |
| **Pinecone** | Managed serverless SaaS | — | Proprietary | No self-hosting |
| Also: Elasticsearch/OpenSearch kNN, Redis vector sets, MongoDB Atlas Vector Search, Cassandra 5 | | | | General-purpose DBs adding vector features |

Sources: [Milvus](https://milvus.io/), [Qdrant](https://qdrant.tech/), [Weaviate](https://weaviate.io/), [pgvector](https://github.com/pgvector/pgvector), [Pinecone](https://www.pinecone.io/); Redis vector sets in core Redis 8 **[verified]** — [Redis blog](https://redis.io/blog/agplv3/)

### Inferences
- For a "veille" (monitoring/watch) project: Elasticsearch/OpenSearch for full-text search over collected articles; Neo4j for actor/relationship maps (who-cites-whom, company–person networks); a vector store (pgvector or Qdrant) for semantic similarity and LLM-based Q&A (RAG) over the corpus.
- The "re-open-sourcing" wave (Elastic 2024, Redis 2025) happened after community forks gained traction under neutral foundations — forks are a credible check on vendor relicensing.
- Vector search is becoming a *feature* of existing databases rather than requiring a dedicated product.

### Gaps
- Exact Stack Overflow 2025 percentages for Elasticsearch, MongoDB, Redis could not be extracted from the official page; secondary figures conflict.
- Current DB-Engines positions of MongoDB, Elasticsearch, Cassandra, Neo4j not retrieved.

---

## 4. Data lakes, warehouses, lakehouses; table formats (Delta, Iceberg, Hudi); file formats (Parquet, ORC, Avro); object storage

### Takeaway
Warehouse = structured, schema-on-write, SQL/BI; lake = cheap object storage of raw files, schema-on-read (risk of "data swamp"); lakehouse = lake + open table format adding ACID transactions, schema evolution and time travel so warehouse-style SQL and ML run on the same open files. Apache Iceberg has emerged as the cross-vendor standard (v3 spec 2025; Databricks bought Tabular in 2024; Snowflake's Polaris catalog became an Apache top-level project in Feb 2026), while Delta Lake remains Databricks' native format with interoperability via UniForm.

### Cited Findings
- Lakehouse concept formalised in Armbrust, Ghodsi, Xin, Zaharia, "Lakehouse: A New Generation of Open Platforms that Unify Data Warehousing and Advanced Analytics" (CIDR 2021) — [CIDR 2021 paper](https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf)
- June 2024: Databricks agreed to acquire **Tabular** (founded by Iceberg's creators, Ryan Blue et al.), reportedly for >$1B, to bring Delta Lake and Iceberg interoperability (UniForm); Snowflake reportedly also bid. Same week Snowflake announced the **Polaris** Iceberg REST catalog and promised to open-source it; Databricks open-sourced **Unity Catalog** **[verified]** — [Databricks press release](https://www.databricks.com/company/newsroom/press-releases/databricks-agrees-acquire-tabular-company-founded-original-creators); [TechCrunch](https://techcrunch.com/2024/06/04/databricks-acquires-tabular-to-build-a-common-data-lakehouse-standard); [TechTarget](https://techtarget.com/searchdatamanagement/news/366588032/Databricks-1B-plus-Tabular-acquisition-adds-Iceberg-support)
- **Apache Polaris** graduated to an Apache top-level project in February 2026 **[verified, Dremio-affiliated sources]** — [Dremio newsroom](https://www.dremio.com/newsroom/dremio-deepens-apache-iceberg-leadership-with-v3-support/); [DEV: State of Apache Polaris July 2026](https://dev.to/alexmercedcoder/the-state-of-apache-polaris-in-july-2026-from-incubating-catalog-to-the-governance-layer-of-the-1n3h)
- **Iceberg v3 spec** (2025): deletion vectors, VARIANT type, row lineage, geospatial types, nanosecond timestamps; Iceberg 1.10 (Sept 2025) matured v3 and the REST catalog API, with Google contributions **[verified]** — [Google Open Source Blog](https://opensource.googleblog.com/2025/09/apache-iceberg-110-maturing-the-v3-spec-the-rest-api-and-google-contributions.html); [Snowflake blog on v3](https://www.snowflake.com/ko/blog/apache-iceberg-v3-table-spec-oss-shared-success/)
- Iceberg practitioner survey (Jan 2026, self-selected Iceberg users): 78.6% use Iceberg exclusively among table formats, 39.3% also use Delta; catalogs: AWS Glue 39.3%, Polaris 21.4% **[verified, directional only; sample size unknown]** — [Data Lakehouse Hub survey](https://datalakehousehub.com/blog/2026-02-state-of-the-apache-iceberg-ecosystem/)
- Dremio "is now part of SAP" (banner on Dremio site) **[verified, seen on Dremio page; details not checked]** — [Dremio](https://www.dremio.com/newsroom/dremio-deepens-apache-iceberg-leadership-with-v3-support/)
- AWS launched **S3 Tables** (managed Iceberg tables in S3) in Dec 2024 — [AWS S3 Tables](https://aws.amazon.com/s3/features/tables/)

**Open table formats comparison**

| | Delta Lake | Apache Iceberg | Apache Hudi |
|---|---|---|---|
| Origin | Databricks (2019), now Linux Foundation | Netflix (2017), Apache TLP 2020 | Uber (2016), Apache TLP 2020 |
| Metadata | `_delta_log` JSON transaction log + Parquet checkpoints | Hierarchical metadata files → manifest lists → manifests; catalog pointer (REST/Glue/Polaris/HMS) | Timeline of commits; Copy-on-Write / Merge-on-Read tables |
| Key features | ACID, time travel, MERGE, Z-order/liquid clustering, deletion vectors, UniForm (exposes Iceberg/Hudi metadata) | ACID, hidden partitioning, partition evolution, schema evolution, time travel, branching/tagging, v3 deletion vectors/VARIANT | Upserts/incremental pulls, record-level indexes, CDC-heavy pipelines |
| Engine support | Best on Databricks/Spark; readers for Trino, Flink, DuckDB, Fabric | Broadest multi-engine (Spark, Flink, Trino, Snowflake, BigQuery, Athena/Redshift, DuckDB, Dremio, Cloudera) | Spark, Flink, Presto/Trino; strongest in AWS EMR |
| Momentum 2026 | Strong (Databricks/Fabric ecosystem) | **De-facto industry standard** | Niche (streaming upserts) |

Sources: [Delta Lake](https://delta.io/), [Apache Iceberg](https://iceberg.apache.org/), [Apache Hudi](https://hudi.apache.org/), Iceberg momentum per [Google OSS blog](https://opensource.googleblog.com/2025/09/apache-iceberg-110-maturing-the-v3-spec-the-rest-api-and-google-contributions.html) and [TechCrunch](https://techcrunch.com/2024/06/04/databricks-acquires-tabular-to-build-a-common-data-lakehouse-standard)

**File formats**

| Format | Layout | Origin | Best for |
|---|---|---|---|
| **Parquet** | Columnar, compressed, row groups + column stats | Twitter/Cloudera (Dremel-inspired) | Analytics; default storage of Delta/Iceberg/Hudi |
| **ORC** | Columnar, stripes + indexes | Hortonworks/Hive | Hive workloads |
| **Avro** | Row-based, schema in JSON stored with data, strong schema evolution | Hadoop (Doug Cutting) | Kafka messages, streaming ingestion, write-heavy |
| CSV/JSON | Row/text | — | Exchange, raw landing zone |

Sources: [Apache Parquet](https://parquet.apache.org/), [Apache ORC](https://orc.apache.org/), [Apache Avro](https://avro.apache.org/)

**Object storage**
- Amazon S3, Azure Data Lake Storage Gen2 (hierarchical namespace on Blob; accessed via ABFS — Hadoop deprecated WASB **[verified]**), Google Cloud Storage; MinIO = S3-compatible self-hosted (AGPLv3) — [Amazon S3](https://aws.amazon.com/s3/); [ADLS Gen2](https://learn.microsoft.com/azure/storage/blobs/data-lake-storage-introduction); [GCS](https://cloud.google.com/storage); [MinIO](https://min.io/); [Hadoop 3.4.1 notes](https://hadoop.apache.org/docs/r3.4.1/hadoop-project-dist/hadoop-common/release/3.4.1/RELEASENOTES.3.4.1.html)
- Microsoft OneLake (Fabric) exposes ADLS Gen2 data through "shortcuts" **[verified]** — [Fabric blog for Synapse users](https://blog.fabric.microsoft.com/blog/microsoft-fabric-explained-for-existing-synapse-users?ft=All)

### Inferences
- The industry has converged on a layered "open" stack: object storage → Parquet files → table format (Iceberg/Delta) → catalog (Polaris/Unity/Glue) → any engine (Spark, Trino, Snowflake, DuckDB). Storage and compute are decoupled; the **catalog** is the new battleground.
- Delta-vs-Iceberg is less of a war in 2026 than in 2023 because of UniForm and multi-format readers.

### Gaps
- MinIO's 2025 changes to its community edition (reported removal of admin UI / reduced community distribution) were not verified this session — check before recommending MinIO to students.
- No neutral (non-vendor) adoption statistic on Delta vs Iceberg vs Hudi found.

---

## 5. Cloud data platforms (Databricks, Snowflake, BigQuery, AWS Redshift/EMR/Athena, Microsoft Fabric/Synapse, Cloudera) and free/student access

### Takeaway
Databricks (lakehouse, Spark-born) and Snowflake (cloud warehouse, now Iceberg-capable) are the two independent leaders and are converging (both add Postgres OLTP, AI agents, open catalogs); Databricks overtook Snowflake in run-rate revenue around 2025–2026. Google BigQuery is the serverless reference; Microsoft is steering Synapse users to Fabric; AWS offers a toolkit (S3 + Glue + EMR + Athena + Redshift). Students can practice for free with Databricks Free Edition, BigQuery sandbox, Azure for Students, AWS Educate and the Snowflake 30-day trial.

### Cited Findings
**Market data**
- Snowflake FY2026 (year ended 31 Jan 2026): Q4 revenue $1.28B (+30%), full-year product revenue $4.47B (+29%), net revenue retention 125%, 733 customers >$1M, RPO $9.77B (+42%); FY2027 product revenue guidance $5.66B (~27% growth) **[verified, primary]** — [Snowflake investor press release](https://investors.snowflake.com/news/news-details/2026/Snowflake-Reports-Financial-Results-for-the-Fourth-Quarter-and-Full-Year-of-Fiscal-2026/default.aspx); [SEC 8-K](https://www.sec.gov/Archives/edgar/data/1640147/000162828026011631/fy2026q4earnings.htm)
- Databricks (private) reported ~$4.8B ARR earlier and ~$6.9B annualized revenue by mid-2026 (+80% YoY) per VC/analyst blogs; Databricks figures are self-reported and vary by date **[verified, secondary — treat as approximate]** — [Tomasz Tunguz](https://tomtunguz.com/databricks-widens-lead/); [Sacra](https://sacra.com/research/databricks-at-48b-arr/); [SaaStr](https://www.saastr.com/databricks-vs-snowflake-at-5b-arr-same-revenue-2x-valuation-gap-heres-why)
- Analysts frame Iceberg adoption as a long-term risk for Snowflake (lower switching cost when data sits in open formats on S3/GCS); Jefferies sees room for both vendors **[verified, secondary]** — [Proactive Investors / Jefferies](https://www.proactiveinvestors.com.au/companies/news/1094071/snowflake-faces-intensifying-competition-from-databricks-but-jefferies-sees-room-for-both-1094071.html)
- Convergence moves in 2025: Databricks acquired Neon (serverless Postgres → "Lakebase"); Snowflake acquired Crunchy Data (Postgres) — [Databricks–Neon press release](https://www.databricks.com/company/newsroom/press-releases/databricks-agrees-acquire-neon-help-developers-deliver-ai-systems); [Snowflake–Crunchy Data](https://www.snowflake.com/en/news/press-releases/)

**Microsoft**
- Microsoft states no current plans to retire **Azure Synapse Analytics** but most innovation goes to **Microsoft Fabric** (SaaS unifying Data Factory, Spark data engineering, Data Warehouse, Real-Time Intelligence, Power BI on OneLake); free migration assistant for Synapse Spark artifacts; independent analysts: Synapse "safe to use" near-term but Fabric is the path **[verified]** — [Fabric blog: Fabric for Synapse users](https://blog.fabric.microsoft.com/blog/microsoft-fabric-explained-for-existing-synapse-users?ft=All); [Microsoft Fabric migration](https://www.microsoft.com/en-us/microsoft-fabric/migration); [Directions on Microsoft roadmap (Oct 2025)](https://www.directionsonmicrosoft.com/roadmaps/ref/synapse-analytics-roadmap/)

**Platform comparison**

| | Databricks | Snowflake | Google BigQuery | Microsoft Fabric | AWS (Redshift / EMR / Athena) |
|---|---|---|---|---|---|
| Origin / idea | Spark creators (2013); "Data Intelligence Platform"/lakehouse | Cloud-native warehouse (2012), separated storage & compute | Dremel-based serverless warehouse (2010) | SaaS analytics suite (GA 2023) | Toolkit: Redshift (MPP warehouse, ParAccel-based), EMR (managed Spark/Hadoop/Flink), Athena (serverless Trino on S3) |
| Storage | Your cloud object store; Delta (+ Iceberg via UniForm); Unity Catalog | Managed proprietary storage + Iceberg tables; Polaris/Horizon catalog | Managed Capacitor storage + BigLake/Iceberg tables | OneLake (Delta/Parquet on ADLS) | S3 (+ S3 Tables Iceberg), Redshift managed storage |
| Compute model | Clusters / serverless; Spark, Photon (C++) | Virtual warehouses (auto-suspend), serverless | Serverless slots (on-demand per TB scanned or capacity) | Capacity units (F SKUs) | Provisioned or serverless |
| Languages | Python, SQL, Scala, R | SQL, Python (Snowpark), Java/Scala | SQL, Python (BigFrames), BigQuery ML | SQL, PySpark, KQL, DAX | SQL, PySpark |
| Streaming | Structured Streaming, DLT/Lakeflow, Spark RTM | Snowpipe Streaming, Dynamic Tables | Streaming inserts, Pub/Sub, Dataflow | Eventstreams, Real-Time Intelligence (KQL) | Kinesis, MSK, Managed Flink |
| AI | Mosaic AI, Genie, Model Serving, Agent Bricks | Cortex AI, Snowflake Intelligence | Gemini in BigQuery, Vertex AI | Copilot, Fabric data agents | Bedrock, SageMaker Unified Studio |
| Strengths | ML/AI, open formats, engineering flexibility | Ease of use, governance, data sharing/marketplace | Zero-ops, scale, Google ecosystem | Power BI integration, M365 shops | Breadth, S3 ecosystem |
| Weaknesses | Complexity, cost control | Proprietary storage (mitigated by Iceberg), cost at scale | GCP lock-in, scan-based pricing surprises | Young, capacity model complexity | Many disjoint services |

Sources: [Databricks](https://www.databricks.com/), [Snowflake](https://www.snowflake.com/), [BigQuery](https://cloud.google.com/bigquery), [Microsoft Fabric](https://www.microsoft.com/microsoft-fabric), [Amazon Redshift](https://aws.amazon.com/redshift/), [Amazon EMR](https://aws.amazon.com/emr/), [Amazon Athena](https://aws.amazon.com/athena/)

**Free tiers / education programs (for the L3 student)**

| Offer | What you get | Source |
|---|---|---|
| **Databricks Free Edition** (launched 11 June 2025, replaced Community Edition) | No-cost, serverless (no VMs to manage), SQL + Python, notebooks, dashboards, ETL, Genie, Assistant, Model Serving; non-commercial; up to 5 users per account; part of a $100M education investment **[verified]** | [Databricks press release](https://www.databricks.com/company/newsroom/press-releases/databricks-launches-free-edition-and-announces-100-million); [Free Edition docs](https://docs.databricks.com/aws/en/getting-started/free-edition); [How to teach with Free Edition](https://www.databricks.com/blog/how-teach-databricks-free-edition); [University Alliance](https://www.databricks.com/resources/student-resources) |
| **BigQuery sandbox** | No credit card; limited free storage and query quota per month, tables expire after 60 days (check page for current limits) | [BigQuery sandbox docs](https://cloud.google.com/bigquery/docs/sandbox) |
| **Azure for Students** | Credit (historically US$100) without credit card, renewable yearly, + free services; Fabric trial | [Azure for Students](https://azure.microsoft.com/free/students/) |
| **AWS Educate / AWS Academy** | Free self-paced labs without credit card; AWS Academy via institutions; AWS Free Tier | [AWS Educate](https://aws.amazon.com/education/awseducate/) |
| **Snowflake trial** | 30-day trial with free credits (historically $400); Snowflake for Academia | [Snowflake trial signup](https://signup.snowflake.com/) |

### Inferences
- The Snowflake/Databricks rivalry has shifted from "warehouse vs lake" to "who owns the catalog and the AI agent layer", with both now supporting Iceberg and Postgres.
- For a student project, Databricks Free Edition (Spark + Delta + dashboards) and BigQuery sandbox (SQL on public datasets, e.g., GDELT news events — useful for veille) give realistic platform experience at zero cost.

### Gaps
- Exact 2026 credit amounts/limits for BigQuery sandbox, Azure for Students and Snowflake trial not re-verified this session.
- Gartner/Forrester 2025–2026 Magic Quadrant/Wave positions for cloud DBMS/data platforms not retrieved (paywalled).
- Databricks' official 2026 revenue figure not confirmed from a Databricks primary release.

---

## 6. Reference architectures (Lambda, Kappa, modern data stack, lakehouse, data mesh) and how the pieces fit together

### Takeaway
Lambda (batch + speed layers) gave way to Kappa (one streaming pipeline with replayable log) and then to the lakehouse, where streaming and batch write to the same open tables; the "modern data stack" is the cloud-SaaS assembly (ingestion → cloud warehouse → dbt → BI); data mesh is an organisational principle (domain-owned data products), not a technology.

### Cited Findings
- **Lambda architecture** (Nathan Marz): batch layer (immutable master dataset, e.g., Hadoop), speed layer (Storm), serving layer merging both; drawback: two codebases — [Marz & Warren, *Big Data* (Manning)](https://www.manning.com/books/big-data); critique and **Kappa architecture** proposal: single stream-processing path, reprocess by replaying the Kafka log — [Jay Kreps, "Questioning the Lambda Architecture" (O'Reilly, 2014)](https://www.oreilly.com/radar/questioning-the-lambda-architecture/)
- **Lakehouse**: ACID table formats on object storage serving BI + ML from one copy — [CIDR 2021](https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf); "medallion" bronze/silver/gold layering popularised by Databricks — [Databricks: medallion architecture](https://www.databricks.com/glossary/medallion-architecture)
- **Data mesh** (Zhamak Dehghani, 2019): domain ownership, data as a product, self-serve platform, federated computational governance — [martinfowler.com](https://martinfowler.com/articles/data-monolith-to-mesh.html)
- **Modern data stack**: ELT ingestion (Fivetran/Airbyte) → cloud warehouse (Snowflake/BigQuery/Databricks) → transformation (dbt) → BI (Power BI, Looker, Superset) + orchestration (Airflow) — [dbt Labs: modern data stack](https://www.getdbt.com/blog/future-of-the-modern-data-stack)
- Spark Declarative Pipelines in 4.1 bring the declarative pipeline (DLT-style) pattern into open-source Spark **[verified]** — [Spark 4.1.0 release](https://spark.apache.org/releases/spark-release-4.1.0.html)

**Architecture comparison**

| | Lambda | Kappa | Lakehouse |
|---|---|---|---|
| Paths | Batch + speed (2 codebases) | Stream only (replay log to recompute) | Batch & streaming write same ACID tables |
| Typical tech | HDFS+MapReduce/Spark + Storm, serving in HBase/Cassandra | Kafka + Flink/Kafka Streams | Object store + Iceberg/Delta + Spark/Flink + Trino/warehouse |
| Pros | Accurate batch + low-latency views | One codebase | One copy, open formats, BI + ML |
| Cons | Duplicate logic, complexity | Reprocessing large history is costly | Catalog/governance complexity |
| 2026 status | Legacy pattern | Common for event-driven systems | Dominant pattern |

**How it fits together (typical 2026 veille/analytics pipeline)**
1. Collect: crawlers/APIs/RSS/social → Kafka (or files) — [Kafka](https://kafka.apache.org/)
2. Store raw: object storage (S3/ADLS/GCS/MinIO) in Parquet/JSON (bronze)
3. Process: Spark/Flink (or DuckDB/Polars when small) → clean, deduplicate, NLP enrichment (silver) into Iceberg/Delta tables
4. Serve: warehouse/lakehouse SQL (Databricks SQL, Snowflake, BigQuery, Trino) for BI (gold); Elasticsearch/OpenSearch for full-text search; Neo4j for relationship graphs; vector DB for semantic search/RAG
5. Visualise/monitor: Kibana/OpenSearch Dashboards, Power BI, Superset; orchestrate with Airflow

### Inferences
- Lambda is a useful exam/teaching concept but rarely chosen for new systems in 2026; Spark 4.1 RTM and Flink unify latency classes, reinforcing Kappa/lakehouse designs.

### Gaps
- No quantitative adoption data for data mesh found.

---

## 7. The ELK / Elastic Stack as a classic veille & monitoring stack

### Takeaway
ELK = Elasticsearch (search/analytics store) + Logstash (ingest pipelines) + Kibana (dashboards), extended by Beats (lightweight shippers, increasingly unified into Elastic Agent/Fleet). It remains the archetypal stack for log monitoring, SIEM and media/web monitoring; OpenSearch + OpenSearch Dashboards + Data Prepper/Fluent Bit is the Apache-licensed alternative.

### Cited Findings
- Components: Elasticsearch (Lucene-based distributed search & analytics), Logstash (input→filter→output pipelines, e.g., grok parsing), Kibana (visualisation, Discover, Lens, dashboards, alerting), Beats (Filebeat, Metricbeat, Packetbeat…), Elastic Agent + Fleet as unified collector — [Elastic Stack](https://www.elastic.co/elastic-stack); [Beats](https://www.elastic.co/beats); [Elastic Agent](https://www.elastic.co/elastic-agent)
- Licensing: Elasticsearch and Kibana available under AGPLv3 (plus SSPL & Elastic License) since 8.16 (late 2024) **[verified]** — [Elastic blog](https://www.elastic.co/blog/elasticsearch-is-open-source-again); [Elastic open source page](https://www.elastic.co/about/open-source)
- OpenSearch (Linux Foundation) provides an Apache-2.0 equivalent stack **[verified]** — [TechCrunch](https://techcrunch.com/2024/09/16/aws-brings-opensearch-under-the-linux-foundation-umbrella); [OpenSearch](https://opensearch.org/)
- Elastic positions the stack across Search, Observability and Security (SIEM), and adds vector/semantic search (ELSER, dense vectors) for RAG — [Elastic](https://www.elastic.co/)

### Inferences
- For a veille project: crawl/collect (RSS, APIs) → Logstash or a Python script → Elasticsearch index (with analyzers for French/English text) → Kibana dashboards (term frequency over time, sources, geo maps) and alerting on keywords. This is easy to run locally with Docker under AGPL/free tier.
- Competitors in observability (ClickHouse-based stacks, Grafana Loki) are cheaper at log scale, but ELK remains the reference for *text search + dashboards*.

### Gaps
- No 2025–2026 market-share figures for ELK vs OpenSearch vs Splunk found.

---

## 8. Market adoption data and trends 2024–2026

### Takeaway
Key trends: (1) decline of on-prem Hadoop and retirement of its satellite projects; (2) Iceberg as the open table standard and catalogs (Polaris, Unity) as the new control point; (3) Databricks outgrowing Snowflake, both converging on "data + AI + Postgres" platforms; (4) re-opening of licences (Elastic, Redis) after foundation-backed forks; (5) single-node analytics (DuckDB/Polars) and PostgreSQL as the developers' default; (6) AI integration everywhere (vector search, LLM assistants, agents in data platforms).

### Cited Findings
- Hadoop satellite retirements: Sqoop (2021), Oozie (2025) **[verified]** — [Apache Attic](https://attic.apache.org/projects.html)
- Iceberg: Databricks–Tabular (2024), Polaris TLP (Feb 2026), v3 spec (2025), all major cloud platforms reported offering some v3 support by April 2026 (vendor claims) **[verified]** — [TechCrunch](https://techcrunch.com/2024/06/04/databricks-acquires-tabular-to-build-a-common-data-lakehouse-standard); [Dremio newsroom](https://www.dremio.com/newsroom/dremio-deepens-apache-iceberg-leadership-with-v3-support/); [Google OSS blog](https://opensource.googleblog.com/2025/09/apache-iceberg-110-maturing-the-v3-spec-the-rest-api-and-google-contributions.html)
- Snowflake FY2026 product revenue $4.47B (+29%) vs Databricks ~$6.9B annualized (+80%, secondary) **[verified]** — [Snowflake IR](https://investors.snowflake.com/news/news-details/2026/Snowflake-Reports-Financial-Results-for-the-Fourth-Quarter-and-Full-Year-of-Fiscal-2026/default.aspx); [Tunguz](https://tomtunguz.com/databricks-widens-lead/)
- Licence reversals: Elastic AGPL (2024), Redis AGPL (2025); OpenSearch → Linux Foundation (2024) **[verified]** — [Elastic](https://www.elastic.co/blog/elasticsearch-is-open-source-again); [Redis](https://redis.io/blog/agplv3/); [TechCrunch](https://techcrunch.com/2024/09/16/aws-brings-opensearch-under-the-linux-foundation-umbrella)
- PostgreSQL is the most-used database among developers (Stack Overflow 2025) **[verified, secondary]** — [Stack Overflow 2025](https://survey.stackoverflow.co/2025/technology/); [EDB](https://enterprisedb.com/blog/postgresqls-incredible-trip-top-developers-0)
- Microsoft consolidating analytics into Fabric (Synapse maintained, not extended) **[verified]** — [Fabric blog](https://blog.fabric.microsoft.com/blog/microsoft-fabric-explained-for-existing-synapse-users?ft=All)
- Education push: Databricks Free Edition + $100M talent investment (June 2025) **[verified]** — [Databricks press release](https://www.databricks.com/company/newsroom/press-releases/databricks-launches-free-edition-and-announces-100-million)
- AI integration: Spark 4.x Python/ML on Spark Connect; Redis vector sets; Databricks Genie/Assistant in Free Edition **[verified]** — [Spark 4.1](https://spark.apache.org/releases/spark-release-4.1.0.html); [Redis](https://redis.io/blog/agplv3/); [Databricks Free Edition docs](https://docs.databricks.com/aws/en/getting-started/free-edition)

### Inferences
- "Big Data" as a separate category is dissolving into "data + AI platforms": the hard distributed-systems parts (HDFS, YARN, ZooKeeper) are hidden behind managed services, and students mostly interact through SQL, Python notebooks and open formats.
- Opinion pieces argue the Databricks/Snowflake model faces a ceiling as open formats commoditise storage ("the great data closure") — opinion, not fact — [Towards Data Science](https://towardsdatascience.com/the-great-data-closure-why-databricks-and-snowflake-are-hitting-their-ceiling/)

### Gaps
- Gartner/Forrester 2025–2026 summaries not obtained (paywalled).
- Independent market-size figures for Hadoop/big data market are mostly from low-quality market-research press releases; none used.
- Many 2026 comparison articles found (e.g., tech-insider.org) appear AI-generated aggregators and were deliberately not used as sources.
