# Disaster Recovery

Types

- On-Prem => On-Prem
- On-Prem => Cloud
- Cloud Region 1=> Cloud Region 2

RPO (Recovery Point Objective)

- data lost between failure and last backup

RTO (Recovery Time Objective)

- time taken to recover from failure

---

Strategies:

- Backup and Restore
  - use S3, Glacier, etc.
- Pilot Light
  - small version of environment always running
- Warm Standby
  - full system up, but scaled down
- Hot Site / Multi-Site

---

Database Migration Service (DMS)

- migrate databases to AWS easily and securely
- supports
  - homogeneous migrations (e.g., Oracle to Oracle)
  - heterogeneous migrations (e.g., Oracle to Amazon Aurora)
- continuous data replication with CDC
- SCT when migrating from different database engines (e.g., Oracle to Aurora MySQL)

---

MySQL RDS -> Aurora MySQL Migration Example

- DB snapshot from RDS MySQL restored as MySQL Aurora DB
- Create Aurora read replica from your RDS MySQL, and when replication lag is 0, promote it to be standalone

External Database Migration Examples

- External MySQL -> Aurora using Percona XtraBackup
- mysqldump

Using DMS

---

PostgreSQL RDS -> to Aurora PostgreSQL Migration Example

- DB snapshot from RDS PostgreSQL restored as PostgreSQL Aurora DB
- Create Aurora read replica from your RDS PostgreSQL, and when replication lag is 0, promote it to be standalone

External Database Migration Examples

- create a dump file using pg_dump -> S3 -> import aws_s3 Aurora extension

Using DMS

---

On-Premise strategy with AWS

- Ability to download Amazon Linux 2 AMI and run it on-premise using virtualization software
- VM Import/Export
  - import existing virtual machines from your on-premises environment to AWS
- AWS Application Discovery Service
  - helps plan migration projects by gathering information about on-premises data centers
- AWS Database Migration Service (DMS)
  - migrate databases to AWS easily and securely
- AWS Server Migration Service (SMS)
  - automate, schedule, and track incremental replications of live servers

---

AWS Backup

- Centralized Management
  - You create one Backup Plan and apply it to S3, RDS, DynamoDB, EFS, EBS, and even FSx. You don't have to go to each service's individual console

- Cross-Account & Cross-Region Backup
  - Crucial for Disaster Recovery (DR). You can automatically copy backups to a separate AWS account (to protect against a "rogue admin" deleting everything) or a separate region (to protect against a regional outage)

- AWS Backup Vault Lock
  - This is the "Security/Compliance" hero. It allows you to set a policy that makes backups immutable. Even the root user cannot delete a backup until its retention period expires

- automate and manage backups across AWS services
- Create policies - backup plans
  - frequency, backup window, lifecycle policies, etc.
- enforce WORM (Write Once Read Many) compliance (cannot delete backups)

---

Application Discovery Service

Before you move anything, you need to know what you have. This service scans your on-premises data center to identify what’s running and how servers talk to each other.

You install this on your physical servers or VMs. It collects deep data: CPU/RAM usage, OS details, and network dependencies (e.g., "Web Server A always talks to DB Server B")

The Output: It feeds all this data into the AWS Migration Hub, where you can group servers into "Applications" so you don't accidentally migrate a web server and leave its database behind.

- helps plan migration projects by gathering information about on-premises data centers
- agent-based and agentless options

AWS Application Migration Service

Once you have a plan, MGN is the primary service used to actually "Lift and Shift" (Rehost) your servers to AWS with minimal downtime

AWS Replication Agent - You install it on your source servers (on-prem or in another cloud).

- lift-and-shift migration service
- continuously replicates your source servers' block-level data

---

Transfer Large Data

- Over the Internet / Site-to-Site VPN
  - immediate setup
  - long time for large data
  - 180 days

- direct connect
  - long time setup (1 month+)
  - will be quicker, 18 days

- AWS Snowball
  - will take couple Snowballs in parallel
  - about 7 days

- Ongoing Transfer
  - Site-to-Site VPN
  - Direct Connect with DMS
  - DataSync
