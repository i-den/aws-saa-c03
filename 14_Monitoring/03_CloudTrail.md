# CloudTrail

Provides governance, compliance and audit for your AWS account

- history of events (API calls made on your account)
- management events
  - enabled by default
  - operations that manage resources within your AWS account
  - Creating an EC2 instance (RunInstances), deleting an S3 bucket, creating an IAM user.
- data events
  - disabled by default
  - operations performed on or within a resource (S3 object-level API activity, Lambda function execution activity)
  - Uploading an object to S3 (PutObject), invoking an AWS Lambda function, or reading/writing an item in a DynamoDB table.

---

CloudTrail Insights

- detect unusual operational activity

---

Retention

- stored for up to 30 days
- beyond that - logs stored in S3 buckets, can use Athena to query them

---

CloudTrail Lake

If CloudTrail is the "Black Box" recorder of your AWS account, CloudTrail Lake is the searchable, high-speed database for those recordings.  

In the past, if you wanted to search through 3 years of logs to find who deleted a specific database, you had to move logs from S3 to Athena or a third-party tool like Splunk. CloudTrail Lake simplifies this by providing a managed, SQL-compatible data lake directly within the CloudTrail service.

- query and analyze CloudTrail logs using SQL

---

S3 Log Hardening & Compliance

- Log File Integrity Validation: When turned on, CloudTrail generates a cryptographic hash for every log file it drops into S3. You can use this to prove mathematically to an auditor that the logs have not been tampered with or modified since CloudTrail wrote them.
- KMS Encryption: By default, logs are encrypted via S3 server-side encryption. For strict security, you should configure CloudTrail to use a Customer Managed Key (CMK) via AWS KMS so you can tightly control who can decrypt and read the audit history.
- S3 Object Lock / MFA Delete: To prevent anyone—even an administrator—from deleting log history, store CloudTrail data in an S3 bucket configured with S3 Object Lock in Write-Once-Read-Many (WORM) compliance mode.
