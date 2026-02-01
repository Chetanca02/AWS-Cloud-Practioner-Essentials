# AWS Data Analytics Services

## What are AWS Data Analytics Services?

AWS Data Analytics services help you **collect, process, store, analyze, and visualize data** at any scale.

- Fully managed and scalable
- Real-time and batch analytics
- Pay-as-you-go
- Integrates tightly with S3 (data lake)

---

## Analytics Service Categories

| Category             | Purpose                        | AWS Services           |
| -------------------- | ------------------------------ | ---------------------- |
| Data Ingestion       | Collect streaming & batch data | Kinesis, MSK, DataSync |
| Data Processing      | Transform data                 | Glue, EMR              |
| Data Storage         | Analytical storage             | S3, Redshift           |
| Query & Analysis     | SQL & interactive queries      | Athena, Redshift       |
| Real-Time Analytics  | Stream analytics               | Kinesis Data Analytics |
| Visualization        | BI & dashboards                | QuickSight             |
| Governance & Catalog | Metadata & discovery           | Glue Data Catalog      |

---

## Data Ingestion Services

### Amazon Kinesis

Amazon Kinesis is used for **real-time streaming data ingestion**.

#### Components

- Kinesis Data Streams
- Kinesis Data Firehose
- Kinesis Data Analytics

Use cases:

- Real-time log ingestion
- Clickstream analysis
- IoT telemetry

---

### Amazon MSK (Managed Streaming for Apache Kafka)

- Fully managed Apache Kafka
- Used for event streaming at scale

Use cases:

- Event-driven architectures
- Real-time pipelines

---

## Data Processing Services

### AWS Glue

AWS Glue is a **serverless ETL service**.

Key features:

- Crawlers for schema discovery
- ETL jobs using Spark
- Glue Data Catalog

Use cases:

- Data lake ETL
- Schema discovery
- Batch transformations

---

### Amazon EMR

Amazon EMR is a **managed big data platform**.

Supported frameworks:

- Hadoop
- Spark
- Hive
- Presto

Use cases:

- Large-scale batch processing
- Complex analytics
- ML preprocessing

---

## Data Storage for Analytics

### Amazon S3 (Data Lake)

- Central storage for analytics
- Stores structured and unstructured data
- Integrates with most analytics services

---

### Amazon Redshift

- Columnar data warehouse
- Optimized for OLAP
- MPP architecture

Use cases:

- BI reporting
- Data warehousing

---

## Query & Analysis Services

### Amazon Athena

- Serverless SQL queries on S3
- Pay per query
- No infrastructure management

Use cases:

- Ad-hoc analysis
- Log analysis
- Data lake querying

---

### Amazon Redshift Spectrum

- Query S3 data directly from Redshift
- No data loading required

---

## Real-Time Analytics

### Kinesis Data Analytics

- Real-time stream processing
- Supports SQL and Apache Flink

Use cases:

- Fraud detection
- Real-time metrics

---

## Visualization & BI

### Amazon QuickSight

- Serverless BI service
- Interactive dashboards
- ML-powered insights

Use cases:

- Business intelligence
- Executive dashboards

---

## Data Governance & Metadata

### AWS Glue Data Catalog

- Central metadata repository
- Schema discovery and management
- Used by Athena, Redshift, EMR

---

## High-Level Comparison

| Service    | Type      | Serverless | Real-Time | Typical Use            |
| ---------- | --------- | ---------- | --------- | ---------------------- |
| Kinesis    | Streaming | Partial    | Yes       | Event ingestion        |
| MSK        | Streaming | No         | Yes       | Kafka workloads        |
| Glue       | ETL       | Yes        | No        | Data transformation    |
| EMR        | Big Data  | No         | No        | Large-scale processing |
| Athena     | Query     | Yes        | No        | Ad-hoc SQL             |
| Redshift   | Warehouse | No         | No        | Analytics              |
| QuickSight | BI        | Yes        | No        | Dashboards             |

---

## Exam Memory Map 🧠

- **S3** → Data lake
- **Glue** → ETL + catalog
- **Athena** → SQL on S3
- **Redshift** → Data warehouse
- **Kinesis** → Real-time streams
- **QuickSight** → Visualization

---

## Common Exam Traps

- Using EMR when Glue is sufficient
- Loading data into Redshift when Athena can query directly
- Confusing Kinesis Data Streams vs Firehose

---
