# Migrating to AWS Cloud

---

## Why Migrate to AWS?

Organizations migrate to AWS to achieve:

- Reduced infrastructure cost
- Improved scalability and availability
- Faster innovation
- Global reach

---

## AWS Cloud Adoption Framework (CAF)

AWS CAF provides **guidance for successful cloud adoption**.

---

### Six Perspectives of AWS CAF

### Business Perspective

- Business case development
- Cost-benefit analysis
- Cloud value realization

---

### People Perspective

- Skills and training
- Organizational change management

---

### Governance Perspective

- Risk management
- Compliance
- Financial controls

---

### Platform Perspective

- Architecture and networking
- Infrastructure and DevOps

---

### Security Perspective

- Identity and access management
- Data protection

---

### Operations Perspective

- Monitoring and incident management
- Business continuity

---

## Three Phases of Migration

AWS migration typically follows **three structured phases**.

---

### Phase 1 – Assess

Goal:

- Understand current environment
- Build migration strategy

Activities:

- Application discovery
- Dependency mapping
- TCO analysis
- Select migration strategy (6 Rs)

Key Tools:

- AWS Application Discovery Service
- AWS Migration Evaluator

---

### Phase 2 – Mobilize

Goal:

- Prepare AWS environment
- Reduce migration risks

Activities:

- Build landing zone
- Set up networking and security
- Pilot migrations
- Train teams

Key Services:

- AWS Control Tower
- AWS Organizations
- IAM
- CloudTrail and Config

---

### Phase 3 – Migrate and Modernize

Goal:

- Migrate workloads
- Optimize for cloud

Activities:

- Server migration
- Database migration
- Data transfer
- Application modernization

Key Services:

- AWS Application Migration Service (MGN)
- AWS Database Migration Service (DMS)
- AWS DataSync
- AWS Snow Family

---

## Migration Strategies (7 Rs)

---

### Rehost (Lift and Shift)

- Move applications from on-premises (or another cloud) to AWS without changing the application.
- No code changes
- Fast migration

**Example**:
> You move a Java app running on a VMware VM to an EC2 instance with the same OS and configuration.

---

### Relocate

- Move VMware workloads as-is into AWS without converting them to EC2.
- Move entire infrastructure
- Hypervisor-level shift
- No/Low Downtime

**Example**:
> You move your entire VMware cluster into AWS using VMware Cloud on AWS and run workloads unchanged.

---

### Replatform

- Minor cloud optimizations

---

### Refactor

- Cloud-native redesign

---

### Repurchase

- Move to SaaS

---

### Retain

- Keep on-prem workloads

---

### Retire

- Decommission unused apps

---

## AWS Migration Services and Tools

---

### Migration Planning

- AWS Migration Hub
- AWS Application Discovery Service

---

### Server Migration

- AWS Application Migration Service (MGN)
- AWS Server Migration Service (Legacy)

---

## Database Migration to AWS

---

### AWS Database Migration Service (DMS)

- Minimal downtime
- Homogeneous and heterogeneous migration

---

### AWS Schema Conversion Tool (SCT)

- Converts DB schema
- Used with DMS

---

## Data Migration (Online and Offline)

---

### Online Data Transfer

### AWS DataSync

- Automated
- Encrypted
- Fast

---

### AWS Transfer Family

- SFTP, FTPS, FTP

---

### Offline Data Transfer

### AWS Snow Family

- Snowcone
- Snowball
- Snowmobile

---

## Online vs Offline Data Transfer

| Aspect       | Online          | Offline      |
| ------------ | --------------- | ------------ |
| Connectivity | Required        | Not required |
| Data Size    | Small to medium | Very large   |
| Example      | DataSync        | Snowball     |

---

## End-to-End Migration Flow

- Assess environment
- Build landing zone
- Select migration strategies
- Migrate servers
- Migrate databases
- Transfer data
- Optimize workloads

---

## Exam Memory Hooks 🧠

- **Assess** → Discover & plan
- **Mobilize** → Prepare AWS
- **Migrate & Modernize** → Move and optimize
- **6 Rs** → Migration options
- **MGN** → Server migration
- **DMS + SCT** → Database migration
- **Snowball** → Offline data

---

## Common Exam Traps

- Skipping Mobilize phase ❌
- Using DMS for schema conversion ❌
- Assuming Snowball works online ❌

---

## What’s Next?

We can continue with:

- **AWS Well-Architected Framework**
- **Hybrid connectivity (VPN vs Direct Connect)**
- **Disaster Recovery strategies**
- **Migration scenario questions**

Just say the next topic 🚀
