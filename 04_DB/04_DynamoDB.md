# DynamoDB

Standard and Infrequent Access Table classes

Can scale up to 100s of TB of storage

Made of Tables, each table has a Primary Key (Partition + Sort Key) . Max record size is 400 KB

---

Read/Write Capacity Modes

Provisioned

- specify number of reads/writes per second
- pay for provisioned Read/Write Capacity Units (RCU & WCU)

On-Demand

- pay per request, more expensive
- great for unpredictable workloads

DynamoDB Accelerator (DAX)

- fully managed, highly available, in-memory cache for DynamoDB
- individual object caching
- read congestion (read requests exceed your table's capacity RCUs)
- microsecond latency

DynamoDB Global Tables

- multi-region, fully replicated tables
- Active-Active replication across AWS Regions (can READ and WRITE in any region)
- must enable DynamoDB Streams on the table

Backups

- continuous backups with point-in-time recovery (PITR)
  - optionally enabled for up to 35 days
  - recovery creates a new table

- on-demand backups
  - retained until explicitly deleted
