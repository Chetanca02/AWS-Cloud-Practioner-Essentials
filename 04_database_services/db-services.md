# AWS Database Services

## What are AWS Database Services?

AWS provides a wide range of **fully managed database services** to support different data models, workloads, scalability needs, and performance requirements.

- No infrastructure management
- Automated backups and patching
- Built-in high availability and scaling
- Pay-as-you-go pricing

---

## AWS Database Categories

AWS databases are broadly classified based on **data model**.

| Category       | Data Model          | AWS Services |
| -------------- | ------------------- | ------------ |
| Relational     | Tables, rows, SQL   | RDS, Aurora  |
| Key-Value      | Key-value pairs     | DynamoDB     |
| Document       | JSON-like documents | DocumentDB   |
| In-Memory      | Key-value (RAM)     | ElastiCache  |
| Graph          | Nodes and edges     | Neptune      |
| Time Series    | Time-based data     | Timestream   |
| Ledger         | Immutable records   | QLDB         |
| Data Warehouse | Columnar            | Redshift     |

---

## Relational Databases

### Amazon RDS (Relational Database Service)

Amazon RDS is a managed service for **traditional relational databases**.

#### Supported Engines

- MySQL
- PostgreSQL
- MariaDB
- Oracle
- SQL Server

#### Key Features

- Automated backups
- Multi-AZ deployments
- Read replicas
- Vertical and limited horizontal scaling

#### Use Cases

- OLTP applications
- Traditional business apps
- ERP and CRM systems

---

### Amazon Aurora

Amazon Aurora is a **cloud-native relational database** compatible with MySQL and PostgreSQL.

#### Key Features

- Up to 5x faster than MySQL
- Storage auto-scales up to 128 TB
- 6-way replication across 3 AZs
- Fast failover

#### Use Cases

- High-performance OLTP
- SaaS applications
- Mission-critical workloads

---

## NoSQL Databases

### Amazon DynamoDB

DynamoDB is a **serverless key-value and document database**.

#### Key Features

- Fully managed and serverless
- Single-digit millisecond latency
- Automatic scaling
- Global tables for multi-region

#### Use Cases

- High-scale web applications
- Gaming leaderboards
- Session stores
- IoT data

---

### Amazon DocumentDB

DocumentDB is a **MongoDB-compatible document database**.

#### Key Features

- JSON document storage
- Automatic scaling of storage
- High availability with replicas

#### Use Cases

- Content management
- User profiles
- Catalogs

---

## In-Memory Databases

### Amazon ElastiCache

ElastiCache is a **managed in-memory data store**.

#### Supported Engines

- Redis
- Memcached

#### Key Features

- Microsecond latency
- Used as cache or session store
- Improves application performance

#### Use Cases

- Caching
- Session management
- Real-time analytics

---

## Specialized Databases

### Amazon Neptune (Graph Database)

- Stores relationships between data
- Supports Gremlin and SPARQL
- Used for social networks and fraud detection

---

### Amazon Timestream (Time Series)

- Optimized for time-stamped data
- Serverless
- Built-in lifecycle management

Use cases:

- IoT metrics
- Application monitoring

---

### Amazon QLDB (Ledger Database)

- Immutable, cryptographically verifiable ledger
- Tracks changes with full history

Use cases:

- Financial transactions
- Audit logs
- Supply chain systems

---

## Data Warehouse

### Amazon Redshift

Redshift is a **fully managed, petabyte-scale data warehouse**.

- Columnar storage
- Massively Parallel Processing (MPP)
- Optimized for analytics

Use cases:

- BI reporting
- Large-scale analytics
- Data warehousing

---

## High-Level Comparison

| Service     | Type        | SQL      | Serverless | Multi-AZ | Typical Use           |
| ----------- | ----------- | -------- | ---------- | -------- | --------------------- |
| RDS         | Relational  | Yes      | No         | Yes      | OLTP                  |
| Aurora      | Relational  | Yes      | Partial    | Yes      | High-performance OLTP |
| DynamoDB    | Key-Value   | No       | Yes        | Yes      | Massive scale apps    |
| ElastiCache | In-Memory   | No       | No         | Optional | Caching               |
| DocumentDB  | Document    | No       | No         | Yes      | JSON data             |
| Neptune     | Graph       | No       | No         | Yes      | Relationships         |
| Redshift    | Warehouse   | Yes      | No         | Yes      | Analytics             |
| Timestream  | Time Series | Partial  | Yes        | Yes      | Metrics               |
| QLDB        | Ledger      | SQL-like | Yes        | Yes      | Audit trails          |

---

## Exam Memory Map 🧠

- **RDS / Aurora** → SQL, OLTP
- **DynamoDB** → Massive scale, serverless
- **ElastiCache** → Speed, cache
- **Redshift** → Analytics
- **Neptune** → Relationships
- **Timestream** → Time-based data
- **QLDB** → Immutable ledger

---
