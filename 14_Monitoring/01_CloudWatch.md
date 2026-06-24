# Cloud Watch

Metric

- variable to monitor (CPU Utilization, Disk Read/Write, Network In/Out)
  - It does NOT natively send Memory (RAM) Utilization or Disk Space OS metrics
- belongs to Namespace (EC2, RDS, Lambda)
- has timestamp

CloudWatch Metrics (Standard vs. Detailed)

- Standard: 5-minute granularity, free
- Detailed: 1-minute granularity, costs $0.30 per metric per month

Metrics Stream

- near real-time stream of CloudWatch metrics to a destination (Kinesis Data Firehose)

Dimension

- attribute of a metric (InstanceId, AutoScalingGroupName)
- up to 30 dimensions per metric

Custom Metrics:

- Memory utilization
- Disk swap utilization
- Disk space utilization
- Page file utilization
- Log collection

---

Logs

- groups (name, usually an app name)
- streams (sequence of log events, usually per instance)
- expiration (retention period, default is never expire)
- can send to S3, Firehose, Lambda...

---

Insights

- querying inside CloudWatch Logs

Container Insights

- monitor, troubleshoot, and alert on your containerized applications and microservices

Lambda Insights

- monitor, troubleshoot, and alert on your Lambda functions

Contributor Insights

- analyze log data to create time series that display top-N contributors
- find bad actors, understand usage patterns, and identify trends

Application Insights

- automatic dashboard and alarms for common application problems

---

Alarms

- monitor a single metric over a time period
- trigger actions (SNS, AutoScaling, EC2 actions)
- states: OK, ALARM, INSUFFICIENT_DATA
- can have multiple conditions (AND, OR)
- can create composite alarms
