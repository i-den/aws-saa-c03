# S3

Region specific, but global namespace

Generally for:

- Backup and Store
- Disaster Recovery
- Archive
- Hybrid Cloud Storage
  - on prem to cloud
- Data Lake / Big Data Analytics

---

Buckets

- store objects (files) into buckets (like folders)
- buckets have globally unique name (across all regions and accounts)

---

Objects

- max size 5TB
  - must use Multipart Upload for files > 100MB
- files stored in buckets, have a key (name)
- key is the full path to the object in the bucket
  - e.g. s3://my-bucket/photos/2024/vacation/image1.jpg
- have metadata (key-value pairs)
- tags (key-value pairs) for categorization, up to 10 tags per object
- versioning (keep multiple versions of an object)

---

Versioning

- keep multiple versions of an object in the same bucket
- null for unversioned objects (after enabling)
- disabling doesn't delete existing versions

---

Replication

Only if versioning is enabled

After enabling only new objects are replicated. For old ones - enable S3 Batch Replication.

- Cross-Region Replication (CRR)
  - asynchronously replicate objects across different AWS regions

- Same-Region Replication (SRR)
  - asynchronously replicate objects within the same AWS region

CRR used for:

- compliance, latency, backup

SRR used for:

- log aggregation, live replication between envs

Deletes

- can replicate delete markers (optional)
- can't replicate versioned deletes

No bucket chaining

---

Storage Classes

can move manually or automatically (lifecycle policies) between classes

General Purpose

- big data analytics, mobile & gaming apps, content distribution
- frequently accessed data
- sustain 2 concurrent facility failures

Standard-Infrequent Access (Standard-IA)

- 30 days minimum storage duration
- disaster recovery, backups
- data that is accessed less frequently, but requires rapid access when needed
- lower cost than Standard, cost on retrieval

One Zone-Infrequent Access (One Zone-IA)

- 30 days minimum storage duration
- secondary backups, data easily re-creatable
- high durability within a single AZ

Glacier Instant Retrieval

- millisecond retrieval for archive data
- min storage duration 90 days

Glacier Flexible Retrieval

- expedited (1-5 mins)
- standard (3-5 hrs)
- bulk (5-12 hrs), free
- min storage duration 90 days
- glacier priovisioned capacity
  - Glacier Provisioned Capacity is a way to guarantee that your "Expedited" retrieval requests will be processed immediately during times of high demand.
  - Our Disaster Recovery plan must guarantee we can pull 100 files in under 5 minutes at any time

Glacier Deep Archive

- standard (12 hrs)
- bulk (48 hrs), free
- min storage duration 180 days

Intelligent-Tiering

- move objects between access tiers (frequent & infrequent) based on changing access patterns
- no retrieval fees
- Frequent Access Tier
- Infrequent Access Tier (not accessed for 30 days)
- Archive Instant Access Tier (not accessed for 90 days)
- Archive Access Tier (not accessed for 90 days to 700+ days)
- Deep Archive Access Tier (not accessed for 180 days to 700+ days)

---

Lifecycle Rules

- applied to specific prefix
- applied to specific tags

Transition actions

- move objects between storage classes based on age

Expiration actions

- delete objects after a specified period
- delete old versions (if versioning enabled)
- delete incomplete multipart uploads

S3 Analytics

- helps you decide when to transition objects to IA storage classes
- only for Standard and Standard IA (no One Zone or Glacier)
- 24 to 48 hours to generate report

---

Event notifications

published to:

- SQS
- SNS
- Lambda

It is "simple" but limited. You can only have one configuration per prefix (e.g., you can't have two different rules for the /uploads folder easily).

S3 + Amazon EventBridge (The Modern Way)

How it works: S3 sends all events to the EventBridge Bus. You then write "Rules" to match specific events and send them to targets.

Destinations: Almost any AWS service (over 18 targets), including Step Functions, Kinesis, or even cross-account event buses.

Exam Gotcha: If the question mentions "Advanced filtering" (e.g., "only trigger if the file is larger than 5MB") or "Multiple targets", EventBridge is the answer

---

Performance

S3 Byte Range fetches

- faster downloads for large objects
- retrieve only a portion of an object

---

Batch operations

S3 Inventory -> Athena -> Batch Operations

includes

- objects to perform actions on
- action to be performed
- optional params

perform bulk operations on existing objects with a single request

- modify object metadata
- copy objects between buckets
- encrypt objects
- modify ACLs, tags
- restore archived objects from Glacier
- invoke Lambda functions on objects

---

Storage Lens

Free (around 28 free metrics)

- up to 14 days

Paid (advanced metrics and recommendations)

- up to 15 months

understand, analyze and optimize storage usage and activity across entire organization

- Summary metrics
  - general insights across all accounts and buckets
  - storage bytes, object counts, requests, replication status, etc

- Cost-Optimization metrics
  - identify cost-saving opportunities
  - unused or infrequently accessed objects, incomplete multipart uploads, etc

- Data Protection metrics
  - monitor data protection and security
  - encryption status, public access, replication status, etc

- Access Management metrics
  - analyze access patterns and permissions
  - access frequency, requester pays status, etc

- Event Metrics
  - S3 event notifications

- Performance Metrics
  - request latency, throughput, etc

- Activity Metrics
  - how your storage is requested

- Detailed Status Code metrics

---

Amazon S3 Access Points

The Concept: "Mini-Gates" to the Bucket
Instead of everyone hitting the main bucket gate, you create dedicated "Access Points" (unique hostnames) for each team or application.

- simplify managing access to shared datasets by providing unique, application-specific hostnames with dedicated permissions (IAM policies) and network controls for S3 buckets
- Granular Control: Create hundreds of access points for a single bucket, allowing, for example, separate access policies for different applications or teams.
- Network Security: Restrict access to specific Virtual Private Clouds (VPCs) to keep traffic within private networks.
- Simplified Policy Management: Avoid complex, massive bucket policies by creating smaller, tailored policies per access point.

A common scenario is "Ensure S3 data can only be accessed from our private VPC." You can create an S3 Access Point and set the "Network origin" to VPC.

---

S3 object lambda

With S3 Object Lambda, AWS automatically runs a Lambda function to transform the data before it ever reaches the user.

---

S3 server access logging

S3 Server Access Logging provides a detailed record of every single request made to your S3 bucket.

- requester's account ID
- IP address
- request time
- the specific file (object) they touched
- the action (GET, PUT, DELETE)
- the HTTP status code (200 OK, 403 Forbidden)

Storage: Logs are stored as text files in a Target Bucket that you specify.

Region Rule: The Target Bucket must be in the same AWS Region as the source bucket.

Cost: The feature itself is free. You only pay for the storage space the logs take up in S3.
