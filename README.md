<div align="center">

<!-- Animated SVG Banner -->
<img src="assets/banner.svg" alt="Awesome Cloud Log Aggregation Banner" width="100%" />

# 📜 Awesome Cloud Log Aggregation 🚀

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Log-Aggregation/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Log-Aggregation?style=social" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

**A curated directory of open-source cloud log aggregation engines, high-throughput OpenTelemetry pipelines, log shippers, and enterprise SaaS log management platforms.**

*Star this repository if you find it useful! 🌟*

</div>

---

## 📖 Table of Contents

- [💻 Open-Source Cloud Log Aggregation Projects](#-open-source-cloud-log-aggregation-projects)
  - [🗄️ Log Storage, Indexing & Search Engines](#️-log-storage-indexing--search-engines)
  - [🚀 Log Collectors, Forwarders & Telemetry Pipelines](#-log-collectors-forwarders--telemetry-pipelines)
  - [📊 Full-Stack Observability & Log Analytics Suites](#-full-stack-observability--log-analytics-suites)
- [🌐 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS & Hosted Cloud Log Management Platforms](#️-saas--hosted-cloud-log-management-platforms)
- [📈 Star History](#-star-history)
- [🤝 Contributing](#-contributing)
- [💖 Support](#-support)

---

## 💻 Open-Source Cloud Log Aggregation Projects

> **🌟 Sorted by GitHub_Stars:** All open-source projects below are ordered in descending order by GitHub Stars_Count within each category. Click any Stars_Badge to explore its stargazers.

### 🗄️ Log Storage, Indexing & Search Engines

- **[Elasticsearch](https://github.com/elastic/elasticsearch)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/elasticsearch?style=social&color=white)](https://github.com/elastic/elasticsearch/stargazers) — Distributed, RESTful search and analytics engine capable of near real-time indexing, full-text log search, vector search, and petabyte-scale log analytics.
- **[Meilisearch](https://github.com/meilisearch/meilisearch)** [![GitHub_Stars](https://img.shields.io/github/stars/meilisearch/meilisearch?style=social&color=white)](https://github.com/meilisearch/meilisearch/stargazers) — Lightning-fast, Rust-powered search engine frequently utilized for low-latency application log indexing and developer-facing audit log search.
- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers) — High-performance, column-oriented SQL database management system widely adopted as the storage engine for petabyte-scale cloud log aggregation.
- **[Grafana Loki](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers) — Horizontally scalable, multi-tenant log aggregation system inspired by Prometheus that indexes only metadata labels rather than full log text, persisting compressed chunks directly to object storage.
- **[ZincSearch](https://github.com/zincsearch/zincsearch)** [![GitHub_Stars](https://img.shields.io/github/stars/zincsearch/zincsearch?style=social&color=white)](https://github.com/zincsearch/zincsearch/stargazers) — Lightweight, Go-based full-text search engine that serves as a drop-in, low-memory alternative to Elasticsearch for log indexing.
- **[OpenObserve](https://github.com/openobserve/openobserve)** [![GitHub_Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers) — Rust-based, cloud-native observability and log engine built on Parquet columnar storage and S3-compatible object stores, delivering up to 140x lower storage costs than Elasticsearch.
- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers) — Community-driven, Apache 2.0-licensed fork of Elasticsearch and Kibana engineered for scalable cloud log analytics, observability, and security information management.
- **[Quickwit](https://github.com/quickwit-oss/quickwit)** [![GitHub_Stars](https://img.shields.io/github/stars/quickwit-oss/quickwit?style=social&color=white)](https://github.com/quickwit-oss/quickwit/stargazers) — Cloud-native, distributed search engine written in Rust built on Tantivy that executes sub-second full-text and analytical queries directly over stateless S3-compatible object storage.
- **[Graylog](https://github.com/Graylog2/graylog2-server)** [![GitHub_Stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social&color=white)](https://github.com/Graylog2/graylog2-server/stargazers) — Centralized log management platform featuring structured GELF ingestion, processing pipelines, role-based access control, and real-time alerting.
- **[Parseable](https://github.com/parseablehq/parseable)** [![GitHub_Stars](https://img.shields.io/github/stars/parseablehq/parseable?style=social&color=white)](https://github.com/parseablehq/parseable/stargazers) — Lightweight, cloud-native log storage and observability engine written in Rust that ingests high-volume log streams directly into Apache Parquet files on object storage with SQL querying.
- **[VictoriaLogs](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers) — Schema-free, high-compression log database supporting LogsQL, native OpenTelemetry/Loki/Elasticsearch ingestion, and single-binary or clustered deployment with minimal RAM overhead.

### 🚀 Log Collectors, Forwarders & Telemetry Pipelines

- **[Vector](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers) — High-performance, memory-safe observability data pipeline written in Rust for collecting, transforming (via Vector Remap Language), and routing logs and metrics across cloud backends.
- **[Logstash](https://github.com/elastic/logstash)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/logstash?style=social&color=white)](https://github.com/elastic/logstash/stargazers) — Server-side data processing and ETL pipeline that ingests from dozens of sources simultaneously, parses unstructured events via Grok/Mutate filters, and ships to diverse destinations.
- **[Fluentd](https://github.com/fluent/fluentd)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluentd?style=social&color=white)](https://github.com/fluent/fluentd/stargazers) — CNCF-graduated unified logging layer featuring over 1,000 community plugins for reliable log collection, persistent disk buffering, and multi-destination routing.
- **[Elastic Beats (Filebeat)](https://github.com/elastic/beats)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/beats?style=social&color=white)](https://github.com/elastic/beats/stargazers) — Lightweight Go-based edge data shippers (`Filebeat`, `Winlogbeat`, `Auditbeat`) designed to tail, harvest, and forward server and container logs with minimal footprint.
- **[Benthos / Redpanda Connect](https://github.com/redpanda-data/connect)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers) — Declarative, stateless stream processor in Go for connecting, enriching, and routing high-volume JSON/text log streams between Kafka, S3, and cloud logging APIs.
- **[Fluent Bit](https://github.com/fluent/fluent-bit)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers) — CNCF-graduated, ultra-lightweight C-based log and metrics processor built for containerized Kubernetes environments, edge devices, and SQL stream processing.
- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) — Vendor-agnostic telemetry proxy and pipeline for receiving, processing, batching, and exporting OTLP logs, traces, and metrics to any cloud or self-hosted backend.
- **[Syslog-ng](https://github.com/syslog-ng/syslog-ng)** [![GitHub_Stars](https://img.shields.io/github/stars/syslog-ng/syslog-ng?style=social&color=white)](https://github.com/syslog-ng/syslog-ng/stargazers) — Enterprise-grade enhanced syslog daemon capable of collecting, parsing, classifying, and correlating high-throughput log streams from network appliances and cloud VMs.
- **[Rsyslog](https://github.com/rsyslog/rsyslog)** [![GitHub_Stars](https://img.shields.io/github/stars/rsyslog/rsyslog?style=social&color=white)](https://github.com/rsyslog/rsyslog/stargazers) — Rocket-fast, multi-threaded log processing system supporting RELP reliable delivery, TLS encryption, and direct forwarding to Kafka, Elasticsearch, and cloud endpoints.
- **[Grafana Alloy](https://github.com/grafana/alloy)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/alloy?style=social&color=white)](https://github.com/grafana/alloy/stargazers) — OpenTelemetry Collector distribution with built-in Prometheus pipelines and native log shipping support for Grafana Loki and cloud observability backends.
- **[Tremor](https://github.com/tremor-rs/tremor-runtime)** [![GitHub_Stars](https://img.shields.io/github/stars/tremor-rs/tremor-runtime?style=social&color=white)](https://github.com/tremor-rs/tremor-runtime/stargazers) — High-throughput event processing engine written in Rust built for structured log filtering, rate-limiting, and backpressure-aware routing.
- **[Gogstash](https://github.com/tsaikd/gogstash)** [![GitHub_Stars](https://img.shields.io/github/stars/tsaikd/gogstash?style=social&color=white)](https://github.com/tsaikd/gogstash/stargazers) — Lightweight Logstash alternative written in Go utilizing channel-based streaming for low-memory Kubernetes sidecar log shipping.

### 📊 Full-Stack Observability & Log Analytics Suites

- **[Grafana](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) — Leading open-source observability visualization platform with native LogQL exploration, live log tailing, and metric-to-log correlation across Loki, Elasticsearch, and ClickHouse.
- **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers) — OpenTelemetry-native APM and observability suite backed by ClickHouse for ultra-fast SQL log search, trace-to-log correlation, and alert management.
- **[Kibana](https://github.com/elastic/kibana)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/kibana?style=social&color=white)](https://github.com/elastic/kibana/stargazers) — Interactive visualization, log exploration, and SIEM analytics interface for the Elastic Stack.
- **[Dozzle](https://github.com/amir20/dozzle)** [![GitHub_Stars](https://img.shields.io/github/stars/amir20/dozzle?style=social&color=white)](https://github.com/amir20/dozzle/stargazers) — Lightweight, real-time web-based Docker and container log viewer with regex filtering, multi-host support, and zero database storage overhead.
- **[Uptrace](https://github.com/uptrace/uptrace)** [![GitHub_Stars](https://img.shields.io/github/stars/uptrace/uptrace?style=social&color=white)](https://github.com/uptrace/uptrace/stargazers) — Open-source OpenTelemetry APM and distributed log management backend built on ClickHouse and PostgreSQL.
- **[HyperDX](https://github.com/hyperdxio/hyperdx)** [![GitHub_Stars](https://img.shields.io/github/stars/hyperdxio/hyperdx?style=social&color=white)](https://github.com/hyperdxio/hyperdx/stargazers) — ClickHouse-powered open-source observability platform combining centralized log search, session replay, APM traces, and developer-friendly natural search syntax.
- **[Loggie](https://github.com/loggie-io/loggie)** [![GitHub_Stars](https://img.shields.io/github/stars/loggie-io/loggie?style=social&color=white)](https://github.com/loggie-io/loggie/stargazers) — Cloud-native, Kubernetes-first lightweight log agent and aggregator written in Go supporting dynamic CRD-based pipeline configuration.

---

## 🌐 Sector Overview & Market Dynamics

The global cloud log management and observability market is estimated at **$3.5B–$4.2B+ annually** (growing at ~12%–15% CAGR), driven by microservices adoption, Kubernetes telemetry volume, and compliance/SIEM requirements. The sector is **moderately fragmented**: hyperscalers and mega-cap platforms (Cisco/Splunk, Datadog, Oracle) capture the largest enterprise budgets, while specialized cloud-native challengers (Grafana Labs, Sumo Logic, Coralogix, Logz.io) compete aggressively on object-storage-native architectures and predictable ingestion pricing.

---

## ☁️ SaaS & Hosted Cloud Log Management Platforms

> **🏢 Sorted by Company Size:** Commercial platforms below are ordered in descending order by market capitalization, valuation, or enterprise parent scale.

| Platform | Company Size (Revenue / Valuation) | Starting Paid Pricing | Free Tier / Trial Limits | Key Highlights |
| :--- | :--- | :--- | :--- | :--- |
| **[Oracle Cloud Logging](https://www.oracle.com/cloud/logging/)** | ~$450B+ Market Cap (Oracle, NYSE: ORCL) | **$0.05 / GB** ingested | **Always Free:** 10 GB/month ingestion | Native OCI service & custom VM log ingestion with unified search |
| **[Splunk Cloud](https://www.splunk.com/en_us/products/splunk-cloud-platform.html)** | ~$240B+ Parent Market Cap (Cisco, NASDAQ: CSCO) | **$150 / month** (workload/ingest tiers) | **14-day free trial:** up to 5 GB/day | Enterprise SIEM, SPL query language, and compliance reporting |
| **[Datadog Logging](https://www.datadoghq.com/product/log-management/)** | ~$45B+ Market Cap (NASDAQ: DDOG) | **$0.10 / GB** ingested (+ $1.70/1M events indexed) | **14-day free trial:** full platform access | Unified APM, metrics, and log correlation with live tailing |
| **[Grafana Cloud Logs](https://grafana.com/products/cloud/)** | ~$6B+ Valuation (Grafana Labs) | **$19 / month** (Pro base + $0.50/GB) | **Always Free:** 50 GB/month logs, 14-day retention | Managed Loki service with Prometheus & Tempo integration |
| **[SolarWinds Loggly / Papertrail](https://www.loggly.com/)** | ~$2.5B+ Market Cap (NYSE: SWI) | **$79 / month** (Loggly Standard) / **$7 / month** (Papertrail) | **Always Free (Loggly Lite):** 200 MB/day, 7-day retention | Lightweight developer-friendly log tailing and alerting |
| **[Sumo Logic](https://www.sumologic.com/)** | ~$1.7B+ Acquisition Valuation (Francisco Partners) | **$3.14 / TB** scanned (Flex) / **$30 / month** | **30-day free trial:** up to 1 GB/day | Cloud SIEM, Flex scan-based pricing, and audit analytics |
| **[Coralogix](https://coralogix.com/)** | ~$1B+ Valuation (Private) | **$0.42 / GB** for logs (S3-backed) | **14-day free trial:** full streaming analytics | In-stream Parquet conversion to customer-owned S3 buckets |
| **[Logz.io](https://logz.io/)** | ~$500M+ Valuation (Private) | **$98 / month** (1 GB/day, 7-day retention) | **14-day free trial:** up to 1 GB/day | Managed OpenSearch, OpenTelemetry, and cloud SIEM |
| **[Mezmo (LogDNA)](https://www.mezmo.com/)** | ~$300M+ Valuation (Private) | **$1.25 / GB** ingested | **Always Free:** 1 user, live tailing (no retention) | Telemetry pipelines, PII redaction, and real-time alerting |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Log-Aggregation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Log-Aggregation&type=date&legend=top-left)

---

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines when adding tools:
1. **Open-Source Projects:** Include the official GitHub URL, a concise single-sentence description, and the GitHub_Stars_Badge (`https://img.shields.io/github/stars/{owner}/{repo}?style=social&color=white`) linking to `/stargazers`. Maintain descending star-count order within each section.
2. **SaaS / Hosted Platforms:** Keep commercial entries strictly separate from open-source tools and include verified starting pricing, free-tier/trial limits, and company scale.
3. Submit a Pull Request with clear commit messages.

---

## 💖 Support

Thank you for exploring **Awesome Cloud Log Aggregation**! 🙏 If this curated directory saved you time or helped you architect a better logging pipeline:
- ⭐ **Star this repository** to help others discover it!
- 🍴 **Fork it** to customize your own observability stack reference.
- 📢 **Share it** with your DevOps, SRE, and Platform Engineering teams.
- 👤 **Follow [@ishandutta2007](https://github.com/ishandutta2007)** on GitHub for more curated open-source directories.
- ☕ **Buy me a coffee / Sponsor** ongoing open-source curation on the **[GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)**.
