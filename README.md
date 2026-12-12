# Awesome-Cloud-Log-Aggregation
# Awesome-Cloud-Log-Aggregation

<div align="center">

<!-- Animated SVG Banner -->
<img src="assets/banner.svg" alt="Awesome Cloud Log Aggregation Banner" width="100%" />

# 📜 Awesome Cloud Log Aggregation 🚀

[![Awesome](https://awesome.re)](https://awesome.re)
[![Discord](https://shields.io)](https://discord.com)
[![GitHub Followers](https://shields.io)](https://github.com)

**A curated directory of open-source cloud log aggregation engines, high-throughput telemetry pipelines, log shippers, and enterprise SaaS platforms.**

*Star this repository if you find it useful! 🌟*

</div>

---

## 📖 Table of Contents

- [🌐 Sector & Market Overview](#-sector--market-overview)
- [💻 Open-Source GitHub Projects](#-open-source-github-projects)
  - [🗄️ Log Storage, Indexing & Search Engines](#️-log-storage-indexing--search-engines)
  - [🚀 Log Collectors, Forwarders & Telemetry Pipelines](#-log-collectors-forwarders--telemetry-pipelines)
  - [📊 Full-Stack Observability & Log Analytics Suites](#-full-stack-observability--log-analytics-suites)
- [☁️ SaaS & Hosted Cloud Platforms](#️-saas--hosted-cloud-platforms)
- [📈 Star History](#-star-history)
- [🤝 Contributing](#-contributing)
- [💖 Support](#-support)

---

## 🌐 Sector & Market Overview

Cloud log aggregation has shifted away from heavy, full-text inverted indexes toward **object-storage-native architectures** (S3/GCS/Azure Blob), **columnar Parquet storage**, and **label-indexed streaming engines**. Modern cloud-native teams prioritize decoupling ingestion from compute, OpenTelemetry (OTel) standardization, and in-stream PII redaction/filtering to eliminate unpredictable vendor ingestion spikes.

While commercial SaaS vendors provide turnkey compliance, SIEM, and zero-maintenance scaling, open-source cloud log aggregation platforms deliver **10x–140x lower storage footprints**, full data sovereignty, and zero vendor lock-in.

---

## 💻 Open-Source GitHub Projects

> **🌟 Sorted by GitHub Stars:** All open-source projects below are ordered in descending order by GitHub star count within each category. Click any badge to explore its stargazers.

### 🗄️ Log Storage, Indexing & Search Engines

- **[Elasticsearch](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Distributed, RESTful search and analytics engine capable of near real-time indexing, full-text log search, vector search, and petabyte-scale log analytics.
- **[Grafana Loki](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Horizontally scalable, multi-tenant log aggregation system inspired by Prometheus that indexes only metadata labels rather than full log text, persisting compressed chunks directly to object storage.
- **[OpenObserve](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Rust-based, cloud-native observability and log engine built on Parquet columnar storage and S3-compatible object stores, delivering up to 140x lower storage costs than Elasticsearch.
- **[Quickwit](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Cloud-native, distributed search engine written in Rust built on Tantivy that executes sub-second full-text and analytical queries directly over stateless S3-compatible object storage.
- **[OpenSearch](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Community-driven, Apache 2.0-licensed fork of Elasticsearch and Kibana engineered for scalable cloud log analytics, observability, and security information management.
- **[Graylog](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Centralized log management platform featuring structured GELF ingestion, processing pipelines, role-based access control, and real-time alerting.
- **[Parseable](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Lightweight, cloud-native log storage and observability engine written in Rust that ingests high-volume log streams directly into Apache Parquet files on object storage with SQL querying.
- **[VictoriaLogs](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Schema-free, high-compression log database supporting LogsQL, native OpenTelemetry/Loki/Elasticsearch ingestion, and single-binary or clustered deployment with minimal RAM overhead.
- **[Meilisearch](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Lightning-fast, Rust-powered search engine frequently utilized for low-latency application log indexing and developer-facing audit log search.
- **[Rootprint](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Self-hosted, open-source log and distributed trace aggregator powered by Quickwit for full-text search directly atop S3-compatible object storage.

---

### 🚀 Log Collectors, Forwarders & Telemetry Pipelines

- **[Vector](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — High-performance, memory-safe observability data pipeline written in Rust for collecting, transforming (via Vector Remap Language), and routing logs and metrics across cloud backends.
- **[Logstash](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Server-side data processing and ETL pipeline that ingests from dozens of sources simultaneously, parses unstructured events via Grok/Mutate filters, and ships to diverse destinations.
- **[Fluentd](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — CNCF-graduated unified logging layer featuring over 1,000 community plugins for reliable log collection, persistent disk buffering, and multi-destination routing.
- **[Elastic Beats (Filebeat)](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Lightweight Go-based edge data shippers (`Filebeat`, `Winlogbeat`, `Auditbeat`) designed to tail, harvest, and forward server and container logs with minimal footprint.
- **[Fluent Bit](https://github.com/fluent/fluent-bit)** [![GitHub_Stars](https://shields.io)](https://github.com) — CNCF-graduated, ultra-lightweight C-based log and metrics processor built for containerized Kubernetes environments, edge devices, and SQL stream processing.
- **[OpenTelemetry Collector](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Vendor-agnostic telemetry proxy and pipeline for receiving, processing, batching, and exporting OTLP logs, traces, and metrics to any cloud or self-hosted backend.
- **[Syslog-ng](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Enterprise-grade enhanced syslog daemon capable of collecting, parsing, classifying, and correlating high-throughput log streams from network appliances and cloud VMs.
- **[Rsyslog](https://github.com)** [![GitHub_Stars](https://shields.io)](https://github.com) — Rocket-fast, multi-threaded log processing system supporting RELP reliable delivery, TLS encryption, and direct forwarding to Kafka, Elasticsearch, and cloud endpoints.
