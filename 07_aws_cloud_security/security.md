# Security in AWS

## AWS Shared Responsibility Model

Security in AWS follows the **Shared Responsibility Model**.

| AWS Responsibility        | Customer Responsibility |
| ------------------------- | ----------------------- |
| Physical data centers     | Data security           |
| Hardware & networking     | IAM configuration       |
| Underlying infrastructure | OS patching             |
| Managed services security | Application security    |

**Rule of thumb**

- **AWS secures the cloud**
- **Customer secures what’s in the cloud**

---

## Identity and Access Management (IAM)

### AWS IAM

IAM controls **who can access what** in AWS.

Key components:

- Users
- Groups
- Roles
- Policies

Key concepts:

- Least privilege
- Identity-based policies
- Resource-based policies

Use cases:

- Access control
- Cross-account access
- Temporary credentials

---

### IAM Policy?

An IAM policy is a **JSON document** that defines:

- Who can access AWS resources
- What actions are allowed or denied
- Under what conditions

Policies follow the **least privilege principle**.

---

#### Types of IAM Policies

| Policy Type                  | Attached To                 | Purpose                           |
| ---------------------------- | --------------------------- | --------------------------------- |
| Identity-based               | Users, Groups, Roles        | Control what identities can do    |
| Resource-based               | Resources (S3, SQS, Lambda) | Control who can access a resource |
| Permission boundaries        | Users, Roles                | Maximum permissions allowed       |
| SCP (Service Control Policy) | Accounts / OUs              | Account-level permission limits   |
| Session policies             | Temporary sessions          | Restrict assumed role permissions |

---

#### IAM Policy Structure

##### Basic Policy Elements

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

##### Key Fields Explained

- Version – Policy language version
- Statement – One or more permission rules
- Effect – Allow or Deny
- Action – AWS API actions
- Resource – AWS resources (ARNs)
- Condition – Optional constraints

---

#### Explicit Deny vs Allow

- **Explicit Deny always wins**
- Allow grants access
- Anything not explicitly allowed is **implicitly denied**

---

#### IAM Evaluation Logic (MOST IMPORTANT)

AWS evaluates permissions in the following order:

#### Step-by-Step Evaluation Flow

- Start with **implicit deny**
- Check **SCPs**

  - If explicitly denied → access denied
- Check **resource-based policies**
- Check **identity-based policies**
- Check **permission boundaries**
- Check **session policies**
- If at least one Allow and no explicit Deny → access allowed

---

#### Evaluation Priority Rules

##### Rule 1: Explicit Deny Overrides Everything

- Identity policy deny
- Resource policy deny
- SCP deny

##### Rule 2: Implicit Deny is Default

- No allow → access denied

##### Rule 3: SCP Sets the Maximum Limit

- Even Admin cannot bypass SCP

---

#### Resource-Based vs Identity-Based Policies

| Aspect               | Identity Policy | Resource Policy |
| -------------------- | --------------- | --------------- |
| Attached To          | User / Role     | Resource        |
| Cross-account Access | No              | Yes             |
| Common Services      | IAM             | S3, SQS, Lambda |
| Who Defines Access   | Identity owner  | Resource owner  |

---

#### Conditions in IAM Policies

Conditions allow **fine-grained access control**.

##### Common Condition Keys

- aws:SourceIp
- aws:MultiFactorAuthPresent
- aws:RequestedRegion
- aws:PrincipalTag

Example:

```json
"Condition": {
  "Bool": {
    "aws:MultiFactorAuthPresent": "true"
  }
}
```

---

#### Permission Boundaries

Permission boundaries define **maximum permissions** an identity can have.

- Does not grant permissions
- Limits what policies can grant
- Often used in delegated admin models

---

#### Service Control Policies (SCPs)

- Apply to AWS accounts or OUs
- Do not grant permissions
- Restrict available services or actions

Example use cases:

- Block deleting CloudTrail
- Restrict regions

---

#### Policy Evaluation Example (Real Scenario)

Scenario:

- IAM user has Allow S3 policy
- SCP denies s3:DeleteObject

Result:

- ❌ DeleteObject denied
- Explicit SCP deny overrides user allow

---

#### Common Exam Traps

- Thinking Allow overrides Deny ❌
- Forgetting SCPs apply to root user ❌
- Assuming resource policy is optional for cross-account ❌

---

#### One-Line Memory Hooks 🧠

- **Implicit deny first**
- **Explicit deny always wins**
- **SCP = account guardrail**
- **Permission boundary = max permission**
- **Resource policy = cross-account**

---

#### Quick Decision Table

| Scenario                     | Solution              |
| ---------------------------- | --------------------- |
| Cross-account S3 access      | Resource-based policy |
| Limit admin privileges       | SCP                   |
| Restrict role creation power | Permission boundary   |
| Enforce MFA                  | IAM condition         |

---

### AWS IAM Roles

#### What is an IAM Role?

An IAM Role is an **AWS identity with permissions** that:

- Is **not associated with a specific user**
- Is **assumed temporarily**
- Provides **temporary security credentials**

Roles are used to **delegate access securely** without sharing credentials.

---

#### Why IAM Roles Exist

Without roles:

- Long-term access keys are required
- Credentials may be leaked
- Rotation becomes difficult

With roles:

- Temporary credentials
- Automatic rotation
- Secure service-to-service access

---

#### Key Characteristics of IAM Roles

- No username or password
- Uses **temporary credentials**
- Credentials expire automatically
- Can be assumed by:

  - AWS services
  - IAM users
  - External identities

---

#### Components of an IAM Role

An IAM Role consists of:

- **Trust policy**

  - Who can assume the role
- **Permission policy**

  - What the role can do

---

#### Trust Policy (Who Can Assume the Role)

A trust policy is a **resource-based policy** that defines:

- Which principals can assume the role
- Uses `sts:AssumeRole`

Example trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Meaning:

- EC2 instances can assume this role

---

#### Permission Policy (What the Role Can Do)

Attached policies define:

- Allowed actions
- Accessible resources

Example:

- S3 read access
- DynamoDB write access

---

#### How Role Assumption Works

- Entity requests to assume role
- AWS STS issues **temporary credentials**
- Credentials include:

  - Access Key
  - Secret Key
  - Session Token
- Credentials expire automatically

---

#### Common Types of IAM Roles

##### Service Roles

Used by AWS services.

Examples:

- EC2 accessing S3
- Lambda writing to DynamoDB
- ECS pulling images from ECR

---

##### Cross-Account Roles

Used to grant access between AWS accounts.

Use cases:

- Centralized logging
- Shared services account
- Dev → Prod access

---

##### Federated Roles

Used for external identity providers.

Supported providers:

- SAML
- OIDC
- Cognito
- Google, Azure AD

---

#### Role vs User (Quick Comparison)

| Feature       | IAM User  | IAM Role  |
| ------------- | --------- | --------- |
| Credentials   | Long-term | Temporary |
| Best For      | Humans    | Services  |
| Rotation      | Manual    | Automatic |
| Cross-account | Difficult | Easy      |
| Security      | Lower     | Higher    |

---

#### IAM Role for EC2 (Very Important)

##### Instance Profile

- A container for an IAM role
- Required to attach a role to EC2
- Only one role per instance

Flow:

- EC2 assumes role
- Temporary creds available via metadata service
- Application uses creds automatically

---

#### IAM Role for Lambda

- Assigned at function level
- Grants permissions to:

  - Access AWS services
  - Write logs to CloudWatch

---

#### Security Best Practices

- Use roles instead of access keys
- Apply least privilege
- Use permission boundaries for role creation
- Enforce MFA for role assumption where needed

---

#### Common Exam Traps

- Thinking roles have passwords ❌
- Confusing trust policy with permission policy ❌
- Forgetting EC2 needs an **instance profile** ❌
- Assuming roles use long-term credentials ❌

---

#### One-Line Memory Hooks 🧠

- **Role = temporary access**
- **Trust policy = who**
- **Permission policy = what**
- **STS = credentials**
- **Instance profile = EC2 role wrapper**

---

## Network Security

### Security Groups

- Stateful firewall
- Instance-level
- Allows only rules
- Return traffic automatically allowed

---

### Network ACLs (NACLs)

- Stateless firewall
- Subnet-level
- Allow and deny rules
- Return traffic must be explicitly allowed

---

### AWS Shield

- DDoS protection
- Shield Standard (default)
- Shield Advanced (paid)

---

### AWS WAF

- Web Application Firewall
- Protects against:

  - SQL injection
  - XSS attacks
- Works with CloudFront, ALB, API Gateway

---

## Data Protection

### Encryption in AWS

#### Encryption at Rest

- AWS KMS
- SSE-S3
- SSE-KMS
- SSE-C

#### Encryption in Transit

- TLS/SSL
- HTTPS endpoints

---

### AWS Key Management Service (KMS)

- Central key management
- Integrated with AWS services
- Supports customer-managed and AWS-managed keys

---

## Monitoring, Logging & Auditing

### AWS CloudTrail

- Logs all API calls
- Tracks:

  - Who did what
  - From where
  - When

---

### Amazon CloudWatch

- Metrics and logs
- Alarms and alerts
- Security monitoring

---

### AWS Config

- Tracks resource configuration changes
- Compliance auditing
- Drift detection

---

## Threat Detection & Response

### Amazon GuardDuty

- Threat detection service
- Uses ML and threat intelligence
- Detects:

  - Malicious IPs
  - Compromised credentials
  - Unusual API activity

---

### Amazon Inspector

- Automated vulnerability assessment
- Scans:

  - EC2
  - Container images
  - Lambda functions

---

### AWS Security Hub

- Central security dashboard
- Aggregates findings from:

  - GuardDuty
  - Inspector
  - Macie
- Compliance checks

---

## Data Privacy & Compliance

### Amazon Macie

- Discovers sensitive data in S3
- Detects:

  - PII
  - Credentials
  - Financial data

---

### AWS Artifact

- Compliance reports
- Audit documentation

---

## Infrastructure Protection

### AWS Organizations

- Multi-account management
- Service Control Policies (SCPs)
- Centralized governance

---

### AWS Control Tower

- Automated multi-account setup
- Security guardrails

---

## Application Security

### Secrets Management

- AWS Secrets Manager
- AWS Systems Manager Parameter Store

Use cases:

- Store passwords
- Store API keys
- Automatic rotation

---

### API Security

- API Gateway with IAM
- Cognito for authentication
- WAF for protection

---

## High-Level Security Service Comparison

| Service    | Purpose                  |
| ---------- | ------------------------ |
| IAM        | Identity & access        |
| KMS        | Key management           |
| WAF        | Web attack protection    |
| Shield     | DDoS protection          |
| GuardDuty  | Threat detection         |
| Inspector  | Vulnerability scanning   |
| Macie      | Sensitive data discovery |
| CloudTrail | Audit logging            |
| Config     | Compliance tracking      |

---

## Exam Memory Hooks 🧠

- **IAM** → Who can do what
- **KMS** → Keys & encryption
- **CloudTrail** → API logs
- **GuardDuty** → Threat detection
- **Macie** → Sensitive data
- **WAF** → Web protection
- **Shield** → DDoS

---

## Common Exam Traps

- Confusing **IAM roles vs users**
- Using Security Groups instead of NACLs for subnet control
- Thinking **CloudWatch logs API calls** ❌ (CloudTrail does)

---
