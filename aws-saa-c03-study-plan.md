# AWS Solutions Architect Associate (SAA-C03) — Your Study Plan

> A 14-week roadmap built around your schedule (working professional, evening study, hands-on labs on personal machine)
> Mentor: Morgan, Staff DevOps Engineer

---

## Table of Contents

1. [How to Use This Document](#1-how-to-use-this-document)
2. [Exam Overview](#2-exam-overview)
3. [The 14-Week Schedule (At a Glance)](#3-the-14-week-schedule-at-a-glance)
4. [Already Covered — Reinforcement Section](#4-already-covered--reinforcement-section)
5. [Topics Ahead — Week by Week](#5-topics-ahead--week-by-week)
6. [Daily and Weekly Time Allocation](#6-daily-and-weekly-time-allocation)
7. [Resources](#7-resources)
8. [Progress Tracking Checklist](#8-progress-tracking-checklist)
9. [What Comes After SAA-C03](#9-what-comes-after-saa-c03)

---

## 1. How to Use This Document

This is a reference, not a script. Read top to bottom once, then come back to whichever section you need.

**The study loop you should follow for every topic:**

1. **Read or watch** the concept — official AWS docs, a tutorial, or both
2. **Write recall** — close the source, write everything you remember on a blank page
3. **Hands-on** — do at least one small exercise (real AWS or Floci)
4. **Teach back** — explain it out loud, or message me and explain it
5. **Move on** when you can explain it without notes

Passive watching feels like learning but doesn't stick. The recall and hands-on steps are the actual learning. Skip them and you'll go blank in interviews like last time.

**On real AWS vs Floci:** Do every concept on real AWS at least once for muscle memory and exam fidelity. Use Floci for repetition, IaC testing, and anything you'd be nervous about leaving running. The exam tests real AWS behavior, so real AWS comes first.

**On time:** A working professional aiming for SAA-C03 typically needs 3-4 months at 8-12 hours per week. This plan assumes 14 weeks (about 3.5 months) at roughly 10 hours per week. If life gets in the way for a week, just shift the schedule — don't try to compress.

---

## 2. Exam Overview

**Code:** SAA-C03
**Format:** 65 multiple choice and multiple response questions
**Duration:** 130 minutes
**Score:** Scaled score out of 1000, passing score is 720
**Cost:** ~$150 USD (price varies by region; in India typically around ₹12,000-15,000)
**Validity:** 3 years
**Delivery:** Pearson VUE testing center or online proctored from home

**Exam domains and approximate weighting:**

| Domain | Weight | What it tests |
|---|---|---|
| Design Secure Architectures | 30% | IAM, encryption, network security, secure data |
| Design Resilient Architectures | 26% | HA/DR, decoupling, fault tolerance |
| Design High-Performing Architectures | 24% | Performance optimization, scaling, caching |
| Design Cost-Optimized Architectures | 20% | Cost-effective storage, compute, networking |

**Verify before booking:** AWS occasionally updates exam content. Check the official exam guide at https://aws.amazon.com/certification/certified-solutions-architect-associate/ for the latest version. The exam tests scenario-based architecture decisions far more than memorized facts.

---

## 3. The 14-Week Schedule (At a Glance)

| Week | Phase | Main Topics |
|---|---|---|
| 1 | Reinforce | IAM, S3 deep dive |
| 2 | Reinforce | Route 53, VPC basics review, networking fundamentals |
| 3 | Compute | EC2 instance types, AMIs, pricing models |
| 4 | Compute | EBS, EC2 Auto Scaling, placement groups |
| 5 | Networking | VPC advanced (NAT, Endpoints, Peering, Transit Gateway) |
| 6 | Networking | Elastic Load Balancing (ALB, NLB, GLB) |
| 7 | Storage | EFS, FSx, Storage Gateway, S3 advanced features |
| 8 | Databases | RDS, Aurora, Multi-AZ, Read Replicas |
| 9 | Databases | DynamoDB, ElastiCache, Redshift basics |
| 10 | Serverless and Containers | Lambda, API Gateway, ECS, EKS, Fargate |
| 11 | Integration and Monitoring | SQS, SNS, EventBridge, Kinesis, CloudWatch, CloudTrail |
| 12 | Security | KMS, Secrets Manager, WAF, Shield, GuardDuty, Cognito |
| 13 | Architecture | DR strategies, Well-Architected, cost optimization |
| 14 | Exam Prep | Practice tests, weak area review, book the exam |

---

## 4. Already Covered — Reinforcement Section

Topics already studied. Use this section as a quick lookup. If anything feels foggy, that's the cue to redo the relevant flashcards and exercises.

### 4.1 IAM (Identity and Access Management)

**Core concepts:**

- **Root user vs IAM user** — Root has unrestricted access including billing; never use day-to-day. IAM users have policy-controlled access.
- **IAM Users, Groups, Roles** — Users are people, Groups bundle permissions for multiple users, Roles are temporary identities assumable by users, services, or AWS resources.
- **Policies** — JSON documents defining Effect (Allow/Deny), Action (what), Resource (on what). Policies attach to Users, Groups, or Roles.
- **Default deny** — Everything is denied unless explicitly allowed. An explicit Deny always wins over an Allow.
- **Principle of Least Privilege** — Only grant permissions needed for the task, nothing more.
- **MFA** — Multi-factor authentication. Mandatory on root, strongly recommended on all IAM users.

**Service-linked concepts to also know:**

- **Cross-account access** via roles with trust policies
- **STS** (Security Token Service) for issuing temporary credentials
- **IAM Identity Center** (formerly AWS SSO) for centralized identity management
- **Permissions boundaries** for setting maximum permissions on a user/role
- **Service Control Policies (SCPs)** at the AWS Organizations level

**Reinforcement exercises:**

1. Create a `Developers` group with `ReadOnlyAccess`, create a test user, verify denied operations.
2. Create a role that allows EC2 to access a specific S3 bucket. Understand the trust relationship vs permission policy.
3. Create a custom JSON policy allowing read-only access to one specific S3 bucket only.

### 4.2 S3 (Simple Storage Service)

**Core concepts:**

- **Buckets and objects** — Bucket is the container, object is the file. Bucket names are globally unique across all of AWS.
- **Storage classes** — Standard, Standard-IA, One Zone-IA, Glacier Instant Retrieval, Glacier Flexible Retrieval, Glacier Deep Archive, Intelligent Tiering.
- **Versioning** — Keeps every version of every object. Protects against accidental overwrites and deletes.
- **Static website hosting** — Serve HTML/CSS/JS directly from S3 without a server.
- **Block Public Access** — Account-level setting. Keep on by default.

**Advanced features to learn next (covered in Week 7):**

- Lifecycle policies (auto-transition between storage classes)
- Cross-Region Replication (CRR) and Same-Region Replication (SRR)
- Encryption (SSE-S3, SSE-KMS, SSE-C, client-side)
- Presigned URLs (temporary access to private objects)
- Object Lock (WORM compliance)
- Transfer Acceleration (CloudFront edge upload)
- S3 Multipart Upload (large files)
- Event notifications (trigger Lambda/SQS on uploads)

### 4.3 Route 53

**Core concepts:**

- **DNS basics** — Translates domain names to IP addresses
- **Three jobs** — Domain registration, DNS hosting, health checks and routing
- **Record types** — A (IPv4), AAAA (IPv6), CNAME (alias for another domain), ALIAS (AWS-specific, works at root domain), MX (mail), TXT (verification/SPF)
- **Routing policies** — Simple, Weighted, Latency-based, Failover, Geolocation, Geoproximity, Multivalue Answer
- **Health checks** — Continuous endpoint monitoring; integrates with Failover routing

**Key distinction to lock in:**

- **CNAME** can't be used at the root domain (only subdomains)
- **ALIAS** is AWS-specific and works at root level, free of charge, required for pointing root domains to AWS resources like Load Balancers or CloudFront

### 4.4 VPC Basics, Security Groups, NACLs

**Core concepts:**

- **VPC** — Virtual Private Cloud. Your isolated network in AWS, defined by CIDR blocks (e.g., 10.0.0.0/16).
- **Subnets** — Subdivisions of a VPC. Each subnet lives in one Availability Zone. Can be public (route to internet) or private (no direct internet route).
- **Security Groups** — Instance-level, **stateful** firewall. Response traffic is automatically allowed.
- **NACLs** (Network Access Control Lists) — Subnet-level, **stateless** firewall. Need explicit inbound AND outbound rules.

**To revisit in Week 5 (advanced VPC):**

- Route tables, Internet Gateway, NAT Gateway, NAT Instance
- VPC Peering, VPC Endpoints (Gateway and Interface)
- Transit Gateway, VPN, Direct Connect
- VPC Flow Logs

---

## 5. Topics Ahead — Week by Week

### Week 3 — EC2 Deep Dive (Part 1)

**Concepts:**

- **Instance families** — T (burstable), M (general purpose), C (compute-optimized), R (memory-optimized), I (storage-optimized), G/P (GPU), X (high memory). Know which family fits which workload.
- **Instance sizes** — nano, micro, small, medium, large, xlarge, 2xlarge, and so on. Understand the relationship between size and cost.
- **Pricing models:**
  - **On-Demand** — pay per second/hour, no commitment, highest cost
  - **Reserved Instances (RI)** — 1 or 3 year commitment, up to 72% savings
  - **Savings Plans** — flexible commitment, up to 72% savings, applies across services
  - **Spot Instances** — up to 90% off, but can be terminated by AWS with 2 minutes notice
  - **Dedicated Hosts** — physical server dedicated to you, used for licensing or compliance
  - **Dedicated Instances** — runs on hardware dedicated to a single customer
- **AMIs** (Amazon Machine Images) — templates for launching instances. Can be AWS-provided, Marketplace, or custom-built.
- **User Data** — script run at instance launch (e.g., install software, configure server)
- **Instance Metadata** — accessible from inside an instance via http://169.254.169.254. Used by IAM roles to deliver credentials.

**Hands-on exercises:**

1. Launch a `t2.micro` instance from the console. SSH into it. Install nginx via user-data. Terminate when done.
2. Create a custom AMI from your running instance. Launch a new instance from your AMI.
3. Launch a Spot Instance with a max price you're willing to pay. Observe behavior.

**Recall checkpoint:**
- When would you choose a Reserved Instance vs Spot vs On-Demand?
- What's the difference between Reserved Instances and Savings Plans?
- How does an EC2 instance get AWS credentials without storing access keys?

### Week 4 — EC2 Deep Dive (Part 2) and Storage Foundations

**Concepts:**

- **EBS (Elastic Block Store)** — network-attached block storage for EC2
  - **Volume types:** gp3 (general purpose SSD, default modern choice), gp2 (older general SSD), io2/io1 (provisioned IOPS, high performance), st1 (throughput-optimized HDD), sc1 (cold HDD)
  - **Snapshots** — point-in-time backup of a volume, stored in S3
  - **Encryption** — at rest using KMS keys, encryption flows to snapshots and child volumes
  - **Multi-Attach** — io1/io2 volumes can attach to multiple instances in the same AZ
- **Instance Store** — temporary block storage physically attached to the host. Lost on stop/terminate. Very fast.
- **EBS vs Instance Store** — EBS persists, Instance Store doesn't. Use EBS for data you care about.
- **EC2 Auto Scaling** — automatically add or remove instances based on demand
  - **Launch Template** — defines what to launch
  - **Auto Scaling Group (ASG)** — manages a fleet of instances, defines min, max, desired capacity
  - **Scaling policies** — target tracking, step scaling, scheduled scaling
- **Placement Groups** — control how instances are placed
  - **Cluster** — packed close together for low latency (single AZ)
  - **Spread** — distributed across separate hardware (across AZs)
  - **Partition** — separated into logical partitions (for distributed databases like Hadoop)

**Hands-on exercises:**

1. Attach a new EBS volume to your EC2 instance. Format it, mount it, store a file, unmount, detach.
2. Take a snapshot of your EBS volume. Restore the snapshot to a new volume.
3. Create a Launch Template and an Auto Scaling Group with min=1, max=3. Trigger a scale-out by adding CPU load.

**Recall checkpoint:**
- When would you use gp3 vs io2?
- What happens to EBS data when you stop vs terminate the instance it's attached to?
- What's the difference between Cluster and Spread placement groups?

### Week 5 — VPC Deep Dive

**Concepts:**

- **CIDR notation** — /16 (65,536 IPs), /24 (256 IPs). Understand subnetting basics.
- **Subnets:**
  - **Public subnet** — has a route to an Internet Gateway
  - **Private subnet** — no direct internet route
  - **Each subnet** lives in exactly one Availability Zone
- **Route Tables** — direct traffic between subnets and gateways. Each subnet associates with one route table.
- **Internet Gateway (IGW)** — allows VPC resources to reach the internet (and be reached from it, if they have public IPs)
- **NAT Gateway** — allows private subnet instances to reach the internet for updates/downloads, but blocks inbound. Managed by AWS, highly available within an AZ.
- **NAT Instance** — older alternative to NAT Gateway. Self-managed EC2 instance. Not recommended for production.
- **VPC Peering** — connect two VPCs privately. Not transitive (A-B and B-C doesn't give you A-C).
- **VPC Endpoints** — private connections from your VPC to AWS services without going over the internet
  - **Gateway Endpoints** — only for S3 and DynamoDB, free
  - **Interface Endpoints** — for most other services, uses ENI, has hourly cost
- **Transit Gateway** — hub-and-spoke connectivity for many VPCs and on-premise networks
- **VPN** — encrypted connection over the internet between your network and AWS
- **Direct Connect** — dedicated physical connection from your data center to AWS. Lower latency, higher throughput, more expensive.
- **VPC Flow Logs** — capture network traffic metadata for monitoring and security analysis

**Hands-on exercises:**

1. Create a custom VPC with two public and two private subnets across two AZs.
2. Add an IGW for the public subnets. Add a NAT Gateway in a public subnet for the private subnets to reach the internet.
3. Launch one instance in each. Verify the public one is reachable, the private one isn't directly but can curl out via NAT.

**Recall checkpoint:**
- When would you use VPC Endpoints over a NAT Gateway?
- Why is VPC Peering not transitive, and what do you use instead at scale?
- What's the practical difference between an Internet Gateway and a NAT Gateway?

### Week 6 — Elastic Load Balancing and Auto Scaling Integration

**Concepts:**

- **Why load balance?** — distribute traffic across multiple instances for HA, scaling, and SSL offloading.
- **Application Load Balancer (ALB)** — Layer 7 (HTTP/HTTPS). Routes based on path, host header, query string. Supports WebSockets and HTTP/2. Used for web applications.
- **Network Load Balancer (NLB)** — Layer 4 (TCP/UDP). Extremely high performance, ultra-low latency. Provides static IPs. Used for non-HTTP workloads.
- **Gateway Load Balancer (GWLB)** — for inserting third-party network appliances (firewalls, IDS/IPS) into the traffic path.
- **Classic Load Balancer (CLB)** — legacy. Don't use for new work. Know it exists for the exam.
- **Target Groups** — what the load balancer routes to. Can target instances, IPs, or Lambda functions.
- **Health Checks** — load balancer continuously checks targets and stops routing to unhealthy ones.
- **Sticky Sessions** — bind a user's session to a specific target for the duration.
- **Cross-Zone Load Balancing** — distribute traffic evenly across all AZs regardless of how many instances are in each.
- **SSL/TLS Termination** — load balancer handles HTTPS; backend instances receive HTTP. Reduces load on backends.
- **SNI (Server Name Indication)** — host multiple SSL certificates on one ALB.

**Integration with Auto Scaling:** ASG can register/deregister instances with a target group automatically. Load balancer health checks can drive ASG decisions.

**Hands-on exercises:**

1. Launch two EC2 instances behind an ALB. Verify traffic distributes between them.
2. Stop one instance. Watch the ALB stop routing to it. Restart and watch it come back.
3. Connect your ASG from Week 4 to an ALB. Trigger scale-out and verify new instances register automatically.

**Recall checkpoint:**
- When would you choose NLB over ALB?
- What's the difference between SNI and a wildcard certificate?
- Why does cross-zone load balancing matter when AZ instance counts differ?

### Week 7 — Storage Services

**Concepts:**

- **S3 advanced:**
  - **Lifecycle policies** — auto-transition objects between storage classes or expire them
  - **Replication** — Cross-Region Replication (CRR) and Same-Region Replication (SRR). Requires versioning on both buckets.
  - **Encryption** — SSE-S3 (S3-managed keys), SSE-KMS (KMS-managed keys, audit trail), SSE-C (customer-provided keys), client-side
  - **Presigned URLs** — temporary signed URL granting time-limited access to a private object
  - **Object Lock** — WORM (Write Once Read Many) for compliance scenarios
  - **Event notifications** — trigger Lambda, SQS, or SNS on object operations
  - **Transfer Acceleration** — upload to nearest CloudFront edge, then to S3 backend
  - **S3 Select / Glacier Select** — query data inside objects with SQL
- **EFS (Elastic File System)** — managed NFS, mountable from many EC2 instances simultaneously, multi-AZ. Used when you need a shared file system.
- **FSx** — managed file systems for specific workloads
  - **FSx for Windows** — SMB-based, AD-integrated, for Windows workloads
  - **FSx for Lustre** — high-performance, used for HPC, ML training
  - **FSx for NetApp ONTAP** — multi-protocol enterprise file system
  - **FSx for OpenZFS** — for ZFS-based workloads
- **Storage Gateway** — hybrid storage connecting on-prem to AWS
  - **File Gateway** — NFS/SMB to S3
  - **Volume Gateway** — iSCSI to EBS snapshots
  - **Tape Gateway** — virtual tape library backed by S3/Glacier
- **AWS Backup** — centralized backup across services (EBS, RDS, DynamoDB, EFS, FSx)
- **Snow Family** — physical devices for offline data transfer
  - **Snowcone** — up to 8 TB
  - **Snowball Edge** — up to 80 TB, has compute
  - **Snowmobile** — exabyte-scale truck, AWS sends you a truck

**Storage decision tree (memorize this):**

| Need | Service |
|---|---|
| Object storage, web accessible | S3 |
| Block storage for one EC2 instance | EBS |
| Shared file system for many Linux instances | EFS |
| Shared file system for Windows | FSx for Windows |
| High-performance compute file system | FSx for Lustre |
| Backup on-prem to AWS | Storage Gateway |
| Move TBs/PBs offline | Snow Family |

**Hands-on exercises:**

1. Set up an S3 lifecycle policy moving objects to Glacier after 90 days, deleting after 365.
2. Generate a presigned URL for a private S3 object and verify it works from a browser, then expires.
3. Create an EFS, mount it from two EC2 instances in different AZs, verify shared access.

**Recall checkpoint:**
- When would you use EFS over EBS?
- What's the difference between SSE-S3 and SSE-KMS, and when does the difference matter?
- Why would you ever use Snowball over an S3 upload?

### Week 8 — Relational Databases (RDS and Aurora)

**Concepts:**

- **RDS supported engines** — MySQL, PostgreSQL, MariaDB, Oracle, SQL Server
- **Multi-AZ deployment** — synchronous replica in another AZ for **high availability**. Automatic failover on primary failure. Not for read scaling.
- **Read Replicas** — asynchronous copies for **read scaling**. Up to 15 replicas per source. Can be in same region or cross-region.
- **Automated Backups** — daily snapshot plus transaction logs, retention 0-35 days, point-in-time recovery
- **Manual Snapshots** — kept until you delete them, useful for long-term retention
- **Encryption at rest** — using KMS. Must be enabled at creation; can't be added to existing unencrypted RDS.
- **Encryption in transit** — SSL/TLS connection to the database
- **RDS Proxy** — connection pooling and failover acceleration
- **Aurora** — AWS-native MySQL/PostgreSQL-compatible engine
  - 5x faster than MySQL, 3x faster than PostgreSQL (per AWS marketing)
  - Storage auto-scales up to 128 TB
  - 6 copies across 3 AZs by default
  - Up to 15 Aurora replicas with faster failover than RDS
  - **Aurora Serverless** — auto-scales capacity, pay per use
  - **Aurora Global Database** — read replicas in up to 5 regions with sub-second cross-region replication
  - **Cluster endpoints** — writer endpoint (always primary), reader endpoint (load-balances reads)

**Hands-on exercises:**

1. Launch a small RDS MySQL instance with Multi-AZ enabled. Connect to it from EC2.
2. Create a Read Replica. Write to the primary, read from the replica.
3. Take a manual snapshot. Restore it to a new RDS instance.

**Recall checkpoint:**
- When do you need Multi-AZ vs Read Replicas?
- Why would you use Aurora over standard RDS?
- What's the failover behavior difference between Multi-AZ RDS and Aurora?

### Week 9 — Non-Relational Databases and Caching

**Concepts:**

- **DynamoDB** — managed NoSQL key-value and document database
  - Single-digit millisecond latency at any scale
  - **Provisioned mode** — specify RCU/WCU capacity
  - **On-Demand mode** — pay per request, auto-scales
  - **Partition key** and optional **sort key** (composite primary key)
  - **Secondary indexes** — Local Secondary Index (same partition key, different sort key), Global Secondary Index (different partition key)
  - **DynamoDB Streams** — change data capture, triggers Lambda
  - **DAX** (DynamoDB Accelerator) — in-memory cache for DynamoDB, microsecond latency
  - **Global Tables** — multi-region, multi-active replication
  - **TTL** — auto-delete items after expiration
  - **Transactions** — ACID across multiple items
- **ElastiCache** — managed in-memory cache
  - **Redis** — feature-rich, supports persistence, replication, transactions, pub/sub. Use when you need advanced features.
  - **Memcached** — simpler, multi-threaded, no persistence, no replication. Use for simple caching needs.
- **Redshift** — data warehouse (OLAP), columnar storage, petabyte-scale analytics. Not for transactional workloads.
- **DocumentDB** — MongoDB-compatible
- **Neptune** — graph database
- **Timestream** — time-series database
- **Keyspaces** — Cassandra-compatible
- **QLDB** — immutable ledger database

**Database decision tree:**

| Need | Service |
|---|---|
| SQL, complex queries, transactions | RDS or Aurora |
| Key-value or document, single-digit ms | DynamoDB |
| In-memory cache | ElastiCache |
| Data warehouse, analytics | Redshift |
| Graph relationships | Neptune |
| Time-series | Timestream |

**Hands-on exercises:**

1. Create a DynamoDB table with partition key and sort key. Insert items via CLI. Query and scan.
2. Set up an ElastiCache Redis cluster. Connect from EC2 and run basic Redis commands.
3. Enable DynamoDB Streams on your table. Watch records appear when you write items.

**Recall checkpoint:**
- When would you use DynamoDB vs RDS?
- When Redis vs Memcached?
- What's the difference between LSI and GSI in DynamoDB?

### Week 10 — Serverless and Containers

**Concepts:**

- **Lambda** — run code without managing servers
  - Supported runtimes: Node.js, Python, Java, Go, Ruby, .NET, custom
  - Max execution time: 15 minutes
  - Memory: 128 MB to 10,240 MB
  - **Triggers** — S3 events, API Gateway, DynamoDB Streams, SQS, EventBridge, and many more
  - **Layers** — share code and dependencies across functions
  - **Environment variables**
  - **VPC configuration** — connect Lambda to your VPC if it needs private resources
  - **Cold starts** — first invocation has startup delay; provisioned concurrency eliminates this
  - **Pricing** — pay per request and per GB-second of compute
- **API Gateway** — managed API service
  - **REST API** — full-featured, request/response transformations, caching, throttling
  - **HTTP API** — cheaper, simpler, lower latency
  - **WebSocket API** — for real-time bidirectional communication
- **Step Functions** — visual workflow orchestration for serverless apps
- **ECS (Elastic Container Service)** — AWS-native container orchestration
  - **EC2 launch type** — you manage the EC2 hosts
  - **Fargate launch type** — serverless containers, no host management
- **EKS (Elastic Kubernetes Service)** — managed Kubernetes
  - Industry standard if your team has K8s expertise
  - More complex than ECS but portable across clouds
- **ECR (Elastic Container Registry)** — managed Docker registry
- **Fargate** — serverless compute engine for containers, used with ECS or EKS

**Hands-on exercises:**

1. Write a Lambda function in Python that returns a JSON response. Trigger it from API Gateway. Hit the endpoint from your browser.
2. Trigger a Lambda from S3 — upload a file, function executes.
3. Containerize a simple app, push to ECR, run it on ECS Fargate.

**Recall checkpoint:**
- When would you choose Lambda over ECS Fargate?
- What's the difference between REST API and HTTP API in API Gateway?
- ECS vs EKS — what factors influence the choice?

### Week 11 — Application Integration and Monitoring

**Concepts:**

- **SQS (Simple Queue Service)** — managed message queue
  - **Standard queue** — at-least-once delivery, best-effort ordering, nearly unlimited throughput
  - **FIFO queue** — exactly-once processing, strict ordering, limited throughput (3000 msg/s with batching)
  - **Visibility Timeout** — how long a message is hidden after being received (default 30s)
  - **Dead Letter Queue (DLQ)** — captures messages that fail repeatedly
  - **Long Polling** — wait for messages up to 20s, reduces empty receives
- **SNS (Simple Notification Service)** — managed pub/sub
  - **Topics** — channels publishers send to
  - **Subscriptions** — endpoints that receive (HTTP, email, SMS, SQS, Lambda, mobile push)
  - **Fan-out pattern** — SNS topic with multiple SQS subscriptions
  - **Message filtering** — subscriptions can filter messages by attributes
- **EventBridge** — serverless event bus
  - **Default bus** — receives AWS service events
  - **Custom buses** — your own events
  - **Rules** — pattern-match events and route to targets
  - **Schemas Registry** — discover and validate event structure
  - **Schedules** — cron-like scheduled invocations (replaces CloudWatch Events scheduled rules)
- **Kinesis** — real-time streaming
  - **Data Streams** — millisecond latency, you manage shards
  - **Data Firehose** — fully managed, near-real-time delivery to S3/Redshift/OpenSearch
  - **Data Analytics** — run SQL on streams (renamed to Managed Service for Apache Flink)
- **CloudWatch** — monitoring and observability
  - **Metrics** — numerical time-series data, namespaces (AWS/EC2, custom)
  - **Logs** — log aggregation; can query with CloudWatch Logs Insights
  - **Alarms** — threshold-based notifications, can trigger actions (Auto Scaling, SNS)
  - **Dashboards** — visualize metrics
  - **Events** — legacy name, now folded into EventBridge
- **CloudTrail** — API call auditing
  - Records all AWS API calls (console, CLI, SDK)
  - Default trail captures last 90 days
  - For longer retention, create a trail and send to S3
  - **Insights** — detect unusual activity
- **AWS Config** — track resource configuration changes over time, evaluate compliance

**Hands-on exercises:**

1. Create an SQS queue. Send messages via CLI. Receive and delete them.
2. Create an SNS topic. Subscribe your email. Subscribe an SQS queue. Publish a message and verify fan-out.
3. Create a CloudWatch alarm on EC2 CPU utilization. Trigger high CPU on the instance and watch the alarm fire.

**Recall checkpoint:**
- When SQS vs SNS vs EventBridge?
- What's the fan-out pattern and why is it useful?
- CloudTrail vs CloudWatch — what does each one do?

### Week 12 — Security Services Deep Dive

**Concepts:**

- **KMS (Key Management Service)** — managed cryptographic keys
  - **Customer Managed Keys (CMK)** — you create, manage rotation, policies
  - **AWS Managed Keys** — AWS creates, you can't manage rotation
  - **AWS Owned Keys** — invisible, used internally by AWS services
  - **Envelope Encryption** — data encrypted with data key, data key encrypted with master key
  - **Automatic key rotation** — every 1 year for CMKs
- **Secrets Manager** — store and rotate secrets (database passwords, API keys)
  - Automatic rotation for supported services (RDS, Redshift, DocumentDB)
  - More expensive than Parameter Store but with rotation built in
- **Systems Manager Parameter Store** — config and secrets storage
  - Free for standard parameters; advanced parameters cost
  - No automatic rotation (you build it)
  - Use this for config; Secrets Manager for secrets needing rotation
- **AWS WAF (Web Application Firewall)** — Layer 7 filtering
  - Attaches to ALB, CloudFront, API Gateway, AppSync
  - Rules block based on IP, geography, request patterns, SQL injection, XSS
- **AWS Shield** — DDoS protection
  - **Standard** — automatic, free, basic protection
  - **Advanced** — paid, sophisticated protection, 24/7 DDoS Response Team
- **GuardDuty** — threat detection using ML
  - Analyzes CloudTrail, VPC Flow Logs, DNS logs
  - Detects unusual API calls, compromised instances, reconnaissance
- **Macie** — discovers PII in S3 buckets
- **Inspector** — vulnerability scanning for EC2, ECR, Lambda
- **Cognito** — identity for your applications
  - **User Pools** — user directory, sign-up, sign-in, MFA
  - **Identity Pools (Federated Identities)** — provide AWS credentials to authenticated users
- **IAM Identity Center** (formerly AWS SSO) — workforce identity, centralized access across multiple AWS accounts
- **Certificate Manager (ACM)** — provision and manage SSL/TLS certificates, free for AWS services
- **AWS Organizations** — manage multiple AWS accounts
  - **Service Control Policies (SCPs)** — guardrails across accounts
  - **Consolidated billing**

**Hands-on exercises:**

1. Create a KMS key. Encrypt a file using the CLI. Decrypt it.
2. Store a database password in Secrets Manager. Retrieve it via CLI from your EC2 instance.
3. Enable GuardDuty. Generate sample findings to see how alerts appear.

**Recall checkpoint:**
- Parameter Store vs Secrets Manager — when to use each?
- What's the difference between Shield Standard and Shield Advanced?
- When would you use Cognito User Pools vs Identity Pools?

### Week 13 — Architecture Patterns and the Well-Architected Framework

**Concepts:**

- **High Availability (HA)** — system continues operating during component failures. Achieved with Multi-AZ.
- **Disaster Recovery (DR) strategies** (ranked by cost and complexity):
  1. **Backup and Restore** — cheap, slow (hours-days RTO), suitable for non-critical systems
  2. **Pilot Light** — minimal core systems always running, scale up on failover
  3. **Warm Standby** — scaled-down version always running, scale up on failover
  4. **Multi-site Active/Active** — full capacity in multiple regions, near-zero RTO, highest cost
- **RTO (Recovery Time Objective)** — how long can you be down?
- **RPO (Recovery Point Objective)** — how much data can you afford to lose?
- **Decoupling** — separate components so failure of one doesn't cascade. Use SQS, SNS, EventBridge.
- **Stateless design** — don't store state on the instance; use DynamoDB, RDS, ElastiCache.
- **Caching strategies** — write-through, write-around, lazy loading. CloudFront for content delivery. ElastiCache for application data.
- **Auto Scaling everywhere** — EC2, ECS, DynamoDB, Aurora

**The 6 Pillars of the Well-Architected Framework (heavily tested):**

1. **Operational Excellence** — running and monitoring systems, continuous improvement, IaC
2. **Security** — protecting data, systems, assets. Least privilege, encryption, defense in depth.
3. **Reliability** — system recovers from failures, scales to meet demand
4. **Performance Efficiency** — efficient use of resources, scaling, right-sizing
5. **Cost Optimization** — avoid unnecessary costs, monitor spending
6. **Sustainability** — minimize environmental impact

**Cost optimization techniques:**

- Right-sizing instances (use Compute Optimizer recommendations)
- Reserved Instances and Savings Plans for predictable workloads
- Spot Instances for fault-tolerant workloads
- S3 Intelligent-Tiering and lifecycle policies
- Stop dev/test environments outside business hours
- Set up Budgets and Cost Explorer
- Use AWS Trusted Advisor for cost recommendations

**Hands-on exercises:**

1. Set up an AWS Budget with email alerts.
2. Use the Cost Explorer to identify your biggest spend over the last month.
3. Open Trusted Advisor and review cost recommendations.

**Recall checkpoint:**
- For a system with RTO of 1 hour and RPO of 5 minutes, which DR strategy fits?
- What does "decoupling" mean and how does SQS achieve it?
- Name the 6 pillars of the Well-Architected Framework.

### Week 14 — Exam Preparation

This week is mostly testing yourself, not learning new material.

**Day 1-2: Full-length practice exam**
- Tutorials Dojo or Whizlabs practice exam, full 65 questions, timed at 130 minutes
- Score yourself, identify weak domains

**Day 3-5: Weak area review**
- For each weak topic, redo the relevant week's recall checkpoint
- Re-read AWS official whitepapers (see resources)

**Day 6: Second full practice exam, different provider**
- Aim for 80%+ before booking

**Day 7: Book the exam**
- Schedule for 7-10 days out so you have buffer

**Final week:**
- Light review only
- AWS FAQs for any service you feel shaky on
- Sleep well the night before

---

## 6. Daily and Weekly Time Allocation

**Weekdays (Mon-Fri):** ~1.5 hours

- 45 min — read AWS docs or notes for current week's topic
- 30 min — write recall (close the source, write everything you remember)
- 15 min — review previous week's flashcards or weak area

**Weekends:** ~3-4 hours each day

- Saturday — main hands-on lab for the week (real AWS)
- Sunday — repeat exercises in Floci, write a summary of what you learned this week

**Total:** ~13-15 hours/week. Adjust down if needed but try to hit at least 8.

**Spillover handling:** If you miss days, don't try to catch up — shift the schedule by a week. Consistency beats intensity. 14 weeks at 10 hours beats 7 weeks at 20 hours then 7 weeks of zero.

---

## 7. Resources

**Official AWS:**

- AWS Documentation — https://docs.aws.amazon.com/ (the canonical source, free)
- AWS Skill Builder — https://skillbuilder.aws/ (official AWS training, has free SAA-C03 path)
- AWS FAQs per service — short, scannable, very useful pre-exam
- AWS Whitepapers — Well-Architected Framework, Security Best Practices, Reliability Pillar (free PDFs)
- AWS Free Tier — https://aws.amazon.com/free/ (12 months of generous limits)

**Hands-on practice:**

- AWS Free Tier on your personal machine
- Floci for local emulation (https://floci.io)
- Tutorials Dojo cheat sheets (best free reference summaries online)
- KodeKloud playgrounds (paid but quality)

**Practice exams (the most important resource for passing):**

- Tutorials Dojo (Jon Bonso) — gold standard, closest to the real exam difficulty
- Whizlabs — solid alternative
- AWS Official Practice Exam — one free attempt via AWS Skill Builder

**Communities:**

- r/AWSCertifications on Reddit
- AWS Certified Slack/Discord communities
- Stack Overflow for specific service questions

**Video courses (if you ever do have time for them):**

- Stephane Maarek (Udemy) — popular and exam-focused
- Adrian Cantrill — deeper, more architecture-focused, longer

---

## 8. Progress Tracking Checklist

Tick these off as you complete each week. If you can't tick the recall checkpoint with confidence, redo the week.

### Phase 1 — Reinforcement

- [ ] Week 1: IAM and S3 reviewed, hands-on exercises complete
- [ ] Week 2: Route 53 and VPC basics reviewed

### Phase 2 — Compute and Networking

- [ ] Week 3: EC2 fundamentals, instance types, pricing
- [ ] Week 4: EBS, Auto Scaling, placement groups
- [ ] Week 5: Advanced VPC (NAT, Endpoints, Peering, Transit Gateway)
- [ ] Week 6: Load Balancers (ALB, NLB, GWLB)

### Phase 3 — Storage and Databases

- [ ] Week 7: EFS, FSx, Storage Gateway, S3 advanced features
- [ ] Week 8: RDS, Aurora, Multi-AZ, Read Replicas
- [ ] Week 9: DynamoDB, ElastiCache, Redshift basics

### Phase 4 — Modern Architectures

- [ ] Week 10: Lambda, API Gateway, ECS, EKS, Fargate
- [ ] Week 11: SQS, SNS, EventBridge, Kinesis, CloudWatch, CloudTrail
- [ ] Week 12: KMS, Secrets Manager, WAF, Shield, GuardDuty, Cognito

### Phase 5 — Architecture and Exam

- [ ] Week 13: DR strategies, Well-Architected Framework, Cost Optimization
- [ ] Week 14: Practice exams, weak area review, exam booked

### Pre-exam confidence check

Before booking the exam:

- [ ] Scored 80%+ on at least two full-length practice exams from different providers
- [ ] Can name the 6 pillars of the Well-Architected Framework
- [ ] Can explain Multi-AZ vs Read Replicas, vs Multi-Region without notes
- [ ] Can describe the four DR strategies and their RTO/RPO trade-offs
- [ ] Know when to choose between similar services (e.g., RDS vs DynamoDB, ALB vs NLB, SQS vs SNS)

---

## 9. What Comes After SAA-C03

You've finished the cert. Now what?

**Immediate:**

- Update your LinkedIn and CV with the cert
- Add a few personal projects using AWS (real or with Floci)
- Start applying for junior DevOps or Cloud Engineer roles

**Next certifications (pick one, not all):**

- **AWS SysOps Administrator Associate (SOA-C02)** — operational focus, complements SAA well
- **AWS DevOps Engineer Professional (DOP-C02)** — heavier, more advanced; aim for this after 6-12 months of real experience
- **Azure AZ-104 (Administrator)** — your stated goal for Azure equivalent. Most practical Azure cert.
- **Certified Kubernetes Administrator (CKA)** — vendor-neutral, very valuable for Platform Engineering

**Skills to build alongside cert work:**

- Linux command line (non-negotiable for DevOps work)
- Git deeply (branching, rebasing, PR workflows)
- Docker (you'll know it from Floci by then)
- Terraform (start with simple modules, build up)
- Python or Bash scripting (your MERN background helps with Python)
- Basic CI/CD with GitHub Actions

**Don't:**

- Don't chase certs without hands-on experience. A wall of certs without a single deployed project looks suspicious to hiring managers.
- Don't try to learn Kubernetes deeply before getting AWS solid. Pick one battle at a time.

---

*End of plan. Come back to it as often as you need. Update the checklist as you go. Adjust the schedule when life happens — that's normal and expected.*

*Questions, gaps, or stuck on something? Come back to chat. That's what I'm here for.*

*— Morgan*
