# AWS Database Offerings — Overview & Guide 🗄️

> A comprehensive reference guide to Amazon Web Services database solutions,  
> covering relational, NoSQL, in-memory, graph, ledger, and time-series databases.

---

## 📋 Table of Contents

- [Why AWS Databases?](#why-aws-databases)
- [Database Categories](#database-categories)
- [Relational Databases (RDS & Aurora)](#relational-databases-rds--aurora)
- [NoSQL — Amazon DynamoDB](#nosql--amazon-dynamodb)
- [In-Memory — ElastiCache & MemoryDB](#in-memory--elasticache--memorydb)
- [Document — Amazon DocumentDB](#document--amazon-documentdb)
- [Graph — Amazon Neptune](#graph--amazon-neptune)
- [Ledger — Amazon QLDB](#ledger--amazon-qldb)
- [Time-Series — Amazon Timestream](#time-series--amazon-timestream)
- [Data Warehousing — Amazon Redshift](#data-warehousing--amazon-redshift)
- [Search — Amazon OpenSearch Service](#search--amazon-opensearch-service)
- [Choosing the Right Database](#choosing-the-right-database)
- [Comparison Table](#comparison-table)
- [Pricing Model Overview](#pricing-model-overview)
- [Best Practices](#best-practices)
- [References](#references)

---

## Why AWS Databases?

AWS offers **15+ purpose-built database services** designed for specific data models and access patterns. Instead of forcing all workloads into a single database engine, AWS follows the **right tool for the right job** principle:

- ✅ **Fully managed** — AWS handles provisioning, patching, backups, and failover
- ✅ **Highly available** — Multi-AZ deployments with automatic failover
- ✅ **Scalable** — Scale compute and storage independently, on demand
- ✅ **Secure** — Encryption at rest and in transit, VPC isolation, IAM integration
- ✅ **Cost-effective** — Pay only for what you use; no upfront hardware costs

---

## Database Categories

```
AWS Database Services
│
├── Relational        → RDS (MySQL, PostgreSQL, MariaDB, Oracle, SQL Server)
│                     → Aurora (MySQL & PostgreSQL compatible)
│
├── NoSQL / Key-Value → DynamoDB
│
├── In-Memory         → ElastiCache (Redis, Memcached)
│                     → MemoryDB for Redis
│
├── Document          → DocumentDB (MongoDB compatible)
│
├── Graph             → Neptune
│
├── Ledger            → QLDB (Quantum Ledger Database)
│
├── Time-Series       → Timestream
│
├── Wide-Column       → Keyspaces (Apache Cassandra compatible)
│
├── Data Warehouse    → Redshift
│
└── Search            → OpenSearch Service
```

---

## Relational Databases (RDS & Aurora)

### Amazon RDS (Relational Database Service)

Amazon RDS makes it easy to set up, operate, and scale a relational database in the cloud.

**Supported Engines:**
| Engine | Use Case |
|--------|----------|
| MySQL | Web apps, CMS, e-commerce |
| PostgreSQL | Analytics, GIS, complex queries |
| MariaDB | MySQL-compatible, open-source |
| Oracle | Enterprise applications |
| Microsoft SQL Server | .NET applications, Windows workloads |

**Key Features:**
- Automated backups (up to 35-day retention)
- Multi-AZ deployment for high availability
- Read replicas for read scaling (up to 15 replicas)
- Automatic minor version upgrades
- Encryption at rest (AES-256) and in transit (SSL/TLS)
- Performance Insights for query monitoring

**When to Use RDS:**
- Existing applications using standard SQL
- ACID-compliant transactions required
- Structured data with defined schemas
- Reporting and complex joins

```sql
-- Example: Connect to RDS MySQL
mysql -h mydb.xxxx.us-east-1.rds.amazonaws.com \
      -u admin -p mypassword \
      -D mydatabase
```

---

### Amazon Aurora

Aurora is a **MySQL and PostgreSQL-compatible** relational database built for the cloud — up to **5x faster than MySQL** and **3x faster than PostgreSQL**.

**Aurora Variants:**
| Variant | Description |
|---------|-------------|
| Aurora MySQL | MySQL 5.7 / 8.0 compatible |
| Aurora PostgreSQL | PostgreSQL 13/14/15 compatible |
| Aurora Serverless v2 | Auto-scales to 0; pay per use |
| Aurora Global Database | Cross-region replication (<1s lag) |
| Aurora Multi-Master | Multiple write nodes |

**Key Features:**
- Storage auto-scales from 10 GB to **128 TB**
- 6-way replication across 3 AZs (2 copies per AZ)
- Continuous backup to S3
- Point-in-time recovery
- Up to **15 Aurora Replicas** with <10ms replica lag
- Backtrack (rewind DB without restoring from backup)

**Aurora Serverless v2 — Scaling:**
```
Min: 0.5 ACUs (Aurora Capacity Units)
Max: 128 ACUs
Scale increment: 0.5 ACUs
Scale time: Milliseconds (no disruption)
```

**When to Use Aurora:**
- High-throughput OLTP workloads
- Variable or unpredictable traffic (Serverless)
- Global applications needing cross-region replication
- Replacing on-premises MySQL/PostgreSQL with minimal code changes

---

## NoSQL — Amazon DynamoDB

Amazon DynamoDB is a **fully managed, serverless, key-value and document database** designed for single-digit millisecond performance at any scale.

**Core Concepts:**
| Concept | Description |
|---------|-------------|
| Table | Collection of items (like a table in SQL) |
| Item | A record (like a row), max 400 KB |
| Attribute | A field (like a column) |
| Partition Key | Primary key for distributing data |
| Sort Key | Optional secondary dimension for ordering |

**Capacity Modes:**
| Mode | Description | Best For |
|------|-------------|----------|
| On-Demand | Pay per request | Unpredictable traffic |
| Provisioned | Set read/write capacity units | Predictable traffic |

**Key Features:**
- **DynamoDB Streams** — Capture item-level changes (CDC)
- **Global Tables** — Multi-region, multi-active replication
- **DAX (DynamoDB Accelerator)** — In-memory cache, microsecond latency
- **TTL (Time to Live)** — Automatically expire items
- **Transactions** — ACID transactions across multiple items
- **Point-in-time recovery** — Restore to any second in the last 35 days

**Example — Create Table (AWS CLI):**
```bash
aws dynamodb create-table \
  --table-name MathQuestAnswers \
  --attribute-definitions \
    AttributeName=username,AttributeType=S \
    AttributeName=timestamp,AttributeType=S \
  --key-schema \
    AttributeName=username,KeyType=HASH \
    AttributeName=timestamp,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST \
  --region us-east-1
```

**Example — Put Item (Python boto3):**
```python
import boto3

dynamodb = boto3.resource('dynamodb', region_name='us-east-1')
table = dynamodb.Table('MathQuestAnswers')

table.put_item(Item={
    'username': 'adithya',
    'timestamp': '2026-05-13T10:58:00Z',
    'level': 3,
    'answer': '12',
    'correct': True
})
```

**When to Use DynamoDB:**
- Serverless applications
- Gaming leaderboards, session state
- IoT data, clickstream data
- Any workload requiring <10ms latency at scale

---

## In-Memory — ElastiCache & MemoryDB

### Amazon ElastiCache

Fully managed **Redis** and **Memcached** in-memory data stores.

| Engine | Use Case | Data Persistence |
|--------|----------|-----------------|
| **Redis** | Caching, pub/sub, leaderboards, queues | Optional (RDB/AOF) |
| **Memcached** | Simple distributed caching | None |

**ElastiCache for Redis Features:**
- Cluster mode with up to 500 nodes
- Automatic failover with Multi-AZ
- In-transit and at-rest encryption
- Geospatial indexing, sorted sets, pub/sub
- Backup and restore

**Common Use Cases:**
```
Database Query Caching  →  Reduce RDS/Aurora load by 90%+
Session Storage         →  Stateless web application sessions
Real-time Leaderboards  →  Sorted sets (ZADD, ZRANK)
Rate Limiting           →  INCR with TTL
Pub/Sub Messaging       →  PUBLISH / SUBSCRIBE
```

---

### Amazon MemoryDB for Redis

A **Redis-compatible, durable, in-memory database** — combines Redis speed with Multi-AZ durability.

- Data persisted to a Multi-AZ transaction log
- Microsecond read / single-digit millisecond write latency
- Use when you need Redis as your **primary database** (not just a cache)

---

## Document — Amazon DocumentDB

Amazon DocumentDB (with MongoDB compatibility) is a **fully managed document database** service.

**Key Features:**
- MongoDB 3.6, 4.0, and 5.0 compatible API
- Storage auto-scales up to 64 TB
- Up to 15 read replicas
- Continuous backup to S3, point-in-time restore
- VPC isolation, encryption at rest and in transit

**Example — Insert Document (Python pymongo):**
```python
from pymongo import MongoClient

client = MongoClient("mongodb://user:pass@cluster.docdb.amazonaws.com:27017/?tls=true")
db = client['gamedb']
collection = db['players']

collection.insert_one({
    "username": "adithya",
    "level": 8,
    "score": 8,
    "email": "adithyatej2002@gmail.com"
})
```

**When to Use DocumentDB:**
- Migrating MongoDB workloads to AWS
- Content management systems
- User profiles and catalogs
- Applications with flexible, semi-structured data

---

## Graph — Amazon Neptune

Amazon Neptune is a **fully managed graph database** supporting:
- **Property Graph** — Apache TinkerPop Gremlin
- **RDF (Resource Description Framework)** — SPARQL

**Use Cases:**
- Social networks (friends-of-friends, recommendations)
- Fraud detection (detecting suspicious transaction patterns)
- Knowledge graphs
- Network and IT operations
- Drug discovery (molecular relationships)

**Example — Gremlin Query (find friends of a user):**
```groovy
g.V().has('person', 'name', 'adithya')
 .out('knows')
 .values('name')
```

**Key Features:**
- Up to 15 read replicas
- Multi-AZ high availability
- Supports billions of relationships with millisecond query latency
- Neptune Streams for change data capture

---

## Ledger — Amazon QLDB

Amazon QLDB (Quantum Ledger Database) is a **fully managed ledger database** with a **cryptographically verifiable, immutable transaction log**.

**Key Properties:**
- **Immutable** — Data cannot be deleted or overwritten
- **Verifiable** — SHA-256 cryptographic hash chain
- **Serverless** — No capacity planning needed
- **SQL-like queries** — PartiQL query language

**Use Cases:**
- Financial transaction records (banking, insurance)
- Supply chain tracking
- Healthcare record history
- Government and compliance records

**Example — Insert and Verify (PartiQL):**
```sql
-- Insert a transaction record
INSERT INTO Transactions
VALUE {
  'transactionId': 'TXN-001',
  'amount': 500.00,
  'from': 'account_A',
  'to': 'account_B',
  'timestamp': `2026-05-13T10:00:00Z`
}

-- Get the digest (cryptographic proof)
SELECT * FROM history(Transactions)
WHERE metadata.id = 'TXN-001'
```

---

## Time-Series — Amazon Timestream

Amazon Timestream is a **fast, scalable, serverless time-series database** for IoT and operational applications.

**Key Features:**
- Automatically scales to trillions of events per day
- Stores and queries time-series data **1/10th the cost** of relational databases
- Built-in time-series analytics functions (interpolation, smoothing, approximation)
- Tiered storage: recent data in memory, historical data in magnetic store

**Use Cases:**
- IoT sensor data (temperature, humidity, pressure)
- Application metrics and monitoring
- DevOps telemetry
- Industrial equipment monitoring

**Example Query:**
```sql
SELECT device_id,
       AVG(temperature) AS avg_temp,
       bin(time, 1h) AS hour
FROM iot_metrics
WHERE time BETWEEN ago(24h) AND now()
GROUP BY device_id, bin(time, 1h)
ORDER BY hour DESC
```

---

## Data Warehousing — Amazon Redshift

Amazon Redshift is a **fully managed, petabyte-scale data warehouse** optimized for OLAP (Online Analytical Processing).

**Key Features:**
- **Columnar storage** — Optimized for analytical queries
- **Massively Parallel Processing (MPP)** — Distributes queries across nodes
- **Redshift Spectrum** — Query data directly in S3 without loading
- **Redshift Serverless** — Auto-scales; pay per query
- **Concurrency Scaling** — Automatically adds cluster capacity for bursts
- **Data Sharing** — Share live data across Redshift clusters
- **ML Integration** — `CREATE MODEL` for in-database machine learning

**Node Types:**
| Type | Best For |
|------|----------|
| RA3 | Managed storage; decouples compute & storage |
| DC2 | Compute-intensive; dense compute SSD |
| Serverless | Variable or unknown workloads |

**Example — Create External Table on S3:**
```sql
CREATE EXTERNAL TABLE spectrum.math_quest_answers (
    username   VARCHAR(100),
    level      INTEGER,
    correct    BOOLEAN,
    timestamp  TIMESTAMP
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE
LOCATION 's3://resource-bucket/answers/';
```

**When to Use Redshift:**
- Business intelligence and reporting
- Analytics on large datasets (GB to PB)
- Combining operational data with historical data
- Replacing on-premises data warehouses (Teradata, Netezza)

---

## Search — Amazon OpenSearch Service

Amazon OpenSearch Service (successor to Amazon Elasticsearch Service) is a **fully managed search and analytics engine**.

**Key Features:**
- Full-text search, log analytics, application monitoring
- OpenSearch Dashboards (formerly Kibana) for visualization
- Managed OpenSearch and legacy Elasticsearch clusters
- Serverless option for variable workloads

**Use Cases:**
- Application log analysis (with CloudWatch Logs integration)
- E-commerce product search
- Security information and event management (SIEM)
- Real-time analytics dashboards

---

## Choosing the Right Database

Use this decision tree to pick the right AWS database:

```
What is your primary data model?
│
├── Structured data + SQL queries?
│   ├── Need high performance, auto-scaling?  → Aurora
│   └── Standard MySQL/PostgreSQL/Oracle?     → RDS
│
├── Key-value or document at massive scale?   → DynamoDB
│
├── Need microsecond latency (caching)?
│   ├── Need durability as primary store?     → MemoryDB
│   └── Cache only?                           → ElastiCache
│
├── Semi-structured / JSON documents?         → DocumentDB
│
├── Highly connected data (relationships)?    → Neptune
│
├── Immutable audit trail / compliance?       → QLDB
│
├── Time-stamped IoT / metrics data?          → Timestream
│
├── OLAP / Analytics / BI?                    → Redshift
│
└── Full-text search / log analytics?         → OpenSearch
```

---

## Comparison Table

| Service | Type | Latency | Scale | Best For |
|---------|------|---------|-------|----------|
| **RDS** | Relational | ms | TB | Transactional SQL apps |
| **Aurora** | Relational | ms | 128 TB | High-perf MySQL/PostgreSQL |
| **DynamoDB** | Key-Value / Document | <10ms | Unlimited | Serverless, high-scale NoSQL |
| **ElastiCache** | In-Memory | µs–ms | Nodes | Caching, sessions |
| **MemoryDB** | In-Memory (durable) | µs read | Nodes | Redis as primary DB |
| **DocumentDB** | Document | ms | 64 TB | MongoDB workloads |
| **Neptune** | Graph | ms | Billions of edges | Relationships, social graphs |
| **QLDB** | Ledger | ms | Serverless | Immutable audit logs |
| **Timestream** | Time-Series | ms | Trillions/day | IoT, metrics |
| **Redshift** | Columnar/Warehouse | sec | PB | Analytics, BI |
| **OpenSearch** | Search/Analytics | ms | TB | Full-text search, logs |
| **Keyspaces** | Wide-Column | ms | Unlimited | Cassandra workloads |

---

## Pricing Model Overview

| Service | Pricing Basis |
|---------|---------------|
| RDS | Instance hours + storage + I/O + backups |
| Aurora | Instance hours + storage (per GB-month) + I/O |
| Aurora Serverless | ACU-hours (per second billing) |
| DynamoDB On-Demand | Per million read/write requests |
| DynamoDB Provisioned | RCU/WCU per hour + storage |
| ElastiCache | Node hours + backup storage |
| MemoryDB | Node hours + snapshot storage |
| DocumentDB | Instance hours + storage + I/O |
| Neptune | Instance hours + storage + I/O |
| QLDB | Write I/Os + storage + data transfer |
| Timestream | Writes + queries + storage (memory + magnetic) |
| Redshift | Node hours (provisioned) or RPU-hours (serverless) |
| OpenSearch | Instance hours + storage |

> 💡 **Free Tier:** RDS (750 hrs/month of db.t2.micro), DynamoDB (25 GB storage + 25 WCU/RCU), and others offer free tier for 12 months.

---

## Best Practices

### General
- Always deploy databases in a **private subnet** (no public IP)
- Use **IAM authentication** where supported (RDS, DynamoDB) instead of passwords
- Enable **encryption at rest** for all databases
- Set up **automated backups** and test restores regularly
- Use **VPC security groups** to restrict database access

### RDS / Aurora
- Use **Multi-AZ** for production workloads
- Use **read replicas** to offload read traffic
- Enable **Performance Insights** to identify slow queries
- Set `deletion_protection = true` in Terraform/CloudFormation

### DynamoDB
- Design your **partition key** to distribute load evenly (avoid hot partitions)
- Use **sparse indexes** (GSI/LSI) only for frequently queried attributes
- Enable **point-in-time recovery** (PITR) for production tables
- Use **DynamoDB Streams + Lambda** for event-driven architectures

### ElastiCache
- Use **cluster mode enabled** Redis for horizontal scaling
- Set appropriate **maxmemory-policy** (e.g., `allkeys-lru` for caching)
- Never store sensitive data without encryption

### Cost Optimization
- Use **Reserved Instances** for RDS/Aurora (up to 69% savings)
- Use **DynamoDB On-Demand** for dev/test, Provisioned for production
- Use **S3 + Redshift Spectrum** instead of loading all data into Redshift
- Enable **Aurora Auto Pause** (Serverless) for dev environments

---

## References

- [Amazon RDS Documentation](https://docs.aws.amazon.com/rds/)
- [Amazon Aurora Documentation](https://docs.aws.amazon.com/aurora/)
- [Amazon DynamoDB Documentation](https://docs.aws.amazon.com/dynamodb/)
- [Amazon ElastiCache Documentation](https://docs.aws.amazon.com/elasticache/)
- [Amazon DocumentDB Documentation](https://docs.aws.amazon.com/documentdb/)
- [Amazon Neptune Documentation](https://docs.aws.amazon.com/neptune/)
- [Amazon QLDB Documentation](https://docs.aws.amazon.com/qldb/)
- [Amazon Timestream Documentation](https://docs.aws.amazon.com/timestream/)
- [Amazon Redshift Documentation](https://docs.aws.amazon.com/redshift/)
- [Amazon OpenSearch Service Documentation](https://docs.aws.amazon.com/opensearch-service/)
- [AWS Database Blog](https://aws.amazon.com/blogs/database/)
- [AWS Database Migration Service](https://aws.amazon.com/dms/)
- [Choose the Right AWS Database](https://aws.amazon.com/products/databases/)

---

*Prepared by: Adithya Tej BM | II SEM MCA (25-27) | May 2026*
