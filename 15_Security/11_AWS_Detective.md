# AWS Detective

If you have thousands of logs from CloudTrail, VPC Flow Logs, and GuardDuty, it’s nearly impossible for a human to manually cross-reference them to see a pattern.

- Detective automatically ingests these logs and builds a Behavior Graph.
- It uses Graph Theory and Machine Learning to visualize relationships (e.g., "This IP address logged into this IAM Role, which then launched this EC2 instance, which then talked to a known malicious IP").

Automatic Ingestion: You don't "configure" what logs to send. Once enabled, it automatically pulls from VPC Flow Logs, CloudTrail, and GuardDuty.