# Aurora

PostgreSQL and MySQL compatible relational database built for the cloud.

- storage grows in increments of 10GB, up to 128TB
- up to 15 read replicas
- failover is instant (typically less than 30 seconds)

---

High Availability

- 6 copies of data across 3 AZs
  - 4/6 copies req for writes
  - 3/6 copies req for reads

Failover

- One instance writes
- automated failover, less than 30 seconds
- Master + up to 15 replicas

![Aurora Setup](pic/rds_aurora.png)

Squares are replicated data

---

Cluster

- Writer Endpoint
- Reader Endpoint
  - Autoscaling (1-15 replicas)
- Custom Endpoints
  - direct traffic to specific replicas
- Shared Volume storage (auto-expands)

![Aurora Cluster](pic/rds_aurora_cluster.png)

---

Aurora Serverless

- good for infrequent, intermittent or unpredictable workloads (on demand)
- on-demand, auto-scaling configuration for Aurora
- automatically starts up, shuts down, scales capacity up or down based on application needs

---

Aurora Global

- Cross-Region read replicas for disaster recovery
- 1 primary region, up to 5 secondary regions
- typical cross-region replication in less than 1 second
- promoting another region takes less than 1 minute

---

Backups

Automated

- automated backups enabled by default, cannot be disabled
- retention period 1-35 days

Manual

- user initiated snapshots
- retained until deleted by user

Cloning

- create a copy of a database
- fast and storage efficient
- copy-on-write
  - initial copy is very fast
  - only changes use additional storage
