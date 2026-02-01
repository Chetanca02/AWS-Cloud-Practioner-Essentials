# 💾 AWS Storage Services

AWS storage services provide **durable, scalable, and cost-effective data storage** for **structured, unstructured, and ephemeral data**, supporting workloads from **backups to high-performance databases**.

---

## AWS Block vs Object vs File Storage Comparison

### High-Level Overview

| Storage Type   | AWS Service | Data Structure  | Access Method   |
| -------------- | ----------- | --------------- | --------------- |
| Block Storage  | Amazon EBS  | Blocks          | Attached to EC2 |
| Object Storage | Amazon S3   | Objects         | REST API        |
| File Storage   | Amazon EFS  | Files & folders | NFS mount       |

---

### Block Storage (Amazon EBS)

#### What is Block Storage?

Block storage stores data in fixed-size blocks and behaves like a traditional hard disk. It must be attached to an EC2 instance and formatted with a file system.

#### Key Characteristics

- Low latency, high performance
- Attached to a single EC2 instance (Multi-Attach for io1/io2)
- Requires a file system (ext4, xfs, etc.)
- AZ-specific
- Persistent even if EC2 stops

#### Common Use Cases

- EC2 root volumes
- Relational and NoSQL databases
- Transaction-heavy applications
- Applications requiring consistent IOPS

#### Pros

- Excellent performance
- Ideal for databases
- Strong consistency

#### Cons

- Tied to one AZ
- Manual scaling
- Not natively shareable across instances

---

### Object Storage (Amazon S3)

#### What is Object Storage?

Object storage stores data as objects consisting of data, metadata, and a unique key in a flat namespace.

#### Key Characteristics

- Virtually unlimited storage
- Accessed via REST APIs
- No file system or directory structure
- Multi-AZ durability by default
- Internet-accessible

#### Common Use Cases

- Backups and archives
- Media storage (images, videos)
- Data lakes and analytics
- Logs and audit trails
- Static website hosting

#### Pros

- Extremely high durability
- Infinitely scalable
- Cost-effective
- No infrastructure management

#### Cons

- Higher latency compared to EBS
- Not suitable for databases
- Cannot be mounted as a traditional disk (without tools)

---

### File Storage (Amazon EFS)

#### What is File Storage?

File storage provides a shared file system that can be mounted by multiple EC2 instances simultaneously using NFS.

#### Key Characteristics

- Fully managed NFS file system
- Can be mounted to multiple EC2 instances
- Automatically scales storage capacity
- Multi-AZ by default
- POSIX-compliant

#### Common Use Cases

- Shared application storage
- Content management systems
- Microservices sharing files
- Home directories
- Big data workloads

#### Pros

- Shared storage across instances
- No capacity planning needed
- High availability and durability

#### Cons

- Higher latency than EBS
- More expensive than S3
- Linux-based workloads only

---

### Side-by-Side Comparison

| Feature         | Block (EBS)   | Object (S3)         | File (EFS)      |
| --------------- | ------------- | ------------------- | --------------- |
| Storage Model   | Block         | Object              | File system     |
| AWS Service     | EBS           | S3                  | EFS             |
| Access Method   | EC2 attach    | REST API            | NFS mount       |
| Performance     | Very high     | Moderate            | High            |
| Scalability     | Manual        | Unlimited           | Automatic       |
| Durability      | High          | Extremely high      | High            |
| Availability    | Single AZ     | Multi-AZ            | Multi-AZ        |
| Shareable       | No (limited)  | Yes                 | Yes             |
| File System     | Required      | Not required        | Built-in        |
| Internet Access | No            | Yes                 | No              |
| Best For        | Databases, OS | Backups, data lakes | Shared app data |

---

### When to Use Which?

#### Use Block Storage (EBS) When:

- You need very low latency
- Running databases
- Storing OS and application binaries
- Strong consistency is required

#### Use Object Storage (S3) When:

- Storing unstructured data
- Building data lakes
- Cost optimization is critical
- Data must be accessed over APIs

#### Use File Storage (EFS) When:

- Multiple EC2 instances need shared storage
- Applications expect a file system
- You want managed NFS
- Auto-scaling storage is required

---

### One-Line Memory Trick (Exam Gold)

- **EBS** → Disk for one EC2
- **EFS** → Shared folder for many EC2
- **S3** → Internet-scale object store

---

## EC2 Instance Store (Instance Storage)

EC2 Instance Store is **temporary block-level storage** that is **physically attached to the host machine** where your EC2 instance runs.

- Also called **ephemeral storage**
- Data exists **only for the lifetime of the instance**
- Storage is **not persistent**

---

### Key Characteristics

- Physically attached to the EC2 host
- Very low latency and very high I/O performance
- Data is lost when:

  - Instance is stopped
  - Instance is terminated
  - Underlying host fails
- Data persists only during:

  - Reboot of the instance

---

### How Instance Store Works

- Storage is automatically available when the instance launches
- Size and number of disks depend on instance type
- Cannot be detached or attached to another instance
- Cannot create snapshots
- Cannot resize the storage

---

### Instance Store vs EBS (Quick Contrast)

| Feature               | Instance Store   | EBS              |
| --------------------- | ---------------- | ---------------- |
| Persistence           | Temporary        | Persistent       |
| Physical Location     | EC2 host         | Network-attached |
| Performance           | Very high        | High             |
| Data Survives Stop    | No               | Yes              |
| Snapshots             | Not supported    | Supported        |
| Attach to Another EC2 | No               | Yes              |
| Use as Root Volume    | Yes (some types) | Yes              |

---

### Common Use Cases

- Caching data (Redis cache, temp cache)
- Scratch space for processing
- Temporary files
- Buffering data before moving to S3 or EBS
- High-performance workloads where data can be recreated

---

### What Happens to Data?

#### Data is LOST when

- EC2 instance is stopped
- EC2 instance is terminated
- Hardware failure occurs

The reason is that the newer instance may be started on another host where that volume is not stored.

#### Data is RETAINED when

- EC2 instance is rebooted

---

### Root Volume with Instance Store

- Some EC2 instance types support **instance store-backed root volumes**
- If the root volume is instance store:

  - Stopping the instance is not allowed
  - Termination deletes all data
- Most modern instances use **EBS-backed root volumes**

---

### Pros and Cons

#### Pros

- Extremely fast I/O
- No additional cost (included with instance)
- Ideal for temporary workloads

#### Cons

- Data is not durable
- No backups or snapshots
- Cannot be used for critical data

---

### When NOT to Use Instance Store

- Databases requiring persistence
- Application data that cannot be recreated
- Long-term storage needs
- Backup storage

---

### Exam & Interview Tip

- **Instance Store = temporary storage tied to EC2 host**
- **EBS = persistent storage independent of EC2 lifecycle**
- **S3 = durable object storage**

---

## 🪣 Amazon S3 (Simple Storage Service)

Object storage designed for **unlimited scale and high durability**.

**Key Features:**

- Objects stored in buckets
- 99.999999999% (11 nines) durability
- Global access via HTTP/HTTPS
- Lifecycle policies and versioning

**Storage Classes:**

| Storage Class                     | AZ Scope      | Availability | Durability             | Retrieval Time      | Minimum Storage Duration | Cost                          |
| --------------------------------- | ------------- | ------------ | ---------------------- | ------------------- | ------------------------ | ----------------------------- |
| **S3 Standard**                   | Multi-AZ      | 99.99%       | 99.999999999% (11 9s)  | Immediate           | None                     | Highest                       |
| **S3 Intelligent-Tiering**        | Multi-AZ      | 99.9%        | 11 9s                  | Immediate           | None                     | Slightly higher than Standard |
| **S3 Standard-IA**                | Multi-AZ      | 99.9%        | 11 9s                  | Immediate           | 30 days                  | Lower than Standard           |
| **S3 One Zone-IA**                | **Single AZ** | 99.5%        | 11 9s                  | Immediate           | 30 days                  | Cheaper than Standard-IA      |
| **S3 Express One Zone**           | **Single AZ** | 99.9%        | Designed for single AZ | **Single-digit ms** | None                     | Higher than Standard          |
| **S3 Glacier Instant Retrieval**  | Multi-AZ      | 99.9%        | 11 9s                  | Milliseconds        | 90 days                  | Low                           |
| **S3 Glacier Flexible Retrieval** | Multi-AZ      | 99.99%       | 11 9s                  | Minutes to hours    | 90 days                  | Very low                      |
| **S3 Glacier Deep Archive**       | Multi-AZ      | 99.99%       | 11 9s                  | Hours (12+)         | 180 days                 | Lowest                        |

**Use Cases:**

- Data lakes
- Backups and archives
- Static website hosting
- Media storage

**Analogy:**
📦 Global warehouse for files.

---

## 💽 Amazon EBS (Elastic Block Store)

Block-level storage for EC2 instances.

**Key Features:**

- Attached to a single EC2 instance
- Availability Zone scoped
- Persistent storage independent of instance lifecycle
- Snapshots stored in S3

**Volume Types:**

> Performance for EBS volumes is measured in IOPs

- gp3 / gp2 (General Purpose SSD)
- io2 (Provisioned IOPS SSD)
- st1 (Throughput Optimized HDD)
- sc1 (Cold HDD)

**Use Cases:**

- Databases
- Operating system disks
- Transactional workloads

**Analogy:**
💻 Internal hard disk.

---

## 🗄️ Amazon EFS (Elastic File System)

Fully managed **NFS-based file storage**.

**Key Features:**

- Shared across multiple EC2 instances
- Automatically scales storage
- Highly available across multiple AZs

**Use Cases:**

- Shared application storage
- Content management systems
- Container workloads

**Analogy:**
🗂️ Shared network drive.

---

## 📦 Amazon FSx (Managed File Systems)

High-performance file systems optimized for specific workloads.

**Types:**

- FSx for Windows File Server
- FSx for Lustre
- FSx for NetApp ONTAP
- FSx for OpenZFS

**Use Cases:**

- Windows-based applications
- High-performance computing
- Enterprise NAS migrations

**Analogy:**
🏢 Enterprise file server.

---

## 🧊 Amazon Glacier (Archive Storage)

Low-cost archival storage (part of Amazon S3).

**Retrieval Options:**

- Instant (milliseconds)
- Flexible (minutes to hours)
- Deep Archive (hours)

**Use Cases:**

- Long-term backups
- Compliance and regulatory archives

**Analogy:**
🧊 Cold storage vault.

---

## 🧰 AWS Storage Gateway

Hybrid cloud storage integration service.

**Gateway Types:**

- File Gateway
- Volume Gateway
- Tape Gateway

**Use Cases:**

- On-premises backup to AWS
- Hybrid cloud storage integration
- Legacy application support
- Data Archiving

**Analogy:**
🔁 Bridge between on-premises storage and cloud storage.

---

## 🔄 AWS DataSync

Automated and accelerated data transfer service.

**Use Cases:**

- One-time data migration
- Ongoing data synchronization
- Large-scale data movement

**Analogy:**
🚚 High-speed moving truck.

---

## 🧠 Storage Selection Guide

| Requirement         | Recommended Service |
| ------------------- | ------------------- |
| Object storage      | Amazon S3           |
| Boot or data disk   | Amazon EBS          |
| Shared file system  | Amazon EFS          |
| Windows file shares | Amazon FSx          |
| Archival storage    | Amazon Glacier      |
| Hybrid storage      | AWS Storage Gateway |

---

## 🎯 Interview-Ready Summary

> **AWS storage services provide object, block, file, and archival storage options, enabling customers to choose storage based on performance, durability, access pattern, and cost.**

---

## Amazon Data Lifecycle Manager (DLM)

Amazon Data Lifecycle Manager (DLM) is a **managed service that automates the creation, retention, and deletion of Amazon EBS snapshots and EBS-backed AMIs** based on defined lifecycle policies.

- Eliminates manual snapshot management
- Ensures data protection and compliance
- Reduces operational overhead

---

### Why DLM is Needed

Without DLM:

- Snapshots must be created manually or via scripts
- Old snapshots may accumulate and increase cost
- Risk of missing backups or compliance violations

With DLM:

- Snapshots are created automatically
- Old snapshots are cleaned up
- Policies enforce consistency and reliability

---

### What Can DLM Manage?

Amazon DLM supports:

- EBS snapshots
- EBS-backed AMIs
- Cross-region snapshot copy (for DR)
- Snapshot retention policies

---

### Key Components of DLM

#### Lifecycle Policy

A lifecycle policy defines **what to back up, when to back up, and how long to keep backups**.

A policy includes:

- Target resources (EBS volumes or EC2 instances)
- Schedule (daily, weekly, custom cron)
- Retention rules
- Optional cross-region copy rules
- Tags for identification

---

### How DLM Works

- You create a lifecycle policy
- DLM identifies resources using **tags**
- Snapshots or AMIs are created automatically
- Older backups are deleted based on retention rules
- Policies run continuously without user intervention

---

### Snapshot Management

#### EBS Snapshot Lifecycle

- Snapshots are incremental
- Stored in Amazon S3 (AWS-managed)
- Can be encrypted
- Can be copied to another region automatically

#### Retention Options

- Retain for a specific number of days
- Retain a fixed number of snapshots
- Automatically delete expired snapshots

---

### AMI Lifecycle Management

DLM can:

- Create AMIs from EC2 instances
- Manage AMI retention
- Delete associated snapshots when AMIs expire

This is useful for:

- Golden image management
- Consistent OS and application builds
- Auto Scaling group recovery

---

### Cross-Region Copy (Disaster Recovery)

DLM supports:

- Automatic copying of snapshots to another AWS region
- Independent retention rules for source and destination regions
- Encrypted snapshot copying

Use cases:

- Disaster recovery
- Regional compliance requirements
- Business continuity

---

### Security and Permissions

- Uses IAM roles to operate
- Supports encrypted EBS volumes
- Works with AWS KMS
- Policies can be restricted using tags

---

### Pricing

- No additional cost for DLM itself
- You pay for:

  - EBS snapshots storage
  - Cross-region data transfer
  - AMI storage

---

### Common Use Cases

- Automated EBS backups
- Compliance-driven retention
- Disaster recovery automation
- AMI version management
- Cost control by deleting old snapshots

---

### Limitations

- Works only with EBS volumes and EBS-backed AMIs
- Does not manage:

  - S3 lifecycle
  - RDS backups
  - EFS backups
- Requires correct tagging strategy

---

### DLM vs Other AWS Backup Options

| Feature          | DLM            | AWS Backup     |
| ---------------- | -------------- | -------------- |
| Scope            | EBS only       | Multi-service  |
| Automation       | Yes            | Yes            |
| Cross-Region     | Yes            | Yes            |
| Centralized Mgmt | Limited        | Yes            |
| Cost             | Free (service) | Free (service) |

---

### Exam & Interview Tips

- **DLM is tag-based automation for EBS snapshots**
- **Snapshots are incremental**
- **Retention is policy-driven**
- **Best for EBS-focused backup automation**

---

### One-Line Memory Hook

- **DLM = “Set and forget” backup automation for EBS**

---
