# AWS Well-Architected Framework (WAF)

---

## What is AWS Well-Architected Framework?

The AWS Well-Architected Framework helps you:

- Design secure, high-performing, resilient, efficient, and sustainable systems
- Identify architectural best practices
- Continuously improve workloads

---

## Purpose of the Framework

- Evaluate existing architectures
- Identify risks and trade-offs
- Apply AWS best practices
- Improve cloud design decisions

---

## Six Pillars of AWS Well-Architected Framework

---

### Operational Excellence Pillar

Focus:

- Running and monitoring systems
- Continually improving processes

Key Design Principles:

- Perform operations as code
- Make frequent, small, reversible changes
- Refine procedures frequently
- Anticipate failure

Best Practices:

- Use CloudWatch and CloudTrail
- Automate operations using IaC
- Use runbooks and playbooks

---

### Security Pillar

Focus:

- Protecting information and systems

Key Design Principles:

- Strong identity foundation
- Enable traceability
- Apply security at all layers
- Protect data in transit and at rest
- Automate security best practices

Best Practices:

- Use IAM roles and least privilege
- Enable CloudTrail and AWS Config
- Encrypt data using KMS
- Use GuardDuty and Security Hub

---

### Reliability Pillar

Focus:

- Ability to recover from failures
- Scale dynamically to meet demand

Key Design Principles:

- Test recovery procedures
- Automatically recover from failure
- Scale horizontally
- Stop guessing capacity

Best Practices:

- Use Multi-AZ architectures
- Use Auto Scaling
- Implement backups and DR

---

### Performance Efficiency Pillar

Focus:

- Efficient use of computing resources

Key Design Principles:

- Democratize advanced technologies
- Go global in minutes
- Use serverless architectures
- Experiment more often

Best Practices:

- Choose correct instance types
- Use caching and CDN
- Prefer managed services

---

### Cost Optimization Pillar

Focus:

- Avoid unnecessary costs
- Optimize spending

Key Design Principles:

- Adopt a consumption model
- Measure overall efficiency
- Stop spending on undifferentiated heavy lifting

Best Practices:

- Use Savings Plans and Spot Instances
- Use Cost Explorer and Budgets
- Right-size resources

---

### Sustainability Pillar

Focus:

- Minimize environmental impact
- Improve energy efficiency

Key Design Principles:

- Understand your impact
- Establish sustainability goals
- Maximize utilization
- Use managed services
- Reduce downstream impacts

Best Practices:

- Right-size workloads
- Use serverless and managed services
- Scale automatically
- Use data lifecycle policies

---

## Well-Architected Tool

- Review workloads against all 6 pillars
- Identify High-Risk Issues (HRIs)
- Get improvement recommendations

---

## High-Risk Issues (HRIs)

HRIs indicate:

- Architectural weaknesses
- Areas requiring immediate improvement

Examples:

- Single AZ workloads
- No backups
- Over-provisioned resources

---

## Pillars Summary Table

| Pillar                 | Primary Focus            |
| ---------------------- | ------------------------ |
| Operational Excellence | Operations & improvement |
| Security               | Protect workloads        |
| Reliability            | Fault tolerance          |
| Performance Efficiency | Resource optimization    |
| Cost Optimization      | Spending efficiency      |
| Sustainability         | Environmental impact     |

---

## Exam Memory Hooks 🧠

- **Operational Excellence** → Operate & improve
- **Security** → Protect & monitor
- **Reliability** → Recover & scale
- **Performance** → Efficient resources
- **Cost** → Optimize spend
- **Sustainability** → Reduce carbon footprint

---

## Common Exam Traps

- Forgetting Sustainability pillar ❌
- Thinking Sustainability is only about hardware ❌
- Confusing Cost Optimization with Sustainability ❌

---

## Relationship with Other AWS Frameworks

- **CAF** → Adoption strategy
- **WAF** → Architecture quality
- **Control Tower** → Governance

---
