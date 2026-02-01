# ☁️ Cloud Compute

> Compute services are the engines of the cloud - they provide the processing power that runs the applications. Understanding compute services is fundamental because every cloud application needs somewhere to run.

Amazon Compute Services provide **different ways to run applications** in AWS, depending on how much **control, flexibility, and operational responsibility** we want. AWS offers compute options ranging from **full control virtual machines** to **fully serverless execution**.

---

## 🏠 Real-World Analogy: Housing Options (Big Picture)

Think of **compute services like housing choices**:

- Some give us **full control but more responsibility**
- Some give us **convenience with less control**
- Some work only **when we need them**

We choose based on **workload type**, not just preference.

![AWS Compute Services](AWS_Compute_Services.png)

---

## 🏠 Amazon EC2 (Elastic Compute Cloud)

### 🔹 What EC2 Is

Amazon EC2 provides resizable **virtual machines (instances)** where you control:

- Operating system
- Installed software
- Security configurations
- Runtime behavior

### 🔹 Key Capabilities

- Multiple instance families (general, compute, memory, GPU)
- Auto Scaling and Load Balancing
- Multiple pricing models:
  - On-Demand
  - Reserved
  - Spot

### 🔹 When to Use EC2

- Legacy applications
- Applications requiring OS-level access
- Custom or long-running workloads

📌 **Control:** Very High  
📌 **Responsibility:** OS, patches, applications

### 🧠 EC2 Instance Families — Big Picture

EC2 instances are grouped by **what kind of work they’re best at**, based on **CPU, memory, storage, and networking**.

Think of it like **vehicles**:

- Bike → light tasks
- Sedan → general purpose
- Truck → heavy lifting
- Sports car → high speed

---
#### 📦 EC2 Instance Family Categories

| Category              | Prefix                | Optimized For          |
| --------------------- | --------------------- | ---------------------- |
| General Purpose       | **T, M**              | Balanced CPU, memory   |
| Compute Optimized     | **C**                 | High CPU               |
| Memory Optimized      | **R, X, Z**           | High RAM               |
| Storage Optimized     | **I, D, H**           | High IOPS / throughput |
| Accelerated Computing | **P, G, F, Inf, Trn** | GPU / ML / HPC         |

---

#### 🏠 General Purpose Instances

##### 🔹 T Family — *Burstable*

**Examples:** `t3`, `t3a`, `t4g`

**How it works:**

- Earn CPU credits when idle
- Spend credits when busy

**Best for:**

- Dev/Test
- Small web servers
- Low, unpredictable workloads

**⚠️ Trap to remember:**
CPU throttles if credits run out.

---

##### 🔹 M Family — *Balanced Workhorse*

**Examples:** `m5`, `m6i`, `m7g`

**Best for:**

- Backend services
- App servers
- Enterprise workloads

**Interview line:**

> *“M instances are the default choice when you don’t know your workload yet.”*

---

#### ⚙️ Compute Optimized — C Family

**Examples:** `c5`, `c6i`, `c7g`

**Optimized for:**

- High CPU-to-memory ratio

**Best for:**

- API servers
- Batch processing
- Scientific modeling
- Game servers

**Real-life analogy:**
🏎️ **Sports car** — fast but not much storage.

---

#### 🧠 Memory Optimized Families

##### 🔹 R Family — *RAM-heavy*

**Examples:** `r5`, `r6i`, `r7g`

**Best for:**

- In-memory databases (Redis)
- Caching
- Real-time analytics

---

##### 🔹 X & Z Families — *Extreme Memory / Performance*

- `x2idn`, `x2iedn` → TBs of RAM
- `z1d` → High CPU + high clock speed

**Best for:**

- SAP HANA
- Large-scale in-memory DBs

---

#### 💾 Storage Optimized Families

##### 🔹 I Family — *High IOPS*

**Examples:** `i3`, `i4i`

**Storage:** NVMe SSD

**Best for:**

- NoSQL databases
- OLTP systems

---

##### 🔹 D & H Families — *Throughput-focused*

- `d3` → HDD-based, cheap
- `h1` → Big data, logs

**Best for:**

- Data lakes
- HDFS
- Log processing

---

#### 🚀 Accelerated Computing Families

##### 🔹 G & P — *GPU*

- `g4dn`, `g5` → Graphics & inference
- `p4d`, `p5` → ML training

##### 🔹 Inf & Trn — *AI Specialized*

- `inf2` → ML inference
- `trn1` → ML training (cheaper than GPU)

##### 🔹 F — *FPGA*

- `f1` → Custom hardware acceleration

---

#### 🔢 Instance Naming Breakdown (VERY IMPORTANT)

Example: `c6i.4xlarge`

| Part    | Meaning           |
| ------- | ----------------- |
| c       | Compute optimized |
| 6       | Generation        |
| i       | Intel processor   |
| 4xlarge | Size              |

##### Processor Letters

- `i` → Intel
- `a` → AMD
- `g` → ARM (Graviton)

---

#### 🧭 Choosing the Right Instance (Decision Guide)

| Workload         | Instance |
| ---------------- | -------- |
| Unknown workload | M        |
| Spiky traffic    | T        |
| CPU-heavy        | C        |
| RAM-heavy        | R        |
| Disk-heavy       | I / D    |
| ML training      | P / Trn  |
| ML inference     | Inf      |
| Big data         | H / D    |

---

#### 🎯 Interview Power Answer

> **EC2 instance families allow precise workload-to-hardware matching, improving performance and cost efficiency.**

---

### 💰 EC2 Pricing Models — Overview

EC2 pricing is based on **how long**, **how reliably**, and **how flexibly** you want to use compute capacity.

---

#### ⏱️ On-Demand Instances

Pay for compute capacity **by the second** (or hour for older instances) with **no long-term commitment**.

**Key Characteristics:**

- No upfront payment
- Start/stop anytime
- Highest per-hour cost

**Best For:**

- Dev/Test environments
- Short-lived workloads
- Unpredictable traffic

**Real-World Analogy:**
🚕 **Taxi ride** — pay only when you travel.

---

#### 📉 Reserved Instances (RI)

Commit to EC2 usage for **1 or 3 years** in exchange for **significant discounts**.

**Types:**

- Standard RI (up to ~72% discount)
- Convertible RI (more flexible, slightly less discount)

**Payment Options:**

- All Upfront
- Partial Upfront
- No Upfront

**Best For:**

- Steady, predictable workloads
- Production systems

**Real-World Analogy:**
🏠 **Long-term house lease** — cheaper but less flexible.

---

#### 📊 Savings Plans

A flexible pricing model where you commit to **spend ($/hour)** instead of instance type.

**Types:**

- Compute Savings Plan
- EC2 Instance Savings Plan

**Key Benefits:**

- Automatically applies discounts
- Covers EC2, Fargate, Lambda (Compute SP)
- Up to ~66% savings

**Best For:**

- Variable instance families
- Multi-service compute usage

**Real-World Analogy:**
📱 **Mobile data plan** — pay a fixed monthly amount, use flexibly.

---

#### ⚡ Spot Instances

Use **unused EC2 capacity** at steep discounts (up to ~90%).

**Key Characteristics:**

- Very low cost
- Can be interrupted with short notice
- Not suitable for critical workloads

**Best For:**

- Batch jobs
- Big data processing
- CI/CD workloads

**Real-World Analogy:**
🚌 **Standby flight ticket** — cheap but unreliable.

---

#### 🛑 Dedicated Hosts

A **physical server fully dedicated** to you.

**Key Characteristics:**

- Full control over host
- Bring your own licenses (BYOL)
- Most expensive option

**Best For:**

- Regulatory compliance
- Legacy licensing requirements

**Real-World Analogy:**
🏢 **Owning the entire building** — maximum control, high cost.

---

#### 🧱 Dedicated Instances

Instances run on **dedicated hardware**, but AWS manages placement.

**Key Difference from Dedicated Host:**

- No visibility into physical host
- Less control, slightly cheaper

**Best For:**

- Isolation requirements
- Compliance needs

**Real-World Analogy:**
🏘️ **Private apartment in a gated society**

---

#### 🔄 Capacity Reservations

Reserve capacity in a specific **AZ** to ensure availability.

**Key Characteristics:**

- No discount by default
- Ensures capacity when needed
- Can be combined with RIs or Savings Plans

**Best For:**

- Mission-critical workloads
- Disaster recovery planning

**Real-World Analogy:**
🎟️ **Concert seat reservation** — availability guaranteed, cost same.

---

#### 📌 Quick Comparison Table

| Pricing Model      | Cost      | Flexibility | Reliability |
| ------------------ | --------- | ----------- | ----------- |
| On-Demand          | High      | Very High   | High        |
| Reserved           | Low       | Low         | High        |
| Savings Plan       | Low       | Medium      | High        |
| Spot               | Very Low  | High        | Low         |
| Dedicated Host     | Very High | Low         | Very High   |
| Dedicated Instance | High      | Medium      | Very High   |

---

#### 🎯 Interview-Ready Summary

> **EC2 pricing models let customers balance cost, flexibility, and reliability by choosing between pay-as-you-go, long-term commitments, or discounted spare capacity.**

---

### 📈 EC2 Auto Scaling — Overview

EC2 Auto Scaling automatically **adds or removes EC2 instances** to maintain **performance, availability, and cost efficiency** based on demand.

---

#### 🧩 Core Components of EC2 Auto Scaling

**Auto Scaling Group (ASG):**

- Logical group of EC2 instances
- Maintains desired number of instances

**Launch Template / Launch Configuration:**

- Defines instance type, AMI, security groups, key pairs

**Scaling Policies:**

- Rules that decide *when* to scale

---

#### 🔢 Auto Scaling Group Capacity Settings

- **Minimum capacity:** Lowest number of instances
- **Desired capacity:** Normal operating size
- **Maximum capacity:** Upper scaling limit

> ASG always tries to keep the desired capacity running.

---

#### ⚖️ Scaling Types

**Manual Scaling**

- Manually adjust desired capacity

**Scheduled Scaling**

- Scale at predefined times (e.g., business hours)

**Dynamic Scaling**

- Scale based on metrics (CPU, memory, custom metrics)

---

#### 📊 Dynamic Scaling Policies

**Target Tracking Scaling**

- Maintain a target metric value (e.g., CPU at 60%)
- AWS adjusts capacity automatically
- Recommended and simplest

**Step Scaling**

- Scale based on step thresholds
- More control, more complexity

**Simple Scaling**

- Legacy approach (cooldown based)

---

#### 📈 Common Scaling Metrics

- CPUUtilization
- NetworkIn / NetworkOut
- RequestCount (via ALB)
- Custom CloudWatch metrics

---

#### ⏱️ Scaling Cooldowns & Instance Warm-Up

**Cooldown Period**

- Prevents rapid scaling events

**Instance Warm-Up**

- Time required for new instance to become effective
- Prevents over-scaling

---

#### ♻️ Health Checks & Instance Replacement

- EC2 health checks
- ELB health checks (recommended)
- Unhealthy instances are automatically terminated and replaced

---

#### 🌐 Multi-AZ & High Availability

- ASG can span multiple Availability Zones
- Automatically balances instances across AZs
- Improves fault tolerance

---

#### 💸 Cost Optimization with Auto Scaling

- Scale in during low demand
- Combine with **Spot Instances**
- Use **Mixed Instance Policies**

---

#### 🧠 Mixed Instance Policies

- Use multiple instance types
- Combine On-Demand + Spot
- Improves availability and reduces cost

---

#### 🔄 Scaling Lifecycle Hooks

- Pause instance launch/termination
- Run custom actions (scripts, config)
- Useful for app initialization or graceful shutdown

---

#### ⚠️ Common Mistakes to Avoid

- Using only CPU for scaling decisions
- Ignoring warm-up time
- Setting max capacity too low
- Not using ALB health checks

---

#### 🎯 Interview-Ready Summary

> **EC2 Auto Scaling ensures the right number of instances are running at all times, automatically adjusting capacity to match demand while optimizing cost and availability.**

---

## ⚡ AWS Lambda (Serverless Compute)

### 🔹 What Lambda Is

AWS Lambda lets one run **code without managing servers**. Code executes only when triggered by events.

### 🔹 Key Capabilities

- Automatic scaling
- Millisecond billing
- Event-driven execution (API, file upload, database change)

### 🔹 When to Use Lambda

- Quick Event-based processing (<15 min)
- Backend APIs
- Automation tasks
- Irregular or unpredictable workloads

📌 **Control:** Very Low  
📌 **Responsibility:** Code only

---

## 📦 Containers (Amazon ECS & Amazon EKS)

### 🔹 What Containers Are

Containers package applications with all dependencies, ensuring **consistent behavior across environments**.

### 🔹 ECS vs EKS

- **ECS**: Elastic Container Service - AWS-native container orchestration
- **EKS**: Elastic Container Service - Managed Kubernetes (industry standard)

### 🔹 Key Capabilities

- Portability
- Faster deployments
- Microservices-friendly architecture

### 🔹 When to Use Containers

- Microservices
- CI/CD pipelines
- Applications needing portability

📌 **Control:** Medium  
📌 **Responsibility:** Containers, application logic

### ECR

- Amazon Elastic Container registry
- Fully managed Docker registry

---

## 🚚 AWS Fargate (Serverless Containers)

### 🔹 What Fargate Is

Fargate runs containers **without managing EC2 instances**. You define resource needs, AWS handles the rest.

### 🔹 Key Capabilities

- No server management
- Integrated with ECS and EKS
- Pay per vCPU and memory

### 🔹 When to Use Fargate

- Containers without operational overhead
- Short-lived or variable workloads
- Teams wanting simplicity

📌 **Control:** Low  
📌 **Responsibility:** Container definition only

---

## 🕯️ Amazon Lightsail

### 🔹 What Lightsail Is

Lightsail offers **simplified virtual servers** with bundled pricing and easy setup.

### 🔹 Key Capabilities

- Fixed monthly pricing
- Simplified networking and storage
- Quick deployments

### 🔹 When to Use Lightsail

- Small websites
- Blogs
- Proof-of-concept projects
- Learning AWS basics

📌 **Control:** Medium–Low  
📌 **Responsibility:** Basic OS & app management

---

## 📊 Compute Service Categories (Comparison)

| Category | Services | Control | Typical Use Case | Billing |
| -------- | -------- | ------- | ---------------- | ------- |
| Virtual Machines | EC2 | High | Custom & legacy apps | Per second/hour |
| Serverless | Lambda | Very Low | Event-driven tasks | Per execution |
| Containers | ECS / EKS | Medium | Microservices | Per resource |
| Serverless Containers | Fargate | Low | Managed containers | vCPU & memory |
| Simplified VMs | Lightsail | Medium–Low | Small workloads | Fixed monthly |

---

## 🧠 Quick Decision Guide

- Need **full OS access** → **EC2**
- Need **run-only-when-needed code** → **Lambda**
- Need **portable microservices** → **Containers**
- Want **containers without servers** → **Fargate**
- Want **simple and predictable setup** → **Lightsail**

---

## ✅ Key Takeaway

> Amazon Compute Services let you choose **how much you manage vs how much AWS manages**—just like choosing between renting an apartment, a hotel, or a serviced home.

---
