# Relational Database Service (RDS)

Managed Service

- automated provisioning, patching
- continuous backups
- monitoring
- Multi-AZ (disaster recovery)
- storage backed by EBS
- no SSH
- auto storage scaling (defined Maximum Storage threshold)

Allows:

- PostgreSQL
- MySQL / MariaDB
- Oracle
- Microsoft SQL Server
- IBM DB2
- Amazon Aurora

---

Read Replicas

- up to 15 read replicas for RDS engines except Oracle and SQL Server
- ASYNC replication
  - free within same region
  - paid cross-region
- can promote read replica to standalone DB instance

Multi-AZ disaster recovery

- SYNC replication
- automatic failover (DNS swap)
- not used for scaling (no read, no write, just failover)
- read replicas can also become Multi-AZ

Multi-AZ DB instance deployment, where Amazon RDS automatically provisions and maintains a synchronous standby replica in a different Availability Zone. The replica database doesn't serve read traffic

![Multi A-Z No Read](pic/rds_multi_az_no_read.png)

Multi-AZ DB cluster deployment, which has a writer DB instance and two reader DB instances in three separate Availability Zones in the same AWS Region. All three DB instances can serve read traffic.

![Multi AZ Read](pic/rds_multi_az_read.png)

---

Single AZ to Multi-AZ upgrade

- can be done w/o downtime
  1. snapshot taken
  2. snapshot restored into a new database instance
  3. sync between primary and new instance

---

RDS Custom

- RDS automates setup, operation and scaling
- connect via SSH
- for applications that require OS access
  - configure settings
  - install patches

---

RDS Backup

in a stopped state storage is still billed, better to take a snapshot and delete the instance

Automated backups

- daily automated backups (during the backup window)
- transaction logs are saved every 5 minutes
- 1 to 35 days retention period

Manual snapshots

- manually triggered by the user
- retained until explicitly deleted

Restoration

- restoring RDS/Aurora backup or a snapshot creates a new database

Can restore MySQL RDS from S3 (on prem -> S3 -> RDS)

Can restore MySQL Aurora from S3 (on prem -- Percona XtraBackup -> S3 -> Aurora)

---

Security

At-Rest Encryption

- data at rest encryption using KMS
- if master is not encrypted, read replicas cannot be encrypted
- to encrypt/decrypt go through DB snapshot & restore

In-Flight Encryption

- SSL/TLS for data in transit
- User/PWD OR IAM roles authentication
- security groups for network access control
- no SSH except on RDS Custom

---

RDS Proxy

- serverless database proxy for RDS
- never publicly accessible, only from VPC
- fully managed, highly available database proxy
- allows applications to pool and share connections
- improves database efficiency and application scalability

---

Babelfish for Aurora PostgreSQL is an extension designed for Amazon Aurora PostgreSQL. It allows the database to interpret commands from applications developed for Microsoft SQL Server. By serving as a translation layer, it converts T-SQL (Microsoft’s SQL dialect) into PostgreSQL, enabling SQL Server applications to run directly on Aurora PostgreSQL with minimal or no changes required to the code.

---

Enhance monitoring metrics include:

- IOPS – the number of I/O operations completed each second.
- Latency – the elapsed time between the submission of an I/O request and its completion.
- Throughput – the number of bytes each second that are transferred to or from disk.
- Queue Depth – the number of I/O requests in the queue waiting to be serviced.

---

Cloudwatch Metrics / RDS

1. Standard CloudWatch Metrics
  - By default, every RDS instance sends basic metrics to CloudWatch every 60 seconds for free. These metrics tell you about the health of the EC2 instance running your database.
  - The "Exam" Constraint: These metrics cannot tell you which specific SQL query is slow. They only show that the entire server is struggling.

2. Enhanced Monitoring
  - How it works: AWS installs an agent on the RDS instance.
  - What you get: CPU usage broken down by process (e.g., "Is it the database process, or is it a rogue script?"), memory breakdown, and disk throughput.

3. RDS Performance Insights
  - Why it's special: It doesn't just show CPU; it shows DB Load (in "Average Active Sessions").
  - It groups that load by SQL statement, user, or host. You can instantly see: "Oh, this one SELECT statement is taking 80% of my CPU time."
  