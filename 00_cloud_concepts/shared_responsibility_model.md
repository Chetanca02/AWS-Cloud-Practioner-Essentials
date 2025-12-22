# ☁️ AWS Shared Responsibility Model

The **AWS Shared Responsibility Model** defines **who is responsible for what** when using AWS cloud services. Security and compliance are **shared** between **AWS (the cloud provider)** and **the customer (you)**.

---

## 🔑 Core Concept

> **AWS is responsible for security *of* the cloud**  
> **Customers are responsible for security *in* the cloud**

This clear separation helps customers focus on their applications and data, while AWS secures the underlying infrastructure.

![AWS Shared Responsibility Model](aws_shared_responsibility_model.png)

---

### 🧱 AWS Responsibility (Security *OF* the Cloud)

AWS manages and secures the **core infrastructure** that runs all AWS services.

- Physical security of data centers
- Hardware (servers, storage, networking)
- Data center facilities (power, cooling, fire protection)
- Global infrastructure (Regions, AZs, Edge Locations)
- Underlying virtualization layer

#### 🏢 Real-World Analogy

AWS responsibility is like a **landlord of an apartment building**:

- Maintains the building structure
- Ensures electricity, water, elevators work
- Provides security guards and fire safety

---

### 🧩 Customer Responsibility (Security *IN* the Cloud)

Customers are responsible for **what they deploy and configure** in AWS.

- Operating systems (patching, updates)
- Applications and code
- Data encryption and protection
- IAM (users, roles, permissions)
- Network security (security groups, NACLs)
- Compliance with regulations

#### 🔐 Real-World Analogy

Customer responsibility is like a **tenant renting an apartment**:

- Locking the doors
- Installing security systems
- Protecting valuables
- Deciding who gets access

---

### 🔄 Responsibility Depends on the Service Type

The level of customer responsibility changes based on the AWS service model.

---

### 🖥️ Infrastructure as a Service (IaaS) – Example: EC2

#### AWS handles

- Physical servers
- Storage hardware
- Networking
- Virtualization layer

#### Customer handles

- Guest OS
- Patching and updates
- Applications
- Data
- Network configurations

📌 **More control = More responsibility**

---

### 🧱 Platform as a Service (PaaS) – Example: RDS, Elastic Beanstalk

#### AWS handles

- Infrastructure
- OS
- Database engine
- Automatic patching

#### Customer handles

- Application code
- Data
- User access
- Database configuration

📌 **Less management = Less responsibility**

---

### ☁️ Software as a Service (SaaS) – Example: Amazon WorkMail

#### AWS handles

- Everything except user data and access

#### Customer handles

- User access
- Data classification
- Data usage policies

📌 **Least control = Least responsibility**

---

### 🍕 Real-World Analogy: Making Pizza

| Model | Analogy |
| ----- | -------- |
| On-Premises | Make pizza at home (you do everything) |
| IaaS | Buy ingredients, cook yourself |
| PaaS | Order semi-cooked pizza, just bake |
| SaaS | Order pizza, just eat |

---

### 📊 Summary Table

| Layer | AWS Responsibility | Customer Responsibility |
| ----- | ------------------- | ------------------------- |
| Data Center | ✔ | ❌ |
| Hardware | ✔ | ❌ |
| Network | ✔ | ❌ |
| Virtualization | ✔ | ❌ |
| Operating System | ❌ | ✔ |
| Applications | ❌ | ✔ |
| Data | ❌ | ✔ |
| IAM | ❌ | ✔ |

---

### ✅ Key Takeaway

> AWS provides a **secure foundation**, but **how securely you use it is your responsibility**.

Understanding the Shared Responsibility Model is **critical for security, compliance, and AWS exams**.

---
