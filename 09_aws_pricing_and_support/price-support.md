# AWS Pricing, Support, and Cost Optimization

---

## AWS Pricing Model

AWS follows a **pay-as-you-go** pricing philosophy.

### Core Pricing Principles

- Pay only for what you use
- No upfront capital expense
- Scale up or down anytime

---

### AWS Pricing Dimensions

AWS pricing is generally based on:

- Compute usage (per second / per hour)
- Storage used (GB per month)
- Data transfer (GB out)
- Requests made (API calls)

---

### AWS Pricing Models

#### On-Demand

- No upfront payment
- Pay per hour or second
- Best for short-term or unpredictable workloads

---

#### Reserved Instances (RI)

- Commit for 1 or 3 years
- Up to ~72% discount over On-Demand
- Suitable for steady workloads

Types:

- Standard RI
- Convertible RI

---

#### Savings Plans

Savings Plans provide **flexible cost savings**.

Types:

- Compute Savings Plans
- EC2 Instance Savings Plans

Benefits:

- Commit to $/hour spend
- Works across instance families and regions (Compute SP)

---

#### Spot Instances

- Use unused EC2 capacity
- Up to ~90% discount
- Can be interrupted

Use cases:

- Batch jobs
- Data processing
- CI/CD workloads

---

#### Free Tier

- 12 months free
- Always Free services
- Trials

---

### Data Transfer Pricing

#### Data Transfer Rules

- Inbound data is usually free
- Data transfer between AZs is charged
- Data transfer out to internet is charged

---

## AWS Support Plans

AWS provides **four support plans**.

---

### Basic Support (Free)

Includes:

- 24/7 customer service
- Documentation and whitepapers
- AWS Trusted Advisor (limited checks)

---

### Developer Support

Cost:

- Monthly fee

Includes:

- Email support
- Business hours response
- General guidance

Best for:

- Development and testing

---

### Business Support

Cost:

- Percentage of monthly AWS spend

Includes:

- 24/7 phone, email, chat
- Architecture guidance
- Full Trusted Advisor checks

Best for:

- Production workloads

---

### Enterprise Support

Cost:

- Highest tier pricing

Includes:

- Technical Account Manager (TAM)
- Proactive monitoring
- Architectural reviews

Best for:

- Mission-critical systems

---

## AWS Cost Management Tools

---

### AWS Cost Explorer

- Visualize usage and costs
- Forecast future spend
- Identify cost trends

---

### AWS Budgets

- Set budget thresholds
- Alerts on overspend
- Supports cost and usage budgets

---

### AWS Cost and Usage Report (CUR)

- Most detailed billing data
- Stored in S3
- Used for advanced analytics

---

### AWS Trusted Advisor

Provides best-practice checks for:

- Cost optimization
- Security
- Performance
- Fault tolerance
- Service limits

---

## Cost Optimization in AWS

---

### Right-Sizing Resources

- Identify underutilized EC2
- Reduce instance sizes
- Use auto scaling

---

### Storage Optimization

- Move data to cheaper storage tiers
- Use lifecycle policies
- Delete unused snapshots

---

### Compute Optimization

- Use Spot Instances where possible
- Use Savings Plans or RIs
- Schedule non-prod instances

---

### Architectural Optimization

- Use managed services
- Serverless over EC2
- Use caching (ElastiCache, CloudFront)

---

### Monitoring and Alerts

- Use AWS Budgets alerts
- Monitor spend via Cost Explorer
- Enable Trusted Advisor

---

## AWS Well-Architected Cost Optimization Pillar

Key focus areas:

- Expenditure awareness
- Cost-effective resources
- Matching supply and demand
- Optimizing over time

---

## Exam Memory Hooks 🧠

- **On-Demand** → No commitment
- **RI** → Long-term savings
- **Savings Plan** → Flexible commitment
- **Spot** → Cheap but interruptible
- **Cost Explorer** → Analyze costs
- **Budgets** → Alerts
- **Trusted Advisor** → Recommendations

---

## Common Exam Traps

- Confusing Savings Plans with Reserved Instances
- Assuming inbound data transfer is charged
- Thinking Basic Support includes technical support

---

## Summary Table

| Area               | Key Service     |
| ------------------ | --------------- |
| Cost Analysis      | Cost Explorer   |
| Budget Alerts      | AWS Budgets     |
| Detailed Billing   | CUR             |
| Optimization Tips  | Trusted Advisor |
| Enterprise Support | Enterprise Plan |

---
