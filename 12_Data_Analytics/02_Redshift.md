# Redshift

OLAP (analytics and data warehousing) fully managed data warehouse service

Scales to PBs of data, optimized for complex queries across large datasets

Columnar storage

Provisioned and Serverless

vs Athena: faster queries, joins, aggregations

Leader node and Compute nodes

---

Standard Redshift is a traditional data warehouse. You have to load data into it before you can use it.

- Storage: Data is stored on the local disks of your Redshift cluster nodes (using High-Performance SSDs).
- Performance: Extremely fast because the data is "local" to the compute nodes and highly optimized (columnar format, sort keys, distribution keys).  
- Use Case: Your "Hot" data—information you query every day for dashboards and core business reports.

---

Snapshots & DR

Multi-AZ mode for some clusters

snapshots are point in time backups stored in S3, they are incremental

you can restore a snapshot to a new cluster

automated snapshots are taken every 8 hours or 5 GB of data change, or on a schedule

You can configure Amazon Redshift to copy snapshots of a cluster to another AWS Region for DR

---

Ingestion

With Firehose

S3 using COPY

EC2 instance

---

Redshift Spectrum

Spectrum is a feature of Redshift that allows you to query data directly from Amazon S3 without loading it into Redshift tables.

- Storage: Data stays in your S3 Data Lake (usually in Parquet, CSV, or JSON).
- Performance: Slower than local Redshift but highly scalable. It uses thousands of "hidden" AWS-managed nodes to scan S3 data in parallel.
- The Power Move: You can write a single SQL query that joins a local table in your Redshift cluster with a massive "External Table" in S3.
- 


Query data directly in S3 without loading into Redshift

Must have Redshift cluster
