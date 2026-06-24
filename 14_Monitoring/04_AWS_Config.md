# AWS Config

It records the configuration details of your AWS resources, logs when they change, and alerts you if they violate a policy

Per Region service, can be aggregated across accounts and regions

---

Config Resources

- supported resource types (EC2 instances, security groups, IAM roles, S3 buckets, RDS instances, Lambda functions, etc.)

---

Resource Timeline

- The Configuration Timeline: If an EC2 instance suddenly stops working, Config lets you look at a visual timeline of that asset. You can see exactly what changed (e.g., "Yesterday at 2:00 PM, an IAM role was detached and Port 22 was opened")

---

Config Rules

- evaluate the configuration of your AWS resources
- can be AWS managed or custom rules (Lambda functions)
- can be triggered on configuration changes, periodic checks, or on-demand
- doesn't deny changes, just reports compliance status

---

Config Remediation

Config does not block a user from creating a bad resource (that's what IAM or SCPs do). Instead, it detects it after it happens and can fix it automatically

- When a resource becomes Non-Compliant, AWS Config can trigger an AWS Systems Manager (SSM) Automation Document or a Lambda function to instantly fix the problem.
- Classic Exam Scenario: A developer launches an S3 bucket and leaves it public. AWS Config detects it, flags it as non-compliant, and immediately triggers an SSM Document to turn off public access automatically.

---

Conformance Packs (Advanced/Enterprise Scaling)

- What it is: A Conformance Pack is a collection of AWS Config rules and remediation actions packaged together into a single YAML template (similar to CloudFormation).
- The Use Case: If a question mentions enforcing an entire compliance standard (like PCI-DSS, HIPAA, or SOC2) across an entire multi-account AWS Organization, you use a Conformance Pack. It deploys the entire rule set across all accounts at once, and member accounts cannot modify or delete them.
