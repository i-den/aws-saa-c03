# AWS Athena

Serveless query service to analyze data in S3 using standard SQL

Uses SQL based on Presto engine to query

Commonly used with AWS Quicksight for BI and data visualization

Use Columnar formats for better performance and lower costs (use Glue to convert the data to):

- Parquet
- ORC

Compress data to reduce storage and improve performance

Partition Data in S3 (/year/month/day/) to reduce the amount of data scanned

Have larger files (128 MB or larger) for better performance

---

Federated Querying

- query data in other databases (RDS, Redshift, DynamoDB, etc.) directly from Athena
- requires Athena Data Source Connectors (hosted on Lambda)
