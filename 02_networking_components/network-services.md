# 🌐 Networking Components of AWS

AWS networking provides the **foundation for connectivity, security, and traffic flow** between applications, users, and services. Understanding these components is critical for **solution design and troubleshooting**.

---

## ☁️ Amazon VPC (Virtual Private Cloud)

A **logically isolated virtual network** in AWS defined by us, where we launch our resources.

**Key Concepts:**

- CIDR block (IPv4 / IPv6)
- Full control over IP addressing
- Region-specific

**Real-World Analogy:**
🏘️ Your own gated community in a city.

---

## 🧱 Subnets

Subdivisions of a VPC that exist **within a single Availability Zone**.

**Types:**

- **Public subnet** – has a route to the Internet Gateway
- **Private subnet** – no direct internet access

**Real-World Analogy:**
🏠 Different blocks inside your gated community.

![Subnets & VPC](subnets.png)

---

## 🚪 Internet Gateway (IGW)

Enables communication between resources in your VPC and the **public internet**.

**Key Points:**

- One IGW per VPC
- Horizontally scalable
- Required for public subnets

**Analogy:**
🚪 Main gate of the community.

---

## 🔀 Route Tables

Control how traffic flows **in and out of subnets**.

**Key Points:**

- Every subnet must be associated with a route table
- Longest prefix match wins

**Analogy:**
🗺️ Road map with directions.

---

## 🔐 Security Groups

Stateful virtual firewalls that control **instance-level traffic**.

**Key Points:**

- Allow rules only
- Inbound & outbound rules
- Automatically allow return traffic

**Analogy:**
🛡️ Security guard at your apartment door.

---

## 🚧 Network ACLs (NACLs)

Stateless firewalls that control **subnet-level traffic**.

**Key Points:**

- Allow and deny rules
- Rules evaluated in order
- Explicit return traffic required

**Analogy:**
🚧 Security gate at the society entrance.

---

Here’s a **clear, detailed, exam- and interview-ready tabular comparison** of **Security Groups vs Network ACLs**, covering exactly what you asked for (scope, state, rule types, return traffic, uses, and more).

---

## 🔐 Security Groups vs Network ACLs (NACLs)

| Feature                         | 🔐 Security Groups                          | 🚧 Network ACLs (NACLs)                      |
| ------------------------------- | ------------------------------------------- | -------------------------------------------- |
| **Scope**                       | Instance / ENI level                        | Subnet level                                 |
| **Level of Protection**         | First line of defense for instances         | Additional subnet-wide control               |
| **State**                       | **Stateful**                                | **Stateless**                                |
| **Rule Types**                  | Allow rules only                            | Allow **and** Deny rules                     |
| **Inbound Rules**               | Explicit allow required                     | Explicit allow required                      |
| **Outbound Rules**              | Explicit allow required                     | Explicit allow required                      |
| **Return Traffic**              | Automatically allowed                       | Must be explicitly allowed                   |
| **Rule Evaluation**             | All rules evaluated together                | Evaluated in **number order** (lowest first) |
| **Default Behavior (Inbound)**  | Deny all                                    | Deny all                                     |
| **Default Behavior (Outbound)** | Allow all                                   | Allow all                                    |
| **Rule Priority**               | No priority / order                         | Priority based (rule numbers)                |
| **Applies To**                  | Elastic Network Interface (ENI)             | All resources in a subnet                    |
| **Association**                 | Multiple SGs can be attached to an instance | One NACL per subnet                          |
| **Logging**                     | No native logging                           | Supports VPC Flow Logs                       |
| **Use Case**                    | Control traffic to individual workloads     | Broad traffic filtering & blocking           |
| **Ease of Management**          | Simple and flexible                         | More complex                                 |
| **Common Mistake**              | Forgetting outbound rules                   | Forgetting return traffic rules              |

---

### 🧠 Key Concept Differences (Quick Memory Hooks)

- **Security Groups = Stateful & Specific**
- **NACLs = Stateless & Broad**
- **SGs protect instances**
- **NACLs protect subnets**

---

### 🎯 Typical Usage Pattern (Best Practice)

| Scenario                        | Recommended     |
| ------------------------------- | --------------- |
| App-level access control        | Security Groups |
| Block specific IP ranges        | NACLs           |
| Compliance / subnet-wide policy | NACLs           |
| Microservice isolation          | Security Groups |

### 💡 Interview Killer One-Liner

> **Security Groups are stateful instance-level firewalls, while Network ACLs are stateless subnet-level firewalls that require explicit return rules.**

---

## 🌍 Elastic IP (EIP)

Static public IPv4 address for dynamic cloud resources.

**Use Case:**

* When public IP persistence is required

**Analogy:**
📞 Permanent phone number.

---

## ⚖️ Load Balancers (ELB)

Distribute incoming traffic across multiple targets.

**Types:**

- Application Load Balancer (Layer 7)
- Network Load Balancer (Layer 4)
- Gateway Load Balancer

**Analogy:**
🚦 Traffic police at a busy junction.

---

## 🌐 NAT Gateway / NAT Instance

Allows **private subnet resources** to access the internet **without being reachable from it**.

**Key Difference:**

- NAT Gateway is managed and scalable
- NAT Instance is self-managed

**Analogy:**
📤 One-way outgoing mail service.

---

## 🌎 VPC Peering

Connect two VPCs privately using AWS backbone.

**Key Points:**

- No transitive peering
- Cross-region supported

**Analogy:**
🤝 Private road between two gated communities.

---

## 🚆 AWS Transit Gateway

Hub-and-spoke connectivity for multiple VPCs and on-prem networks.

**Key Points:**

- Centralized routing
- Scales better than peering

**Analogy:**
🚉 Central railway junction.

---

## 🔌 AWS Direct Connect

Dedicated private connection from on-premises to AWS.

**Benefits:**

- Low latency
- High throughput
- Consistent performance

**Analogy:**
📡 Private leased line.

---

## 🌐 Site-to-Site VPN

Encrypted tunnel over the public internet.

**Use Case:**

- Hybrid cloud connectivity

**Analogy:**
🔐 Secure tunnel under public roads.

---

## 🧭 AWS Route 53

Highly available and scalable **DNS service**.

**Features:**

- Routing policies (latency, geolocation, weighted)
- Health checks

**Analogy:**
📖 Internet phonebook.

---

## 🧠 VPC Endpoints

Privately connect VPCs to AWS services without internet.

**Types:**

- Interface endpoints
- Gateway endpoints

**Analogy:**
🚪 Private service entrance.

---

## 🧰 AWS Networking Stack (Mental Model)

```text
User → Route53 → Load Balancer → VPC → Subnet
      → Security Group → EC2 / Service
```

---

## 🎯 Interview-Ready Summary

> **AWS networking components work together to provide isolated networking, controlled traffic flow, secure access, and global connectivity for cloud workloads.**

---
